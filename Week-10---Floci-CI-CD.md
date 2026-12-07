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
3. Confirm files made it to Github<br>
<img width="794" height="656" alt="Screenshot 2026-12-07 at 11 41 11 AM" src="https://github.com/user-attachments/assets/27d1630e-24c8-4d2b-af52-c5157d6049c3" /><br>

# First Workflow: fmt and validate
My repo holds a Terraform project and nothing else. This lesson adds `.github/workflows/cicd.yml` with five steps: 
1. Check out the code
2. Install Terraform
3. Check formatting
4. Initialize
5. Validate

### Add the Workflow
1. Create `.github/workflows` in `SYS350`
2. `nano .github/workflows/cicd.yml`<br>
<img width="619" height="387" alt="Screenshot 2026-12-07 at 11 45 19 AM" src="https://github.com/user-attachments/assets/2bcd7fb6-0cac-4fde-b784-f8aafd8a8365" /><br>
3. git add, commit, and push
4. TROUBLESHOOTING: My action failed with terraform Exit Code 3. Let's format some stuff<br>
    * <img width="649" height="454" alt="Screenshot 2026-12-07 at 11 52 18 AM" src="https://github.com/user-attachments/assets/a7883b49-ae6f-428f-b753-594ccdc62c2f" /><br>
    * Commit and push
5. Success!<br>
<img width="905" height="100" alt="Screenshot 2026-12-07 at 11 53 36 AM" src="https://github.com/user-attachments/assets/21aa0889-12c7-4dd6-a5fa-ed274d764b4b" /><br>

### One Experiment; The Run that Never Starts
"Before you break anything, watch what a wrong-branch push does. Nothing happens, which is a result, not a bug. The push trigger filters on branches: [cicd-floci], so a commit on main starts no run at all: not red, not green, no run to open. The missing run is the symptom of a branch filter, and the fix is to push the change to the branch the workflow watches."<br>
1. A commit on main, where the branch filter cannot see it<br>
    * `git checkout main`<br>
    * `git commit --allow-empty -m "Does this trigger anything?"`<br>
    * `git push origin main`<br>
    * No new actions in GitHub
2. We'll run this experiment again on the branch the workflow watches<br>
    * `git checkout cicd-floci`<br>
    * `git commit --allow-empty -m "Now on the lab branch"`<br>
    * `git push origin cicd-floci`<br>
    * <img width="897" height="101" alt="Screenshot 2026-12-07 at 12 21 03 PM" src="https://github.com/user-attachments/assets/b74639b1-c617-49ca-8679-ae522a644815" /> <br>

### Break It On Purpose: Formatting (Beat 1)
1. In `main.tf` break the formatting by changing `bucket = "${var.student_name}-course-website"` to `bucket="${var.student_name}-course-website"`<br>
<img width="358" height="62" alt="Screenshot 2026-12-07 at 12 23 32 PM" src="https://github.com/user-attachments/assets/31d83319-1a3a-4273-bd83-71071c30f5f0" /><br>
2. Commit and push
3. Read the red Validate step. We can see that it gives us the file name that the formatting failed on:<br>
<img width="1196" height="608" alt="Screenshot 2026-12-07 at 12 25 50 PM" src="https://github.com/user-attachments/assets/b45990ad-6c86-4d6d-bee6-23b48caa037b" /><br>
4. Run `terraform fmt` _> `commit` -> `push`












