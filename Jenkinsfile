pipeline {
    agent any

    stages {
        stage('Check Python') {
            steps {
                sh 'python3 --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                  if [ -f requirements.txt ]; then
                    pip3 install --user -r requirements.txt
                  else
                    echo "No requirements.txt found"
                  fi
                '''
            }
        }

        stage('Run Python Script') {
            steps {
                sh 'python3 app.py'
            }
        }
    }
}
