## End to end ml project with dockerization
# aws_cicd_pipeline
### deplyment with dockerization is done with ECR,EC2, and DOCKER

• Deployment with dockerization
	• Docker build checked
	• Github workflow
	• IAM user in AWS
• IAM (Identity & Access Mgmt)
	• Having Admin user has the root authority
	• Admin distributes permission according to the user's need to diff instances like ECR, EC2, etc.
• ECR (to keep our image private)- It is used to deploy the docker image. It is a private cloud storage used to store, [manage/share] docker images instead of Github.
• EC2 - It is used to create a virtual server on the cloud. (Virtual computer in the cloud which has RAM, CPU, and storage to run our software 24/7)
• Docker setup in EC2 (we need to install certain packages to setup the Linux server)

• Optional:bash
	
	sudo apt-get update -y

	sudo apt-get upgrade

Use code with caution.
• Required:bash
	
	curl -fsSL https://docker.com -o get-docker.sh   # (install the dependencies of docker in Linux machine)

	sudo sh get-docker.sh                               # (providing admin access)

	sudo usermod -aG docker ubuntu                      # (replacing sudo with docker command)

	newgrp docker

Use code with caution.

- create a self hosted runner on github which will run the virtual server we have on our EC2 instance.

• Workflow Diagram:
	• Github (docker image) \(\rightarrow \) ECR (Repo) \(\rightarrow \) EC2 (Server)
	• Self-hosted runner: to push any changes to server
	• IAM USER provides:
(A .csv file from ECR / IAM):
		• AWS-ACCESS-KEY-ID
		• AWS-SECRET-ACCESS-KEY
		• AWS-REGION
(Copy from ECR profile / repo):
		• AWS-ECR-LOGIN-URI
		• ECR-REPOSITORY-NAME
	• (Note: We need to create 5 secrets in Github repo)


  - our yaml file in the workflows will work accordingly and give us a ci/cd pipeline which whenever made a change in the project it will automatically deploy it on the aws server.
