pipeline {
    agent any

    tools {
        maven 'Maven'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Cloning repo...'
            //  git 'https://github.com/<YOUR-USER>/<YOUR-REPO>.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                cp target/*.jar /var/lib/tomcat10/webapps/
                '''
            }
        }

        stage('Run JAR') {
            steps {
                sh '''
                echo "Stopping previous app if running..."
                pkill -f spring-petclinic || true

                echo "Running Spring Boot JAR..."
                //nohup java -jar target/spring-petclinic-4.0.0-SNAPSHOT.jar > app.log 2>&1 &
                java -jar target/spring-petclinic-4.0.0-SNAPSHOT.jar    
                '''
            }
        }

    }
}
