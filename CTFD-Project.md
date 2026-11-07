# Objective
I'm setting up a ctfd instance on my server to use for a club event. I'm going to follow a similar setup process as I have in previous labs.

** My Github Code:** [/SYS350/ctfd-project](https://github.com/sullivaneg/TechJournal-SYS350/tree/main/ctfd-project)

**Sources**: 
* [Ctfd's Docker-Compose.yaml file](https://github.com/CTFd/CTFd/blob/master/docker-compose.yml)
* [Ctfd Documentation](https://docs.ctfd.io/docs/deployment/installation/)

# Main.tf providers and variables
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

## Secret Key
Ctfd's documentation says to modify the `docker-compose.yaml` to include the secret key, as shown below:<br>
```
environment:
  - SECRET_KEY=<SPECIFY_RANDOM_VALUE>
  - UPLOAD_FOLDER=/var/uploads
  - LOG_FOLDER=/var/log/CTFd
  - DATABASE_URL=mysql+pymysql://root:ctfd@db/ctfd
  - REDIS_URL=redis://cache:6379
  - WORKERS=4
```

**To add this to our `main.tf` we are going to add a `random_password` resource.**<br>

<img width="608" height="99" alt="secret key" src="https://github.com/user-attachments/assets/36ad8815-f7f5-4ea7-bb36-f5389713c0cc" /><br>

# Networking
We are going to create a public network for the web app and an internal network for the database.<br>

1. **Public Network:**<br>
<img width="365" height="81" alt="public network" src="https://github.com/user-attachments/assets/b41ee7f7-4e60-4b8a-ad43-f1bcaf0c6e83" /><br>

2. **Internal Network:**<br>
<img width="476" height="91" alt="internal network" src="https://github.com/user-attachments/assets/29b41852-03fa-4f74-9066-cf9e87511e13" /><br>

# Volumes
We want to store data from ctfd. We want this data to be stored outside of the container so it doesn't get wiped if we shut down the container. To convert this from the `docker-compose` to Terraform, I'm going to define a resource for each of the `.data/` volumes in `docker-compose`.<br>

1. **MySQL:**<br>
Docker-Compose -> `.data/mysql:/var/lib/mysql`<br>
Terraform:<br>
<img width="425" height="61" alt="Screenshot 2026-11-06 at 4 24 23 PM" src="https://github.com/user-attachments/assets/a0925a3b-fa17-416e-91cb-bc4b93c64d9e" /><br>

2. **Redis:**<br>
Docker-Compose -> `.data/redis:/data`<br>
Terraform:<br>
<img width="358" height="64" alt="redis" src="https://github.com/user-attachments/assets/4c969524-5840-474c-a903-5f3b6bc2d851" /><br>

3. **Uploads:**<br>
Docker-Compose -> `.data/CTFd/uploads:/var/uploads`<br>
Terraform:<br>
<img width="425" height="64" alt="uploads" src="https://github.com/user-attachments/assets/4d0985e8-6b16-4b5d-ac24-e99363b193e9" /><br>

3. **Logs:**<br>
Docker-Compose -> `.data/CTFd/logs:/var/log/CTFd`<br>
Terraform:<br>
<img width="369" height="63" alt="logs" src="https://github.com/user-attachments/assets/af30a6fd-f3c5-4edd-8f0f-3b9c17767f2e" /><br>

# Images
We are going to give each software we need its own resource, like we did for the LAMP Stack lab. We are going to pull the image in a separate step from defining the container resource. This is so that it happens first. That way the image gets a unique ID and if it changes, Terraform rebuilds the container with the new image.<br>
<img width="488" height="175" alt="images" src="https://github.com/user-attachments/assets/60b3228e-7642-465c-98d5-ee4d269533f4" /><br>

# Containers
## Database (db)
<img width="610" height="492" alt="Database" src="https://github.com/user-attachments/assets/6866a458-7a7c-42fb-b429-961a098c881e" />

## Cache (cache)
<img width="481" height="229" alt="cache" src="https://github.com/user-attachments/assets/c7944144-e291-47fc-9ea0-60197399c676" />

## Main ctfd container (ctfd)
<img width="1042" height="635" alt="ctfd" src="https://github.com/user-attachments/assets/99cab629-473d-4c5e-84b5-5b8060f43180" />

# Outputs
<img width="549" height="197" alt="Screenshot 2026-11-06 at 8 12 16 PM" src="https://github.com/user-attachments/assets/671cb344-5092-4324-b535-a3592eaa7d24" />

# Terraform.tfvars and gitignore
## terraform.tfvars
<img width="466" height="123" alt="fvars" src="https://github.com/user-attachments/assets/35382ab3-3f07-4961-b2e2-b1ca609f239d" />

## .gitignore
<img width="465" height="142" alt="Screenshot 2026-11-06 at 8 16 38 PM" src="https://github.com/user-attachments/assets/bb46ce24-ad5e-43bb-a8dc-473e964c5a47" />

***

# Deployment
1. `terraform init`<br>
<img width="611" height="138" alt="Screenshot 2026-11-06 at 8 17 43 PM" src="https://github.com/user-attachments/assets/1ddae66a-f0e5-402e-9bc0-8572ed111b16" /><br>

2. `terraform validate`<br>
<img width="504" height="39" alt="Screenshot 2026-11-06 at 8 18 14 PM" src="https://github.com/user-attachments/assets/40bde99b-5837-4c6d-8ea5-3c03f63e53ab" /><br>

3. `terraform plan`<br>
<img width="600" height="202" alt="Screenshot 2026-11-06 at 8 19 04 PM" src="https://github.com/user-attachments/assets/8716bcf2-e07c-4845-acef-9197355cf6e6" /><br>

4. `terraform apply`<br>
<img width="602" height="152" alt="Screenshot 2026-11-06 at 8 20 17 PM" src="https://github.com/user-attachments/assets/6e79b337-b3aa-4820-bedc-6bfc71e09d46" /><br>

5. `docker ps | grep "wicys"`<br>
<img width="1229" height="61" alt="Screenshot 2026-11-06 at 8 20 56 PM" src="https://github.com/user-attachments/assets/1366f592-2828-426f-8a6e-462568c703c1" /><br>

6. `docker network ls --filter name=wicys`<br>
<img width="639" height="62" alt="Screenshot 2026-11-06 at 8 22 32 PM" src="https://github.com/user-attachments/assets/b4368c18-e63d-4628-a306-be6eaf6cc5bb" /><br>

7. Navigate via browser<br>
<img width="1302" height="724" alt="Screenshot 2026-11-06 at 8 30 12 PM" src="https://github.com/user-attachments/assets/771f861b-7d5e-4480-b7b0-46f28979809e" />




