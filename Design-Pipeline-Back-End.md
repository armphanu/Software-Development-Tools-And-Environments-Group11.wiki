# Backend

![back](https://www.img.in.th/images/572608eecbfe34573b77e121b84b9669.png)
### Pull Code

    stages {
        stage('Pull Code') {
            steps {
                checkout scm
            }
        }

ทำการ pull code มาจาก branch main ของ project เมื่อมีการ commit เพิ่ม

### Download dependency
        stage('Download dependency') {
            steps {
                sh '''npm install'''
            }
        }

ทำการติดตั้ง dependencies ต่างๆของ project


### Unit Test 
        stage('Run unit test and code coverage') {
            steps {
                   sh '''npm test -- unit.test.js'''
            }
 
        }

ทดสอบในรูปแบบของ Unit Test

### Component Test
        stage('Run component test') {
            steps {
                    sh '''npm test -- handler.test.js'''
            }
        }

ทดสอบในรูปแบบของ Component test


### Deploy
       stage('deploy') {
            steps {
                withCredentials([
                usernamePassword(credentialsId: 'team11-frontend', passwordVariable: 'password', usernameVariable: 'userName'), 
                string(credentialsId: 'host_back-team11', variable: 'host'), string(credentialsId: 'name-team11', variable: 'name'), 
                usernamePassword(credentialsId: 'docker-hub-team11', passwordVariable: 'dockerpassword', usernameVariable: 'dockerusername')]){
                    script{
                        def remote = [:]
                        remote.name = name
                        remote.host = host
                        remote.user = userName
                        remote.password = password
                        remote.allowAnyHosts = true
                        sshCommand remote: remote, command: "git clone -b matching_post https://github.com/armphanu/Software-Development-Tools-And-Environments-Group11.git"
                        sshCommand remote: remote, command: "docker-compose -f Software-Development-Tools-And-Environments-Group11/docker-compose-build.yml build backtend"
                        
                        
                        sshCommand remote: remote, command: "docker login -u $dockerusername -p $dockerpassword"
                        sshCommand remote: remote, command: "docker push armphanu/team-11-backend:1.0.0"
                              
                        sshCommand remote: remote, command: "docker pull armphanu/team-11-backend:1.0.0"
                        sshCommand remote: remote, command: "docker-compose -f Software-Development-Tools-And-Environments-Group11/docker-compose-deploy.yml up -d backtend"
                        sshRemove remote: remote, path: "Software-Development-Tools-And-Environments-Group11"
                        sshCommand remote: remote, command: "docker logout"

                    }
                }

            }
        }

ทำการ deploy โดยใช้ docker โดยการ deploy นั้นจะทำการ push image ขึ้น docker hub ก่อนแล้ว ค่อย pull มา deploy

### Docker test
       stage('Docker test') {
            steps {
                 sh '''cd back-end
                npm test --e2e.test.js'''
            }
        }
    }
ทำการ เทส ว่า docker ที่ deploy ไปในฝั้ง backend นั้นเรียกใช้ api ได้จริงๆไหม

### Notification
       stage('Notification') {
            steps {
                echo 'All Stage pass'
            }
        }
    }
แจ้งเตือนว่า การทำงานทั้งหมดผ่านทุก state ผ่านทาง email

# Generate test report and code coverage
![back-1](https://www.img.in.th/images/8253cccf5a41837efad2e75f2edf5cb6.jpg)      


### Create code coverage unit test
       stage('Create code coverage unit test') {
            steps {
                publishHTML([allowMissing: false, alwaysLinkToLastBuild: false, keepAll: true, reportDir: 'back-end/coverage_unit/lcov-report', reportFiles: 'index.html', reportName: 'unit code coverage Report', reportTitles: 'unit code coverage Report'])
            }
        }
    }

ทำการ generate code coverage ที่เป็น HTML ของ unit test

### Create test report unit test
       stage('Create test report unit test') {
            steps {
                 publishHTML([allowMissing: false, alwaysLinkToLastBuild: false, keepAll: true, reportDir: 'back-end', reportFiles: 'test-report_unit.html', reportName: 'unit Test Report', reportTitles: 'unit Test Report'])
            }
        }
    }
ทำการ generate test report ที่เป็น HTML ของ unit test


### Create code coverage component test
       stage('Create code coverage component test') {
            steps {
               clover(cloverReportDir: 'back-end/coverage', cloverReportFileName: 'clover.xml',
                    healthyTarget: [methodCoverage: 70, conditionalCoverage: 80, statementCoverage: 80],
                    unhealthyTarget: [methodCoverage: 0, conditionalCoverage: 0, statementCoverage: 0],
                    failingTarget: [methodCoverage: 0, conditionalCoverage: 0, statementCoverage: 0]
                )
                publishHTML([allowMissing: false, alwaysLinkToLastBuild: false, keepAll: true, reportDir: 'back-end/coverage/lcov-report', reportFiles: 'index.html', reportName: 'component code coverage Report', reportTitles: 'component code coverage Report'])
            }
        }
    }
![back-2](https://www.img.in.th/images/e5bb100cb417e0112ad7e6bac97ac7b2.jpg)  

ทำการ generate code coverage ทั้งกราฟและ HTML ของ component test


### Create test report component test
       stage('Create test report component test') {
            steps {
                  publishHTML([allowMissing: false, alwaysLinkToLastBuild: false, keepAll: true, reportDir: 'back-end', reportFiles: 'test-report.html', reportName: 'component Test Report', reportTitles: 'component Test Report'])
            }
        }
    }
ทำการ generate test report ที่เป็น HTML ของ component test