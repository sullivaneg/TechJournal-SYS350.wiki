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
  * <details><summary><b><u>Click Here: Prereq Verification</u></b></summary><img width="833" height="288" alt="image" src="https://github.com/user-attachments/assets/cfb9c370-fbc8-4a12-837d-203d3d9c9061" /></details>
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
  * <details><summary><b><u>Click Here: Tree Output</u></b></summary><img width="647" height="260" alt="Screenshot 2026-10-08 at 10 17 00 PM" src="https://github.com/user-attachments/assets/73c42de9-b3e7-4a75-99d0-e069c2bf17cb" /></details>

# Windows Server Configuration
"Terraform reads all .tf files in the current directory. You can split your configuration across files for
readability. Terraform does not care which file a block is in; it merges them all. The rubric requires that main.tf is split so I am splitting it into different files."

## Note: Conversion from virt to Terraform
| virt-install Flag | Terraform Argument                          | Notes                                                  |
|-------------------|---------------------------------------------|--------------------------------------------------------|
| --name            | name                                        | Direct Mapping                                         |
| --memory          | memory                                      | Value in KiB                                           |
| --vcpus           | vcpu                                        | Direct Mapping                                         |
| --disk / --cdrom  | terraform_data + provisions + devices.disks | Provisioner copies image; domain attaches via devices. |
| --network         | devices.interfaces                          | Use default or custom network                          |
| --graphics vnc    | devices.graphics with spice                 | Spice with auto_port                                   |
| --autostart       | autostart = true                            | VM starts with host                                    |


## Provider Configuration
1. In `main.tf` write: <br>
<img width="787" height="287" alt="image" src="https://github.com/user-attachments/assets/0e73fdfd-5905-448e-90a3-13d443ab4197" /><br>
2. Initialize Terraform -> `terraform init`<br>
 <details><summary><b><u>Click Here: Successful Terraform Initialization</u></b></summary><img width="781" height="479" alt="image" src="https://github.com/user-attachments/assets/1fdfb118-bd6c-4efe-adaf-08e22ef0483c" /></details>

## Variables
In `variables.tf`, define the following variables:<br>
<img width="809" height="662" alt="image" src="https://github.com/user-attachments/assets/21bd0a6d-433b-4b65-b9a4-bdd4aee04dca" />

## Disk Copy
Add the disk copy to `main.tf` underneath the provider block<br>
<img width="996" height="330" alt="image" src="https://github.com/user-attachments/assets/cd616c5b-e4ea-495f-9676-e2c6638a23ec" /><br>

## Domain (VM) Configuration
<i>This is largest block added, it references the copied disk image, connects to the default network, etc.</I><PLACEHOLDER>

## Outputs.tf
<img width="557" height="126" alt="Screenshot 2026-10-07 at 11 34 34 PM" src="https://github.com/user-attachments/assets/3ecb715d-a34b-4755-840f-76685df54b6e" /><br>

## Terraform.tfvars
<img width="577" height="101" alt="Screenshot 2026-10-07 at 11 37 07 PM" src="https://github.com/user-attachments/assets/b1a1b104-df33-4545-a0a8-c07d210933a4" />

## Deployment
* # Initialize -> `terraform init`
* `terraform plan -var "student_name=esullivan"`
* `terraform apply -var "student_name=esullivan"`
* **Troubleshooting:** `sudo mkdir -p /opt/images`<br>
<img width="674" height="95" alt="Screenshot 2026-10-08 at 1 08 01 PM" src="https://github.com/user-attachments/assets/43aa1187-04b3-414e-9782-75163feccd26" /><br>

## Verification
1. `virsh start esullivan-dc1`     
2. `virsh list --all`<br> 
<img width="463" height="111" alt="Screenshot 2026-10-08 at 1 12 53 PM" src="https://github.com/user-attachments/assets/dc288c04-d768-46d1-95a9-ea45d60eb75c" /><br>
3. Find the graphics display -> In the lab it gives us this command: `virsh vncdisplay esullivan-dc1` but we used VM Spice not VNC so I got an error. I used the command `virsh domdisplay esullivan-dc1`<br>
<img width="631" height="29" alt="Screenshot 2026-10-08 at 1 33 12 PM" src="https://github.com/user-attachments/assets/65bd2034-671e-4ce7-ba2f-c64a7688ab60" /><br>
    * <details><summary><b><u>Click Here: VNC Error</u></b></summary><img width="639" height="36" alt="Screenshot 2026-10-08 at 1 37 44 PM" src="https://github.com/user-attachments/assets/1453b08d-4baa-4cd9-887f-ee0a5920e247" /></details>
4. Find the VM's IP address -> `virsh domifaddr esullivan-dc1`<br>
<img width="635" height="69" alt="Screenshot 2026-10-08 at 1 36 48 PM" src="https://github.com/user-attachments/assets/64a875e7-b132-4c11-aa37-6879ce063cc8" /><br>
5. Using cockpit I changed the VM to VNC and viewed it in my browser<br>
  * <details><summary><b><u>Click Here: Successful Cockpit VM Access</u></b></summary><img width="888" height="555" alt="Screenshot 2026-10-08 at 8 54 56 PM" src="https://github.com/user-attachments/assets/69d6eb51-4f90-4d0a-91a5-7b7a2e00ed62" /></details>

# Windows Client
1. Copy `main.tf`, `variables.tf`, and `outputs.tf` to windows-client
2. Change the variables in `terraform.tfvars`<br>
<img width="631" height="88" alt="Screenshot 2026-10-08 at 9 55 57 PM" src="https://github.com/user-attachments/assets/1de68edd-4607-4764-a468-640a93bc5658" /><br>
3. Deploy
  * `cd windows-client`
  * `terraform init`
  * `terraform apply -var "student_name=esullivan"`<br>
<img width="559" height="94" alt="Screenshot 2026-10-08 at 10 15 35 PM" src="https://github.com/user-attachments/assets/af52fa87-8b57-4f66-9d20-b725ac5b60bb" /><br>
4. Destroy   
  * `sudo mkdir -p /opt/images`    
  * `terraform destroy -var "student_name=esullivan"`<br>   
<img width="615" height="67" alt="Screenshot 2026-10-09 at 10 58 03 PM" src="https://github.com/user-attachments/assets/63e2a6f2-4e89-48fb-9a52-2c875b54b473" />

# Git
1. Add `!*.tfvars` to .gitignore
2. [Link to Module-3-Github Folder](https://github.com/sullivaneg/TechJournal-SYS350/tree/main/module-3-infra)



