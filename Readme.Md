Git Version Control Experiment
test


Experiment 8: Automating Application Deployment Using CI/CD Pipeline
Steps followed for revision:
1. Open AWS S3 and create a bucket named cicd-<usn>.
2. Disable Block all public access and acknowledge the warning.
3. Enable Static Website Hosting and set index.html as the index document.
4. Add a public read bucket policy using s3:GetObject.
5. Open AWS CodeCommit and create a repository named dept-site.
6. Create an index.html file containing:
   - BNM Institute of Technology
   - Department of Computer Science and Engineering
   - Version 1
7. Open AWS CodePipeline and select Create pipeline → Build custom pipeline.
8. Enter pipeline name site-pipeline, select V2 and configure the service role.
9. Configure Source stage:
   - Provider: AWS CodeCommit
   - Repository: dept-site
   - Branch: main
10. Skip the Build stage.
11. Skip the Test stage.
12. Configure Deploy stage:
- Provider: Amazon S3
- Select the created S3 bucket.
- Tick Extract file before deploy.
13. Create the pipeline and wait until Source and Deploy show Succeeded.
14. Open the S3 website endpoint and verify that Version 1 is displayed.
15. Edit index.html in CodeCommit and change Version 1 to Version 2.
16. Commit the changes.
17. CodePipeline automatically starts a new execution.
18. After successful deployment, refresh the website and verify Version 2.



Experiment: Designing and Configuring an AWS EC2 Linux Instance Using SSH
Steps followed for revision:
1. Open AWS Management Console and search for EC2.
2. Click Launch instance.
3. Enter instance name Linux-EC2-Instance.
4. Select Amazon Linux 2023 AMI.
5. Select instance type t3.micro.
6. Create a key pair named linux-key and download the .pem file.
7. Create a security group named launch-wizard-1.
8. Configure the inbound security rule:
   - Type: SSH
   - Protocol: TCP
   - Port: 22
   - Source: My IP (IPv4).
9. Keep the default storage configuration.
10. Click Launch instance and wait until the instance state shows Running.
11. Copy the Public IPv4 address of the instance.
12. Open Windows PowerShell and navigate to the Downloads folder:
cd $HOME\Downloads


13. Verify the downloaded key file:
dir linux.pem


14. Connect to the Linux instance using SSH:
ssh -i "linux.pem" ec2-user@<Public-IP>


15. Type yes when prompted for first-time host authentication.
16. Successfully access the Amazon Linux terminal.
17. Verify the Linux system using the following commands:
whoami
uname -a
pwd


18. Update Linux packages:
sudo dnf update -y


19. Create and manage files and directories:
mkdir AWS_Demo
cd AWS_Demo
touch test.txt
ls


20. Check system resources using:
df -h
free -h
uptime


21. Install and start Apache Web Server:
sudo dnf install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd
sudo systemctl status httpd


22. Disconnect from the Linux instance using:
exit




Git Version Control Strategy – Step-by-Step Procedure
Follow these steps in VS Code PowerShell terminal for your Git practical.
Step 1: Configure Git username and email
git config --global user.name "chetangmalleshe"
git config --global user.email "chetangmalleshe245@gmail.com"


Verify configuration:
git config --list


Step 2: Clone the GitHub repository
git clone https://github.com/chetangmalleshe245-cell/CloudTest.git


Move into the project folder:
cd CloudTest


Step 3: Check repository status
git status


Step 4: Create a README file
New-Item README.md


Add content:
Set-Content README.md "# CloudTest"


Step 5: Add files to staging area
git add .


Check status:
git status


Step 6: Commit the changes
git commit -m "Added README file"


Step 7: Rename the branch to main
git branch -M main


Step 8: Push changes to GitHub
git push -u origin main


Step 9: Fetch changes from remote repository
git fetch origin


Step 10: Pull changes
git pull origin main


Step 11: Create a development branch
git checkout -b development


Verify branches:
git branch


Step 12: Make changes and commit
Set-Content test.txt "Git development branch"


git add .
git commit -m "Added development changes"


Push development branch:
git push -u origin development


Step 13: Reset the latest commit (Soft Reset)
First, check commit history:
git log --oneline


If you have at least two commits, execute:
git reset --soft HEAD~1


Check status:
git status


The latest commit is removed, but its changes remain staged.

