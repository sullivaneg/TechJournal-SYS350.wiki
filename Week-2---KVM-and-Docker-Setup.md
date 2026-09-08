# Overview

# Installing KVM
## Hardware Prerequisites
The CPU must have Intel VT-x or AMD-V extensions, and these must be enabled in the BIOS/UEFI firmware. Server hardware typically has these enabled by default, but desktop systems sometimes ship with them disabled.
1. Check for virtualization support in CPU flags -> `grep -c -E '(vmx|svm)' /proc/cpuinfo` -> answer should be > 0 

<details><summary><b>Click to see Deliverable/Task 1 - Successful Harware Check</b></summary><img width="595" height="37" alt="image" src="https://github.com/user-attachments/assets/56b28c59-8223-4fb3-89e5-eb78f764cfd5" /></details>

## Ubuntu Server Installation
1. Update package index and install KVM packages:   
  * `sudo apt update`    
  * `sudo apt install -y qemu-system-x86 libvirt-daemon-system libvirt-clients \`    
  * `bridge-utils virtinst virt-manager cockpit cockpit-machines`    
2. Add your user to the libvirt group
  * `sudo usermod -aG libvirt $USER`
  * `sudo usermod -aG kvm $USER`
3. Start and enable the libvirtd service -> `sudo systemctl enable --now libvirtd`
4. Verify Installation -> `virsh list -all`

<details><summary><b>Click to see Deliverable/Task 2 - Successful Installation</b></summary><img width="435" height="66" alt="image" src="https://github.com/user-attachments/assets/e58f5691-aa48-4001-8493-81f57b897eef" /></details>

## Verification Commands
1. Check if KVM is available and if acceleration is possible -> `kvm-ok`     
2. Verify kernel modules are loaded -> `lsmod | grep kvm`
3. Comprehensive hardware validation -> `sudo virt-host-validate`

<details><summary><b>Click to see Deliverable/Task 3 - Verification Commands</b></summary>
<img width="1046" height="403" alt="image" src="https://github.com/user-attachments/assets/fa373bdd-6c5d-4737-a8fc-0a13d78c4156" />
 </details>

## Nested Virtualization 
"Nested virtualization allows you to run KVM inside a VM. This course uses nested virtualization so each student can run their own hypervisor environment within a single physical host or cloud instance. The outer hypervisor (the host) passes hardware virtualization extensions through to the inner hypervisor (the guest), enabling a full KVM stack inside the VM."
1. Check current nested virtualization status -> `cat /sys/module/kvm_intel/parameters/nested`
2. Enable nested virtualization (**this is temporary until reboot**)
  * `sudo modprobe -r kvm_intel`
  * `sudo modprobe kvm_intel nested=1`
3. Make persistent (**this step makes it stay**) -> `echo "options kvm_intel nested=1" | sudo tee /etc/modprobe.d/kvm-intel.conf`
4. For AMD Processors use: `echo "options kvm_amd nested=1" | sudo tee /etc/modprobe.d/kvm-amd.conf` 
  * Check if my linux machine has an AMD processor: `grep -m 1 "model name" /proc/cpuinfo`

<details><summary><b>Click to see Deliverable/Task 4 - Nested Virtualization</b></summary>
<img width="915" height="177" alt="image" src="https://github.com/user-attachments/assets/72341e73-3e17-40e1-aafa-b9efea2d6dbc" />
 </details>

# Managing VMs with virsh
"virsh is the command-line tool for managing virtual machines through libvirt. It communicates with the
libvirtd daemon to control VM lifecycle, modify configurations, and manage virtual resources. All virsh
operations require libvirt to be running and the user to have appropriate permissions (typically membership
in the libvirt group or root access)."

## VM Lifecycle Commands (**This is just Info** this step won't work until you create VM's later)
1. List all VMs -> `virsh list --all` -> can access the web console from the link in the result
2. Start a VM -> `virsh start ubuntu-server`
3. Graceful Shutdown -> `virsh shutdown ubuntu-server`
4. Force Stop -> `virsh destroy ubuntu-server`
5. Suspend -> `virsh suspend ubuntu-server`
6. Resume from Suspend -> `virsh resume ubuntu-server`

## VM Definitions with dumpxml and define (**This is just Info** this step won't work until you create VM's later)
1. Export VM definition to XML file -> `virsh dumpxml ubuntu-server > ubuntu-server.xml`
2. Define a VM from XML (creates the VM without starting it) -> `virsh define ubuntu-server.xml`
3. Undefine a VM (removes definition, does not affect disk images) -> `virsh undefine ubuntu-server`
4. Edit VM definition in place -> `virsh edit ubuntu-server`

# Creating VMs with virt-install
## virt-install Syntax 
```    
# Essential flags for virt-install    
virt-install \    
-name vm-name \   
-ram 2048 \   
-vcpus 2 \     
-disk path=/var/lib/libvirt/images/vm-name.qcow2,size=20 \    
-cdrom /path/to/install.iso \    
-os-variant ubuntu22.04 \    
-network bridge=virbr0 \    
-graphics vnc,listen=0.0.0.0 \    
-boot uefi    
```
## Creating a Linux VM
1. Download Ubuntu Server 22.04 ISO
```
wget -P /var/lib/libvirt/images/ \
https://releases.ubuntu.com/22.04/ubuntu-22.04.5-live-server-amd64.iso
```

2. Create Ubuntu VM
```
virt-install \
-name ubuntu-server \
-ram 4096 \
-vcpus 4 \
-disk path=/var/lib/libvirt/images/ubuntu-server.qcow2,size=40,format=qcow2 \
-cdrom /var/lib/libvirt/images/ubuntu-22.04.5-live-server-amd64.iso \
-os-variant ubuntu22.04 \
-network bridge=virbr0 \
-graphics vnc,listen=127.0.0.1,port=-1 \
-boot uefi
```

3. Install with Default Info
After you get to a screen in the terminal that hangs with the message that reads:
```
Domain is still running. Installation may be in progress.
Waiting for the installation to complete.
```

Login to your server using Cockpit and click on "Virtual Machines" and complete the
installation. https: /yourServerIP:9090 and login with your cncs-sysadmin credentials. When
you get to the end of the install and reboot, the console you were in will return to the
CLI.

<details><summary><b>Click to see Deliverable/Task 5 - Ubuntu VM Installed</b></summary>
<img width="1399" height="683" alt="image" src="https://github.com/user-attachments/assets/21062f16-6751-4f51-b9f5-63ca52fbca1e" />
 </details>

## Creating a Windows VM (for reference only)
```
virt-install \
-name win-server \
-ram 8192 \
-vcpus 4 \
-disk path=/var/lib/libvirt/images/win-server.qcow2,size=80,format=qcow2 \
-cdrom /var/lib/libvirt/images/WindowsServer2022.iso \
-disk path=/var/lib/libvirt/virtio-win.iso,device=cdrom,bus=sata \
-os-variant win2022 \
-network bridge=virbr0,model=virtio \
-graphics vnc,listen=0.0.0.0,port=-1 \
-boot uefi
```

## Copy-on-Write and Snapshots
* Create a snapshot of a running Vm's disk
```
virsh snapshot-create-as --domain ubuntu-server \
    -- name "pre-upgrade" \
    --description "Snapshot before system upgrade"
