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









Step 1: Open Amazon S3
1. Log in to the AWS Management Console.
2. Search for S3 in the search bar.
3. Select Amazon S3.
4. Click Create bucket.
Step 2: Configure the bucket
Enter the following details:
Field	Value
Bucket type	General purpose
Bucket name	serverless-lab-project
AWS Region	Asia Pacific (Mumbai)
Object Ownership	ACLs disabled
Block Public Access	Keep enabled
5. Keep the remaining settings as default.
6. Click Create bucket.
codetofun.com


Step 3: Create input and output folders
1. Open the newly created bucket.
2. Click Create folder.
3. Enter folder name input.
4. Click Create folder.
5. Repeat the process and create another folder named output.
Your bucket structure should look like this:
serverless-lab-project/
    input/
    output/


Step 4: Create an input text file
1. Open Notepad on your computer.
2. Enter the following text:
hello welcome to aws serverless computing


3. Click File → Save As.
4. Enter the filename:
input.txt


5. Set Save as type to All Files if necessary.
6. Save the file.
Step 5: Upload the input file
1. Open the S3 bucket.
2. Open the input folder.
3. Click Upload.
4. Click Add files.
5. Select input.txt.
6. Click Upload.
Input file uploaded
Your S3 structure is now:
serverless-lab-project/
    input/
        input.txt
    output/


4. Create AWS Lambda Functions
We need to create three Lambda functions:
1. ValidateFile
2. ProcessData
3. SaveOutput
All three functions will use Python.
Step 6: Create the ValidateFile function
1. Search for Lambda in AWS Console.
2. Open AWS Lambda.
3. Click Create function.
4. Select Author from scratch.
5. Enter the following details:
Field	Value
Function name	ValidateFile
Runtime	Python 3.12 (or available compatible Python runtime)
Architecture	x86_64
Execution role	Create a new role with basic Lambda permissions
6. Click Create function.
dev.to


Step 7: Write ValidateFile code
1. Open the newly created ValidateFile function.
2. Go to the Code tab.
3. Open lambda_function.py.
4. Delete the existing code.
5. Paste the following code:
def lambda_handler(event, context):    bucket = event['bucket']    key = event['key']    if not key.endswith('.txt'):        raise Exception("Invalid file format")    return {        'bucket': bucket,        'key': key,        'status': 'Valid'    }


6. Click Deploy.

Purpose: This function checks whether the uploaded file has a .txt extension. If valid, it passes the bucket name and file key to the next function.
Step 8: Create the ProcessData function
1. Go back to the Lambda dashboard.
2. Click Create function.
3. Select Author from scratch.
4. Enter:
Field	Value
Function name	ProcessData
Runtime	Python 3.12
Execution role	Create a new role with basic Lambda permissions
5. Click Create function.
Step 9: Write ProcessData code
1. Open the ProcessData function.
2. Go to the Code tab.
3. Open lambda_function.py.
4. Replace the existing code with:
import boto3s3 = boto3.client('s3')def lambda_handler(event, context):    bucket = event['bucket']    key = event['key']    response = s3.get_object(        Bucket=bucket,        Key=key    )    data = response['Body'].read().decode('utf-8')    processed_data = data.upper()    return {        'bucket': bucket,        'processed_data': processed_data    }


5. Click Deploy.

Purpose: This function reads the input text file from S3, converts the contents into uppercase and returns the processed data.
Step 10: Create the SaveOutput function
1. Return to the Lambda dashboard.
2. Click Create function.
3. Select Author from scratch.
4. Enter:
Field	Value
Function name	SaveOutput
Runtime	Python 3.12
Execution role	Create a new role with basic Lambda permissions
5. Click Create function.
Step 11: Write SaveOutput code
1. Open the SaveOutput function.
2. Go to the Code tab.
3. Open lambda_function.py.
4. Replace the existing code with:
import boto3s3 = boto3.client('s3')def lambda_handler(event, context):    bucket = event['bucket']    data = event['processed_data']    s3.put_object(        Bucket=bucket,        Key='output/output.txt',        Body=data    )    return {        'message': 'Output saved successfully'    }


5. Click Deploy.

Purpose: This function stores the processed uppercase text in the S3 bucket inside output/output.txt.
Three Lambda functions created
5. Configure IAM Permissions
Each Lambda function needs permissions to access AWS services.
Step 12: Configure basic Lambda permissions
Repeat these steps for all three Lambda functions:
1. Open AWS Lambda.
2. Select ValidateFile.
3. Open Configuration → Permissions.
4. Under Execution role, click the role name.
5. This opens the IAM role page.
6. Click Add permissions → Attach policies.
7. Search for:
AWSLambdaBasicExecutionRole


8. Select the policy.
9. Click Add permissions.
Repeat for ProcessData and SaveOutput.

This permission allows the Lambda functions to write execution logs to CloudWatch.
Step 13: Give ProcessData S3 read permission
The ProcessData function needs permission to read the input file.
1. Open IAM → Roles.
2. Select the execution role associated with ProcessData.
3. Click Add permissions → Create inline policy.
4. Select the JSON tab.
5. Replace the existing content with:

