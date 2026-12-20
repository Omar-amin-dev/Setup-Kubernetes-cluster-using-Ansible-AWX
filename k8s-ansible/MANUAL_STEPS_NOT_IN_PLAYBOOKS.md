# Steps done by hand during the build (not automated yet)

1. Host: disable Hyper-V/VBS so VirtualBox works.
2. SSH trust: enable password auth in /etc/ssh/sshd_config.d/60-cloudimg-settings.conf,
   run ssh-copy-id from AWX, copy the key to /root/.ssh, then disable password auth again.
3. AWX docker-compose.yml: mount /var/lib/awx/projects into awx_web and awx_task.
4. VIP migration (after playbook 06):
   a. On each master, regenerate the apiserver cert with the VIP in certSANs
      (kubeadm init phase certs apiserver --config /tmp/kubeadm-patch.yaml), then restart the apiserver pod.
   b. On all nodes, sed 192.168.56.30:8443 -> 192.168.56.50:8443 in kubelet.conf and /root/.kube/config
      (and controller-manager.conf, scheduler.conf, admin.conf on masters), then restart kubelet.
