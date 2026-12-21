pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Terraform Init') {
            steps {
                dir('terraform') {
                    sh 'terraform init'
                }
            }
        }

        stage('Terraform Validate') {
            steps {
                dir('terraform') {
                    sh 'terraform validate'
                }
            }
        }
	stage('Terraform Plan') {
    steps {
        dir('terraform') {
            sh 'terraform plan -var="environment=dev"'
        }
    }
}
		stage('Terraform Destroy') {
    steps {
        dir('terraform') {
            sh 'terraform destroy -auto-approve -var="environment=dev"'
        }
    }
}
    }
}
