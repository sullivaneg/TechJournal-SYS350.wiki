# Overview
In this lab I'm going to be building a Terraform project that deploys Docker services and KVM virtual Machines.

**Github Link:** [module-5/enterprise-build](https://github.com/sullivaneg/TechJournal-SYS350/tree/main/module-5)<br>

**Note:** I did most of this lab but forgot to save my GitHub, so I need to start over, so certain screenshots might show information from further in the lab.
***
# Set Up
1. Create the Project Directory structure<br>
<img width="609" height="157" alt="Screenshot 2026-11-04 at 9 44 18 AM" src="https://github.com/user-attachments/assets/80401f71-d2e6-4284-a167-abceaad0a971" /><br>
2. Create the .gitignore file<br>
<img width="569" height="209" alt="gitignore" src="https://github.com/user-attachments/assets/6c17fdab-9e07-4854-8d4f-e1d5976bafe1" /><br>

# Phase 1: Main.tf Providers and Student_Name Variable
### Provider Block
<img width="734" height="396" alt="provider block" src="https://github.com/user-attachments/assets/42c8d2e4-0234-428a-bb4e-910afb41172c" />

### Student Name Variable
<img width="657" height="159" alt="student-name-variable" src="https://github.com/user-attachments/assets/1dc5deb8-6157-4fd4-8670-82cddebf0462" />

### Phase 1 Deliverables
<details><summary><b><u>Click Here: Terraform Init</u></b></summary><img width="742" height="282" alt="Phase 1 Terraform Init" src="https://github.com/user-attachments/assets/b1ac26ed-d3ba-43fc-9411-ec8a125110b4" /></details>
<details><summary><b><u>Click Here: Terraform Validate</u></b></summary><img width="592" height="35" alt="Phase 1 Terraform Validate" src="https://github.com/user-attachments/assets/688a55d4-dfba-4118-948a-f33e66036264" /></details>

*** 

# Phase 2: Variables and the Control Panel
## Add to Main.tf
1. **Service Variable**<br>
Each key in `services` is a short name like gitea or Wordpress. Terraform builds the full container name using that key. The `network` field names a network segment. Terraform uses that to create subnet names.<br>
<img width="656" height="213" alt="Screenshot 2026-11-04 at 10 05 52 AM" src="https://github.com/user-attachments/assets/95c34069-98f5-4f28-a75f-c1a3e8a1a298" /><br>

2. **VMs Variable**<br>
Each key in `vms` is a full domain name. We prefix it with our student name in tfvars. The `os` field selects an os profile from `locals`.<br>
<img width="721" height="261" alt="vms" src="https://github.com/user-attachments/assets/15517da7-bfcb-4b17-b528-cdac13b2d2ef" /><br>

3. **Networks Variable**<br>
<img width="610" height="99" alt="networks" src="https://github.com/user-attachments/assets/62413287-67b5-4d92-b39d-bbbdab37fc5f" /><br>

4. **Corp_Octet Variable**<br>
<img width="836" height="170" alt="Corp_octet" src="https://github.com/user-attachments/assets/5296702c-2411-4641-b733-222ae9859932" /><br>

5. **Image Paths**<br>
These point at the VM images we downloaded in earlier labs.<br>
<img width="752" height="293" alt="image paths" src="https://github.com/user-attachments/assets/90801163-3cdc-4d7f-82bf-f919bffbed4c" /><br>

6. **OS Profiles with Locals**<br>
Windows VMs need different resources than Ubuntu Vms, we store those differences in `locals`.<br>
<img width="743" height="568" alt="OS Profiles" src="https://github.com/user-attachments/assets/f3fa567c-728f-451f-b41a-47a8755d6032" /><br>
  * Merged VM Map<br>
  <img width="647" height="228" alt="Merged VM Map" src="https://github.com/user-attachments/assets/87c33639-e399-4826-9c86-c0d645334d4a" /><br>

## Edit Terraform.tfvars
We're going to define the variables we have been using in the main.tf file in the `terraform.tfvars` file.<br>
<img width="566" height="167" alt="phase 2 tfvars" src="https://github.com/user-attachments/assets/5ae551d7-9244-4ab0-9026-754cba7c5f10" />

### Phase 2 Deliverables
<details><summary><b><u>Click Here: Terraform Validate</u></b></summary><img width="547" height="37" alt="phase 2 tf validate" src="https://github.com/user-attachments/assets/f2c81fe3-0ca9-474a-a26c-8f54013cbe24" /></details>
<details><summary><b><u>Click Here: Terraform Plan (Read Note)</u></b></summary>I have resources defined because as I mentioned, I am redoing the first part of this lab, therefore the Terraform Plan will show that resources are being allocated.<br> <img width="753" height="255" alt="phase 2 tf plan" src="https://github.com/user-attachments/assets/c1087f66-06b7-4e28-851b-0fcf3a6bfb3b" />
</details>

*** 

# Phase 3: Docker Networks and Containers
## Add to Main.tf
1. **Docker Network Resource**<br>
Each segment in `var.networks` becomes one bridge network that is named using `student_name` and the segment key.<br>
<img width="493" height="111" alt="docker network resource" src="https://github.com/user-attachments/assets/2f5930e2-2234-48d9-a41f-2ead0bc50bd9" /><br>
2. **Docker Container Resource**<br>
One resource block handles every service. `for_eac` iterates through `services`.<br>
<img width="634" height="332" alt="Docker Container Resource" src="https://github.com/user-attachments/assets/9422eaab-55ed-47a6-9346-d6e5c6616d75" /><br>

## Add Gitea to terraform.tfvars
Gitea needs one container, one network, and two ports (HTTP and SSH).<br>
<img width="507" height="168" alt="gitea" src="https://github.com/user-attachments/assets/8ef70b77-1037-4ab5-b163-6a9db9567594" /><br>

## Plan and Apply
I have Gitea, MySQL, and Wordpress in my services because I am redoing the first part of this lab. Therefore they will also initiate when I use terraform apply. I highlighted the parts that should be showing up at this step.<br>
1. `terraform plan`<br>
<img width="977" height="170" alt="phase 3 plan" src="https://github.com/user-attachments/assets/b15e8077-53fd-4ef0-8203-faa8aadb3cc8" /><br>
2. `terraform apply` (If this part wasn't already created, this would show the creation of these resources)<br>
<img width="955" height="186" alt="phase 3 apply" src="https://github.com/user-attachments/assets/a3ec0cc8-28ee-498d-9f51-946701bcd8e3" /><br>

## Verify
1. The Containers are running<br>
<img width="949" height="74" alt="image" src="https://github.com/user-attachments/assets/ed9e1013-9b53-4bb7-8049-56d1844d5b5f" /><br>
2. Networks were created<br>
<img width="899" height="73" alt="phase 3 verify network" src="https://github.com/user-attachments/assets/c45af64e-2e69-4791-9aa0-d35bd3fa068d" /><br>
3. Navigate to gitea via browser<br>
<img width="866" height="464" alt="gitea browser" src="https://github.com/user-attachments/assets/143d4a0f-c70b-4951-a5d8-918eab9340f8" /><br>

    > **Note**: Every Additional Docker Service will follow the same the same three steps
    > 1. Pick a short key and an image from Docker Hub.
    > 2. Assign a network segment and host ports from your range.
    > 3. Add one entry to services in tfvars. Run terraform apply.<br>
    > 
    > You do not write new resource blocks. The docker_container.service resource already handles every entry.

### Phase 3 Deliverables
<details><summary><b><u>Click Here: Terraform State List (Read Note)</u></b></summary>Again, I'm past this part so it's showing additional containers, I highlighted what should be created at this step.<br> <img width="890" height="106" alt="phase 3 terraform state list" src="https://github.com/user-attachments/assets/18879453-fec3-47eb-a83c-db3bc3f2771b" /></details>

*** 

# Wordpress + MySQL
Gitea runs alone, Wordpress needs a MySQL server, database name, user, and password at first boot. In Docker Compose you would declare both services and a shared network. To do this here, we are going to add MySQL and Wordpress as two entries on the same network segment in `services`.

## Add to Terraform.tfvars
1. Add MySQL to the `services` map<br>
<img width="497" height="184" alt="MySQL" src="https://github.com/user-attachments/assets/73c687d4-8612-420a-8971-73fa5ea49e55" /><br>
2. Add Wordpress to the `services` map<br>
<img width="522" height="177" alt="Wordpress" src="https://github.com/user-attachments/assets/e7499433-3c92-427e-8c5a-8760808de56c" /><br>

## Apply and Verify WordPress (Phase 4 Deliverables)
<details><summary><b><u>Click Here: Terraform Apply (Read Note)</u></b></summary>It's already running!<br> <img width="944" height="184" alt="wordpress apply" src="https://github.com/user-attachments/assets/e75664c2-21a9-4df0-a0c1-8869b159936d" /></details>
<details><summary><b><u>Click Here: docker ps</u></b></summary><img width="875" height="76" alt="wordpress ps" src="https://github.com/user-attachments/assets/895b05a6-f6d6-4179-a3a2-e8f09361bbeb" /></details>
<details><summary><b><u>Click Here: Navigate to WordPress in Browser</u></b></summary><img width="953" height="646" alt="wordpress browser" src="https://github.com/user-attachments/assets/edf47a7a-ce5b-46cc-bb90-217ab1597f80" /></details>

## Cross-Network Isolation Check
1. Get the MySQL Container IP on the Web Segment -> `docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' esullivan-mysql`<br>
<img width="1037" height="32" alt="mysql ip" src="https://github.com/user-attachments/assets/91c7fcbc-b787-40d1-ae04-0def18b1f915" /><br>
2. Try to reach MySQL from a container on a different network -> `docker run --rm --network esullivan-devops-net curlimages/curl \ curl -m 3 http://<mysql-ip>:3306 || echo "Blocked (expected)"`<br> 
<img width="880" height="131" alt="network segmentation" src="https://github.com/user-attachments/assets/4c9f71e8-7115-42c4-8bc8-d1ee4757c0e5" /><br>

*** 

# Add the Remaining Services
| Service     | Image                              | Segment  | Internal | External |
|-------------|------------------------------------|----------|----------|----------|
| Draw.io     | jgraph/drawio:latest               | devops   | 8080     | 3001     |
| Vaultwarden | vaultwarden/server:latest          | internal | 80       | 3002     |
| StirlingPDF | frooodle/s-pdf:latest              | internal | 8080     | 3003     |
| PrivateBin  | privatebin/nginx-fpm-alpine:latest | internal | 8080     | 3004     |
| MySQL       | mysql:8.0                          | web      | 3306     | 3005     |
| WordPress   | wordpress:latest                   | web      | 80       | 3006     |
| Grafana     | grafana/grafana:latest             | internal | 3000     | 3007     |
| Jellyfin    | jellyfin/jellyfin:latest           | internal | 8096     | 3008     |

## Add to terraform.tfvars
1. **Draw.io**<br>
<img width="448" height="92" alt="drawio" src="https://github.com/user-attachments/assets/a78c4a81-e5b4-4f0d-b56a-45f0023ac497" /><br>

2. **Vaultwarden**<br>
Vaultwarden has two environment variables that need to be added, `ADMIN_TOKEN` and `I_REALLY_WANT_VOLATILE_STORAGE`<br>
<img width="499" height="134" alt="vaultwarden" src="https://github.com/user-attachments/assets/6ce00d77-fc60-4fb8-9f74-672c1a9b9202" /><br>

3. **StirlingPDF**<br>
<img width="446" height="93" alt="stirlingpdf" src="https://github.com/user-attachments/assets/7b862300-90eb-4740-a8da-76f3055e8b58" /><br>

4. **PrivateBin**<br>
<img width="477" height="99" alt="privatebin" src="https://github.com/user-attachments/assets/cff0f7db-d11b-424a-8717-00485d5aa54b" /><br>

5. **Grafana**: This one is one of my choices.<br>
<img width="508" height="94" alt="grafana" src="https://github.com/user-attachments/assets/7cbd3a8b-fba7-4918-bba1-5e422aa37c17" /><br>

6. **Jellyfin**: This is my other choice.<br>
<img width="475" height="98" alt="jellyfin" src="https://github.com/user-attachments/assets/887bc71d-57a9-4f6f-a748-44c046f61a0b" />

### Phase 5 Deliverables
<details><summary><b><u>Click Here: Terraform Validate</u></b></summary>It's already running!<br> <img width="555" height="40" alt="phase 5 tf validate" src="https://github.com/user-attachments/assets/379b6895-aeca-4b16-9aeb-55efed8e4e84" /></details>
<details><summary><b><u>Click Here: Terraform Apply (All Services)</u></b></summary> Services already started:<br> <img width="939" height="113" alt="phase 5 apply" src="https://github.com/user-attachments/assets/a614068d-e650-4d73-9047-990e54a6e89c" /><br> Services Starting:<br> <img width="649" height="98" alt="phase 5 apply 2" src="https://github.com/user-attachments/assets/b94be525-6f4b-4964-a2e1-daea58e4d259" /><br> </details>

<details><summary><b><u>Click Here: Terraform Apply (One Service Commented Out)</u></b></summary>
Jellyfin commented out:<br>
<img width="515" height="100" alt="jellyfin commented" src="https://github.com/user-attachments/assets/52ba03af-1026-48fd-b2f3-c571078c5f93" /><br>
Services already started:<br>
<img width="995" height="195" alt="phase 5 services" src="https://github.com/user-attachments/assets/da00f37a-5603-4bc9-8ab4-a7f8a66676ca" /><br>
Jellyfin destroyed:<br>
<img width="943" height="156" alt="jellyfin destroyed" src="https://github.com/user-attachments/assets/88d69830-3eaf-4893-b5a7-791df44e8e72" />
</details>

<details><summary><b><u>Click Here: Navigate to Browser for All Services</u></b></summary>

Gitea <IP>:3000<br>
<img width="1039" height="541" alt="gitea again" src="https://github.com/user-attachments/assets/5c9a9313-f17c-41a6-b66a-da90af421f61" /><br>

Draw.io <IP>:3001<br>
<img width="1041" height="580" alt="drawio" src="https://github.com/user-attachments/assets/f3ae19f5-d6d1-45b5-aa9b-3afd5b80d736" /><br>

VaultWarden <IP>:3002<br>
Container is up and working, the actual API can't load without HTTPS (this might be a Safari browser setting).
<img width="1039" height="652" alt="Vaultwarden" src="https://github.com/user-attachments/assets/fe72577c-5586-44e3-a31d-19a7e6e8e443" /><br>

Stirling PDF <IP>:3003<br>
<img width="1038" height="527" alt="stirling PDF" src="https://github.com/user-attachments/assets/4d153163-f5d8-4a67-9de5-f17f1c7fe04a" /><br>

PrivateBin <IP>:3004<br>
<img width="1037" height="654" alt="PrivateBin 2" src="https://github.com/user-attachments/assets/dafb8fb1-9630-4c8d-85de-54cb6d0d8e4a" /><br>

WordPress <IP>:3007<br>
<img width="1039" height="633" alt="WordPress" src="https://github.com/user-attachments/assets/b5ac140c-b145-43b1-9960-9bb13c1e5824" /><br>

Grafana \<IP\>:3008<br>
<img width="1039" height="543" alt="Grafana" src="https://github.com/user-attachments/assets/3ec1a0d2-b50d-4c9b-a773-8c5f065c30f0" /><br>

Jellyfin <IP>:3009<br>
<img width="1036" height="595" alt="jellyfin browser" src="https://github.com/user-attachments/assets/0634254e-6a8a-4677-96e2-0a1a1b6d6d4b" />

</details>

## Phase 5 Network Segmentation Tests
I wasn't sure specifically what to test for this, but it said to test in the rubric.
### Test 1: Test that the devops segment CAN'T reach the web segment (same as above)
1. Get the MySQL Container IP on the web segment -> `docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' esullivan-mysql`<br>
<img width="1045" height="34" alt="Screenshot 2026-11-04 at 3 31 43 PM" src="https://github.com/user-attachments/assets/28c74e4a-ad27-452a-b8c1-65d6d1c37f86" /><br>
2. Try to reach it from a container on devops-net<br>
    > ```
    > docker run --rm --network esullivan-devops-net curlimages/curl \
    >     curl -m 3 http://172.18.0.2:3306 || echo "Blocked (expected)"
    > ```
    <img width="875" height="62" alt="Screenshot 2026-11-04 at 3 33 09 PM" src="https://github.com/user-attachments/assets/39bd1f21-7651-47b0-8f25-8c5697beb8ff" /><br>

### Test 2: Test that devops CAN'T reach internal
1. Get the MySQL Container IP on the internal segment -> `docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' esullivan-vaultwarden`<br>
<img width="1045" height="34" alt="Screenshot 2026-11-04 at 3 31 43 PM" src="https://github.com/user-attachments/assets/28c74e4a-ad27-452a-b8c1-65d6d1c37f86" /><br>
2. Try to reach it from a container on devops-net<br>
    > ```
    > docker run --rm --network esullivan-devops-net curlimages/curl \
    >     curl -m 3 http://172.19.0.2:80 || echo "Blocked (expected)"
    > ```
    <img width="1053" height="61" alt="network segmentation" src="https://github.com/user-attachments/assets/c357b0bc-0fc3-49c2-a155-87b266777130" /><br>

### Test 3: Test that devops CAN reach devops
1. Try to reach it from a container on devops-net<br>
    > ```
    > docker run --rm --network esullivan-devops-net curlimages/curl \
    >     curl -m 3 http://192.168.3.204:3000
    > ```
    <img width="933" height="311" alt="Screenshot 2026-11-04 at 3 38 36 PM" src="https://github.com/user-attachments/assets/8b4b8fbe-5a74-4fb9-891c-86ccf7630695" /><br>

*** 

# KVM VM's & Cloud-Init
1. Add the "libvirt_network.corp" resource to `main.tf`<br>
<img width="655" height="306" alt="libvirt network" src="https://github.com/user-attachments/assets/57a936e1-9bb0-4029-aa13-4b85b83fe6d4" /><br>

## Cloud-init
Cloud-init is the first-boot agent built into Ubuntu cloud images. When the VM boots up, the cloud-init looks for the configuration drive, reads the files put there by Terraform and applies them. It's basically an installer that takes away the need for manual configuration such as hostname, user creation, package install, etc.

2. Generate the Hash for the hashed password -> `openssl passwd -6`
3. Create`cloud-init-server.yaml` file and add hashed password to hashed password section<br>
<img width="1048" height="504" alt="cloud init 3" src="https://github.com/user-attachments/assets/b11a238d-a000-4773-9ce2-2074aa716a7b" /><br>
4. Set up Terraform to generate the keypair by adding the following to `main.tf`<br>
<img width="676" height="172" alt="Screenshot 2026-11-04 at 6 22 51 PM" src="https://github.com/user-attachments/assets/c4c4f25a-4c39-4798-bc96-40a33ce91d0b" /><br>


## Cloud-Init Disk and Ubuntu Volumes
5. Add `libvirt_cloudinit_disk.init` resource to `main.tf`<br>
<img width="733" height="290" alt="ibvirt cloud init disk" src="https://github.com/user-attachments/assets/6546104a-3ad3-44e2-8964-aed8195b2842" /><br>

6. Add `libvirt_volume.ubuntu_base` resource to `main.tf`<br>
<img width="670" height="246" alt="libvirt volume ubuntu base" src="https://github.com/user-attachments/assets/5337a5b9-cb6a-41dc-bf06-4593abf84bfe" /><br>

7. Add `libvirt_volume.vm_disk` resource to `main.tf`<br>
<img width="671" height="246" alt="libvirt volume vm disk" src="https://github.com/user-attachments/assets/f9489152-6dd6-431d-84f7-b523911eff06" /><br>

## Windows Disk Copies
**Note**: Windows can't use cloud-init. Each Windows VM gets a full standalone copy of its image.<br>

8. Add `terraform_data.windows_disk` resource to `main.tf`<br>
<img width="677" height="262" alt="libvirt_data windows_disk" src="https://github.com/user-attachments/assets/cfe41a37-2e5e-48aa-8a45-ae02073fedcb" /><br>

## Domain Resources
**Note:** Windows VMs use UEFI and Ubuntu uses BIOS to keep firmware handling clear. Both set running = true so libvirt starts the domain after creation.

9. Add `libvirt_domain.windows` to `main.tf`<br>
<img width="1130" height="928" alt="libvirt domain 1" src="https://github.com/user-attachments/assets/85bc6a8d-1335-441a-a0b1-83d46c747490" /><br>
<img width="1125" height="579" alt="Screenshot 2026-11-04 at 4 36 44 PM" src="https://github.com/user-attachments/assets/6bcb1266-9ce1-4881-92ea-8cbf6484518a" /><br>

10. Add `libvirt_domain.ubuntu` to `main.tf`<br>
<img width="1076" height="741" alt="ubuntu domain" src="https://github.com/user-attachments/assets/8d0b5ed4-fce8-4b65-b33e-a0250f3ec835" /><br>

11. Add the VM's to `terraform.tfvars`<br>
<img width="601" height="202" alt="vms tfvars" src="https://github.com/user-attachments/assets/fdf4e5a1-07ef-414f-adca-c680703d3861" /><br>

### Phase 6 Deliverables
<details><summary><b><u>Click Here: Terraform Validate</u></b></summary><img width="553" height="36" alt="Screenshot 2026-11-04 at 6 24 50 PM" src="https://github.com/user-attachments/assets/c5a91d4c-feb8-4ffb-87fa-22ca73eb4214" /></details>
<details><summary><b><u>Click Here: Terraform Plan</u></b></summary><img width="1058" height="328" alt="Screenshot 2026-11-04 at 6 27 27 PM" src="https://github.com/user-attachments/assets/38f7569b-c23f-4f7c-b1ea-853e0d7e83c8" /></details>

*** 

# Deploy and Verify
(In main.tf this is called phase 5, I've been calling all of the big task sections, phases for this whole lab. That is why there is a mismatch in the phase numbers. 

## Add to main.tf

1. Add the `docker_services` block<br>
<img width="595" height="175" alt="docker services" src="https://github.com/user-attachments/assets/5bc50f49-b5ff-4ff5-bd53-9c2d579e8b76" /><br>

2. Add the `kvm_vms` block<br>
<img width="841" height="125" alt="kvm vms" src="https://github.com/user-attachments/assets/7f42a4b6-4bd0-4ed2-9547-d76d2ebfb0dc" /><br>

3. Add the `corp_network` block<br><img width="537" height="98" alt="Corp network" src="https://github.com/user-attachments/assets/b43f58b5-6bf3-4354-a46d-878146fc3c92" /><br>

## Full Apply
4. `terraform apply` (It took a while to apply and my ssh timed out while I was away so I didn't get a screenshot right after, but I ran it again and here's everything that got created refreshing.<br>
<img width="1031" height="432" alt="terraform apply" src="https://github.com/user-attachments/assets/a7685d9e-68cc-4682-b8e1-df98c1b14618" /><br>
<details><summary><b><u>Click Here: Terraform Apply Outputs</u></b></summary>
<img width="1168" height="864" alt="Screenshot 2026-11-05 at 6 39 40 PM" src="https://github.com/user-attachments/assets/78830e98-dfd4-4b4b-94a0-8ba0a0985b19" />
<img width="712" height="301" alt="Screenshot 2026-11-05 at 6 40 01 PM" src="https://github.com/user-attachments/assets/3f385dd6-6cfd-4cd2-8095-cb3fe37bd969" />
</details>

### Phase 7 Verification / Deliverables
1. `docker ps`<br>
<img width="1222" height="159" alt="Screenshot 2026-11-05 at 6 51 29 PM" src="https://github.com/user-attachments/assets/ecd1f988-d8db-4607-b8b7-f1f1a0851da5" /><br>
2. `docker network ls --filter name=esullivan`<br>
<img width="897" height="73" alt="docker network" src="https://github.com/user-attachments/assets/766cfde8-99f6-40ee-a30a-5dca306a4f00" /><br>
3. `virsh list --all`<br>
<img width="628" height="97" alt="virsh list" src="https://github.com/user-attachments/assets/6de5ed72-0184-4271-bc38-99ac419abf36" /><br>
4. `virsh net-list --all`<br>
<img width="615" height="81" alt="virsh net list" src="https://github.com/user-attachments/assets/4a6c81e8-7bd6-41d6-b073-5b2a9dfb7c61" /><br>
5. `virsh domifaddr esullivan-win-srv`<br>
<img width="705" height="69" alt="domifaddr win-srv" src="https://github.com/user-attachments/assets/6f6e3e25-c5e1-4895-a661-436cc945e5b3" /><br>
6. `virsh domifaddr esullivan-win11`<br>
<img width="760" height="67" alt="domifaddr win11" src="https://github.com/user-attachments/assets/103ad07b-6ed0-4b1a-a6f9-81efed3c76c1" /><br>
7. `virsh domifaddr esullivan-ubuntu-srv`<br>
<img width="706" height="70" alt="domifaddr ubuntu" src="https://github.com/user-attachments/assets/2acec386-6790-4802-9402-8830fa88f289" /><br>
8. `terraform state list`<br>
<img width="827" height="329" alt="terraform state list" src="https://github.com/user-attachments/assets/a75e9cc2-98a7-4953-a113-72df83194b1d" /><br>
9. <details><summary><b><u>Click Here: Pings Between VMs</u></b></summary> Windows Server (192.168.50.152) to Ubuntu (192.168.50.115) and Windows 11 Client (192.168.50.233):<br> <img width="560" height="696" alt="Screenshot 2026-11-05 at 7 43 44 PM" src="https://github.com/user-attachments/assets/6ae052aa-4bf4-4b2b-b677-42445972b89c" /><br> <br>Windows 11 Client (192.168.50.233) to Windows Server (192.168.50.152) and Ubuntu (192.168.50.115):<br><img width="873" height="684" alt="win client" src="https://github.com/user-attachments/assets/f189385c-1855-4321-b373-5f3cd8d25ddd" /><br><br>Ubuntu (192.168.50.115) to Windows 11 Client (192.168.50.233) and Windows Server (192.168.50.152):<br> <img width="588" height="269" alt="ubuntu" src="https://github.com/user-attachments/assets/8fb17332-9ede-4dc6-bc22-c4c5b72c1d0a" /><br> </details>
