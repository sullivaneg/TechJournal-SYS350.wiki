# Overview
In this lab I will be using pre-built qcow2 images with the Terraform libvirt provider. I will be deploying Windows and Ubuntu VMs on KVM. 
**To see notes from this module, not directly related to the steps and deliverables, [click here](https://github.com/sullivaneg/TechJournal-SYS350/wiki/Week-4-Notes)**

### Notes about KVM VMs with Terraform
* dmacvicar/libvirt is a Terraform provider that managed KVM virtual machines through libvirt.
* A qcow2 file is a complete VM disk image. We will be downloading these images to /opt/images on the KVM host. 

# Lab Setup
1. Check Host Requirements
  * `kvm-ok`
  * `systemctl status libvirtd`
  * <details><summary><b><u>Prereq Verification</u></b></summary><img width="833" height="288" alt="image" src="https://github.com/user-attachments/assets/cfb9c370-fbc8-4a12-837d-203d3d9c9061" /></details>
2. Create the images directory and download the images     

| Image File                    | OS                  |
|-------------------------------|---------------------|
| /opt/images/win2k25.qcow2     | Windows Server 2025 |
| /opt/images/win11.qcow2       | Windows 11          |
| /opt/images/ubuntu22.04.qcow2 | Ubuntu 22.04        |

  * Make the directory -> `sudo mkdir -p /opt/images`
  * Download the Windows Server 2025 -> `sudo wget http://192.168.3.205:3000/win2k25.qcow2 -O /opt/images/win2k25.qcow2`
  * Download the Windows 11 -> `sudo wget http://192.168.3.205:3000/win11.qcow2 -O /opt/images/win11.qcow2`
  * Download the Ubuntu -> `sudo wget http://192.168.3.205:3000/ubuntu22.04.qcow2 -O /opt/images/ubuntu22.04.qcow2`
3. Create Project Directories
  * <details><summary><b><u>Tree Output</u></b></summary><img width="511" height="422" alt="image" src="https://github.com/user-attachments/assets/d31933d6-86cc-4455-ab02-0a16ffb345d4" /></details>

# Windows Server Configuration
## Provider Configuration
In 

