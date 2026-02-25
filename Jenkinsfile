@Library("Shared") _
pipeline{
    
    agent { label "dev"};
    
    stages{
        stage("Code Clone"){
            steps{
               script{
                   clone("<YOUR_GITHUB_REPO_URL>", "main")  // Replace with your GitHub repository URL
               }
            }
        }
        stage("Trivy File System Scan"){
            steps{
                script{
                    trivy_fs()
                }
            }
        }
        stage("Build"){
            steps{
                sh "docker build -t two-tier-flask-app ."
            }
            
        }
        stage("Test"){
            steps{
                echo "Developer / Tester tests likh ke dega..."
            }
            
        }
        stage("Push to Docker Hub"){
            steps{
                script{
                    docker_push("dockerHubCreds","<YOUR_DOCKER_USERNAME>/flaskapp")  // Replace with your Docker Hub username
                }
                }  
            }
        }
        stage("Deploy"){
            steps{
                sh "docker compose up -d --build flask-app"
            }
        }
    }

post{
        success{
            script{
                emailext from: '<YOUR_EMAIL@gmail.com>',  // Replace with your email
                to: '<YOUR_EMAIL@gmail.com>',  // Replace with notification email
                body: 'Build success for Two-Tier Flask App',
                subject: 'Build success for Two-Tier Flask App'
            }
        }
        failure{
            script{
                emailext from: '<YOUR_EMAIL@gmail.com>',  // Replace with your email
                to: '<YOUR_EMAIL@gmail.com>',  // Replace with notification email
                body: 'Build Failed for Two-Tier Flask App',
                subject: 'Build Failed for Two-Tier Flask App'
            }
        }
    }
}
