# Overview
In this lab I will "Take a working LAMP stack built with Docker Compose and convert it to Terraform. Then scale it from one container to ten with a single variable change."

#### Github Link
* [module-4/lamp_stack_docker](https://github.com/sullivaneg/TechJournal-SYS350/tree/main/module-4/lamp-stack-docker)
* [module-4/lamp_stack_terraform](https://github.com/sullivaneg/TechJournal-SYS350/tree/main/module-4/lamp-stack-terraform)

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

<br>**Conversion Cheat Sheet**
| Docker Compose         | Terraform HCL                                      | Key Difference                                         |
|------------------------|----------------------------------------------------|--------------------------------------------------------|
| image: mysql:8.0       | docker_image.mysql                                 | Terraform pulls explicitly;<br> Compose pulls implicitly |
| environment: (map)     | env = ["KEY=val"] (list)                           | Terraform uses a list of strings, not a map            |
| ports: "8080:80"       | ports { internal = 80 external = 8080 }            | Terraform uses a block with named attributes           |
| volumes: - db_data:/path | volumes { volume_name = "--." container_path = "--." } | Terraform separates the volume reference and mount path  |
| depends_on: [db]       | depends_on = [docker_container.db]                 | Direct resource reference                              |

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
>   image: mysql:8.0    
>   environment:    
>     MYSQL_ROOT_PASSWORD: rootpassword    
>     MYSQL_DATABASE: myapp    
>     MYSQL_USER: appuser    
>     MYSQL_PASSWORD: apppassword    
>   volumes:    
>     - db_data:/var/lib/mysql    
>     - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql    
>   networks:    
>     - lamp-network    
> ```     
> **Terraform Equivalent:**<br>
>
> <img width="600" height="366" alt="Screenshot 2026-10-11 at 3 00 58 PM" src="https://github.com/user-attachments/assets/1f200ff4-5dc6-419e-8c97-a201c72593e5" /><br>
> **Note:** The Rubric says to not hardcode variables into main.tf

### Add the PHP Image (build)
> **Docker Compose:**<br>
> ```     
> web:     
>  build:     
>    context: ./php      
>    dockerfile: Dockerfile    
> ``` 
> **Terraform Equivalent:**<br>
>     
> <img width="508" height="125" alt="Screenshot 2026-10-11 at 3 30 07 PM" src="https://github.com/user-attachments/assets/04a3801f-3e9d-4a25-8688-1fe943e99dfa" />

### Add the Web Container
<img width="669" height="403" alt="Screenshot 2026-10-11 at 3 39 56 PM" src="https://github.com/user-attachments/assets/60497f84-2b48-421f-b34e-010696c86b22" />

# Variables and Student Isolation
<I>I don't share a server with any other students, but I still have been using variables for the learning experience</I>

## Variables.tf
<img width="905" height="618" alt="Screenshot 2026-10-11 at 4 11 09 PM" src="https://github.com/user-attachments/assets/f6463b5c-c79c-4569-8962-2035f30312fb" />

## terrform.tfvars
<img width="585" height="102" alt="Screenshot 2026-10-11 at 4 14 57 PM" src="https://github.com/user-attachments/assets/ef269f8b-daf0-4975-84e1-9ec37fab8abb" />

# Scaling with Terraform
"Docker Compose can scale with docker compose up --scale web=10 , but all instances share the same name and port, which causes conflicts. Terraform gives you individual control over each container: unique names, unique ports, and independent lifecycle management."<br>
* The web-count variable sets up esullivan-web-0 on port 8080 through esullivan-web-9 on port 8089

## Make Changes main.tf and variables.tf
1. Add the following lines to `main.tf`<br>
<img width="808" height="411" alt="Screenshot 2026-10-11 at 5 20 42 PM" src="https://github.com/user-attachments/assets/b7c37da5-0f46-4d31-b38e-036c57e8b7d2" /><br>
2. Add this section to `variables.tf`<br>
<img width="420" height="73" alt="Screenshot 2026-10-11 at 5 28 19 PM" src="https://github.com/user-attachments/assets/5d4974e6-1bf2-4b34-9bb8-f3bf1598e348" /><br>

## Create outputs.tf
<img width="741" height="213" alt="Screenshot 2026-10-11 at 5 42 35 PM" src="https://github.com/user-attachments/assets/5ccaf4aa-cf40-4fff-b972-7049f1faed94" />

# Deployment and Verification
1. Initialize -> `terraform init` in `lamp-stack-terraform`   
    * <details><summary><b><u>Click Here: Successful Initialization</u></b></summary><img width="915" height="353" alt="Screenshot 2026-10-11 at 5 46 38 PM" src="https://github.com/user-attachments/assets/db3082ec-d738-4eeb-8784-9ce4db19175a" /></details>
2. Plan with 1 container<br> -> `terraform plan`
    * docker_container.db will be created     
    * docker_container.web[0] will be created    
    * docker_image.mysql will be created    
    * docker_image.web will be created     
    * docker_network.lamp_network will be created    
    * docker_volume.db_data will be created    

## Apply with 1 Container
3. Deploy -> `terraform apply`    
    * <details><summary><b><u>Click Here: Successful Deployment</u></b></summary><img width="892" height="304" alt="Screenshot 2026-10-11 at 6 00 30 PM" src="https://github.com/user-attachments/assets/dfcd80f8-31dd-45d7-b53b-6e444e6fc8ff" /></details><br>
4. Verify Containers are Running -> `docker ps --filter "name=esullivan"`<br>
<img width="905" height="61" alt="Screenshot 2026-10-11 at 6 10 25 PM" src="https://github.com/user-attachments/assets/16f8c1bf-80a5-4379-96c2-a5c14590eafc" /><br>
5. Test the Application -> `curl http://localhost:8080`<br>
<img width="931" height="32" alt="Screenshot 2026-10-11 at 6 13 53 PM" src="https://github.com/user-attachments/assets/f24398d3-aaaa-4baf-ae22-ce93efd6ed8c" /><br>

## Scale to 10 Containers
6. Change `web-count` from 1 to 10 in `terraform.tfvars`
7. Preview the scaling change -> `terraform plan`<br>
<img width="311" height="28" alt="Screenshot 2026-10-11 at 6 17 30 PM" src="https://github.com/user-attachments/assets/a47ba2f2-348c-4d20-bfd2-6c7901afa7c5" /><br>
8. Apply -> `terraform apply`
    * <details><summary><b><u>Click Here: Successful Deployment</u></b></summary><img width="909" height="402" alt="Screenshot 2026-10-11 at 6 19 41 PM" src="https://github.com/user-attachments/assets/20c4d47d-3964-4205-9fc8-d4a17df8d093" /></details><br>
9. Verify all 10 containers -> `docker ps --filter "name=esullivan-web"`<br>
<img width="948" height="170" alt="Screenshot 2026-10-11 at 6 21 20 PM" src="https://github.com/user-attachments/assets/8db18274-31f8-49ea-8c32-d43102a71494" /><br>
10. Test Each container (I added a new line for clarity)
```    
for port in $(seq 8080 8089); do
  curl -s http://localhost:$port | head -1 
  echo ""    
done     
```     
<img width="572" height="156" alt="Screenshot 2026-10-11 at 6 30 50 PM" src="https://github.com/user-attachments/assets/b409b007-3f04-4924-95ea-2f423b2530a0" /><br>

## Scale back to 1
11. Change web_count back to 1 in terraform.tfvars
12. Apply -> `terraform apply`<br>    
    <details><summary><b><u>Click Here: Plan</u></b></summary><img width="918" height="391" alt="Screenshot 2026-10-11 at 6 35 28 PM" src="https://github.com/user-attachments/assets/7f77509d-6857-456f-abfd-86c6c8e68bed" /></details>     
    <details><summary><b><u>Click Here: Successful Deployment</u></b></summary><img width="675" height="147" alt="Screenshot 2026-10-11 at 6 36 41 PM" src="https://github.com/user-attachments/assets/c5e7fe98-97a8-469b-9f96-159e6d1f30dc" /></details>      

## Tear Down
13. Destroy all resources -> `terraform destroy`    
14. Verify Cleanup -> `docker ps --filter "name=esullivan"`      
<img width="671" height="45" alt="Screenshot 2026-10-11 at 6 42 18 PM" src="https://github.com/user-attachments/assets/f69d3062-537a-4793-9ad4-13ebf48ba164" />

