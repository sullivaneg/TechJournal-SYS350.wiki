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

# 