# CI/CD and Monitoring Setup on 4 VMs

This project uses Ansible to set up Jenkins, a two-node Kubernetes cluster, and Prometheus with Grafana. A Jenkins pipeline then builds a Docker image, pushes it to Docker Hub, and deploys it to Kubernetes.

## Architecture

| VM | Role | Installed software |
|----|------|--------------------|
| VM1 | Ansible control node and monitoring | Ansible, Docker, Prometheus, Grafana, node_exporter |
| VM2 | CI server | Jenkins, Java 21, Git, Docker, node_exporter |
| VM3 | Kubernetes master | containerd, kubeadm, kubelet, kubectl, Flannel, node_exporter |
| VM4 | Kubernetes worker | containerd, kubeadm, kubelet, kubectl, node_exporter |

```mermaid
flowchart LR
    VM1[VM1: Ansible + Monitoring] -->|SSH| VM2[VM2: Jenkins]
    VM1 -->|SSH| VM3[VM3: K8s Master]
    VM1 -->|SSH| VM4[VM4: K8s Worker]
    GH[GitHub] -->|source code| VM2
    VM2 -->|push image| DH[Docker Hub]
    VM2 -->|SSH + kubectl| VM3
    VM3 -->|schedules pods| VM4
    DH -->|pull image| VM4
```

## Project files

| File | Purpose |
|------|---------|
| `steps.txt` | Commands to run on VM1 |
| `hosts.ini` | Ansible inventory |
| `1-setup-jenkins-vm2.yml` | Sets up Jenkins, Docker, swap and node_exporter |
| `2-setup-k8s-master-vm3.yml` | Initializes the Kubernetes master |
| `3-setup-k8s-worker-vm4.yml` | Joins the worker to the cluster |
| `4-setup-monitoring-vm1.yml` | Sets up Prometheus and Grafana |
| `jenkinsfile` | Build and deploy pipeline |

## Prerequisites

- Four VMs with `dnf` and an `ec2-user` account (such as Amazon Linux 2023 on AWS EC2)
- At least 2 vCPUs and 2 GB RAM on the Kubernetes master
- The SSH private key (`key.pem`) for VM2, VM3 and VM4
- A Docker Hub account
- An application repository with a `Dockerfile`, serving on port 80

### Network ports

| Port | VM | Use |
|------|----|-----|
| 22 | All | SSH |
| 8080 | VM2 | Jenkins |
| 3000 | VM1 | Grafana |
| 9090 | VM1 | Prometheus |
| 9100 | All | node_exporter |
| 6443 | VM3 | Kubernetes API |
| 10250 | VM3, VM4 | kubelet |
| 8472/UDP | VM3, VM4 | Flannel |
| 30000–32767 | VM4 | Application (NodePort) |

Open SSH and the web interfaces only to your own IP. Keep the other cluster and metrics ports inside the VPC.
For our need we use All Traffic 
## Setup

### 1. Install Ansible on VM1

```bash
sudo dnf update -y
sudo dnf install -y python3 python3-pip
pip3 install --user ansible docker
ansible-galaxy collection install community.docker
echo 'export PATH=$PATH:/home/ec2-user/.local/bin' >> ~/.bashrc
source ~/.bashrc
ansible --version
```

### 2. Configure access

Copy `key.pem` to `/home/ec2-user/` on VM1, then set the private IPs in `hosts.ini`:

```ini
[jenkins]
<VM2_IP>   ansible_user=ec2-user ansible_ssh_private_key_file=/home/ec2-user/key.pem

[master]
<VM3_IP>   ansible_user=ec2-user ansible_ssh_private_key_file=/home/ec2-user/key.pem

[worker]
<VM4_IP>   ansible_user=ec2-user ansible_ssh_private_key_file=/home/ec2-user/key.pem

[k8s:children]
master
worker

[all:vars]
ansible_ssh_common_args='-o StrictHostKeyChecking=no'
```

Set the same IPs as `jenkins_ip`, `master_ip` and `worker_ip` in `4-setup-monitoring-vm1.yml`.

```bash
chmod 400 key.pem
ansible all -i hosts.ini -m ping
```

### 3. Run the playbooks in order

> **Warning:** the first playbook deletes existing Jenkins and Docker data on VM2. The second and third reset any existing Kubernetes setup.

```bash
ansible-playbook -i hosts.ini 1-setup-jenkins-vm2.yml
ansible-playbook -i hosts.ini 2-setup-k8s-master-vm3.yml
ansible-playbook -i hosts.ini 3-setup-k8s-worker-vm4.yml
ansible-playbook -i hosts.ini 4-setup-monitoring-vm1.yml
```

The worker playbook needs the join command that the master playbook saves to VM1.

### 4. Configure Jenkins

1. Open `http://<VM2_PUBLIC_IP>:8080` and enter the initial password printed by the first playbook.
2. Install the suggested plugins and the **SSH Agent** plugin.
3. Add these credentials:

   | ID | Type | Value |
   |----|------|-------|
   | `dockerhub` | Username with password | Docker Hub login |
   | `vm-ssh-key` | SSH username with private key | `ec2-user` and the contents of `key.pem` |

4. In `jenkinsfile`, set `DOCKER_IMAGE`, `K8S_MASTER` (VM3's IP) and the Git repository URL.
5. Create a Pipeline job, paste in the contents of `jenkinsfile`, and run it.

### 5. Set up Grafana

1. Open `http://<VM1_PUBLIC_IP>:3000`, log in with `admin` / `admin`, and change the password.
2. Add a Prometheus data source with the URL `http://<VM1_PRIVATE_IP>:9090`.
3. Import a Node Exporter dashboard (for example, ID `1860`).

## Pipeline stages

1. **Clone Code From GIT:** pulls the `main` branch of the application repository.
2. **Build Docker Image:** tags the image with the Jenkins build number.
3. **Login to Docker Hub:** uses the `dockerhub` credential.
4. **Push Image:** uploads the image.
5. **Deploy to Kubernetes:** deletes the old deployment and service, then creates new ones.

## Verify the deployment

On VM3:

```bash
kubectl get nodes
kubectl get pods -o wide
kubectl get svc novaloc93
```

Open `http://<VM4_PUBLIC_IP>:<NODE_PORT>` to see the application. Check the monitoring targets at `http://<VM1_PUBLIC_IP>:9090/targets`.

## Known issues

These come from reading the code; it has not been run.

- **VM1 metrics target:** Prometheus runs in a container, so `localhost:9100` points to the container, not VM1. Use VM1's private IP in that target.
- **Master IP mismatch:** `K8S_MASTER` in `jenkinsfile` differs from the master IP in `hosts.ini`.
- **Public IPs:** the file comments ask for private IPs, but the configured addresses are public. These can change when an instance is stopped and started.
- **Re-running the master playbook:** `cp -i` may leave the old kubeconfig in place. Use `cp -f`.
- **Docker SDK for Python:** it is installed for `ec2-user`, but the monitoring playbook runs as root. If the container tasks cannot import `docker`, install it for root.
- **Old Kubernetes version:** v1.29 is past end of support.
- **Downtime on deploy:** the app is removed before the new version starts, and the NodePort can change. `kubectl set image` would avoid both.
- **Security:** package signature checks are off for the Kubernetes repo (`gpgcheck=0`), SSH host key checks are disabled, and the Jenkins password is printed and saved in plain text.
- **Persistence:** Grafana and Prometheus have no data volumes, so data is lost if the containers are recreated.
