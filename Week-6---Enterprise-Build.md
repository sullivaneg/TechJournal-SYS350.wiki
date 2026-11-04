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
<details><summary><b><u>Click Here: Terraform Validate</u></b></summary><img width="625" height="169" alt="Screenshot 2026-10-10 at 4 53 39 PM" src="https://github.com/user-attachments/assets/d0c6ce6d-2dba-4cbc-bd1d-e00fc65cf9cc" /></details>

# Phase 2: Variables and the Control Panel
### Service Variable
Each key in `services` is a short name like gitea or Wordpress. Terraform builds the full container name using that key. The `network` field names a network segment. Terraform uses that to create subnet names.<br>
<img width="656" height="213" alt="Screenshot 2026-11-04 at 10 05 52 AM" src="https://github.com/user-attachments/assets/95c34069-98f5-4f28-a75f-c1a3e8a1a298" />


