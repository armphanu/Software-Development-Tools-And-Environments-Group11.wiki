# Backend

![back](https://www.img.in.th/images/8f71bcd7e721b0911664110d29f7a3de.png)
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
        stage('Deploy') {
            steps {
                echo 'Deploy'
            }
        }

ทำการ deploy โดยใช้ heroku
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

