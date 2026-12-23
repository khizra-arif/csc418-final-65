pipeline {
    agent any
    options {
        timestamps()
        disableConcurrentBuilds()
    }
    triggers { pollSCM('* * * * *') }
    environment {
        APP    = 'shopcalc-65'
        PORT   = '8065'
        REG_NO = 'fa23bse65'
    }
    stages {
        stage('Build') {
            steps { sh 'mvn -B -ntp clean compile' }
        }
        stage('Test') {
            steps { sh 'mvn -B -ntp test' }
            post { always { junit 'target/surefire-reports/*.xml' } }
        }
        stage('Package') {
            steps {
                sh 'mvn -B -ntp package -DskipTests'
                archiveArtifacts artifacts: 'target/shopcalc.jar'
            }
        }
        stage('Docker Image') {
            steps { sh 'docker build -t $APP:$BUILD_NUMBER .' }
        }
        stage('Approval') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    input message: "Deploy build ${env.BUILD_NUMBER}?", ok: 'Deploy'
                }
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f $APP || true
                    docker run -d --name $APP --restart unless-stopped -p $PORT:8080 -e REG_NO=$REG_NO $APP:$BUILD_NUMBER
                '''
            }
        }
        stage('Smoke Test') {
            steps {
                sh '''
                    sleep 5
                    test "$(curl -fsS "http://localhost:$PORT/score?x=5")" = "20"
                    test "$(curl -fsS "http://localhost:$PORT/score?x=7")" = "28"
                '''
            }
        }
    }
    post {
        success { echo "SUCCESS: build ${env.BUILD_NUMBER} is live on port ${env.PORT}" }
        failure { echo "FAILURE: build ${env.BUILD_NUMBER} failed, check the red stage" }
        always  { sh 'docker image prune -af' }
    }
}
