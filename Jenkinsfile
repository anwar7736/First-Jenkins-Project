pipeline{
    agent any
    environment{
        MESSAGE = "Welcome to My First Jenkins Project with Github Webhook"
    }
    parameters{
        choice(name: 'ENV', choices:['dev', 'stage', 'prod'], description: 'Please choose any type')
    }
    stages{
        stage('build'){
            steps{
                echo "${MESSAGE}"
            }
        }
        stage('test'){
            steps{
                echo "You are selected: ${params.ENV}"
            }
        }
        stage('deploy'){
            steps{
                script{
                    if(params.ENV == 'dev'){
                        echo "Deploy for development"
                    }
                    else if(params.ENV == 'stage'){
                        echo "Deploy for staging"
                    }
                    else{
                         echo "Deploy for production"
                    }
                }
            }
        }
    }
}