Important: In your previous attempt, this command failed because your repository had only one commit (Initial commit). You need at least two commits for HEAD~1 to work.
Step 14: Delete a local branch
Switch to main:
git checkout main


Delete development branch:
git branch -d development


Step 15: Delete remote branch
git push origin --delete development


Step 16: Verify everything
Check current branch:
git branch


Check commit history:
git log --oneline


Check remote repository:
git remote -v


Check final status:
git status


Important Git commands for revision
Command	Purpose
git init	Initialize repository
git clone	Clone repository
git status	Check file status
git add .	Stage all changes
"git commit -m ""message"""	Save changes
git push	Upload changes
git pull	Download and merge changes
git fetch	Fetch remote changes
git branch	List branches
git checkout -b branch	Create and switch branch
git checkout main	Switch branch
git branch -d branch	Delete local branch
git reset --soft HEAD~1	Undo latest commit, retain staged changes
git log --oneline	View commit history
git remote -v	View remote repository



xperiment: Serverless File Processing Using Amazon S3, AWS Lambda and Step Functions
Steps followed for revision:
1. Open AWS Console and search for Amazon S3.
2. Create a bucket named serverless-lab-project.
3. Create two folders inside the bucket:
   - input
   - output
4. Create a text file named input.txt containing:
hello welcome to aws serverless computing


5. Upload input.txt into the input folder.
6. Open AWS Lambda and create three Python functions:
   - ValidateFile
   - ProcessData
   - SaveOutput
7. Write the Python code for each function and click Deploy.
8. Assign IAM permissions to the Lambda functions:
   - CloudWatch logging permission.
   - S3 read permission for ProcessData.
   - S3 write permission for SaveOutput.
9. Open AWS Step Functions and select Create state machine.
10. Select Standard workflow and open Workflow Studio.
11. Add three Lambda Invoke tasks in the following order:
ValidateFile → ProcessData → SaveOutput


12. Select the respective Lambda functions and configure the input/output data mapping.
13. Configure the Step Functions execution role with Lambda invocation permissions.
14. Name the state machine ServerlessFileProcessing and create it.
15. Open the state machine and click Start execution.
16. Enter the following JSON input:
{
  "bucket": "serverless-lab-project",
  "key": "input/input.txt"
}


17. Click Start execution and verify that all workflow tasks show Succeeded.
18. Open Amazon S3 → serverless-lab-project → output.
19. Verify and download output.txt.
20. Check that the processed file contains:
HELLO WELCOME TO AWS SERVERLESS COMPUTING




Experiment: Design and Implement a DynamoDB Database Solution
Aim: To create an Amazon DynamoDB database to store, manage, and retrieve application data efficiently.
Step-by-step procedure
Step 1: Open DynamoDB
1. Login to the AWS Management Console.
2. Search for DynamoDB.
3. Open Amazon DynamoDB.
4. Select Tables from the left panel.
Step 2: Create a Table
1. Click Create table.
2. Enter the following details:
- Table name: StudentDetails
- Partition key: StudentID
- Data type: String
3. Keep other settings as default.
4. Click Create table.
Step 3: Add Items
1. Open the StudentDetails table.
2. Select Explore table items.
3. Click Create item.
4. Add the following attributes:
Attribute	Value
StudentID	101
Name	Chetan
Course	CSE
Email	chetan@gmail.com
5. Click Create item.
6. Repeat to add more student records.
Step 4: Retrieve Data
1. Open Explore table items.
2. Select Scan to view all records.
3. Use Query to retrieve a particular student using the partition key.
4. Enter StudentID = 101.
5. Click Run.
Step 5: Update Data
1. Select an existing student record.
2. Click Edit item.
3. Modify the required attribute.
4. Click Save changes.
Step 6: Delete Data
1. Select the required student record.
2. Click Delete item.
3. Confirm deletion.
Step 7: Verify
1. Return to Explore table items.
2. Perform a Scan.
3. Verify that the inserted, updated, and deleted records are reflected.


{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::cicd-yourusn/*"
    }
  ]
}

<!DOCTYPE html>
<html>
<head>
    <title>Department of Computer Science and Engineering</title>
</head>
<body>
    <h1>BNM Institute of Technology</h1>
    <h2>Department of Computer Science and Engineering</h2>
    <p>Version 1</p>
</body>
</html>
