# Overview
In this lab I will "Take a working LAMP stack built with Docker Compose and convert it to Terraform. Then scale it from one container to ten with a single variable change."

## Anatomy of the Compose File
| Compose Directive       | Docker Concept        | What It Does                                                        |
|-------------------------|-----------------------|---------------------------------------------------------------------|
| services.db.image       | Container image       | Pulls mysql:8.0 from Docker Hub                                     |
| services.db.environment | Environment Variables | Sets MySQL root password, database name, and user credentials       |
| services.db.volumes     | Volume mounts         | Persists MySQL data to a named volume; runs init.sql on first start |
| services.web.build      | Image build           | Builds the PHP container from a Dockerfile                          |
| services.web.ports      | Port mapping          | Maps host port 8080 to container port 80                            |
| services.web.depends_on | Startup order         | Starts the database before the web server                           |
| networks.lamp-network   | Bridge network        | Creates a private network so containers communicate by name         |

# Lab Setup 
1. Get the lamp-stack.zip from the Canvas and move it to the server
    * Download the zip to the ~/Downloads folder on my computer (Mac)
    * `cd ~/Downloads`
    * `scp lamp-stack.zip esullivan@<SERVER IP>`
2. Unzip .zip and move it into my folder structure<br>
    * <details><summary><b><u>Click Here: Folder Structure</u></b></summary><img width="625" height="169" alt="Screenshot 2026-10-10 at 4 53 39 PM" src="https://github.com/user-attachments/assets/d0c6ce6d-2dba-4cbc-bd1d-e00fc65cf9cc" /></details>

# Docker Compose LAMP Stack
Before building in Terraform, we're going to set up the LAMP stack with Docker Compose. 
1. Create `docker-compose.yml`<br>
<img width="837" height="545" alt="Screenshot 2026-10-10 at 4 39 51 PM" src="https://github.com/user-attachments/assets/e34bdb82-ca92-4610-b442-c5888b10fcc6" /><br> 
2. Build and start the containers -> `docker compose up -d`
3. Check that both containers are running and view logs
    * `docker compose ps`
    * `docker compose logs -f`
    * <details><summary><b><u>Click Here: Containers and Logs</u></b></summary><img width="1200" height="465" alt="Screenshot 2026-10-10 at 5 52 34 PM" src="https://github.com/user-attachments/assets/0c4078ab-1812-4ea3-92c1-faf8149850c9" /></details><br>
4. Test the application -> `curl http://localhost:8080`<br>
<img width="644" height="32" alt="Screenshot 2026-10-10 at 6 04 50 PM" src="https://github.com/user-attachments/assets/72b0ee0f-516c-4849-b327-9313712cc164" /><br>
5. Teardown (also note: I moved all of the files from `module-4/lamp-stack-terraform` to `module-4/lamp-stack-docker`
    * `docker compose down`<br>
    * <img width="555" height="44" alt="Screenshot 2026-10-10 at 6 29 58 PM" src="https://github.com/user-attachments/assets/0e29e99c-ee13-4583-b580-5284994fe396" />

# Docker Compose to Terraform
    
* I moved lamp-stack.zip into docker-compose-terraform<br>    

| Docker Compose         | Terraform Resource         | Notes                         |
|------------------------|----------------------------|-------------------------------|
| services.*.image       | docker_image.*             | Pulls or builds the image     |
| services.* (container) | docker_container.*         | Runs the container            |
| services.*.environment | docker_container.*.env     | Map of environment variables  |
| services.*.ports       | docker_container.*.ports   | Internal vs external ports    |
| services.*.volumes     | docker_container.*.volumes | Mounts volumes or bind mounts |
| services.*.depends_on  | depends_on in HCL          | Startup ordering              |
| volumes.*              | docker_volume.*            | Named volumes for persistence |
| networks.*             | docker_network.*           | Bridge or overlay networks    |
| services.*.build       | docker_image.* with build  | Build from Dockerfile         |

## Main.tf -> Provider Block
<img width="653" height="251" alt="Screenshot 2026-10-10 at 6 54 11 PM" src="https://github.com/user-attachments/assets/6ac33623-251a-4cbe-b085-8e89a9891a7b" />

## Main.tf -> Adding Resources
### Add the Network
> **Docker Compose:**<br>
> ```    
> networks:     
>   lamp-network:    
> ```     
> **Terraform Equivalent:**<br>
>
> <img width="466" height="81" alt="Screenshot 2026-10-10 at 7 09 28 PM" src="https://github.com/user-attachments/assets/9d793815-4f6f-4db4-82de-bd8e21ea548b" />

### Add the Volume
> **Docker Compose:**<br>
> ```    
> volumes:     
>   db_data:    
> ```     
> **Terraform Equivalent:**<br>
>
> <img width="394" height="66" alt="Screenshot 2026-10-10 at 7 12 34 PM" src="https://github.com/user-attachments/assets/7082f886-bb42-4471-9e59-0461b6c182e7" />

### Add the MySQL Image
> **Docker Compose:**<br>
> ```    
> db:     
>   image: mysql:8.0:    
> ```     
> **Terraform Equivalent:**<br>
>
> <img width="367" height="66" alt="Screenshot 2026-10-10 at 7 14 39 PM" src="https://github.com/user-attachments/assets/e2577507-31f9-46bd-b2f1-ec9698663f11" />

### Add the MySQL Container
> **Docker Compose:**<br>
> ```    
> db:     
>   image: mysql:8.0:    
> ```     
> **Terraform Equivalent:**<br>
>
> <img width="367" height="66" alt="Screenshot 2026-10-10 at 7 14 39 PM" src="https://github.com/user-attachments/assets/e2577507-31f9-46bd-b2f1-ec9698663f11" />


