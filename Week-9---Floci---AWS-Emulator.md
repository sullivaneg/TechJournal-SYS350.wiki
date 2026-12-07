# Objective
AWS skills are in high demand but there are barriers to learning them. Floci emulated 119 AWS services. Today we're going to use Terraform to set up Floci. 

Code for this lab can be found [here](https://github.com/sullivaneg/TechJournal-SYS350/tree/main/module-8/floci)

# Installing Floci
We're going to install Floci using the Docker Compose method.<br>
1. Create `docker-compose.yml`    
2. Add the following:<br>
<img width="535" height="206" alt="docker compose" src="https://github.com/user-attachments/assets/c48f8b83-5059-400e-8ccb-686f28c0a5e9" /><br>
3. Start Floci -> `docker compose up -d`<br>
<img width="702" height="227" alt="docker up" src="https://github.com/user-attachments/assets/70b1b306-bde4-488e-897a-ada01265c061" /><br>

# Terraform Provider Config
floci implements the real AWS API. This means the standard hashicorp/aws Terraform provider works - you just point it at localhost instead of AWS. WE're going to take the following main.tf file and add onto it for the rest of the lab.<br>
<img width="696" height="464" alt="main tf" src="https://github.com/user-attachments/assets/16c3a705-7d4e-4396-b43e-3e405f2c1699" /><br>

!Important! The s3_use_path_style = true setting is required. Without it, Terraform tries to use DNS-based bucket URLs that don't resolve locally.

1. `Terraform init`<br>
<img width="708" height="314" alt="terraform init" src="https://github.com/user-attachments/assets/693518ba-84ba-49da-9203-e69d30826b6c" /><br>

# Lab: S3 Static Website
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
5. The website configuration points error_document at this key<br>
<img width="508" height="117" alt="website config" src="https://github.com/user-attachments/assets/b2b7c4fd-b0e0-4c47-99f9-73f98b7fce14" /><br>

### Deploy and Test
1. `terraform init`<br>
<img width="676" height="228" alt="Screenshot 2026-12-06 at 5 58 52 PM" src="https://github.com/user-attachments/assets/589e4d5a-b4ab-4a18-897a-a9598d08c072" /><br>
2. `terraform apply -auto-approve`<br>
<img width="684" height="189" alt="terraform apply" src="https://github.com/user-attachments/assets/4074de7d-14e2-44cd-818d-92ac9fb2b0b8" /><br>
3. Find both objects in state -> `terraform state list | grep aw_s3_object`<br>
<img width="668" height="45" alt="objects" src="https://github.com/user-attachments/assets/4af3855b-0993-4e57-9e9a-f42c97a3cb3b" /><br>
4. Test the website<br>
    * `curl http://localhost:4566/my-course-website/index.html`<br>
     <img width="698" height="128" alt="index test" src="https://github.com/user-attachments/assets/acccf1fd-fd6f-43af-9672-e08df6dbf95c" /><br>
    * `curl http://localhost:4566/my-course-website/error.html`<br>
    <img width="723" height="128" alt="error test" src="https://github.com/user-attachments/assets/d43bfdae-378f-481d-8671-c7961a97cd90" /><br>
5. Test with virtual-hosted-style -> `curl -H "Host: my-course-website.s3.amazonaws.com" \ http://localhost:4566/`<br>
<img width="563" height="156" alt="Screenshot 2026-12-06 at 6 09 01 PM" src="https://github.com/user-attachments/assets/855be152-70bb-48f2-b033-fb5d3b5c5e7b" /><br>
6. Test access via browser<br>
<img width="1199" height="701" alt="Screenshot 2026-12-06 at 6 10 08 PM" src="https://github.com/user-attachments/assets/dd16814b-c8e4-4187-a1a3-262b6eae4e92" /><br>

# Lab: DynamoDB + Lambda
*Objective**: Create a DynamoDB table and deploy a Lambda function - core building blocks of serverless architectures.<br>

### Package the Lambda Function
1. Create the the handler file (handler = lambda_function.lambda_handler) inside of a new directory named lambda, next to main.tf<br>
<img width="601" height="58" alt="lambda" src="https://github.com/user-attachments/assets/b0cd6863-5195-4472-aaa2-8117bfa8d446" /><br>
2. Zip it into lambda.zip next to main.tf<br>
<img width="670" height="32" alt="zip lambda" src="https://github.com/user-attachments/assets/76d90790-af3b-4260-b78a-c0e0a5d57898" /><br>
<img width="700" height="34" alt="Screenshot 2026-12-06 at 6 15 12 PM" src="https://github.com/user-attachments/assets/6b2a2188-2152-47ad-9e77-f369c075bda9" /><br>

### Terraform Configuration
Add the following blocks to `main.tf`.<br>
1. DynamoDb table<br>
<img width="418" height="164" alt="Screenshot 2026-12-06 at 6 16 45 PM" src="https://github.com/user-attachments/assets/0d2f5855-7ed3-4a7a-a4c9-2e474c4ec807" /><br>
2. IAM role for the Lambda execution<br>
<img width="494" height="191" alt="iam lambda" src="https://github.com/user-attachments/assets/f58502a4-1c86-4e76-89d3-ffaccf0b1b39" /><br>
3. Lambda function<br>
<img width="432" height="120" alt="lambda func" src="https://github.com/user-attachments/assets/4a21daa8-dc8b-4934-a4ef-c1f881551328" /><br>

### Verify Resources
1. `terraform apply -auto-approve`<br>
<img width="510" height="134" alt="Screenshot 2026-12-06 at 6 20 15 PM" src="https://github.com/user-attachments/assets/cdd4bcf8-50fd-4712-9d18-866fd90769b0" /><br>
2. Check flock health (shows all services) -> `curl http://localhost:4566/_floci/health | python3 -m json.tool`<br>
<img width="992" height="585" alt="Screenshot 2026-12-06 at 6 20 49 PM" src="https://github.com/user-attachments/assets/76dfed7e-a5dc-4380-b811-1c735d622af2" /><br>
3. Point the AWS CLI at floci with dummy credentials -> `export AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test AWS_DEFAULT_REGION=us-east-1`
4. List DynamoDB tables -> `aws dynamodb list-tables --endpoint-url http://localhost:4566`<br>
<img width="809" height="85" alt="Screenshot 2026-12-06 at 6 22 20 PM" src="https://github.com/user-attachments/assets/e2a44eef-6159-47e2-8bb6-fcccaefe76a0" /><br>

### Services Available
| Service  | Use Case                        | Terraform Resource  |
|----------|---------------------------------|---------------------|
| S3       | Object storage, static websites | aws_s3_bucket       |
| DynamoDB | NoSQL database                  | aws_dynamodb_table  |
| Lambda   | Serverless functions            | aws_lambda_function |
| RDS      | PostgreSQL/MySQL databases      | aws_db_instance     |
| IAM      | Access control                  | aws_iam_role        |

# Lab: EC2 Instances
### Add the EC2 Endpoint
Add the following ec2 line to main.tf, under the already existing endpoints block.<br>
<img width="443" height="127" alt="Screenshot 2026-12-06 at 6 26 21 PM" src="https://github.com/user-attachments/assets/baef23a4-2681-4f06-9077-9c147fabf770" /><br>

### Resolve a Real AMI
floci ships a seeded AMI catalogue with Amazon Linux 2023, Alpine, Debian, and Ubuntu images. The standard data.aws_ami lookup works exactly as it does against real AWS<br>
1. Add this block to `main.tf`<br>
<img width="518" height="147" alt="Screenshot 2026-12-06 at 6 28 06 PM" src="https://github.com/user-attachments/assets/8ef4b4d0-222e-4cdb-981a-4488e9cb592c" /><br>

### Security Group and Instance
Create a security group that allows inbound HTTP, then launch an instance using the resolved AMI. Add the following to `main.tf`:

1. Add the security group<br>
<img width="520" height="281" alt="Screenshot 2026-12-06 at 6 30 30 PM" src="https://github.com/user-attachments/assets/c41ab241-53a3-491f-a834-791d7b0cb9bd" /><br>

2. Add the instance resources<br>
<img width="490" height="150" alt="Screenshot 2026-12-06 at 6 31 01 PM" src="https://github.com/user-attachments/assets/872df304-6304-4b57-8c08-1dcf0acf9895" /><br>

### Deploy and verify
1. `terraform apply -auto-approve`<br>
<img width="613" height="121" alt="Screenshot 2026-12-06 at 6 33 01 PM" src="https://github.com/user-attachments/assets/a1c8b2c2-88f7-443c-9157-943bb08459f7" /><br>
2. Check instance state from Terraform -> `terraform state show aws_instance.web | grep -E "instance_state|public_ip|private_ip"`<br>
<img width="922" height="91" alt="Screenshot 2026-12-06 at 6 34 48 PM" src="https://github.com/user-attachments/assets/80b05e93-7746-4994-9b99-a0fc1a0d4611" /><br>
3. Inspect with the AWS CLI pointed at floci -> `aws ec2 describe-instances --endpoint-url http://localhost:4566`<br>
<img width="999" height="588" alt="Screenshot 2026-12-06 at 6 35 24 PM" src="https://github.com/user-attachments/assets/539452bd-f2e6-4ca0-bb0b-c9308cc45a7b" /><br>
4. Find the instance's backing container (named <floci-container-name>-ec2-i-<instance-id>)<br>
    * `docker ps | grep ec2-i-`<br>
    <img width="660" height="65" alt="Screenshot 2026-12-06 at 6 36 51 PM" src="https://github.com/user-attachments/assets/0e6a71bc-0c06-44c6-9867-d2612b6c346e" /><br>
    * `docker exec <container-id> cat /etc/os-release`<br>
    <img width="658" height="244" alt="Screenshot 2026-12-06 at 6 38 49 PM" src="https://github.com/user-attachments/assets/ace36a5f-03c5-41de-b5ce-233254520504" /><br>

### SSH into the Instance
1. Generate an SSH key -> `ssh-keygen -t ed25519 -f lab-key -N ""`<br>
2. Append the key pair resource to `main.tf`<br>
<img width="424" height="81" alt="Screenshot 2026-12-06 at 6 41 08 PM" src="https://github.com/user-attachments/assets/9c8693a0-df5a-4275-b0ec-52bb1ee3610e" /><br>
3. Add `key_name = aws_key_pair.lab.key_name` to the `aws_instance.web` resource block in `main.tf`<br>
<img width="464" height="169" alt="Screenshot 2026-12-06 at 6 42 58 PM" src="https://github.com/user-attachments/assets/cccd1acb-7547-4a29-82e9-ca1ee86d5000" /><br>
4. Apply -> `terraform apply -auto-approve`<br>
<img width="630" height="163" alt="Screenshot 2026-12-06 at 6 46 07 PM" src="https://github.com/user-attachments/assets/e1fe1c2f-b21d-45dd-a63f-a93cc82b1bed" /><br>
5. Find the instance's backing container and its SSH port<br>
    * `docker ps | grep ec2-i-`<br>
    <img width="875" height="48" alt="Screenshot 2026-12-06 at 6 46 39 PM" src="https://github.com/user-attachments/assets/a15ee61a-bc29-418a-88b0-91bb73e92d1d" /><br>
    * `docker port floci-ec2-i-<instance-id>`<br>
<img width="660" height="45" alt="Screenshot 2026-12-06 at 6 48 47 PM" src="https://github.com/user-attachments/assets/33f1047e-a4f0-453a-87b1-5bc5c7234e29" /><br>

6. The first instance gets host port 2200, and the login user is root<br>
    * `ssh -i lab-key -o StrictHostKeyChecking=accept-new -o UserKnownHostsFile=/dev/null -p 2200 root@localhost`<br>
    <img width="879" height="240" alt="Screenshot 2026-12-06 at 6 49 36 PM" src="https://github.com/user-attachments/assets/96524a1b-9fee-44ca-8623-89edc87ae928" /><br>

    * `cat /etc/hostname`<br>
    <img width="324" height="33" alt="Screenshot 2026-12-06 at 6 50 08 PM" src="https://github.com/user-attachments/assets/cb66d755-b250-4acd-8ed6-f0e75b02f810" /><br>

    * `cat /etc/os-release | head -2`<br>
    <img width="463" height="44" alt="Screenshot 2026-12-06 at 6 50 40 PM" src="https://github.com/user-attachments/assets/21e0a763-a47e-4e51-bafb-047b6273efdd" /><br>

# Lab: RDS Databases
floci's RDS service runs real database containers. When you create a PostgreSQL instance, floci starts a PostgreSQL Docker container. You connect to it with a standard client and run real SQL. It is not a mock. The default engine images are postgres:16-alpine for PostgreSQL and mysql:8.0 for MySQL.<br>

### Create a PostgreSQl Instance
1. Add rds to the endpoints block in `main.tf`<br>
<img width="304" height="139" alt="Screenshot 2026-12-06 at 6 53 05 PM" src="https://github.com/user-attachments/assets/0496448f-d75f-4bb9-be79-120695e7b34d" /><br>
2. Create a PostgreSQL Database<br>
<img width="376" height="211" alt="Screenshot 2026-12-06 at 6 54 04 PM" src="https://github.com/user-attachments/assets/28a44868-1070-4d3c-b3f6-c63ffb18db4c" /><br>
3. Output the endpoint so you know where to connect<br>
<img width="351" height="60" alt="Screenshot 2026-12-06 at 6 54 57 PM" src="https://github.com/user-attachments/assets/a2ee72d5-b9ca-4baa-9179-fd30e0d5e64e" /><br>

### Apply and verify
1. `terraform apply`<br>
<img width="705" height="231" alt="Screenshot 2026-12-06 at 7 03 53 PM" src="https://github.com/user-attachments/assets/b1006297-d211-4f0f-8496-5f4089c6f3c8" /><br>

2. Watch the status until it reports available -> `aws rds describe-db-instances --endpoint-url http://localhost:4566`<br>
<img width="878" height="328" alt="Screenshot 2026-12-06 at 7 05 08 PM" src="https://github.com/user-attachments/assets/8c0efdd5-5813-4a2e-b44b-60cfdde2d251" /><br>

3. Read the connection details from Terraform output -> `terraform output db_endpoint`<br>
<img width="520" height="33" alt="Screenshot 2026-12-06 at 7 06 02 PM" src="https://github.com/user-attachments/assets/45a741ba-baac-4c29-a042-f55fb924b602" /><br>

4. Connect with psql (port 7001 is mapped to the host in Lesson 2) -> `docker run --rm -i --network host postgres:16-alpine \ psql "host=127.0.0.1 port=7001 user=admin dbname=appdb password=StudentPass123!"`<br>

### Run Real Queries
We have now connected and we have a real PostgreSQL 16 container. We are going to create a table, insert rows, and query them. 
    
# Lab: RDS Databases
floci's RDS service runs real database containers. When you create a PostgreSQL instance, floci starts a PostgreSQL Docker container. You connect to it with a standard client and run real SQL. It is not a mock. The default engine images are postgres:16-alpine for PostgreSQL and mysql:8.0 for MySQL.<br>

### Create a PostgreSQl Instance
1. Add rds to the endpoints block in `main.tf`<br>
<img width="304" height="139" alt="Screenshot 2026-12-06 at 6 53 05 PM" src="https://github.com/user-attachments/assets/0496448f-d75f-4bb9-be79-120695e7b34d" /><br>
2. Create a PostgreSQL Database<br>
<img width="376" height="211" alt="Screenshot 2026-12-06 at 6 54 04 PM" src="https://github.com/user-attachments/assets/28a44868-1070-4d3c-b3f6-c63ffb18db4c" /><br>
3. Output the endpoint so you know where to connect<br>
<img width="351" height="60" alt="Screenshot 2026-12-06 at 6 54 57 PM" src="https://github.com/user-attachments/assets/a2ee72d5-b9ca-4baa-9179-fd30e0d5e64e" /><br>

### Apply and verify
1. `terraform apply`<br>
<img width="705" height="231" alt="Screenshot 2026-12-06 at 7 03 53 PM" src="https://github.com/user-attachments/assets/b1006297-d211-4f0f-8496-5f4089c6f3c8" /><br>

2. Watch the status until it reports available -> `aws rds describe-db-instances --endpoint-url http://localhost:4566`<br>
<img width="878" height="328" alt="Screenshot 2026-12-06 at 7 05 08 PM" src="https://github.com/user-attachments/assets/8c0efdd5-5813-4a2e-b44b-60cfdde2d251" /><br>

3. Read the connection details from Terraform output -> `terraform output db_endpoint`<br>
<img width="520" height="33" alt="Screenshot 2026-12-06 at 7 06 02 PM" src="https://github.com/user-attachments/assets/45a741ba-baac-4c29-a042-f55fb924b602" /><br>

4. Connect with psql (port 7001 is mapped to the host in Lesson 2) -> `docker run --rm -i --network host postgres:16-alpine \ psql "host=127.0.0.1 port=7001 user=admin dbname=appdb password=StudentPass123!"`<br>

### Run Real Queries
We have now connected and we have a real PostgreSQL 16 container. We are going to create a table, insert rows, and query them. 

1. Create a table:<br>
<img width="314" height="75" alt="Screenshot 2026-12-06 at 8 00 21 PM" src="https://github.com/user-attachments/assets/d78b0d6f-0189-4d5a-a64f-7ef280a07b99" /><br>
2. Insert rows -> `INSERT INTO students (name) VALUES ('Alice'), ('Bob');`
3. Query them back -> `SELECT * FROM students;`<br>
<img width="223" height="95" alt="Screenshot 2026-12-06 at 8 02 39 PM" src="https://github.com/user-attachments/assets/a0a5881c-fe92-43bc-8e22-75dbe0d10eef" /><br>

# Lab: PHP + Apache on EC2
**Objectives:**<br>
    * Install PHP and Apache in user_data with dnf
    * Write user_data that deploys a PHP application
    * Understand how user_data executes in the container
    * Serve real PHP with Apache and verify with curl

### Deploy a PHP App with user_data
EC2 user_data is a script that runs when the instance boots. In floci it is base64-decoded and executed inside the container after the metadata service is ready. Write a script that installs PHP and Apache, creates a PHP page, and starts the services:<br>
1. Add the PHP instance resource to `main.tf`<br>
<img width="819" height="387" alt="Screenshot 2026-12-06 at 8 08 40 PM" src="https://github.com/user-attachments/assets/4775a6fc-8892-41a9-a45f-8622537d5727" /><br>

### Deploy and Verify
1. `terraform apply`<br>
<img width="515" height="131" alt="Screenshot 2026-12-06 at 8 13 41 PM" src="https://github.com/user-attachments/assets/2dc1aa4e-adb0-4417-9119-6b8e20c3735b" /><br>

2. Wait about 45 seconds for user_data to run, then find the container -> `docker ps | grep ec2-i-`<br>
<img width="730" height="98" alt="Screenshot 2026-12-06 at 8 14 40 PM" src="https://github.com/user-attachments/assets/b26ee076-2af6-44b5-9702-d8102c06b56a" /><br>

3. Confirm the marker file exists (user_data finished) -> `docker exec <container-id> cat /tmp/php-ready`<br>
<img width="620" height="34" alt="Screenshot 2026-12-06 at 8 16 46 PM" src="https://github.com/user-attachments/assets/292898a5-b564-4772-a69a-8dc475efeb63" /><br>

4. Verify the PHP page is served -> `docker exec <container-id> curl -s http://localhost:8080/`<br>
<img width="716" height="35" alt="Screenshot 2026-12-06 at 8 15 44 PM" src="https://github.com/user-attachments/assets/cb373559-24ef-4022-a3d9-bb660b0d89ff" /><br>