{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::serverless-lab-project/input/*"
        }
    ]
}



6. Click Next.
7. Enter policy name:
ProcessDataS3ReadPolicy


8. Click Create policy.

Purpose: Allows ProcessData to read objects inside the S3 input folder.
Step 14: Give SaveOutput S3 write permission
The SaveOutput function needs permission to store the processed file.
1. Open IAM → Roles.
2. Select the execution role associated with SaveOutput.
3. Click Add permissions → Create inline policy.
4. Select the JSON tab.
5. Paste the following policy:

{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "s3:PutObject",
            "Resource": "arn:aws:s3:::serverless-lab-project/output/*"
        }
    ]
}



6. Click Next.
7. Enter policy name:
SaveOutputS3WritePolicy


8. Click Create policy.

Purpose: Allows SaveOutput to write the processed file into the S3 output folder.
IAM permission summary
Lambda function	Required permissions
ValidateFile	CloudWatch logging
ProcessData	CloudWatch logging + S3 GetObject
SaveOutput	CloudWatch logging + S3 PutObject
6. Create AWS Step Functions Workflow
Step Functions connects the three Lambda functions and executes them in sequence.
Step 15: Open Step Functions
1. Search for Step Functions in the AWS Console.
2. Open AWS Step Functions.
3. Click Create state machine.
4. Select Visual workflow / Workflow Studio if prompted.
5. Choose Standard workflow.
aws.amazon.com


Step 16: Add the first Lambda task
1. In the left-side Actions panel, search for:
Lambda Invoke


2. Drag the Lambda Invoke task onto the workflow canvas.
3. Select the task.
4. Under the Lambda function selector, choose:
ValidateFile


5. Configure the function payload to use the complete state input:
$


This passes the incoming JSON data to the Lambda function.
Step 17: Add the second Lambda task
1. Drag another Lambda Invoke task onto the canvas.
2. Place it after ValidateFile.
3. Select the Lambda function:
ProcessData


4. Configure its input to receive the output of the previous Lambda task.

The required input is:
{
    "bucket": "serverless-lab-project",
    "key": "input/input.txt"
}


Step 18: Add the third Lambda task
1. Drag another Lambda Invoke task onto the canvas.
2. Place it after ProcessData.
3. Select:
SaveOutput


4. Configure its input to receive the processed output from ProcessData.

The required input is:
{
    "bucket": "serverless-lab-project",
    "processed_data": "HELLO WELCOME TO AWS SERVERLESS COMPUTING"
}


Step 19: Verify workflow order
Your workflow must contain the three tasks in this exact order:
ValidateFile

Validate .txt extension

ProcessData

Read and convert to uppercase

SaveOutput

Save output.txt to S3


Important: Configure Lambda output mapping

AWS Lambda Invoke returns the function result inside a Payload field.

You must configure the output of each task so that the next task receives the Lambda function's Payload, rather than the complete Lambda integration response.

For example:
- ValidateFile output should pass bucket and key.
- ProcessData output should pass bucket and processed_data.
- SaveOutput receives bucket and processed_data.
Use the task's result/output configuration in Workflow Studio to pass the Payload forward. The exact field names may vary depending on the console version.
Step 20: Configure Step Functions IAM role
1. Click Create or Next, depending on the Workflow Studio version.
2. Enter the state machine name:
ServerlessFileProcessing


3. Under Execution role, select the option to create a new role if offered.
4. Allow AWS to generate the required permissions to invoke all three Lambda functions.
5. If using an existing role, ensure it has lambda:InvokeFunction permission for all three functions.
6. Review the workflow.
7. Click Create state machine.
Step Functions workflow created
7. Execute the Step Functions Workflow
Step 21: Open the state machine
1. Open AWS Step Functions.
2. Select the state machine:
ServerlessFileProcessing


3. Click Start execution.
Step 22: Enter JSON input
In the execution input box, enter the following JSON:

{
    "bucket": "serverless-lab-project",
    "key": "input/input.txt"
}



Explanation:
- bucket: Name of the S3 bucket.
- key: Location of the input text file inside the bucket.
4. Click Start execution.
Step 23: Verify execution status
1. Open the execution details.
2. View the Execution graph.
3. Check the execution of all three Lambda tasks.
Expected execution sequence:
ValidateFile  →  Succeeded
ProcessData   →  Succeeded
SaveOutput    →  Succeeded


aws.amazon.com


If all three tasks show green, the workflow has completed successfully.
8. Verify the Output in Amazon S3
Step 24: Open the S3 bucket
1. Go to Amazon S3.
2. Open serverless-lab-project.
3. Open the output folder.
4. Click Refresh.
5. Verify that the file output.txt is available.
Step 25: Download and verify the output
1. Select output.txt.
2. Click Download.
3. Open the downloaded file.
Expected output:
output.txt
Expected output

HELLO WELCOME TO AWS SERVERLESS COMPUTING



Your final S3 structure should be:
serverless-lab-project/
    input/
        input.txt
    output/
        output.txt


9. Troubleshooting
Error	Solution
Invalid file format	Ensure the input file ends with .txt
AccessDenied on GetObject	Check ProcessData S3 read permission
AccessDenied on PutObject	Check SaveOutput S3 write permission
Step Functions cannot invoke Lambda	Check lambda:InvokeFunction permission
Output file missing	Check SaveOutput input and ProcessData output mapping
No CloudWatch logs	Attach AWSLambdaBasicExecutionRole
10. Final Result
Successfully designed and implemented a serverless file-processing application using Amazon S3, AWS Lambda and AWS Step Functions. The application validates a text file, converts its contents into uppercase and stores the processed output file in Amazon S3.
