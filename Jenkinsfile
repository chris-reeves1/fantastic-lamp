stages {
        stage("Init") {
            steps {
                docker rm -f flask-app 2>/dev/null || true
            }
        }

        stage("Security Scan") {
            steps {
                
            } 
        }

        stage('Build') {
            steps {
             
            }
        }

        stage('Deploy') {
            steps {
                
            }
        }

        stage('Execute Tests') {
            steps {
                
            }
        }
        stage('Push') {
            steps {
                
            }
        }
    }

  



TODO:

set up repo - dockerfile, jenkinsfile, app.py, reqs.txt
set up job in jenkins.

any ec2 set up thats needed. 

jenkinsfile:
Trivy fs scan archive the result.

build docker image

Trivy scan the image archive the result.

run the container test it works in browser or with curl.

test - run 1 unit/int test and archive the result.
  
push - tag and push + login with creds to your dockerhub registry. 

stretch tasks available if required. 