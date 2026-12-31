# Jenkins Remote Deployment to EC2

## 1. Project Overview

This project uses Jenkins to deploy a Node.js application from GitHub to a separate EC2 Target Server.

I used two EC2 instances:

- **Jenkins Server:** Runs Jenkins and executes the pipeline.
- **Target Server:** Receives the application files and runs the Node.js application.

Jenkins performs the deployment using the instructions written in the `Jenkinsfile`.

## 2. Project Flow

```text
GitHub Repository
       |
       | 1. Jenkins downloads the code
       v
Jenkins Server (EC2)
       |
       | 2. Connects to Target Server using SSH
       | 3. Copies files using SCP
       v
Target Server (EC2)
       |
       | 4. Runs npm install
       | 5. Starts app.js using PM2
       v
Node.js App on Port 3000
       |
       v
Browser: Welcome To Jenkinsfiles
```

## 3. Tools Used

- AWS EC2
- Jenkins
- Git and GitHub
- Ubuntu
- Node.js and npm
- Express.js
- SSH and SCP
- PM2

## 4. Project Files

| File | What it does |
|---|---|
| `Jenkinsfile` | Defines the Jenkins pipeline and deployment steps. |
| `app.js` | Contains the Node.js application. |
| `package.json` | Defines the app details and Express dependency. |
| `screenshots/` | Shows the Jenkins job and application output. |

## 5. Understanding My Jenkinsfile

My `Jenkinsfile` has three main stages.

### Pipeline configuration

Before the stages, I defined these environment variables:

- `SERVER_IP` – Private IP address of the Target Server.
- `SSH_CREDENTIAL` – Jenkins credential ID for the SSH private key.
- `REPO_URL` – GitHub repository URL.
- `BRANCH` – Git branch to download (`main`).
- `REMOTE_USER` – Target Server login user (`ubuntu`).
- `REMOTE_PATH` – Destination folder on the Target Server (`/home/ubuntu/nodejs-app`).

`agent any` means Jenkins can run the pipeline on an available agent.

**Security note:** Do not publish your real server IP, SSH private key, or passwords in a public repository. Replace the IP with a placeholder in the public copy of the Jenkinsfile.

### Stage 1: Clone Repository

```groovy
stage('Clone Repository') {
    steps {
        git branch: "${BRANCH}", url: "${REPO_URL}"
    }
}
```

Jenkins downloads the source code from the `main` branch of my GitHub repository.

### Stage 2: Upload Files to Target Server

```groovy
stage('Upload Files to target-server') {
    steps {
        sshagent([SSH_CREDENTIAL]) {
            sh """
                ssh -o StrictHostKeyChecking=no ${REMOTE_USER}@${SERVER_IP} 'mkdir -p ${REMOTE_PATH}'
                scp -o StrictHostKeyChecking=no -r * ${REMOTE_USER}@${SERVER_IP}:${REMOTE_PATH}/
            """
        }
    }
}
```

In this stage:

1. Jenkins uses the SSH credential to connect to the Target Server.
2. It creates the application folder if it does not already exist.
3. It copies the project files to that folder using SCP.

### Stage 3: Install Dependencies and Start the App

```groovy
stage('Install Dependencies & Start App on the target server') {
    steps {
        sshagent([SSH_CREDENTIAL]) {
            sh """
                ssh -o StrictHostKeyChecking=no ${REMOTE_USER}@${SERVER_IP} '
                    cd ${REMOTE_PATH} &&
                    npm install &&
                    pm2 start app.js --name nodejs-app || pm2 restart nodejs-app
                '
            """
        }
    }
}
```

In this stage:

1. Jenkins connects to the Target Server.
2. It opens the application folder.
3. `npm install` installs the required packages.
4. PM2 starts the Node.js app. If the PM2 process already exists, the command restarts it.

### Post section

- If the pipeline succeeds, Jenkins displays `Application deployed successfully!`.
- If the pipeline fails, Jenkins displays `Deployment failed.`.

## 6. Node.js Application

The `app.js` file uses Express.js and listens on port `3000`.

When someone opens the application in a browser, it displays:

```text
Welcome To Jenkinsfiles
```

## 7. Project Screenshots

### Jenkins Dashboard

![Jenkins Dashboard](<img width="1920" height="1080" alt="Screenshot 2026-12-31 132542" src="https://github.com/user-attachments/assets/dec73b55-c8fb-46e0-8df1-6d1a45985965" />
)


### Application Output on Target Server

![Application Output](<img width="1920" height="1080" alt="Screenshot 2026-12-31 131653" src="https://github.com/user-attachments/assets/0624e665-773c-4ab7-bf42-0ed4a37534a3" />
)


## 8. Steps to Run the Project

1. Create a Jenkins Server EC2 instance and a Target Server EC2 instance.
2. Install and configure Jenkins on the Jenkins Server.
3. Install Node.js, npm and PM2 on the Target Server.
4. Configure SSH access from Jenkins Server to Target Server.
5. Add the Target Server SSH private key to Jenkins Credentials.
6. Set the credential ID in `SSH_CREDENTIAL` (my Jenkinsfile uses `target-server-key`).
7. Set the Target Server private IP in `SERVER_IP`.
8. Set the GitHub repository URL and branch in the Jenkinsfile.
9. Create a Pipeline job in Jenkins and connect it to the GitHub repository.
10. Run the job using **Build Now** and check **Console Output**.
11. Open `http://<TARGET-SERVER-PUBLIC-IP>:3000` in a browser.

The Target Server security group must allow inbound TCP traffic on port `3000` from the intended users. SSH access on port `22` must also be allowed from the Jenkins Server.

## 9. Final Result

The Jenkins pipeline downloads the code from GitHub, transfers it to the Target Server using SSH and SCP, installs the dependencies, and starts the Node.js application with PM2.

**Application output:** `Welcome To Jenkinsfiles`

