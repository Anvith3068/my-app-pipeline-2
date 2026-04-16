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

        stage('Deploy using Ansible') {
            steps {
                sh '''
                cd /project/ansible
                ansible-playbook -i inventory.ini deploy.yml
                '''
            }
        }

    }
}
