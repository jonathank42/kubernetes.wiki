    qm create 300 --name kinetic-cloud --memory 4096 --sockets 1 --cores 2 --net0 virtio,bridge=vmbr0,tag=30
    qm set 300 --agent enabled=1
    wget https://cloud-images.ubuntu.com/kinetic/current/kinetic-server-cloudimg-amd64.img
    qm importdisk 300 kinetic-server-cloudimg-amd64.img slow
    rm kinetic-server-cloudimg-amd64.img
    qm set 300 --scsihw virtio-scsi-pci --scsi0 slow:vm-300-disk-0
    qm set 300 --boot c --bootdisk scsi0
    qm set 300 --ide2 slow:cloudinit
    qm set 300 --sshkey id_rsa.pub
    ssh-keygen 
    qm set 300 --sshkey /root/,ssh/id_rsa.pub
    qm set 300 --sshkey id_rsa.pub
    qm set 300 --sshkey /root/.ssh/id_rsa.pub
    qm template 300
    qm clone 300 201 --full --name k8s-node-01
    qm clone 300 202 --full --name k8s-node-02
    qm clone 300 203 --full --name k8s-node-03
    qm set 201 --ipconfig0 ip=10.1.30.31/24,gw=10.1.30.1
    qm set 202 --ipconfig0 ip=10.1.30.32/24,gw=10.1.30.1
    qm set 203 --ipconfig0 ip=10.1.30.33/24,gw=10.1.30.1
    qm set 201 --nameserver 10.1.20.2
    qm set 202 --nameserver 10.1.20.2
    qm set 203 --nameserver 10.1.20.2
    for i in {201..203}; do qm resize $i scsi0 60G; done
    for i in {201..203}; do qm set $i --onboot=1; done
    for i in {201..203}; do qm start $i; done