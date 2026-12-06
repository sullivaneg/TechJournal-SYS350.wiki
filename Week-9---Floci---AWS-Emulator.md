# Objective
AWS skills are in high demand but there are barriers to learning them. Floci emulated 119 AWS services. Today we're going to use Terraform to set up Floci. 

# Installing Floci
We're going to install Floci using the Docker Compose method.<br>
1. Create `docker-compose.yml`    
2. Add the following:<br>
<img width="535" height="206" alt="docker compose" src="https://github.com/user-attachments/assets/c48f8b83-5059-400e-8ccb-686f28c0a5e9" /><br>
3. Start Floci -> `docker compose up -d` 

# Terraform Provider Config
floci implements the real AWS API. This means the standard hashicorp/aws Terraform provider works - you just point it at localhost instead of AWS. WE're going to take the following main.tf file and add onto it for the rest of the lab.<br>
<img width="696" height="464" alt="main tf" src="https://github.com/user-attachments/assets/16c3a705-7d4e-4396-b43e-3e405f2c1699" /><br>

!Important! The s3_use_path_style = true setting is required. Without it, Terraform tries to use DNS-based bucket URLs that don't resolve locally.

1. `Terraform init`<br>
<img width="708" height="314" alt="terraform init" src="https://github.com/user-attachments/assets/693518ba-84ba-49da-9203-e69d30826b6c" /><br>

# S3 Static Website
**Objective:** Create an S3 bucket with static website hosting, then upload the site's files from disk into the bucket. floci implements the S3 API including website hosting, so these are the same provider resources you would use against real AWS.

### Create the website files
Terraform uploads the files into the bucket, so you edit pages in your editor and re-apply to push changes.<br>
1. Create a `site directory` nest to `main.tf`<br>
<img width="420" height="79" alt="tree" src="https://github.com/user-attachments/assets/2bf9ca53-e24c-45e5-b73f-35c87c4018f9" /><br>
2. Create `index.html` inside the site directory<br>
<img width="561" height="142" alt="index" src="https://github.com/user-attachments/assets/d7f116b8-6577-4bc6-8448-c6826b667b06" /><br>
3. Create `error.html` inside the site directory <br>
<img width="570" height="145" alt="error" src="https://github.com/user-attachments/assets/c9145488-1d06-40e6-b29a-008ebba8840c" /><br>

### Terraform Configuration
Add the following resources to `main.tf`.<br>
1. Create the S3 bucket<br>
<img width="316" height="64" alt="s3 bucket" src="https://github.com/user-attachments/assets/8400bc48-914f-4aa1-a562-1eda2ae37346" /><br>
2. Enable versioning<br>
<img width="436" height="106" alt="versioning" src="https://github.com/user-attachments/assets/1875ef34-2c72-425d-81b4-468c6d9d6d26" /><br>
3. Configure static website hosting<br>
<img width="566" height="147" alt="static" src="https://github.com/user-attachments/assets/0294979b-1a3d-4917-87b9-26f5ec448d0c" /><br>
4. Upload the local files to the bucket<br>
<img width="474" height="122" alt="ocal files" src="https://github.com/user-attachments/assets/a43ca74a-99a6-47a8-9307-e5241777d3a2" /><br>
5. 


