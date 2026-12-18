pipeline {
    agent any
    environment {
        NETLIFY_SITE_ID = '717c434c-d19d-4dc5-86e1-45ab09259a44'
        NETLIFY_AUTH_TOKEN = credentials('netlify_pat')
    }
    stages {
        stage('Build') {
            agent {
                docker {
                    image 'node:18-alpine'
                    reuseNode true
                }
            }
            steps {
                sh '''
                    ls -la
                    node --version
                    npm --version
                    npm ci
                    npm run build
                '''
            }
        }
        // stage('Run Tests') {
        //     parallel {
        //         stage('Test'){
        //             agent {
        //                 docker {
        //                     image 'node:18-alpine'
        //                     reuseNode true
        //                 }
        //             }
        //             steps {
        //                 sh '''
        //                     test -f build/index.html
        //                     npm test
        //                 '''
        //             }
        //         }
        //         stage('E2E'){
        //             agent {
        //                 docker {
        //                     image 'mcr.microsoft.com/playwright:v1.49.1-noble'
        //                     reuseNode true
        //                 }
        //             }
        //             steps {
        //                 /* & makes command run in background */
        //                 sh '''
        //                     npm install serve
        //                     node_modules/.bin/serve -s build &
        //                     sleep 10
        //                     npx playwright test --reporter=html
        //                 '''
        //             }
        //         }
        //     }
        // }
        
        stage('Deploy') {
            agent {
                docker {
                    image 'node:18-alpine'
                    reuseNode true
                }
            }
            steps {
                sh '''
                    npx --yes netlify-cli --version
                    echo "Deploying to prod with site id $NETLIFY_SITE_ID"
                    npx --yes netlify-cli status
                    npx --yes netlify-cli deploy --dir=build --prod --no-build
                '''
            }
        }
        stage('E2E Prod'){
                agent {
                    docker {
                        image 'mcr.microsoft.com/playwright:v1.49.1-noble'
                        reuseNode true
                    }
                }
                environment {
                    CI_ENVIRONMENT_URL = 'https://profound-lollipop-056291.netlify.app'
                }
                steps {
                    /* & makes command run in background */
                    sh '''
                        node_modules/.bin/serve -s build &
                        sleep 10
                        npx playwright test --reporter=html
                    '''
                }
            }
    }
         
    post {
        always {
            junit 'jest-results/junit.xml'
            publishHTML([allowMissing: false, alwaysLinkToLastBuild: false, icon: '', keepAll: false, reportDir: 'playwright-report', reportFiles: 'index.html', reportName: 'Playwright HTML Report', reportTitles: '', useWrapperFileDirectly: true])
        }
    }
}
