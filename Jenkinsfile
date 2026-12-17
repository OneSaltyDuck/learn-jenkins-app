pipeline {
    agent any
    environment {
        NETLIFY_SITE_ID = '717c434c-d19d-4dc5-86e1-45ab09259a44'
        nNETLIFY_pat = credentials('netlify_pat')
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
                    npm install -netlify-cli
                    npx netlify --version
                    echo "Deploying to prod with site id $NETLIFY_SITE_ID"
                    node_modules/.bin/netlify status
                    node_modules/.bin/netlify deploy --dir=build --prod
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
