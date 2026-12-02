pipeline
{
    agent any
    stages
    {
        stage('git checkout')
        {
            steps
            {
                git branch:'main',
                    url:'https://github.com/MNAJULAG7/AutoScaling.git'
            }
        }
        stage('file list')
        {
            steps
            {
                sh 'ls'
            }
        }
        stage('maven version')
        {
            steps
            {
                sh 'mvn --version'
            }
        }

        stage('images')
        {
            steps
            {
                sh 'cd OrderController'
                echo 'entered OrderContoller'
                sh 'pwd'
                sh 'ls'
                sh 'mvn clean package -DskipTests'
                sh 'cd ..'
                sh 'cd Product-service'
                sh 'mvn clean package -DskipTests'
                sh 'cd ..'
                sh 'cd User-service'
                sh 'mvn clean package -DskipTests'
                sh 'cd ..'
            }
        }
    }
    post
    {
        success
        {
            echo 'sucesffuly excuted'
        }
        failure
        {
            echo 'something is wrong'
        }
    }
}