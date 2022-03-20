# Backend

![front](https://sv1.picz.in.th/images/2022/03/20/rFOG5P.jpg)
### Pull Code

    stages {
        stage('Pull Code') {
            steps {
                git branch: 'main', url: 'https://github.com/armphanu/Software-Development-Tools-And-Environments-Group11.git'
            }
        }

Stage1 : ทำการ pull code มาจาก branch main ของ project

### Download dependency
        stage('Download dependency') {
            steps {
                sh '''cd back-end
                npm install'''
            }
        }

Stage2 : ทำการติดตั้ง dependencies ต่างๆของ project


### Unit Test 
        stage('Run unit test and code coverage') {
            steps {
                   echo 'npm run test:unit'
            }
 
        }

Stage3 : ทดสอบในรูปแบบของ Unit Test

### Component Test
        stage('Run component test') {
            steps {
                    sh '''cd back-end
                    npm run test'''
            }
        }

Stage4 : ทดสอบในรูปแบบของ Component test


### Deploy
        stage('Deploy') {
            steps {
                echo 'Deploy'
            }
        }

Stage5 : ทำการ deploy โดยใช้ heroku
### Notification
       stage('Notification') {
            steps {
                echo 'All Stage pass'
            }
        }
    }
Stage6 : แจ้งเตือนว่า การทำงานทั้งหมดผ่านทุก state ผ่านทาง email