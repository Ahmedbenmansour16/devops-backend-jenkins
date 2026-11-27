pipeline {
    agent any
    tools {
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }
    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }
    environment {
        MAVEN_OPTS = '-Dstyle.color=never -Djansi.strip=true'
    }
    triggers {
        cron('H/2 * * * *')
        githubPush()
    }
    stages {
        stage('Checkout') {
            steps {
                deleteDir()
                git branch: 'main', url: 'https://github.com/Ahmedbenmansour16/devops-backend-jenkins.git'
            }
        }
        stage('Compile') {
            steps {
                sh 'mvn compile'
            }
        }
    }
}
