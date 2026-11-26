
pipeline {
    agent any

    stages {
        stage('Environment Check') {
            steps {
                echo 'Checking Jenkins environment'

                script {
                    if (isUnix()) {
                        sh '''
                            echo "Operating System:"
                            uname -a

                            echo "Python:"
                            python3 --version || true

                            echo "Git:"
                            git --version || true

                            echo "Docker:"
                            docker --version || true
                        '''
                    } else {
                        bat '''
                            echo Operating System:
                            ver

                            echo Python:
                            python --version

                            echo Git:
                            git --version

                            echo Docker:
                            docker --version
                        '''
                    }
                }
            }
        }
    }
}
