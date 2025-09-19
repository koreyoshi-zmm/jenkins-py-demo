pipeline {
    agent any
    stages {
        stage('拉取代码') {
            steps {
                git url: 'https://github.com/koreyoshi-zmm/jenkins-py-demo.git', branch: 'main'
            }
        }
        stage('运行 Python') {
            steps {
                sh 'python3 main.py'
            }
        }
    }
}
