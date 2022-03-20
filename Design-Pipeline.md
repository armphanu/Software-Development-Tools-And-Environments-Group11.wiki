# Frontend

![front](https://www.img.in.th/images/fbb2bb05d5c92e4db1ba2d9458d92873.png)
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
                sh '''cd front-end
                npm install'''
            }
        }

Stage2 : ทำการติดตั้ง dependencies ต่างๆของ project

### Scan code with Lint
        stage('Scan code with Lint') {
            steps {
                sh '''cd front-end
                npm run lint'''
            }
        }

Stage3 : ทำการเช็ค error ของไฟล์ code โดยใช้ lint

### Unit Test and Code Coverage
        stage('Run unit test and code coverage') {
            steps {
                sh '''cd front-end
                npm run test:unit'''
            }
 
        }

Stage4 : ทำ unit test กับแสดง code coverage

### Component Test
        stage('Run component test') {
            steps {
                    sh '''cd front-end
                    npm run component_test'''
            }
        }

Stage5 : ทดสอบในรูปแบบของ Component test

### E2E test
        stage('Run E2E test') {
            steps {
                    sh '''cd front-end
                    npx browserslist@latest --update-db
                    npm run e2e_test'''
            }
        }

Stage6 :  ทดสอบในรูปแบบของ e2e test
### Build
        stage('Build') {
            steps {
                    sh '''cd front-end
                    npm run build'''
            }
        }

Stage7 : ทำการ Build project

### Deploy
        stage('Deploy') {
            steps {
                echo 'Deploy'
            }
        }

Stage8 : ทำการ deploy โดยใช้ heroku
### Notification
       stage('Notification') {
            steps {
                echo 'All Stage pass'
            }
        }
    }
Stage9 : แจ้งเตือนว่า การทำงานทั้งหมดผ่านทุก state ผ่านทาง email