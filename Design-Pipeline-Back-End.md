# Backend

![back](https://www.img.in.th/images/fda80ce86782a0577c412c03f8695687.png)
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
                script{
                    def remote = [:]
                    remote.name = "root"
                    remote.host = '159.223.45.216'
                    remote.user = 'root'
                    remote.password = 'xitgmLwmp12q'
                    remote.allowAnyHosts = true
                    sshCommand remote: remote, command: "git clone -b matching_post https://github.com/armphanu/Software-Development-Tools-And-Environments-Group11.git"
                    sshCommand remote: remote, command: "docker-compose -f Software-Development-Tools-And-Environments-Group11/docker-compose-build.yml build backtend"
                    sshCommand remote: remote, command: "docker-compose -f Software-Development-Tools-And-Environments-Group11/docker-compose-deploy.yml up -d backtend"
                    sshCommand remote: remote, command: "rm -r Software-Development-Tools-And-Environments-Group11"

                }
            }
            post{
                failure{
                    script{
                        def testing = build job: "team-11-frontend"
                        sh '$testing.getNumber()'
                    }
                    withCredentials([gitUsernamePassword(credentialsId: '7882d410-36db-40f1-9bd4-80675b0f5556', gitToolName: 'git-tool')]) {
                    sh 'git tag -d ' + '1.0.'+ $testing.getNumber()
                    }
                        
                }
            }
        }

ทำการ deploy โดยใช้ docker โดยถ้า deploy ไม่สำเร็จจะลบ tag ที่สร้างจาก font-end ด้วย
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

