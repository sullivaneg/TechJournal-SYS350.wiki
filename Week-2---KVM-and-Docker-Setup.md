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

