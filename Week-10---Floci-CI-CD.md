# Objective
By the end of Lesson 5 your workflow runs seven steps in order on every push to `cicd-floci`:<br>
1. **Check out repository.** Copies your repo onto the runner so the job has your files.
2. **Set up Terraform.** Installs the Terraform CLI on the runner.
3. **Check formatting, Initialize, Validate configuration.** terraform fmt -check, terraform init, and terraform validate prove the config is clean before anything is deployed.
4. **Build Lambda package.** Zips lambda/lambda_function.py into lambda.zip.
5. **Start floci.** Starts the AWS emulator in Docker and waits until it is healthy.
6. **Plan.** Writes a saved plan file that the next step consumes.
7. **Apply, Verify, Destroy.** Deploys to floci, proves the site and the database are there, then tears everything down.

# Repo and Terraform Project
### Start in your Existing Repo
1. We're going to be working in the top level of my existing class repo
2. Create the lab branch -> `git checkout -b cicd-floci`<br>
<img width="431" height="31" alt="Screenshot 2026-12-07 at 10 53 09 AM" src="https://github.com/user-attachments/assets/a58b5d30-0e82-4a97-96e5-f37b9aed2906" /><br>

### Project Layout
```
SYS350/
|-- main.tf
|-- .gitignore
|-- site/
|   |-- index.html
|   `-- error.html
`-- lambda/
    `-- lambda_function.py
```

### Main.tf
We have a completed `main.tf` we're going to copy this into `~/SYS350/main.tf`. Here's the code for main.tf. {ADD IT HERE}

### Site and Lambda Files
1. Create the site directory and the two pages<br>
    * `index.html`<br>
    <img width="573" height="155" alt="Screenshot 2026-12-07 at 11 13 07 AM" src="https://github.com/user-attachments/assets/b83f387d-6c57-4857-87d2-9135594da8f2" /><br>
    * `error.html`<br>
    <img width="532" height="146" alt="Screenshot 2026-12-07 at 11 14 49 AM" src="https://github.com/user-attachments/assets/2db24c92-d6fa-4241-8346-d3e00ef96066" /><br>
2. Lambda Handler - Keep the h1 text exactly as written.<br>
<img width="558" height="74" alt="Screenshot 2026-12-07 at 11 15 42 AM" src="https://github.com/user-attachments/assets/8505a6f8-24e9-4c98-8ffe-d1d0014db7c0" /><br>

### Git
1. Create `.gitignore`<br>
<img width="435" height="86" alt="Screenshot 2026-12-07 at 11 16 57 AM" src="https://github.com/user-attachments/assets/c6e2cac8-bbd4-43ef-94b2-bafc834d6607" /><br>
2. Commit the new files (including the lock file)<br>
    * `terraform init`
    * `git add main.tf .gitignore .terraform.lock.hcl site/ lambda/`<br>
    * `git commit -m "Terraform project: S3 site, DynamoDB, Lambda"`
    * `git push -u origin cicd-floci`
3. Confirm files made it to Github





