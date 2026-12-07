# Objective
By the end of Lesson 5 your workflow runs seven steps in order on every push to `cicd-floci`:<br>
1. **Check out repository.** Copies your repo onto the runner so the job has your files.
2. **Set up Terraform.** Installs the Terraform CLI on the runner.
3. **Check formatting, Initialize, Validate configuration.** terraform fmt -check, terraform init, and terraform validate prove the config is clean before anything is deployed.
4. **Build Lambda package.** Zips lambda/lambda_function.py into lambda.zip.
5. **Start floci.** Starts the AWS emulator in Docker and waits until it is healthy.
6. **Plan.** Writes a saved plan file that the next step consumes.
7. **Apply, Verify, Destroy.** Deploys to floci, proves the site and the database are there, then tears everything down.

## Link to Deliverables
* All screenshots can be found in this tech journal.
* URL of my Github Repo on branch cicd-floci: [Here](https://github.com/sullivaneg/TechJournal-SYS350/tree/cicd-floci)
* Reflection is at the bottom of the tech journal.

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
3. Read the red formatting step. We can see that it gives us the file name that the formatting failed on:<br>
<img width="1196" height="608" alt="Screenshot 2026-12-07 at 12 25 50 PM" src="https://github.com/user-attachments/assets/b45990ad-6c86-4d6d-bee6-23b48caa037b" /><br>
4. Run `terraform fmt` _> `commit` -> `push`
5. Successful Action!<br>
<img width="895" height="96" alt="Screenshot 2026-12-07 at 12 30 42 PM" src="https://github.com/user-attachments/assets/2169de59-3607-437a-92fe-3a8a1ecffe26" /><br>

### Break It On Purpose: Validation (Beat 2)
1. In `main.tf` change one of the occurrences of `var.student_name` to `var.student_nam`<br>
<img width="362" height="55" alt="Screenshot 2026-12-07 at 12 32 02 PM" src="https://github.com/user-attachments/assets/bf601dd9-f8a2-4730-a2ce-1a2006f1fcb9" /><br>
2. Commit and push
3. Read the red Validate step. We can see that it gives us the file name that the validation failed on:<br>
<img width="1178" height="719" alt="Screenshot 2026-12-07 at 1 20 37 PM" src="https://github.com/user-attachments/assets/80fc1931-8448-4f04-9ed0-c8019391f15d" /><br>
4. Fix the name and push<br>
<img width="897" height="98" alt="Screenshot 2026-12-07 at 1 30 39 PM" src="https://github.com/user-attachments/assets/535eb63d-ca3f-4996-9079-0b49cba22a91" /><br>

# flock in the Pipeline + Plan
My workflow contains five steps: check out, set up Terraform, check formatting, initialize, validate. All of them run on a bare VM. This section adds two steps, Start floci and Plan, and the pipeline starts touching infrastructure.<br>

### Add Start floci and Plan steps to cicd.yml
1. Add Start Floci Step to `/.github/workflows/cicd.yml`. It goes under the `steps` part of the yml file, after `Validate Configuration`<br>
<img width="654" height="287" alt="Screenshot 2026-12-07 at 1 37 21 PM" src="https://github.com/user-attachments/assets/019839dd-e039-4c85-b747-89a6f5db07c8" /><br>
2. Add Plan Step to `/.github/workflows/cicd.yml`. Under the Start Floci Step we just added.<br>
<img width="481" height="58" alt="Screenshot 2026-12-07 at 1 38 33 PM" src="https://github.com/user-attachments/assets/a6825bdc-fc7b-4170-a935-25cb62fe4106" /><br>
3. Commit and push
4. Check CICD workflow<br>
<img width="1195" height="507" alt="Screenshot 2026-12-07 at 1 42 11 PM 1" src="https://github.com/user-attachments/assets/39addd63-cd40-474c-b38f-bb6da49af344" /><br>

### Break It On Purpose: The Missing Skip Flag (Beat 3)
1. In `main.tf` delete the `skip_requesting_account_id = true` line from the provider block.<br>
2. Commit and push
3. Find the failed plan step. It should show why it failed:<br>
<img width="1896" height="901" alt="Screenshot 2026-12-07 at 1 46 47 PM" src="https://github.com/user-attachments/assets/34a76350-4c48-4585-89a1-667d445c0b5e" /><br>
    * Without that line the provider tries to confirm which AWS account owns the dummy test credentials, and the call it makes goes to real AWS. <br>

4. Fix the line -> format -> add, commit push -> Check that it goes green now<br>
<img width="895" height="98" alt="Screenshot 2026-12-07 at 1 51 14 PM" src="https://github.com/user-attachments/assets/a2564702-ee7a-4ecb-be9d-2716e4f58eae" /><br>
<img width="873" height="578" alt="Screenshot 2026-12-07 at 1 51 46 PM" src="https://github.com/user-attachments/assets/00529c07-cb5f-4b80-b610-3cf4ba8c3d36" /><br>
<img width="812" height="79" alt="Screenshot 2026-12-07 at 1 53 15 PM" src="https://github.com/user-attachments/assets/32492266-25eb-4995-abf1-45d4590f5cbb" /><br>

# Apply + Verify
My current workflow has seven steps. In this section I'm adding four new steps that deploy, steps that check deployment, and then steps that destroy.<br>

### New Steps
I'm going to add four new steps to `.github/workflows/cicd.yml` underneath our last `Plan` step<br>
1. Apply<br>
<img width="528" height="60" alt="Screenshot 2026-12-07 at 1 58 08 PM" src="https://github.com/user-attachments/assets/abda3e89-326e-4e81-9be3-9277b6465ae3" /><br>
2. Build Lambda Package<br>
<img width="503" height="54" alt="Screenshot 2026-12-07 at 1 58 30 PM" src="https://github.com/user-attachments/assets/cfda1482-e194-4ed9-b60f-d7ceefa29f25" /><br>
3. Verify S3 Website<br>
<img width="831" height="75" alt="Screenshot 2026-12-07 at 1 59 10 PM" src="https://github.com/user-attachments/assets/b579c71e-4a9b-4e35-92bc-b95f758ad440" /><br>
4. Verify DynamoDB and Lambda<br>
<img width="634" height="87" alt="Screenshot 2026-12-07 at 1 59 45 PM" src="https://github.com/user-attachments/assets/1d4a277e-d05c-4186-9e14-a5a66b5b1694" /><br>

### Break It On Purpose: Step Ordering (Beat 4)
1. Add, commit, and push -> Look for step failure. Apply goes red with "no such file or directory" for `lambda.zip`, because the Build Lambda step is after Apply. <br>
<img width="1078" height="609" alt="Screenshot 2026-12-07 at 2 09 11 PM" src="https://github.com/user-attachments/assets/f5f4fdb3-d7d1-4b9d-8045-ed7c68e9d01c" /><br>
2. Move the lambda step above the Start Floci Step (that's where it is in the final workflow in the appendix) -> add, commit, push -> check workflow for success<br>
<img width="575" height="183" alt="Screenshot 2026-12-07 at 2 15 53 PM" src="https://github.com/user-attachments/assets/322586c9-eb67-404b-a902-63b0f490c752" /><br>
    * NOTE: Despite my push being successful and my commit going though (see here)[https://github.com/sullivaneg/TechJournal-SYS350/commit/11a4e12], it's not going to my workflows. I'm going to try to send a commit and see if that goes through.
    * `git commit --allow-empty -m "Retrigger CI"` -> `git push`<br> 
    * This also didn't publish an action to my workflow :(
    * My commits are doing something weird <br>
    <img width="1102" height="353" alt="Screenshot 2026-12-07 at 2 35 15 PM" src="https://github.com/user-attachments/assets/422e80e1-a529-4779-998b-4a82a3de81be" /><br>
    * I found the issue:<br>
    <img width="680" height="383" alt="Screenshot 2026-12-07 at 2 37 09 PM" src="https://github.com/user-attachments/assets/0a929609-ee7a-489a-9f99-e2ed46cbffe0" /><br>
    * Update: <br>
    <img width="680" height="383" alt="Screenshot 2026-12-07 at 2 37 09 PM" src="https://github.com/user-attachments/assets/a6ee3c2d-41e7-491a-ad40-643bec14d7cc" /><br>
    * My retrigger CI action went through!

### Break It On Purpose: The Missing Env Block (Beat 5)
As we can see in the results from our push after beat 4, it failed on the Verify step. With no env: block, TF_VAR_student_name is unset, so the curl URL expands to http://localhost:4566/-course-website/index.html with an empty bucket name. floci returns 404, curl -f exits nonzero, and the step fails.br>
<img width="1184" height="750" alt="image" src="https://github.com/user-attachments/assets/b14e2af9-8fcc-48eb-978a-a0e3dcb9ae96" /><br>

1. Hardcode the bucket name temporarily.<br>
<img width="506" height="67" alt="Screenshot 2026-12-07 at 2 52 10 PM" src="https://github.com/user-attachments/assets/d8ff9ad7-c2a9-4e19-96b0-bfe4ed4dfa75" /><br>
2. Add, commit, push -> look for status in workflow. The Verify DynamoDB and Lambda step goes red with "You must specify a [AWS] region". The lab specifies that the error will be "Unable to locate credentials", but both errors seem to come from a lack of configuration for AWS settings.<br>
<img width="1189" height="746" alt="Screenshot 2026-12-07 at 2 58 44 PM" src="https://github.com/user-attachments/assets/b08f557d-0eaf-4a9e-a6ed-0f0aad8fc323" /><br>

3. To fix it, we are going to add an `env` block to `.github/workflows/cicd.yml` under `terraform:`, beside `runs-on:`<br>
<img width="462" height="170" alt="Screenshot 2026-12-07 at 3 00 35 PM" src="https://github.com/user-attachments/assets/f0e9cbb2-30a1-4345-b4b3-f98308765fdc" /><br>
4. Undo the hardcoded URL -> add, commit, push
5. Success!<br>
<img width="895" height="94" alt="Screenshot 2026-12-07 at 3 04 23 PM" src="https://github.com/user-attachments/assets/92616ff1-024d-49f4-b9d8-89ee0e4967c9" /><br>

### Close the Loop with Destroy
1. Add the Destroy step to `.github/workflows/cicd.yml` at the end. It will tear down everything the job created. <br>
<img width="545" height="64" alt="Screenshot 2026-12-07 at 3 04 56 PM" src="https://github.com/user-attachments/assets/df3012a1-fbd9-43fb-879a-5c6174b4faf0" /><br>

### The Full Green Run
<img width="1195" height="679" alt="Screenshot 2026-12-07 at 3 11 50 PM" src="https://github.com/user-attachments/assets/c2453e50-2207-4ead-98de-b0fc9e27cb86" />

<details>
<summary>Click Here: Set Up Terraform</summary>
<img width="637" height="89" alt="Screenshot 2026-12-07 at 3 12 38 PM" src="https://github.com/user-attachments/assets/4e5a8dec-301c-4b07-99f5-c28e64831512" />
</details>

<details>
<summary>Click Here: Check Formatting</summary>
<img width="318" height="67" alt="Screenshot 2026-12-07 at 3 12 44 PM" src="https://github.com/user-attachments/assets/e5477dfd-5244-4c29-aedd-86c77dab250e" />
</details>

<details>
<summary>Click Here: Initialize</summary>
<img width="721" height="340" alt="Screenshot 2026-12-07 at 3 12 26 PM" src="https://github.com/user-attachments/assets/0d88fe2c-1fd9-44a8-baf3-0b3c9cc9df63" />
</details>

<details>
<summary>Click Here: Validate Configuration</summary>
<img width="328" height="98" alt="Screenshot 2026-12-07 at 3 13 36 PM" src="https://github.com/user-attachments/assets/b8087af8-ae95-4443-8e80-50e40e179264" />
</details>

<details>
<summary>Click Here: Build Lambda Package</summary>
<img width="455" height="88" alt="Screenshot 2026-12-07 at 3 13 59 PM" src="https://github.com/user-attachments/assets/2456a4c8-3659-4a69-82cc-6882396847bd" />
</details>

<details>
<summary>Click Here: Start Floci</summary>
<img width="853" height="578" alt="Screenshot 2026-12-07 at 3 14 24 PM" src="https://github.com/user-attachments/assets/4ad52d11-7804-4ad1-80b3-618c041c40d7" />
</details>

<details>
<summary>Click Here: Plan</summary>
<img width="543" height="234" alt="Screenshot 2026-12-07 at 3 15 05 PM" src="https://github.com/user-attachments/assets/58f2065a-fb68-4ad3-b621-8cadf8e29f39" />
</details>

<details>
<summary>Click Here: Apply</summary>
<img width="765" height="474" alt="Screenshot 2026-12-07 at 3 15 27 PM" src="https://github.com/user-attachments/assets/1882a02f-0745-40de-ae28-e594869a7687" />
</details>

<details>
<summary>Click Here: Verify S3 Website</summary>
<img width="784" height="91" alt="Screenshot 2026-12-07 at 3 15 48 PM" src="https://github.com/user-attachments/assets/5bb65336-b227-4a5f-819c-60d5f730db11" />
</details>

<details>
<summary>Click Here: Verify DynamoDB and Lambda</summary>
<img width="805" height="404" alt="Screenshot 2026-12-07 at 3 16 39 PM" src="https://github.com/user-attachments/assets/c801b2ef-34ce-47d6-b855-0a6333bb1f23" />
</details>

<details>
<summary>Click Here: Destroy</summary>
<img width="806" height="427" alt="Screenshot 2026-12-07 at 3 17 14 PM" src="https://github.com/user-attachments/assets/2978793f-ce82-4f81-a746-b9bca1a09828" />
</details>

# Pull Requests and Gating
### Two Events, One Workflow
The `on:` block in our workflow names both push and pull_request against cicd-floci. 
1. Branch off of cicd-floci -> `git checkout cicd-floci` -> `git checkout -b update-greeting`<br>
2. Edit the paragraph under the h1 in site/index.html, then commit and push the branch
<img width="585" height="170" alt="Screenshot 2026-12-07 at 3 21 26 PM" src="https://github.com/user-attachments/assets/85996cce-3f7f-4a59-a22c-4776342ff5fa" /><br>
3. Add, Commit
4. Push -> `git push -u origin update-greeting`<br>
5. Check Github for the pull request banner: <br>
<img width="799" height="171" alt="Screenshot 2026-12-07 at 3 23 36 PM" src="https://github.com/user-attachments/assets/052bdfa4-9ab6-4b59-9131-3506b0a1c56a" /><br>
6. Open the pull request, set the base branch to `cicd-floci`, leave the compare as 'update-greeting' and create the pull request.<br>
<img width="785" height="202" alt="Screenshot 2026-12-07 at 3 25 14 PM" src="https://github.com/user-attachments/assets/eb769844-0060-45ff-8273-e325b960c137" /><br>

### Reading the PR Run
When we created the pull request, it started an action in our workflow. As we can see, Apply, both Verify sites, and Destroy were skipped. This is because the condition from the 5th section `github.event_name == 'push'` is false. This is because the run was triggered by a pull request. So the github.event_name is `pull_request`.<br>
<img width="1186" height="680" alt="Screenshot 2026-12-07 at 3 27 30 PM" src="https://github.com/user-attachments/assets/d3a18be0-56b7-4a35-879e-4dc219d94c43" /><br>

### Merge and Watch cicd-floci
We are going to merge the pull request. The merge is a push to cicd-floci, so a new run starts with github.event_name equal to 'push'. This should cause all of our steps to be successful.<br>
1. Merge the pull request on GitHub. 
2. `git checkout cicd-floci` -> `git pull`
3. Find the action associated with the pull. It should be a completely green run.<br>
<img width="1190" height="680" alt="Screenshot 2026-12-07 at 3 35 53 PM" src="https://github.com/user-attachments/assets/8a144aea-9568-4f19-bc45-bddc1594d669" /><br>

# Reflection
I actually had fun doing this lab, short of the Github outage. It was interesting to get to use features of GitHub I hadn't used before and understand what people mean when they talk about the CI/CD pipeline. With capstone deployment around the corner, it could be good to have this in my back pocket to help with deploying configurations of different boxes. 