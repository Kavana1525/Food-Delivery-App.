
pipeline {
    agent any

    options {
        timestamps()
    }

    environment {
        STAGING_DIR = 'C:\\Jenkins\\staging\\Food-Delivery-App'
    }

    stages {
        stage('1. Checkout') {
            steps {
                echo 'Retrieving source code from GitHub'
                checkout scm
            }
        }

        stage('2. Validation') {
            steps {
                echo 'Validating application files'

                powershell '''
                    $files = @("index.html", "style.css", "script.js")

                    foreach ($file in $files) {
                        if (!(Test-Path $file)) {
                            throw "Application file is missing: $file"
                        }
                    }

                    $content = Get-Content "index.html" -Raw

                    if ($content -notmatch "Online Food Delivery App") {
                        throw "Application validation failed"
                    }

                    if ($content -notmatch "Pizza" -or
                        $content -notmatch "Burger") {
                        throw "Required food menu content is missing"
                    }

                    Write-Host "Application validation successful"
                '''
            }
        }

        stage('3. Build and Package') {
            steps {
                echo 'Creating application package'

                powershell '''
                    if (Test-Path "food-delivery.zip") {
                        Remove-Item "food-delivery.zip" -Force
                    }

                    Compress-Archive `
                        -Path "index.html", "style.css", "script.js" `
                        -DestinationPath "food-delivery.zip" `
                        -Force

                    Write-Host "Application package created successfully"
                '''

                archiveArtifacts artifacts: 'food-delivery.zip',
                    fingerprint: true
            }
        }

        stage('4. Deploy to Staging') {
            steps {
                echo 'Deploying application to staging'

                powershell '''
                    New-Item -ItemType Directory `
                        -Path $env:STAGING_DIR `
                        -Force | Out-Null

                    Get-ChildItem -Path $env:STAGING_DIR -Force `
                        -ErrorAction SilentlyContinue |
                        Remove-Item -Recurse -Force

                    Expand-Archive `
                        -Path "food-delivery.zip" `
                        -DestinationPath $env:STAGING_DIR `
                        -Force

                    Write-Host "Deployment to staging successful"
                '''
            }
        }

        stage('5. Smoke Testing') {
            steps {
                echo 'Checking staging deployment'

                powershell '''
                    $files = @("index.html", "style.css", "script.js")

                    foreach ($file in $files) {
                        $path = Join-Path $env:STAGING_DIR $file

                        if (!(Test-Path $path)) {
                            throw "Staging deployment failed: $file not found"
                        }
                    }

                    $app = Join-Path $env:STAGING_DIR "index.html"
                    $content = Get-Content $app -Raw

                    if ($content -notmatch "Online Food Delivery App") {
                        throw "Staging application heading verification failed"
                    }

                    if ($content -notmatch "Pizza" -or
                        $content -notmatch "Burger") {
                        throw "Staging food menu verification failed"
                    }

                    Write-Host "Staging smoke test passed"
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Application deployed and verified in staging.'
        }

        failure {
            echo 'FAILURE: Pipeline execution failed. Check Console Output.'
        }
    }
}
