pipeline {
agent any

stages {

    stage('Clean Workspace') {
        steps {
            deleteDir()
        }
    }

    stage('Clone') {
        steps {
            git branch: 'main', url: 'https://github.com/Anvith3068/my-app-pipeline-2.git'
        }
    }

    stage('Clean Only This Project') {
        steps {
            sh '''
            docker compose -p project2 down || true
            docker builder prune -f
            '''
        }
    }

    stage('Build Fresh Image') {
        steps {
            sh 'docker compose -p project2 build --no-cache'
        }
    }

    stage('Deploy') {
        steps {
            sh 'docker compose -p project2 up -d --force-recreate'
        }
    }
}
}
