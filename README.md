# Highly Available Kubernetes Cluster Built with Ansible AWX

![Ansible AWX](https://img.shields.io/badge/Ansible_AWX-17.1.0-EE0000?logo=ansible&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.29.15-326CE5?logo=kubernetes&logoColor=white)
![Calico](https://img.shields.io/badge/CNI-Calico_v3.27.0-FB8C00)
![HAProxy](https://img.shields.io/badge/HAProxy-+_Keepalived_VIP-1B5E20)
![Vagrant](https://img.shields.io/badge/Vagrant-1868F2?logo=vagrant&logoColor=white)

This project builds a **5-node Kubernetes cluster that keeps working when one control-plane node dies**. Five virtual machines are created with Vagrant, and **Ansible AWX** then installs and joins everything in the right order. You press one button in a web page, and the cluster builds itself.

**In one sentence:** Vagrant makes the machines, AWX configures them, and a floating IP address keeps the cluster reachable even if a master goes down.

## Table of Contents
1. [Project Overview & Screenshot](#1-project-overview--screenshot)
2. [Tech Stack](#2-tech-stack)
3. [Project Workflow](#3-project-workflow)
4. [Deployment Steps](#4-deployment-steps)
5. [Troubleshooting](#5-troubleshooting)
6. [Authors](#6-authors)

---

## 1. Project Overview & Screenshot

### What you get
- **3 master nodes** (the "brain" of Kubernetes) and **2 worker nodes** (where applications run).
- **No single point of failure** at the entrance: HAProxy and Keepalived share one virtual IP, `192.168.56.50`, so `kubectl` and all nodes keep working if any one master goes down.
- **One-click rebuild:** five Ansible playbooks, run by AWX in a fixed order.
- **A full record of every problem** met on the way, with its fix (see [Troubleshooting](#5-troubleshooting)).

### The machines

| Name | IP address | What it does | CPU | RAM |
|------|-----------|--------------|-----|-----|
| `awx` | `192.168.56.22` | Runs AWX, the tool that automates the build | 2 | 4 GB |
| `master-1` | `192.168.56.30` | Control plane, etcd, HAProxy, Keepalived | 2 | 2 GB |
| `master-2` | `192.168.56.31` | Control plane, etcd, HAProxy, Keepalived | 2 | 2 GB |
| `master-3` | `192.168.56.32` | Control plane, etcd, HAProxy, Keepalived | 2 | 2 GB |
| `worker-1` | `192.168.56.33` | Runs workloads | 2 | 4 GB |
| `worker-2` | `192.168.56.34` | Runs workloads | 2 | 4 GB |
| VIP | `192.168.56.50` | The shared "front door" address (no machine of its own) | - | - |

Everything runs on one Windows laptop (about 47 GB RAM, 12 logical processors) with Vagrant and VirtualBox. All machines use Ubuntu 22.04 on the private network `192.168.56.0/24`.

### Words used in this project

| Word | Plain meaning |
|------|---------------|
| **AWX** | A web page that runs Ansible playbooks for you, stores the SSH key safely and keeps a log of every run |
| **Inventory** | The list of servers AWX manages, split into groups (`Masters`, `Workers`) |
| **Credential** | The stored SSH key AWX uses to log in to the servers |
| **Project** | The folder that holds the playbooks (here, `k8s-ansible`) |
| **Job template** | One saved recipe: this playbook, on this inventory, with this credential |
| **Workflow** | A chain of job templates that run one after another |
| **etcd** | The database where Kubernetes keeps its state. It runs on each master ("stacked") |
| **HAProxy** | A load balancer: it receives requests on port `8443` and passes them to a working API server on port `6443` |
| **Keepalived / VIP** | Keepalived moves one shared IP (the VIP) to another master if the current holder fails |

### The AWX setup

| Object | Name |
|--------|------|
| Organization | `k8s-lab` |
| Credential | `k8s` (Machine type, user `root`, SSH key) |
| Inventory | `k8s-cluster` (5 hosts, groups `Masters` and `Workers`) |
| Project | `k8s-ansible` (Manual, stored on the AWX server) |
| Job templates | `01-k8s-prerequisites`, `02-haproxy-setup`, `03-master-init`, `04-master-join`, `05-worker-join`, plus `06-haproxy-keepalived-ha` for the HA upgrade |
| Workflow | `k8s-full-cluster-deploy` (chains templates 01 to 05, each step runs only if the previous one succeeded) |

### What is in this repository
```text
.
├── vagrant/Vagrantfile                  # creates the 5 cluster machines
├── k8s-ansible/                         # the AWX project
│   ├── MANUAL_STEPS_NOT_IN_PLAYBOOKS.md # the few steps done by hand
│   ├── playbooks/
│   │   ├── 01_prerequisites.yml         # every node
│   │   ├── 02_haproxy.yml               # master-1
│   │   ├── 03_master_init.yml           # master-1
│   │   ├── 04_master_join.yml           # master-2 and master-3
│   │   ├── 05_worker_join.yml           # worker-1 and worker-2
│   │   └── 06_haproxy_keepalived_ha.yml # HA upgrade, all masters
│   └── roles/                           # the tasks the playbooks use
│       ├── common/
│       ├── k8s_prerequisites/
│       ├── k8s_master_init/
│       ├── k8s_master_join/
│       └── k8s_worker_join/
└── images/                              # screenshots used below
```

### Screenshots

**1. Right after the build (workflow stages 1 to 5).** All 5 nodes are `Ready` on Kubernetes v1.29.15 with containerd 2.2.5, and Calico, CoreDNS, the 3 etcd members and the 3 API servers are `Running`. The control plane still answers at `https://192.168.56.30:8443`, because the virtual IP did not exist yet.

![Cluster after the build](images/cluster-verification.jpg)

**2. The virtual IP answers.** From `master-2`, `curl -k https://192.168.56.50:8443/healthz` returns `ok`. The `ip addr` line prints nothing here because `master-2` is not the master holding the VIP at that moment, which is expected.

![VIP health check](images/vip-healthcheck.jpg)



---

## 2. Tech Stack

| What | Tool |
|------|------|
| Virtual machines | Vagrant, VirtualBox (plugins `vagrant-hostmanager`, `vagrant-vbguest`) |
| Operating system | Ubuntu 22.04 LTS |
| Automation | Ansible, Ansible AWX 17.1.0 (Docker Compose) |
| Container runtime | containerd 2.2.5 |
| Kubernetes | kubeadm, kubelet, kubectl v1.29.15 |
| Pod network | Calico v3.27.0, pod range `192.168.0.0/16` |
| High availability | HAProxy (port `8443`) and Keepalived (virtual IP `192.168.56.50`) |
| Troubleshooting tools | `kubectl`, `crictl`, `etcdctl`, `journalctl`, `systemctl` |

---

## 3. Project Workflow

```mermaid
flowchart TB
    ADM["You<br/>click Launch in AWX"] --> WF

    subgraph AWX["AWX - 192.168.56.22"]
        direction TB
        WF["Workflow<br/>k8s-full-cluster-deploy"] --> T1["01 prerequisites"] --> T2["02 haproxy"] --> T3["03 master init"] --> T4["04 master join"] --> T5["05 worker join"]
        T5 -.-> T6["06 HA upgrade<br/>HAProxy + Keepalived"]
    end

    T5 -->|"SSH"| CL
    T6 -.->|"SSH"| CL

    subgraph CL["Kubernetes cluster - 192.168.56.0/24"]
        direction TB
        VIP(["Floating VIP 192.168.56.50:8443"])
        subgraph MAS["3 masters: HAProxy :8443, API server :6443, etcd"]
            direction LR
            M1["master-1 .30"]
            M2["master-2 .31"]
            M3["master-3 .32"]
        end
        subgraph WRK["2 workers"]
            direction LR
            W1["worker-1 .33"]
            W2["worker-2 .34"]
        end
        VIP -.-> M1
        VIP -.-> M2
        VIP -.-> M3
        WRK -->|"API requests"| VIP
    end
```

### What each stage does

| Stage | Playbook | Runs on | What happens |
|-------|----------|---------|--------------|
| 1 | `01_prerequisites.yml` | all nodes | Turns off swap, loads kernel modules, sets network settings, tells kubelet which IP to use, turns off automatic updates, installs containerd and kubeadm/kubelet/kubectl 1.29 |
| 2 | `02_haproxy.yml` | `master-1` | Installs HAProxy on port `8443` |
| 3 | `03_master_init.yml` | `master-1` | Runs `kubeadm init` (pod range `192.168.0.0/16`), installs Calico, saves the join commands |
| 4 | `04_master_join.yml` | `master-2`, `master-3`, one at a time | Creates a fresh join token, joins the master, fixes the etcd address if needed, waits for `Ready`, adds it to HAProxy |
| 5 | `05_worker_join.yml` | `worker-1`, `worker-2`, one at a time | Creates a fresh join token, joins the worker, waits for `Ready` |
| HA upgrade | `06_haproxy_keepalived_ha.yml` | all 3 masters | Puts HAProxy and Keepalived on every master and creates the VIP (priorities: `master-1` 110, `master-2` 105, `master-3` 100) |

Each stage in the workflow starts only if the one before it succeeded, so a failure stops the chain instead of piling up confusing errors.

---

## 4. Deployment Steps

### Step 1: Prepare the Windows laptop
VirtualBox and Windows' own virtualization (Hyper-V / VBS) cannot run together. In an Administrator PowerShell:
```powershell
bcdedit /set hypervisorlaunchtype off
reg add "HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard" /v "EnableVirtualizationBasedSecurity" /t REG_DWORD /d 0 /f
```
Turn off **Core Isolation → Memory Integrity** in Windows Security, reboot, and check that `systeminfo | findstr "Virtualization"` no longer says VBS is *Running*. Then install the plugins:
```powershell
vagrant plugin install vagrant-vbguest
vagrant plugin install vagrant-hostmanager
```
> This breaks WSL2 and other tools that need Hyper-V. Turn Hyper-V back on if you need them later.

### Step 2: Make sure AWX is ready
AWX is installed separately. You need:
- **AWX 17.1.0** running at `http://192.168.56.22`, and an admin login.
- AWX's `web` and `task` containers able to see the folder `/var/lib/awx/projects`. If they cannot, add this line under both services in `docker-compose.yml` and restart (details in [Troubleshooting](#5-troubleshooting), problem 4):
```yaml
volumes:
  - "/var/lib/awx/projects:/var/lib/awx/projects:rw"
```

### Step 3: Create the 5 machines
```powershell
cd vagrant
vagrant up master-1
vagrant up master-2 master-3 worker-1 worker-2
vagrant hostmanager
```
Masters get 2 GB of RAM and workers 4 GB (`MASTER_RAM` and `WORKER_RAM` in the Vagrantfile). The Vagrantfile also sets `config.vm.boot_timeout = 800`, so Vagrant waits up to 800 seconds for a slow first boot instead of giving up early.

### Step 4: Let AWX log in to every node without a password
**4a. On the AWX machine,** create a dedicated key:
```bash
ssh-keygen -t ed25519 -C "awx-ansible" -f /root/.ssh/id_ed25519 -N ""
```
**4b. On the Windows laptop,** switch SSH password login on for a moment (Vagrant boxes turn it off, so the key cannot be installed otherwise):
```powershell
foreach ($node in @("master-1","master-2","master-3","worker-1","worker-2")) {
  vagrant ssh $node -- "sudo sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/' /etc/ssh/sshd_config.d/60-cloudimg-settings.conf && sudo systemctl restart ssh"
}
```
**4c. On the AWX machine,** install the key, copy it to `root`, and test:
```bash
NODES="192.168.56.30 192.168.56.31 192.168.56.32 192.168.56.33 192.168.56.34"
for ip in $NODES; do ssh-copy-id -o StrictHostKeyChecking=accept-new -i /root/.ssh/id_ed25519.pub vagrant@$ip; done
for ip in $NODES; do
  ssh vagrant@$ip "sudo mkdir -p /root/.ssh && sudo cp ~/.ssh/authorized_keys /root/.ssh/authorized_keys && sudo chmod 700 /root/.ssh && sudo chmod 600 /root/.ssh/authorized_keys"
done
for ip in $NODES; do ssh root@$ip "hostname"; done
```
**4d.** When all five answer with their name, set `PasswordAuthentication no` again on each node. If you rebuilt the machines, first clear the old fingerprints: `ssh-keygen -f /root/.ssh/known_hosts -R <ip>`.

### Step 5: Set up AWX
**5a. Copy the project to the AWX machine.** From PowerShell in the AWX Vagrant folder:
```powershell
vagrant scp .\k8s-ansible awx:/tmp/k8s-ansible
```
Then on the AWX machine:
```bash
sudo mkdir -p /var/lib/awx/projects
sudo mv /tmp/k8s-ansible /var/lib/awx/projects/
sudo chmod -R a+rX /var/lib/awx/projects/k8s-ansible
```
**5b. Create the AWX objects** in the web page, in this order:

| # | Where | What to enter |
|---|-------|---------------|
| 1 | Organizations | Name `k8s-lab` |
| 2 | Credentials | Name `k8s`, organization `k8s-lab`, type **Machine**, username `root`, paste the private key from `/root/.ssh/id_ed25519`, escalation method `sudo` |
| 3 | Inventories | Name `k8s-cluster`. Add 5 hosts, each with `ansible_host: <ip>` (the IPs in the table above). Add the groups `Masters` (master-1, master-2, master-3) and `Workers` (worker-1, worker-2) |
| 4 | Projects | Name `k8s-ansible`, source **Manual**, playbook directory `k8s-ansible` |
| 5 | Templates → Job Template | Create the five templates below. Inventory `k8s-cluster`, project `k8s-ansible`, credential `k8s`, tick **Enable Privilege Escalation** |
| 6 | Templates → Workflow Template | Name `k8s-full-cluster-deploy`. In the Visualizer, add the five job templates in order, each link set to **On Success** |

> Group names are **case-sensitive**. The playbook says `hosts: Workers`, so the group must be spelled exactly `Workers`.

| Job template | Playbook | Timeout |
|--------------|----------|---------|
| `01-k8s-prerequisites` | `playbooks/01_prerequisites.yml` | default |
| `02-haproxy-setup` | `playbooks/02_haproxy.yml` | default |
| `03-master-init` | `playbooks/03_master_init.yml` | default |
| `04-master-join` | `playbooks/04_master_join.yml` | 900 s |
| `05-worker-join` | `playbooks/05_worker_join.yml` | 900 s |

The join playbooks join **one node at a time** (`serial: 1`), because two masters joining etcd at the same moment can clash. The 900 s timeout stops AWX from cutting off a slow join.

### Step 6: Build the cluster and check it
Launch `k8s-full-cluster-deploy` and watch the boxes turn green. The first time, you can also run each template alone and read its **PLAY RECAP** at the bottom. A good run has `failed=0` and `unreachable=0` for every host:
```text
master-2 : ok=13  changed=9  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
master-3 : ok=13  changed=9  unreachable=0  failed=0  skipped=0  rescued=0  ignored=0
```
Then check the real cluster from the AWX machine (a green badge alone is not proof):
```bash
ssh root@192.168.56.30 "kubectl get nodes -o wide"
ssh root@192.168.56.30 "kubectl get pods -A"
ssh root@192.168.56.30 "kubectl cluster-info"
```
You should see:
- **5 nodes `Ready`:** three `control-plane` and two workers, all `v1.29.15` with `containerd://2.2.5`.
- **Everything in `kube-system` `Running`:** `calico-node` x5, `calico-kube-controllers`, `coredns` x2, `etcd` x3, `kube-apiserver` x3, `kube-controller-manager` x3, `kube-scheduler` x3, `kube-proxy` x5.
- **The control plane answering** at `https://192.168.56.30:8443` (the screenshot above).

At this point there are 3 masters, but every client still goes through `master-1`'s address. The next step fixes that.

### Step 7: Add the floating VIP
**7a. Install HAProxy and Keepalived on all masters.** Create a job template `06-haproxy-keepalived-ha` (same inventory, project and credential, playbook `playbooks/06_haproxy_keepalived_ha.yml`, escalation on) and launch it. Then check:
```bash
ssh root@192.168.56.30 "ip addr show enp0s8 | grep 192.168.56.50"
curl -k https://192.168.56.50:8443/healthz     # prints: ok
```
The health check is shown in screenshot 2.

**7b. Make the API certificate accept the VIP.** The original certificate only knew the real node IPs. Run this on **each of the three masters**:

<details>
<summary>Show the commands</summary>

```bash
cat > /tmp/kubeadm-patch.yaml << 'EOT'
apiVersion: kubeadm.k8s.io/v1beta3
kind: ClusterConfiguration
kubernetesVersion: v1.29.15
controlPlaneEndpoint: 192.168.56.50:8443
apiServer:
  certSANs:
  - 192.168.56.30
  - 192.168.56.31
  - 192.168.56.32
  - 192.168.56.50
  - 10.96.0.1
  - master-1
  - master-2
  - master-3
EOT
cp -r /etc/kubernetes/pki /etc/kubernetes/pki.bak
rm /etc/kubernetes/pki/apiserver.crt /etc/kubernetes/pki/apiserver.key
kubeadm init phase certs apiserver --config /tmp/kubeadm-patch.yaml
crictl ps | grep apiserver | awk '{print $1}' | xargs -r crictl stop
systemctl restart kubelet
```
</details>

**7c. Point every node at the VIP** instead of `master-1`:

<details>
<summary>Show the commands</summary>

```bash
for ip in 192.168.56.30 192.168.56.31 192.168.56.32 192.168.56.33 192.168.56.34; do
  ssh root@$ip "sed -i 's/192.168.56.30:8443/192.168.56.50:8443/g' /etc/kubernetes/kubelet.conf /root/.kube/config 2>/dev/null; systemctl restart kubelet"
done
for ip in 192.168.56.30 192.168.56.31 192.168.56.32; do
  ssh root@$ip "sed -i 's/192.168.56.30:8443/192.168.56.50:8443/g' /etc/kubernetes/controller-manager.conf /etc/kubernetes/scheduler.conf /etc/kubernetes/admin.conf 2>/dev/null; systemctl restart kubelet"
done
```
</details>

**7d. Check:** `kubectl get nodes` must work through `192.168.56.50:8443` with no certificate errors and no `--insecure-skip-tls-verify`. Screenshot 3 shows `kubectl cluster-info` answering at the VIP.

> Steps 7b and 7c are done by hand (they are listed in `k8s-ansible/MANUAL_STEPS_NOT_IN_PLAYBOOKS.md`), so a full rebuild needs them again.

### Step 8: Prove it survives a failure
Switch off the master that holds the VIP and check that the cluster keeps working:
```bash
ssh root@192.168.56.30 "shutdown -h now"
sleep 30
ssh root@192.168.56.31 "ip addr show enp0s8 | grep 192.168.56.50"   # the VIP moved to a surviving master
ssh root@192.168.56.31 "kubectl get nodes"                          # still answers
```
**Result in this lab: passed.** The VIP moved to a surviving master and `kubectl` kept working. API calls can pause for a few seconds while the VIP moves, and running workloads are not affected. Start the machine again with `vagrant up master-1`.

### The final state

| Item | Value |
|------|-------|
| Kubernetes | v1.29.15 |
| Container runtime | containerd 2.2.5 |
| Pod network | Calico v3.27.0, `192.168.0.0/16` |
| Entry point to the API | VIP `192.168.56.50:8443` |
| etcd | Stacked on the 3 masters |
| AWX | 17.1.0 (Docker Compose) |

### Ideas for the next improvement
These are not problems with the build. They are the next things worth doing.
- **Start with the VIP:** run playbook 06 before `kubeadm init` and use `192.168.56.50:8443` from the beginning. That removes Steps 7b and 7c.
- **Keepalived health check:** use a negative weight (for example `-20`) so the VIP also moves if only HAProxy stops on the master holding it. Test it with `systemctl stop haproxy`.
- **Node IP lookup:** the `192.168.56` lookup returns two addresses on the master that holds the VIP. Use `ansible_host` before re-running playbooks 01 or 06 on a live cluster.
- **Calico on two network adapters:** set `IP_AUTODETECTION_METHOD=interface=enp0s8` and check pod-to-pod traffic across nodes.
- **HAProxy timeouts:** the default 50 seconds can cut `kubectl logs -f` and `exec`. Raise them.
- **Hard-coded values:** move the IPs, the interface name and the Keepalived password (`auth_pass`) into variables or an AWX credential.
- **Ready check:** the worker wait-for-Ready task uses `ignore_errors`, so also check `kubectl get nodes` after a run.
- **Control-plane restarts:** `kube-controller-manager` and `kube-scheduler` restart every so often on the 2 GB masters (see screenshot 3). Check their previous logs (`kubectl -n kube-system logs <pod> --previous`) for leader-election timeouts, check clock drift with `timedatectl`, and consider more RAM for the masters.
- **Versions:** `containerd.io` is not pinned, and Kubernetes 1.29 reached end of life on 2025-02-28. Plan a `kubeadm upgrade` to a supported release.

### Quick-reference commands

<details>
<summary>Show the commands</summary>

```bash
# Cluster health
kubectl get nodes -o wide
kubectl get pods -A
kubectl cluster-info

# etcd members: every PEER and CLIENT address must be 192.168.56.x, never 10.0.2.15
kubectl -n kube-system exec etcd-master-1 -- etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/peer.crt \
  --key=/etc/kubernetes/pki/etcd/peer.key \
  member list -w table

# containerd and CRI
systemctl status containerd
crictl ps -a
crictl logs <container-id>
crictl images

# Fresh join commands (run on master-1)
kubeadm token create --print-join-command                       # worker join
CERT=$(kubeadm init phase upload-certs --upload-certs 2>/dev/null | tail -1)
echo "<worker-join-command> --control-plane --certificate-key ${CERT}"   # master join

# Reset a node that failed to join
kubeadm reset -f
rm -rf /etc/cni/net.d /root/.kube

# VIP and Keepalived
ip addr show enp0s8 | grep 192.168.56.50
curl -k https://192.168.56.50:8443/healthz
systemctl status keepalived haproxy
```
```powershell
# Vagrant and VirtualBox recovery (Windows)
vagrant status
vagrant reload <node>
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" list runningvms
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" startvm "<vm-name>" --type separate
```
</details>

---

## 5. Troubleshooting

Every problem below really happened during this build. Find your symptom, then read the fix.

### Windows and virtual machines

| # | What you see | Why it happens | Fix |
|---|--------------|----------------|-----|
| 1 | `vagrant up` stops with *Timed out while waiting for the machine to boot* although the VM is running | Windows virtualization (Hyper-V / VBS) fights with VirtualBox | Do Step 1: turn off Hyper-V launch, Memory Integrity and VBS, then reboot. Also raise `config.vm.boot_timeout` in the Vagrantfile (800 seconds in this project) so slow boots are not cut off |
| 2 | `kex_exchange_identification: Connection reset`: the SSH port is open but login fails | `sshd` inside the VM did not start properly after a cold start | Open the VM window with `VBoxManage startvm <vm-name> --type separate`, log in as `vagrant`, run `sudo systemctl restart ssh` |
| 3 | `REMOTE HOST IDENTIFICATION HAS CHANGED!` after rebuilding the VMs | The AWX machine remembers the old VMs' fingerprints for the same IPs | Run `ssh-keygen -f /root/.ssh/known_hosts -R <ip>` for each node, then redo Step 4 |

### AWX

| # | What you see | Why it happens | Fix |
|---|--------------|----------------|-----|
| 4 | *There are no available playbook directories* when creating the project | The AWX containers cannot see `/var/lib/awx/projects` | Add the volume line (Step 2) to both `web` and `task` in `docker-compose.yml`, then `docker-compose down && docker-compose up -d` |
| 5 | *The role 'X' was not found* | AWX runs jobs from a temporary folder, so a short role name cannot be found | Refer to roles with `{{ playbook_dir }}/../roles/X` (already done in these playbooks) |
| 6 | *Could not match supplied host pattern* and every host is skipped | The group name in the playbook and in AWX differ in capital letters | Use exactly `Masters` and `Workers` |
| 7 | The Playbook dropdown on a job template is empty | The project did not sync, or points at the wrong folder | Check the project status is green and the folder holds the `.yml` files |
| 8 | A join job is cut off before it ends | The default timeout is too short on nested virtualization | Set the job template timeout to 900 seconds |
| 9 | `Permission denied (publickey)` on the first SSH test | Vagrant boxes turn password login off, so the key cannot be installed | Turn password login on for a moment, run `ssh-copy-id`, turn it off again (Step 4) |

### Building Kubernetes

| # | What you see | Why it happens | Fix |
|---|--------------|----------------|-----|
| 10 | etcd errors such as `failed to dial endpoint https://10.0.2.15:2379`, joins hanging on `10.0.2.15`, or `kube-apiserver` in `CrashLoopBackOff` | Every VM has two network cards: a NAT card (`10.0.2.15`, only for internet) and a private card (`192.168.56.x`). Kubernetes picked the first one, which other nodes cannot reach | Be explicit: find the `192.168.56.x` address and use it for kubelet `--node-ip` and for `--apiserver-advertise-address`. For a node already joined, fix the etcd file with `sed 's\|10.0.2.15\|<ip>\|g' /etc/kubernetes/manifests/etcd.yaml` and correct the member with `etcdctl member update` |
| 11 | `kubeadm join` fails or hangs with an identity error | The token or the control-plane certificate key (valid about 2 hours) had expired because an old join command was reused | Create a fresh token and certificate key right before every join, in the same play |
| 12 | Joining two masters at once fails or damages the join | Two masters joining etcd at the same moment clash | Use `serial: 1` |
| 13 | HAProxy install fails with *Could not get lock /var/lib/dpkg/lock-frontend* | `unattended-upgrades` was holding the package lock | Stop and disable it before installing packages. The `common` role now does this automatically |
| 14 | kubeadm stops at *container runtime is not running* / `unknown service runtime.v1.RuntimeService` | containerd's config was never regenerated: the package already ships a small `config.toml`, so a task guarded with `creates:` skipped the generation | Always run `containerd config default > /etc/containerd/config.toml`, then set `SystemdCgroup = true` and restart containerd. This is now an ordered task in `k8s_prerequisites` |
| 15 | `kubeadm init` fails on a port conflict | HAProxy and the API server both wanted port `6443` | Keep the API server on `6443` and put HAProxy on `8443`, in every playbook and kubeconfig |

### High availability and certificates

| # | What you see | Why it happens | Fix |
|---|--------------|----------------|-----|
| 16 | After powering off `master-1`, `kubectl get nodes` fails (`no route to host`) and every node shows `NotReady`, even though the other API servers answer on `6443` | HAProxy existed only on `master-1`, and every kubeconfig and `kubelet.conf` pointed at `192.168.56.30`. There were three masters but one door | Install HAProxy and Keepalived on all three masters, create the VIP `192.168.56.50`, and move every config to it (Step 7) |
| 17 | After switching to the VIP: `x509: certificate is valid for 10.96.0.1, 192.168.56.30, 192.168.56.31, not 192.168.56.50` | The API certificate was made at `kubeadm init`, before the VIP existed | Re-issue it with `kubeadm init phase certs apiserver` and a config that lists the VIP in `certSANs` (Step 7b). Check with `openssl x509 -in /etc/kubernetes/pki/apiserver.crt -noout -text \| grep -A3 "Subject Alternative Name"` |

### Lessons that apply everywhere
- **High availability needs every layer to be redundant:** the entry point, the control plane and the data store, not just three masters.
- **Never let tools guess a network card:** set the IP explicitly for kubelet, kubeadm and etcd.
- **Make playbooks safe to run twice:** guard installs, config files and `kubeadm init`.
- **Create expiring secrets just before you use them:** join tokens and certificate keys time out.
- **Plan certificate addresses:** adding a new address later means re-issuing certificates.
- **Check one layer at a time:** test the API server on `6443` directly before blaming everything.
- **Plan ports early:** pick `8443` for HAProxy and `6443` for the API server and use them everywhere.
- **Fail loudly, recover gracefully:** health checks, retries and a wait for `Ready` help a long build survive slow machines.

---

## 6. Authors

| Name | Role | Contribution |
|------|------|--------------|
| **Omar Mohamed Amin Youssef** | DevOps and Application Support Engineer | Designed the architecture, wrote the Ansible roles and playbooks, built the AWX project and workflow, tested the failover, and wrote the documentation |

Contact: omarmohamedamin0793@gmail.com

**Acknowledgments:** Ansible AWX, Ansible, kubeadm, Calico, HAProxy and Keepalived.
