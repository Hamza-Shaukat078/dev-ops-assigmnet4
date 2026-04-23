# DevOps Assignment 4 — Advanced Jenkins Pipeline Configuration
<img width="975" height="540" alt="image" src="https://github.com/user-attachments/assets/012efa69-fb2c-4d41-bec9-317246c616ed" />


Assignment 4 of the DevOps course series. Extends foundational CI/CD pipeline knowledge with advanced Jenkins features: parameterized builds, conditional stage execution, post-build actions, artifact archiving, and pipeline notifications.

---

## Objectives

- Design pipelines with input parameters for flexible, reusable workflows
- Implement conditional stage logic using `when` directives
- Archive build artifacts for downstream consumption or auditing
- Configure `post` blocks for success/failure/always notifications
- Apply pipeline best practices: fast feedback, fail-fast, and clean workspaces

---

## Project Structure

```
dev-ops-assigmnet4/
├── Jenkinsfile                  # Advanced declarative pipeline
├── Dockerfile                   # Application container definition
├── scripts/
│   ├── build.sh                 # Build automation script
│   ├── test.sh                  # Test runner script
│   └── notify.sh                # Notification helper
├── configs/
│   ├── dev.env                  # Dev environment config
│   └── prod.env                 # Prod environment config
└── README.md
```

---

## Pipeline Features

### Parameterized Build

The pipeline accepts runtime parameters, allowing the same Jenkinsfile to serve multiple deployment targets:

```groovy
parameters {
    choice(name: 'DEPLOY_ENV', choices: ['dev', 'staging', 'prod'], description: 'Target environment')
    booleanParam(name: 'RUN_TESTS', defaultValue: true, description: 'Run test suite?')
    string(name: 'IMAGE_TAG', defaultValue: 'latest', description: 'Docker image tag to deploy')
}
```

### Conditional Stage Execution

```groovy
stage('Deploy to Production') {
    when {
        expression { params.DEPLOY_ENV == 'prod' }
        branch 'main'
    }
    steps {
        sh './scripts/deploy.sh prod'
    }
}

stage('Run Tests') {
    when {
        expression { params.RUN_TESTS == true }
    }
    steps {
        sh './scripts/test.sh'
    }
}
```

### Artifact Archiving

```groovy
stage('Archive') {
    steps {
        archiveArtifacts artifacts: 'build/**/*.jar', fingerprint: true
        junit 'test-results/**/*.xml'
    }
}
```

### Post-Build Actions

```groovy
post {
    success {
        echo "Pipeline succeeded. Notifying team..."
        sh './scripts/notify.sh success'
    }
    failure {
        echo "Pipeline failed. Sending alert..."
        sh './scripts/notify.sh failure'
        cleanWs()
    }
    always {
        echo "Pipeline complete. Build #${env.BUILD_NUMBER}"
    }
}
```

---

## Full Jenkinsfile

```groovy
pipeline {
    agent any

    parameters {
        choice(name: 'DEPLOY_ENV', choices: ['dev', 'staging', 'prod'], description: 'Deployment target')
        booleanParam(name: 'RUN_TESTS', defaultValue: true, description: 'Execute test suite')
        string(name: 'IMAGE_TAG', defaultValue: 'latest', description: 'Docker image tag')
    }

    environment {
        IMAGE_NAME = "hamzashaukat/app"
        REGISTRY_CRED = credentials('dockerhub-cred')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo "Branch: ${env.BRANCH_NAME} | Build: #${env.BUILD_NUMBER}"
            }
        }

        stage('Build') {
            steps {
                sh './scripts/build.sh'
                sh "docker build -t ${IMAGE_NAME}:${params.IMAGE_TAG} ."
            }
        }

        stage('Test') {
            when { expression { params.RUN_TESTS } }
            steps {
                sh './scripts/test.sh'
            }
        }

        stage('Push Image') {
            steps {
                sh "echo ${REGISTRY_CRED_PSW} | docker login -u ${REGISTRY_CRED_USR} --password-stdin"
                sh "docker push ${IMAGE_NAME}:${params.IMAGE_TAG}"
            }
        }

        stage('Deploy') {
            steps {
                sh "./scripts/deploy.sh ${params.DEPLOY_ENV} ${params.IMAGE_TAG}"
            }
        }

        stage('Production Gate') {
            when {
                expression { params.DEPLOY_ENV == 'prod' }
            }
            steps {
                input message: 'Confirm production deployment?', ok: 'Deploy'
                sh './scripts/deploy.sh prod'
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'build/**', fingerprint: true
            }
        }
    }

    post {
        success { sh './scripts/notify.sh success' }
        failure { sh './scripts/notify.sh failure'; cleanWs() }
        always  { echo "Build #${env.BUILD_NUMBER} finished." }
    }
}
```

---

## Key Concepts Demonstrated

- **Parameterized pipelines** — same Jenkinsfile handles dev/staging/prod without code duplication
- **Conditional stages** — `when` blocks prevent unnecessary work (e.g. skip tests on hotfix branches)
- **Manual approval gate** — `input` step prevents accidental production deployments
- **Artifact fingerprinting** — links build outputs to pipeline runs for auditability
- **Credential binding** — Docker Hub secrets injected via `credentials()`, never in plaintext
- **Workspace cleanup** — `cleanWs()` on failure prevents stale artifacts from polluting next build

---

## Author

**Hamza Shaukat** — BS Cybersecurity, COMSATS University Islamabad  
[GitHub](https://github.com/Hamza-Shaukat078) · [LinkedIn](https://www.linkedin.com/in/hamza-shaukat-7185792b7/)
