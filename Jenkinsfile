pipeline{
    agent any
    environment {
        DOCKER_IMAGE = 'myflaskapi:latest'
        CONTAINER_NAME = 'flaskapi-container'
    }
    stages{
        stage('Checkout'){
            steps{
                git branch: 'main', url: 'https://github.com/riyabhutal/myapp.git'
            }
        }
        stage('Build'){
            steps{
                sh 'docker build -t $DOCKER_IMAGE .'
            }
        }
        stage('Test'){
            steps{
                sh 'docker run --rm $DOCKER_IMAGE pytest'
            }
        }
        stage('Deploy'){
            steps{
                sh 'docker rm -f $CONTAINER_NAME || true'
                sh 'docker run -d -p 5000:5000 --name $CONTAINER_NAME $DOCKER_IMAGE'
            }
        }
    }
    post{
        success{
            echo 'Pipeline completed successfully.'
        }
        failure{
            echo 'Pipeline failed. Please check the logs.'
        }
    }
}