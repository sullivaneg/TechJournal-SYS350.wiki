# Objective
I'm setting up a ctfd instance on my server to use for a club event. I'm going to follow a similar setup process as I have in previous labs.

**Sources**: 
* [Ctfd's Docker-Compose.yaml file](https://github.com/CTFd/CTFd/blob/master/docker-compose.yml)

# Phase 1: Main.tf providers and name variable
## Provider Block
<img width="715" height="254" alt="Screenshot 2026-11-06 at 12 20 46 PM" src="https://github.com/user-attachments/assets/6c32b676-0f44-4abf-99ef-dde2c1e13408" />

## Variables
Ctfd needs a DB and it recommends that you use MariaDB. In main.tf we're going to specify a variable for the port, db_password, and dr_root_password.<br>

1. **Student Name Variable:** this is going to help me keep separate what is running for class in this environment and what is part of these wicys resources.<br>
 <img width="603" height="159" alt="student name" src="https://github.com/user-attachments/assets/8b4b9ae5-8396-4df4-bad1-f206bb40b5be" /><br>
2. **Ctfd Port Variable**<br>
<img width="512" height="103" alt="ctfd port" src="https://github.com/user-attachments/assets/855b722a-b0f3-4c49-b4f4-466599ad3aac" /><br>
3. **db_root_password**<br>
<img width="429" height="92" alt="db root password" src="https://github.com/user-attachments/assets/082a5aeb-cb94-4b16-bacd-0792c76bf35a" /><br>
4. **db_password**<br>
<img width="528" height="94" alt="db password" src="https://github.com/user-attachments/assets/4e80ff09-74a0-425f-94e3-0400b13ae504" /><br>


