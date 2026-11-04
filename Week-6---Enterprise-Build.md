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