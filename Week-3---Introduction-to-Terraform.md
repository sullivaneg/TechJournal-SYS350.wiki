# Objective
Last lab we set everything up by hand. This is not always the best option because it's not reproducible, not version-controlled, not scalable and not auditable. 

# Clean Up
We are going to remove all Docker containers, networks, volumes and images from Module 1. 

## Docker Clean-Up
1. Stop all running containers -> `sudo docker stop $(docker ps -q)`
2. Remove all containers -> `sudo docker rm $(docker ps -aq)`
3. Remove all images -> `sudo docker rmi $(docker images -q) -f`
4. Remove all volumes -> `sudo docker volume rm $(docker volume ls -q)`
5. Remove all networks (except default ones) -> `sudo docker network rm $(docker network ls | grep -v "bridge\|host\|none" | awk '/ / {print $1}')`
6. Remove all build cache -> `sudo docker builder prune -a -f`

## Libvirt Clean-Up
1. List all VMs (running and stopped) -> `virsh list --all`<br>     
2. Stop all running VMs -> `for i in $(virsh list --name --state-running); do virsh destroy "$i"; done`     
<img width="878" height="48" alt="image" src="https://github.com/user-attachments/assets/ccc60d69-a3bc-4a9b-9cfe-2fe7b94675ad" /><br>     
3. Remove all VMs (undefine with associated storage) -> `virsh list --all --name | xargs -I {} virsh undefine {} --remove-all-storage`<br>     
4. List all virtual networks -> `virsh net-list --all`<br>     
5. Stop all active networks -> `virsh net-list --active --name | xargs -I {} virsh net-destroy {}`<br>     
6. Remove all networks -> `virsh net-list --all --name | xargs -I {} virsh net-undefine {}`<br>     
7. List all storage pools -> `virsh pool-list --all`<br>     
8. Stop all active pools -> `virsh pool-list --active --name | xargs -I {} virsh pool-destroy {}`<br>     
9. Remove all storage pools -> `virsh pool-list --all --name | xargs -I {} virsh pool-undefine {}`<br>     
10. Delete all volumes in default pool -> `virsh vol-list default | awk 'NR>2 {print $1}' | xargs -I {} virsh vol-delete {} --pool default`<br>    
11. Remove all snapshots for all VMs -> `virsh list --all --name | xargs -I {} virsh snapshot-list {} --name 2>/dev/null | xargs -I {} virsh snapshot-delete {} {}`<br>    
12. Remove all saved VM states -> `virsh list --all --name | xargs -I {} virsh managedsave-remove {} 2>/dev/null`<br>    
13. Clean up leftover disk images (careful - this deletes files!)<br>    
13a.  Remove libvirt image files -> `rm -rf /var/lib/libvirt/images/*`<br>    
13b. Remove qemu files -> `rm -rf /var/lib/libvirt/qemu/*`<br>     
14. Nuclear option - remove everything:<br>    
14a. Stop and remove all VMs -> `virsh list --running --name | xargs -I {} virsh destroy {} && virsh list --all --name | xargs -I {} virsh undefine {} --remove-all-storage`<br>    
15. Remove all networks -> `virsh net-list --all --name | xargs -I {} virsh net-destroy {} 2>/dev/null && virsh net-list --all --name | xargs -I {} virsh net-undefine {}`<br>     
16. Remove all storage pools and volumes -> `virsh pool-list --active --name | xargs -I {} virsh pool-destroy {} && virsh pool-list --all --name | xargs -I {} virsh pool-undefine {}`<br>     
17. Clean disk images -> `sudo rm -rf /var/lib/libvirt/images/*`<br>    

## Nested Virtualization Cleanup
1. Remove persistent nested virt config:     
  * `sudo rm -f /etc/modprobe.d/kvm-intel.conf`    
  * `sudo rm -f /etc/modprobe.d/kvm-amd.conf`    
2. Verify nested virt is disabled after next reboot     
  * `sudo modprobe -r kvm_intel 2>/dev/null`    
  * `sudo modprobe kvm_intel 2>/dev/null`     
  * `cat /sys/module/kvm_intel/parameters/nested`     


## Full Verification
*Click the drop downs to see the screenshot*
<details><summary><b>Docker: Should Show Empty Lists</b></summary>
<img width="745" height="270" alt="image" src="https://github.com/user-attachments/assets/046a3261-449e-4022-a999-a694d50ba37a" /></details>
<details><summary><b>libvirt: Should show no VMs, only default network</b></summary>
<img width="878" height="572" alt="image" src="https://github.com/user-attachments/assets/b058b18f-5092-41ba-be87-32dfb1a7984e" /></details>    
<details><summary><b>libvirt: libvirtd should still be running</b></summary>
<img width="603" height="79" alt="image" src="https://github.com/user-attachments/assets/e87fee74-9696-47ab-bedd-fd5e389843db" /></details>

