# Execution Code - Website Deployment Automation with Jenkins CI

Documentation of the Jenkins project construction process for CI/CD automation

---

## Step 1: Connection to Ubuntu Server

```bash
ssh -i web-project-key.pem ubuntu@44.220.163.65
```

---

## Step 2: System Update

```bash
sudo apt update
```

---

## Step 3: Java Installation (OpenJDK 25)

```bash
sudo apt install default-jdk-headless -y
```

Installation verification:
```bash
java -version
```

---

## Step 4: Installation of Additional Packages

Install curl and gnupg:
```bash
sudo apt install curl gnupg -y
```

---

## Step 5: Jenkins Repository and Key Installation

```bash
sudo mkdir -p /etc/apt/keyrings

curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee /etc/apt/keyrings/jenkins-keyring.asc > /dev/null

echo deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/ | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update
```

---

## Step 6: Jenkins Installation and Start

```bash
sudo apt install jenkins -y

sudo systemctl restart jenkins

sudo systemctl status jenkins
```

---

## Step 7: Obtaining Initial Jenkins Password

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Expected result: `2921300abd1548c4887d560d856d54b1`

---

## Step 8: Access Jenkins in Browser

URL: `http://44.220.163.65:8080`

1. Paste administrator password
2. Install suggested plugins
3. Create administrator user

---

## Step 9: Creating a New Task in Jenkins

**Project Name:** `tooling_github`

**Type:** Create a Free Style Job

---

## Step 10: Source Code Origin Configuration

**SCM:** Git

**Repository URL:** `https://github.com/AliTalalEl-Abur/tooling.git`

**Branch Specifier:** `*/main`

---

## Step 11: Triggers Configuration

**Trigger:** GitHub hook trigger for GITScm polling

---

## Step 12: Build Steps - Shell Command

```bash
echo "Cloning repo..."
ls -la
```

---

## Step 13: Creating Jenkinsfile (First Version)

```groovy
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/AliTalalEl-Abur/tooling.git'
            }
        }

        stage('Build') {
            steps {
                sh 'echo "Building project..."'
                sh 'ls -la'
            }
        }

        stage('Test') {
            steps {
                sh 'echo "Running tests..."'
            }
        }

        post {
            always {
                echo "Build completed"
            }
        }
    }
}
```

---

## Step 14: SSH Key Generation on Server

```bash
ssh-keygen -t rsa -b 4096
```

Responses:
- File location: `/home/ubuntu/.ssh/id_rsa`
- Passphrase: (empty - press Enter)
- Confirm passphrase: (empty - press Enter)

Result:
- Private key: `/home/ubuntu/.ssh/id_rsa`
- Public key: `/home/ubuntu/.ssh/id_rsa.pub`

Key fingerprint: `SHA256:lKoA5bZ671JCQwXf7Fy2/GRiEzp2PMnWnf52/NBSD+M`

---

## Step 15: Adding SSH Credentials to Jenkins

1. Go to Jenkins Dashboard → Manage Jenkins → Credentials
2. Create new SSH credential
3. Type: SSH Username with private key
4. Username: `ubuntu`
5. Private key: Copy content from `/home/ubuntu/.ssh/id_rsa`

---

## Step 16: Editing Jenkinsfile (Second Version - Deploy to EC2)

```groovy
pipeline {
    agent any

    stages {
        stage('Clone repo') {
            steps {
                git 'https://github.com/AliTalalEl-Abur/tooling.git'
            }
        }

        stage('Deploy to EC2') {
            steps {
                sshagent(['ec2-ssh']) {
                    sh '''
                    ssh -o StrictHostKeyChecking=no ubuntu@54.147.138.11 << 'EOF'
                    echo "🚀 Deploy from Jenkins OK"
                    hostname
                    uptime
                    ls -la
                    EOF
                    '''
                }
            }
        }
    }
}
```

---

## Step 17: Editing Jenkinsfile (Third Version - Deploy to NFS)

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building...'
            }
        }

        stage('Deploy to NFS') {
            steps {
                sshagent(['ec2-ssh']) {
                    sh """
                    scp -o StrictHostKeyChecking=no -r * ubuntu@54.242.181.160:/mnt/apps
                    """
                }
            }
        }
    }
}
```

---

## Step 18: Creating /mnt/apps Directory on NFS Instance

```bash
# On EC2 NFS instance (54.242.181.160)
sudo mkdir -p /mnt/apps
sudo chmod 777 /mnt/apps
sudo chown -R ubuntu:ubuntu /mnt/apps
ls -ld /mnt/apps
```

Result:
```
drwxrwxrwx 2 ubuntu ubuntu 4096 Jun 17 17:25 /mnt/apps
```

---

## Summary of Main Commands Executed

### On local machine (Windows):
```bash
ssh -i web-project-key.pem ubuntu@44.220.163.65
```

### On Ubuntu server:
```bash
# System update
sudo apt update
sudo apt upgrade -y

# Installation of dependencies
sudo apt install default-jdk-headless -y
sudo apt install curl gnupg -y

# Jenkins
sudo apt install jenkins -y
sudo systemctl restart jenkins
sudo systemctl status jenkins

# Get password
sudo cat /var/lib/jenkins/secrets/initialAdminPassword

# SSH
ssh-keygen -t rsa -b 4096

# NFS - Create directory
sudo mkdir -p /mnt/apps
sudo chmod 777 /mnt/apps
sudo chown -R ubuntu:ubuntu /mnt/apps
```

---

## AWS Security Groups Configuration

- **SSH (22):** TCP, Anywhere (0.0.0.0/0)
- **Custom TCP (8080):** Anywhere (0.0.0.0/0)

---

## Important URLs and Endpoints

- **Jenkins:** `http://44.220.163.65:8080`
- **GitHub Repository:** `https://github.com/AliTalalEl-Abur/tooling.git`
- **EC2 Instance 1 (Jenkins):** `54.147.138.11`
- **EC2 Instance 2 (NFS):** `54.242.181.160`

---

## Final Project Status

✅ Jenkins installed and configured
✅ Pipeline created and executed successfully
✅ GitHub integration configured
✅ Deploy to NFS implemented
✅ SSH credentials configured
✅ Webhooks configured on GitHub

