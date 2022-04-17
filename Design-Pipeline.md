# Frontend

![front](https://www.img.in.th/images/e1dcfb6804e7c5e852cd2c161cd94fa3.png)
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
                sh '''cd front-end
                npm install'''
            }
        }

ทำการติดตั้ง dependencies ต่างๆของ project

### Scan code with Lint
        stage('Scan code with Lint') {
            steps {
                sh '''cd front-end
                npm run lint'''
            }
        }

ทำการเช็ค error ของไฟล์ code โดยใช้ lint

### Run Unit Test
        stage('Run unit test and code coverage') {
            steps {
                sh '''cd front-end
                npm run test:unit'''
            }
 
        }

ทดสอบในรูปแบบของ unit test 

### Component Test
        stage('Run component test') {
            steps {
                    sh '''cd front-end
                    npm run component_test'''
            }
        }

ทดสอบในรูปแบบของ Component test


### Tagging github
        stage('tagging github') {
            steps {
                   withCredentials([gitUsernamePassword(credentialsId: '7882d410-36db-40f1-9bd4-80675b0f5556', gitToolName: 'git-tool')]) {
                    sh 'git tag ' + '1.0.'+ BUILD_NUMBER
                    sh 'git tag'
                    sh 'git push origin ' + '1.0.' + BUILD_NUMBER
                }
            }
        }

ทำการ ติด tag ให้ สำหรับการ build แต่ละครั้ง ในjenkins

### Deploy
        stage('Deploy') {
            steps {
                withCredentials([
                usernamePassword(credentialsId: 'team11-frontend', passwordVariable: 'password', usernameVariable: 'userName'), 
                string(credentialsId: 'host-team11', variable: 'host'), string(credentialsId: 'name-team11', variable: 'name'), 
                usernamePassword(credentialsId: 'docker-hub-team11', passwordVariable: 'dockerpassword', usernameVariable: 'dockerusername')]){
                    script{
                        def remote = [:]
                        remote.name = name
                        remote.host = host
                        remote.user = userName
                        remote.password = password
                        remote.allowAnyHosts = true
                        sshCommand remote: remote, command: "git clone -b matching_post https://github.com/armphanu/Software-Development-Tools-And-Environments-Group11.git"
                        sshCommand remote: remote, command: "docker-compose -f Software-Development-Tools-And-Environments-Group11/docker-compose-build.yml build frontend"
                        
                        
                        sshCommand remote: remote, command: "docker login -u $dockerusername -p $dockerpassword"
                        sshCommand remote: remote, command: "docker push armphanu/team-11-frontend:1.0.0"
                           
                        sshCommand remote: remote, command: "docker pull armphanu/team-11-frontend:1.0.0"
                        sshCommand remote: remote, command: "docker-compose -f Software-Development-Tools-And-Environments-Group11/docker-compose-deploy.yml up -d frontend"
                        sshRemove remote: remote, path: "Software-Development-Tools-And-Environments-Group11"

                    }
                }

            }
            post{
                failure{
                    withCredentials([gitUsernamePassword(credentialsId: '7882d410-36db-40f1-9bd4-80675b0f5556', gitToolName: 'git-tool')]) {
                    sh 'git tag -d ' + '1.0.'+ BUILD_NUMBER
                    }
                        
                }
            }
        }

ทำการ deploy โดยใช้ docker โดยถ้า deploy ไม่สำเร็จ จะทำการลบ tag  โดยการ จะทำการ push image เข้า docker hub ก่อนแล้ว ค่อย pull มา deploy
### Docker test
       stage('Docker test') {
            steps {
                 sh '''cd front-end
                 npm run e2e_test'''
            }
        }
    }

test ว่าdocker ที่ deploy ไปใช้ได้จริงๆไหม โดยเทสแบบ e2e เทส

### Notification
       stage('Notification') {
            steps {
                echo 'All Stage pass'
            }
        }
    }
แจ้งเตือนว่า การทำงานทั้งหมดผ่านทุก state ผ่านทาง email

# Generate test report and code coverage
![front-1](https://www.img.in.th/images/de42d84635cc4b363fec719854ad1b0b.jpg)      


### Create code coverage unit test
       stage('Create code coverage unit test') {
            steps {
                clover(cloverReportDir: 'front-end/coverage', cloverReportFileName: 'clover.xml',
                    healthyTarget: [methodCoverage: 70, conditionalCoverage: 80, statementCoverage: 80],
                    unhealthyTarget: [methodCoverage: 0, conditionalCoverage: 0, statementCoverage: 0],
                    failingTarget: [methodCoverage: 0, conditionalCoverage: 0, statementCoverage: 0]
                )
                publishHTML([allowMissing: false, alwaysLinkToLastBuild: false, keepAll: true, reportDir: 'front-end/coverage/lcov-report', reportFiles: 'index.html', reportName: 'Unit code coverage Report', reportTitles: 'Unit code coverage Report'])
            }
        }
    }
![front-2](https://www.img.in.th/images/45d0f92be429d60a8fd30e86b3fd6cf8.jpg)

ทำการ generate code coverage ทั้งกราฟและ HTML ของ unit test

### Create test report unit test
       stage('Create test report unit test') {
            steps {
                 publishHTML([allowMissing: false, alwaysLinkToLastBuild: false, keepAll: true, reportDir: 'front-end', reportFiles: 'test-report.html', reportName: 'Unit Test Report', reportTitles: 'Unit Test Report'])
            }
        }
    }
ทำการ generate test report ที่เป็น HTML ของ unit test

### Create test report component test
       stage('Create test report component test') {
            steps {
                  publishHTML([allowMissing: false, alwaysLinkToLastBuild: false, keepAll: true, reportDir: 'front-end/cypress/reports', reportFiles: 'index.html', reportName: 'component Test Report', reportTitles: 'component Test Report'])
            }
        }
    }
ทำการ generate test report ที่เป็น HTML ของ component test