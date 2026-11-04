# Overview
In this lab I'm going to be building a Terraform project that deploys Docker services and KVM virtual Machines.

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

</details>