```
* List snapshots for a VM -> `virsh snapshot-list ubuntu-server`
* Revert to a snapshot -> `virsh snapshot-revert ubuntu-server -snapshotname "pre-upgrade"`
* Delete a snapshot -> `virsh snapshot-delete ubuntu-server -snapshotname "pre-upgrade"`

<details><summary><b>Click to see Deliverable/Task 5 - Ubuntu VM Installed</b></summary>
<img width="517" height="95" alt="image" src="https://github.com/user-attachments/assets/3d6a22cd-135e-40c6-b1a1-a7ae9166f4c3" />
 </details>

# Essential Docker Commands
1. Install Docker -> `sudo apt install docker.io docker-compose-v2`
2. Pull an image from a registry -> `sudo docker pull nginx:latest`
3. Run a container
```
docker run -d \
--name web-server \
-p 8080:80 \
-v /data/nginx/html:/usr/share/nginx/html:ro \
nginx:latest
```

4. List running containers -> `docker ps`
5. List all containers -> `docker ps -a`
6. View container logs -> `docker logs -f web-server`
7. Execute a command in a running container -> `docker exec -it web-server /bin/bash`
8. Stop and remove a container -> `docker stop web-server` -> `docker rm web-server`
9. Remove an image -> `docker rmi nginx:latest`

<details><summary><b>Click to see Deliverable/Task 6 - Docker Installation</b></summary>
<img width="1098" height="98" alt="image" src="https://github.com/user-attachments/assets/be6f3c3f-872e-4258-93fb-7e36780ca265" />
 </details>

# Docker Compose
Add all of this information into docker-compose.yml.
```
# docker-compose.yml
# Defines a three-tier application: web server, app, and database
# Top-level 'services' key lists each container in the stack
services:
# Frontend: Nginx reverse proxy serving static files
web:
# Pull the Nginx image from Docker Hub
image: nginx:latest
ports:
# Map host port 8080 to container port 80
- "8080:80"
volumes:
# Mount local ./html directory into Nginx's web root (read-only)
- ./html:/usr/share/nginx/html:ro
depends_on:
# Wait for 'app' to start before starting 'web'
- app
# Backend: Python application server
app:
# Use the official Python 3.12 slim image
image: python:3.12-slim
environment:
# Connection string uses the 'db' service name as the hostname
- DATABASE_URL=postgres://db:5432/myapp
volumes:
# Named volume for persistent application data
- app-data:/app/data
# Database: PostgreSQL
db:
# PostgreSQL 15 from Docker Hub
image: postgres:15
volumes:
# Named volume so database data survives container removal
- pg-data:/var/lib/postgresql/data
environment:
# Required: sets the PostgreSQL superuser password
- POSTGRES_PASSWORD=secret
# Top-level 'volumes' key declares named volumes managed by Docker
# These persist across 'docker compose down' unless you pass -v
volumes:
app-data:
pg-data:
```
1. Start services `docker compose up -d`
2. View running services `docker compose ps`
3. View logs for all services `docker compose logs -f`
4. Stop and remove all services `docker compose down`
5. Stop and remove including volumes `docker compose down -v`

<details><summary><b>Click to see Deliverable/Task  - Docker Compose</b></summary>
<img width="1098" height="119" alt="image" src="https://github.com/user-attachments/assets/3be2c569-2528-414d-b5c1-eb4a4a5841b5" />
 </details>

# Reflection

1. What did you like the most about this exercise?
I thought it was cool to set up VMs. I have experience in the backend of Proxmox but I've never set up VMs that could be managed from a web interface on a Linux machine before. 

2. What did you like the least about this exercise?
At times I found that the lab documentation confused me. For example, there were a couple of things labelled as tasks that were installing and setting up docker or docker compose and within the same code block, uninstalling or shutting them down. For me, it was confusing whether all of it was the task or just the setup.