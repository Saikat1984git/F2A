pipeline {
    agent any

    parameters {
        booleanParam(
            name: 'DEPLOY_ONLY',
            defaultValue: false,
            description: 'Run deployment stage only'
        )

        booleanParam(
            name: 'SIMULATE_FAILURE',
            defaultValue: false,
            description: 'Simulate pipeline failure'
        )
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Source code checkout completed'
            }
        }

        stage('Build') {
            when {
                expression { !params.DEPLOY_ONLY }
            }
            steps {
                echo 'Building F2A application'
            }
        }

        stage('Test') {
            when {
                expression { !params.DEPLOY_ONLY }
            }
            steps {
                echo 'Executing application tests'

                script {
                    if (params.SIMULATE_FAILURE) {
                        error(
                            'Database connection timeout: ' +
                            'Unable to connect to MySQL server'
                        )
                    }
                }

                echo 'All tests passed'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Simulating application deployment'
            }
        }
    }

    post {
        success {
            echo 'BUILD SUCCESSFUL'
        }

        failure {
            echo 'BUILD FAILED - AI investigation required'
        }

        always {
            echo 'Pipeline execution completed'
        }
    }
}
