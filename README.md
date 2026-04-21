# Devops5 Jenkins
# Q5 – Jenkins Pipeline (Complete Setup)

## Objective

To build and run a Dockerized Flask application using Jenkins pipeline.

---

## Step 1: Create Project Files

### 1. app.py

from flask import Flask
app = Flask(**name**)

@app.route('/')
def home():
return "Hello from Jenkins"

app.run(host='0.0.0.0', port=5000)

---

### 2. requirements.txt

flask

---

### 3. Dockerfile

FROM python:3.11
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
EXPOSE 5000
CMD ["python","app.py"]

---

### 4. Jenkinsfile

pipeline {
agent any
stages {
stage('Build') {
steps {
sh 'docker build -t myapp .'
}
}
stage('Run') {
steps {
sh 'docker run -d -p 5000:5000 myapp'
}
}
}
}

---

## Step 2: Run Jenkins using Docker

docker run -d -p 8080:8080 -p 50000:50000 jenkins/jenkins:lts

---

## Step 3: Get Container ID

docker ps

(Copy CONTAINER ID)

---

## Step 4: Get Jenkins Password

docker exec -it <container_id> cat /var/jenkins_home/secrets/initialAdminPassword

---

## Step 5: Open Jenkins

http://localhost:8080

Paste password → Install Plugins → Create User

---

## Step 6: Create Pipeline Job

New Item → Pipeline → Name: myapp → OK

---

## Step 7: Connect GitHub

Pipeline → Pipeline script from SCM
SCM → Git

Repository URL:
https://github.com/<your-username>/<repo-name>.git

Branch: main
Script Path: Jenkinsfile

---

## Step 8: Build Pipeline

Click → Build Now

Click build → Console Output

---

## Step 9: Output

Jenkins builds Docker image and runs container successfully.

---

## Result

Successfully implemented Jenkins CI/CD pipeline.
app.py
Dockerfile
requirements.txt
Jenkinsfile
