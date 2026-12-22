
pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Build') {
            steps {
                echo 'Starting ShopCalc build...'
                sh 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                echo 'Running JUnit tests...'
                sh 'mvn test'
                junit 'target/surefire-reports/*.xml'
            }
        }

        stage('Package') {
            steps {
                echo 'Packaging ShopCalc application...'
                sh 'mvn package -DskipTests'
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building ShopCalc Docker image...'
                sh "docker build -t shopcalc-182:${BUILD_NUMBER} ."
            }
        }

        stage('Manual Approval') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    input message: 'Approve deployment of ShopCalc?',
                          ok: 'Deploy'
                }
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying ShopCalc container...'
                sh '''
                    docker rm -f shopcalc-182 || true

                    docker run -d \
                      --name shopcalc-182 \
                      -e REG_NO=FA23-BSE-182 \
                      -p 8182:8080 \
                      shopcalc-182:${BUILD_NUMBER}
                '''
            }
        }

        stage('Smoke Test') {
            steps {
                echo 'Testing deployed ShopCalc application...'
                sh '''
                    sleep 5

                    RESULT1=$(curl -fsS "http://localhost:8182/score?x=5")
                    RESULT2=$(curl -fsS "http://localhost:8182/score?x=7")

                    echo "Test 1 result: $RESULT1"
                    echo "Test 2 result: $RESULT2"

                    test "$RESULT1" = "20"
                    test "$RESULT2" = "28"

                    echo "Both smoke tests passed!"
                '''
            }
        }
    }

    post {
        success {
            echo 'ShopCalc pipeline completed successfully!'
        }

        failure {
            echo 'ShopCalc pipeline failed. Check the console output.'
        }

        always {
            sh 'docker image prune -f'
        }
    }
}
