pipeline {
    agent any
    environment {
        PORT = '5000'
        PM2_HOME = '/home/ubuntu/.pm2'
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Install Dependencies') {
            steps {
                sh '''
                    set -e
                    APP_DIR="/home/ubuntu/apps/flask-app"
                    mkdir -p "$APP_DIR"
                    rsync -a --delete --exclude='.git' --exclude='venv' ./ "$APP_DIR/"
                    python3 -m venv "$APP_DIR/venv"
                    "$APP_DIR/venv/bin/pip" install --upgrade pip
                    "$APP_DIR/venv/bin/pip" install -r "$APP_DIR/requirements.txt"
                '''
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                    set -e
                    APP_DIR="/home/ubuntu/apps/flask-app"
                    pm2 delete flask-app 
                    pm2 start "$APP_DIR/venv/bin/python" --name flask-app --cwd "$APP_DIR" -- app.py
                    pm2 save
                '''
            }
        }
    }
}
