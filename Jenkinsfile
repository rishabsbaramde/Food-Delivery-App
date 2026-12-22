
pipeline {
    agent any

    options {
        timestamps()
    }

    environment {
        STAGING_DIR = "${WORKSPACE}/staging/Food-Delivery-App"
    }

    stages {
        stage('1. Checkout') {
            steps {
                echo 'Retrieving source code from GitHub'
                checkout scm
            }
        }

        stage('2. Validation') {
            steps {
                echo 'Validating application files'
                sh '''
                    test -f index.html
                    grep -q "Food Delivery Application" index.html
                    grep -q "Pizza" index.html
                    grep -q "Burger" index.html
                    echo "Application validation successful"
                '''
            }
        }

        stage('3. Build and Package') {
            steps {
                echo 'Creating application package'
                sh '''
                    rm -f food-delivery.zip
                    zip food-delivery.zip index.html
                    echo "Application package created"
                '''
                archiveArtifacts artifacts: 'food-delivery.zip', fingerprint: true
            }
        }

        stage('4. Deploy to Staging') {
            steps {
                echo 'Deploying application to staging'
                sh '''
                    mkdir -p "$STAGING_DIR"
                    rm -rf "$STAGING_DIR"/*
                    unzip -o food-delivery.zip -d "$STAGING_DIR"
                    echo "Deployment to staging successful"
                '''
            }
        }

        stage('5. Smoke Testing') {
            steps {
                echo 'Checking staging deployment'
                sh '''
                    test -f "$STAGING_DIR/index.html"
                    grep -q "Food Delivery Application" "$STAGING_DIR/index.html"
                    grep -q "Pizza" "$STAGING_DIR/index.html"
                    grep -q "Burger" "$STAGING_DIR/index.html"
                    echo "Staging smoke test passed"
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Application deployed and verified in staging.'
        }
        failure {
            echo 'FAILURE: Check Console Output.'
        }
    }
}
