pipeline {
agent any
options {
timestamps()
disableConcurrentBuilds()
}

environment {
APP_NAME = 'eventpulse'
DEPLOYMENT_NAME = 'eventpulse'
MINIKUBE_PROFILE = 'minikube'
KUBE_CONTEXT = 'minikube'
}

stages {

// 1. Get source code from GitHub
stage('Checkout') {
steps {
checkout scm
}
}

// 2. Verify development tools and start cluster
stage('Prepare Environment') {
steps {
bat '''
where.exe java
java -version

where.exe mvn
mvn -version

where.exe docker
docker version

where.exe minikube
where.exe kubectl

minikube -p %MINIKUBE_PROFILE% start

kubectl --context=%KUBE_CONTEXT% get nodes
'''
}
}

// 3. Compile, test and package the Java application
stage('Build and Test') {
steps {
bat '''
if exist mvnw.cmd (
call mvnw.cmd -B clean verify
) else (
mvn -B clean verify
)
'''

archiveArtifacts(
artifacts: 'target/*.jar',
fingerprint: true
)
}
}

// 4. Build Docker image
stage('Docker Build') {
steps {
bat '''
docker build --pull ^
-t %APP_NAME%:%BUILD_NUMBER% .
'''
}
}

// 5. Transfer image into Minikube
stage('Load Image into Kubernetes') {
steps {
bat '''
minikube -p %MINIKUBE_PROFILE% image load ^
%APP_NAME%:%BUILD_NUMBER%
'''
}
}

// 6. Deploy application
stage('Deploy to Kubernetes') {
steps {
bat '''
powershell -NoProfile ^
-ExecutionPolicy Bypass ^
-File scripts/deploy.ps1
'''
}
}
}

post {
success {
echo 'CI/CD Pipeline completed successfully!'
}

failure {
echo 'Pipeline failed. Check the console output.'
}
}
}