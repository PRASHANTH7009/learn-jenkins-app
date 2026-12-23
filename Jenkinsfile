pipeline{
    agent any

    stages{


        stage('Build'){
            steps{
                echo "building git node app with docker agent on jenkins"
            }
        }

        stage('Run'){
            agent{
                docker{
                    image "node:18-alpine"
                }
            }
            steps{
                    sh'npm ci'
                    sh'npm run build'
                    sh 'ls -la'
            }
        }

        stage('test'){

            agent {
                docker{
                    image 'node:18-alpine'
                    reuseNode true
                }
            }
            steps{
                sh 'test -f build/index.html'
                sh 'npm test'
            }
        }
    }
    
}