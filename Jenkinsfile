pipeline {
    agent any
    environment{
        SONARQUBE_SERVER= 'sonar-server'
        //SCANNER_HOME= tool 'sonar-scanner'
        BUILD_NUMBER= "${env.BUILD_NUMBER}"
        MAVEN_IMAGE = "96622564/myapp-base-devsecops"
    }

    stages{
        stage('Clone'){
            steps{
                checkout scm
            }
        }
        // stage('Analyse Sonarqube'){
        //     environment {
        //         SCANNER_HOME = tool 'sonar-scanner'
        //     }
        //     steps{
        //         withSonarQubeEnv("${SONARQUBE_SERVER}"){
        //             sh """
        //             ${SCANNER_HOME}/bin/sonar-scanner \
        //             -Dsonar.projectKey=maven-demo \
        //             -Dsonar.projectName=maven-demo \
        //             -Dsonar.sources=.
        //             """
        //         }
        //     }
        // }
        // stage('Quality Gate'){
        //     steps{
        //         timeout(time: 5, unit:'MINUTES'){
        //             waitForQualityGate abortPipeline:false
        //         }   
        //     }
        // }

        // stage('Trivy File Scan'){
        //     steps{
        //         echo "Trivy File Scan"
        //         sh 'trivy fs . > rapportfs.txt'
        //     }
        // }

        stage('Build Image Docker'){
            steps{
                script{
                    docker.build("${env.MAVEN_IMAGE}:${BUILD_NUMBER}", '.') 
                }
            }
        }

        // stage('Trivy Image Scan'){
        //     environment{
        //         TMPDIR = "/var/tmp"
        //     }
        //     steps{
        //         sh "trivy image --scanners vuln ${env.MAVEN_IMAGE}:${BUILD_NUMBER} > rapportimage.txt || true"
        //     }
        // }

        stage('Docker Push'){
            steps{
                script{
                    withDockerRegistry(credentialsId: 'id_docker_jules', url: 'https://index.docker.io/v1/'){
                        //docker.image("${env.MAVEN_IMAGE}").push(latest)
                        sh "docker push ${env.MAVEN_IMAGE}:${BUILD_NUMBER}"
                    }
                }
            }
        }

        stage('push new code to gitlab'){
            environment{
                GIT_REPO_NAME='myapp_j2e_learning'
                GIT_USER_NAME='jules.gregoire'
            }
            steps{
                dir('manifests_devscops'){
                    withCredentials([string(credentialsId:'id_gitlab_jules_devsecops', variable: 'gitlab')]){
                        sh """
                        git config user.name "Jules Gregoire"
                        git config user.email "jules.gregoire@test.com"
                        imageTag=\$(grep -oP '(?<=jules.gregoire/myapp-base-devsecops:)[^ ]+' deploy.yaml)
                        echo \$imageTag
                        echo ${MAVEN_IMAGE}:\$imageTag
                        sed -i "s|jules.gregoire/myapp-base-devsecops:\$imageTag|jules.gregoire/myapp-base-devsecops:${BUILD_NUMBER}|" deploy.yaml
                        git add deploy.yaml
                        git commit -m "Update deployment image to version ${BUILD_NUMBER}"
                        git push https://${GIT_USER_NAME}:\$gitlab@repo-dev.efi-academy.com/${GIT_USER_NAME}/${GIT_REPO_NAME} HEAD:master
                        """
                    }
                }
            }
        }
    }
}