pipeline
{
    agent any
    stages
    {
       
       stage('Git Clone') {
           steps {
               git branch: 'main',
                   credentialsId: 'github-token',
                   url: 'https://github.com/MNAJULAG7/AutoScaling.git'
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

        stage('package order controller')
        {
            steps
            {
                dir('OrderController')
                {
                    echo 'entered OrderContoller'
                    sh 'pwd'
                    sh 'ls'
                    sh 'mvn clean package -DskipTests'
                }

            }
        }

        stage('package product service')
        {
            steps
            {
                dir('Product-service')
                {
                    sh 'mvn clean package -DskipTests'
                    sh 'ls'
                }
            }
        }

        stage('package usr service ')
        {
            steps
            {
                dir('User-service')
                {
                     sh 'mvn clean package -DskipTests'
                     sh 'ls'
                }
            }
        }

        stage('docker') {
            steps {
                sh '''
                    sudo docker compose up
                    sudo docker images
                   '''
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
