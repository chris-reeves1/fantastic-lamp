pipeline{
    agent any
    stages {
        stage("Init") {
            steps {
                sh "docker rm -f flask-app 2>/dev/null || true"
            }
        }

        stage("Security Scan") {
            steps {
                sh "trivy fs --format json -o trivy-report.json ."
            } 
            post {
                always {
                    // Archive the Trivy report
                    archiveArtifacts artifacts: 'trivy-report.json', onlyIfSuccessful: true
                }
            }
        }

        stage('Build') {
            steps {
             sh 'docker build -t flask-app .'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker run -d -p 80:5500 --name flask-app  flask-app:latest'
            }
        }

        stage('Execute Tests') {
            steps {
                script {
                    catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE') {
                        sh '''
                            python3 -m venv .venv
                            . .venv/bin/activate
                            pip install -r requirements.txt
                            python3 -m unittest discover -s tests .
                            deactivate
                        '''
            }
        }
            }
        stage('Push') {
            steps {
                //
            }
        }
    }
}
    }
}


  



// TODO:

// set up repo - dockerfile, jenkinsfile, app.py, reqs.txt
// set up job in jenkins.

// any ec2 set up thats needed. 

// jenkinsfile:
// Trivy fs scan archive the result.

// build docker image

// Trivy scan the image archive the result.

// run the container test it works in browser or with curl.

// test - run 1 unit/int test and archive the result.
  
// push - tag and push + login with creds to your dockerhub registry. 

// stretch tasks available if required. 