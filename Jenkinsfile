pipeline {
    agent {label 'JAVA'}
    triggers {
        nithinscm('* * * * *')
    }

    stages {
        stage ('git commands'){
            steps{
                git url:'https://github.com/spring-projects/spring-petclinic.git',
                branch:'main'
            }
        }
        stage ('build'){
            steps{
                sh 'mvn package'
            }
        }
    }
}