# Terraform + Docker
## Install Terraform
[Documentation](https://developer.hashicorp.com/terraform/install#linux)
1. `Sudo apt-get update && sudo apt install -y gpg`
2. `wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg`
3. `sudo apt update && sudo apt install terraform`

## Creating Main.tf
[Click here to see my main.tf file](https://github.com/sullivaneg/TechJournal-SYS350/blob/main/module-2/docker/main.tf)

## Testing
1. Initialize the working directory -> `terraform init`
2. Preview -> `terraform plan -var="student_name=esullivan"
3. Create the resources -> `terraform apply -var="student_name=esullivan" -var="host_port=8080"` -> type yes when prompted
4. Verify the docker container is running -> `docker ps`    
<img width="1123" height="80" alt="image" src="https://github.com/user-attachments/assets/50bebb87-568e-4b1d-8dd0-8efc002661ea" />
4.1. Troubleshooting: `sudo usermod -aG docker $USER` -> `newgrp docker`
5. `Terraform State List`
<img width="646" height="100" alt="image" src="https://github.com/user-attachments/assets/bd610f10-18e5-4250-b9aa-013b711229ed" />
6. Tear down resources when done -> `terraform destroy -var="student_name=esullivan"`

# Terraform + Libvirt
## Creating main-libvirt.tf
[Click here to see my main-libvirt.tf file](https://github.com/sullivaneg/TechJournal-SYS350/blob/main/module-2/libvirt/main-libvirt.tf)

## Testing
1. `terraform init`
2. `terraform plan -var="student_name=esullivan"`
3. `terraform apply -var="student_name=esullivan"`

### AppArmor Issue Troubleshooting
> <img width="1114" height="242" alt="image" src="https://github.com/user-attachments/assets/929f6866-e799-4758-aecc-2bbaf1ad32cc" /><br>       
> * `sudo nano /etc/libvirt/qemu.conf`     
> * Find the line `#security_driver = "selinux", "apparmor"` and change it to `security_driver = "none"`    
> * Restart and reapply -> `sudo systemctl restart libvirtd` -> `terraform apply -var="student_name=esullivan"`    
> * Success!    
> <img width="869" height="187" alt="image" src="https://github.com/user-attachments/assets/8b0d7af8-1b8b-48b0-b5f6-22c931a5ee84" />

4. verify the VM is running -> `virsh list --all`
<img width="561" height="86" alt="image" src="https://github.com/user-attachments/assets/d5cfedb1-52ee-432b-92cb-42ba24d194b0" />

5. Verify the network exists -> `virsh net-list --all` 
<img width="570" height="114" alt="image" src="https://github.com/user-attachments/assets/fd89ab03-ea2e-4ec8-be5c-9d7eadaa1097" />
6. `terraform state list`    
<img width="762" height="117" alt="image" src="https://github.com/user-attachments/assets/ae39e619-309c-4fd7-9166-22a659f09372" />

7. Tear down -> `terraform destroy -var="student_name=esullivan"`

# State Management and Git
The state file (terraform.tfstate) is Terraform's memory. It stores the mapping between your configuration and the real infrastructure - resource IDs, attributes, dependencies, and metadata. Without it, Terraform cannot know what it manages.
**Always add terraform state files to .gitignore**    
```    
# .gitignore for Terraform projects
.terraform/     
terraform.tfstate    
terraform.tfstate.backup    
terraform.tfstate.*.backup     
*.tfvars     
!example.tfvars     
crash.log    
override.tf    
override.tf.json    
*_override.tf    
*_override.tf.json    
```    
## Setting up my github
1. Create Key and Connect to server
  * `ssh-keygen -t ed25519 -C "<EMAIL>"`
  * `cat ~/.ssh/id_ed25519.pub`
2. Copy key and go to `Settings` -> `SSH and GPG Keys` -> `New SSH Key` in Github. Paste the key there.
3. Test Connection -> `ssh -T git@github.com`
4. Fill out global information
  * `git config --global user.name "<NAME>"`
  * `git config --global user.email "<EMAIL>"`
5. Initialize the repo and create .gitignore
  * `git init`
  * `git branch -M main`
  * `nano .gitignore` -> Copy the block from above    
<img width="576" height="238" alt="image" src="https://github.com/user-attachments/assets/84dd3ffc-7a23-4a0e-b6e4-28798c441084" /><br>
6. Add files
  * `git add .gitignore`
  * `git add docker/main.tf`
  * `git add libvirt/main-libvirt.tf`
7. Git commit with message
8. Use `Git Status` to check for state files before pushing
9. Connect to repo and push
  * `git remote add origin git@github.com:<USERNAME>/<REPO>.git`
  * My repo is empty so I don't need to run this, but for documentation sake you run this to pull: `git pull origin main --allow-unrelated-histories --no-rebase --no-edit`
  * `git push -u origin main`
10. `git log --oneline`<br>
<img width="677" height="56" alt="image" src="https://github.com/user-attachments/assets/af22e4d4-34af-401a-a829-1ea2b73c147e" /><br>
<img width="805" height="142" alt="image" src="https://github.com/user-attachments/assets/a52efeb2-ebdf-46ed-bc7f-ae4bcaf90216" />
