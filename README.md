# Automated CI/CD Pipeline for Microservices 🚀

An enterprise-grade, secure, and fully automated DevSecOps CI/CD pipeline engineered to build, scan, containerize, and deploy microservices dynamically. This pipeline focuses on integrating comprehensive security gates (Shift-Left Security) before launching applications to production.

---

## 🏗️ Pipeline Architecture & Workflow

The pipeline triggers automatically on code commits and executes the following stages sequentially:

1. **Checkout:** Retrieves the latest code from Git using the GitFlow strategy.
2. **Static Code Analysis:** Enforces code quality, smells, and bugs checking via **SonarQube**.
3. **Software Composition Analysis (SCA):** Scans third-party open-source dependencies for known vulnerabilities using **OWASP Dependency-Check**.
4. **Artifact Build:** Compiles the application source code.
5. **Containerization:** Builds an optimized production Docker image.
6. **Container Vulnerability Scanning:** Performs deep image scanning via **Trivy** to intercept security risks before pushing.
7. **Image Push:** Ships the hardened image to Docker Hub / Amazon ECR.
8. **Orchestrated Deployment:** Deploys and manages the application state on a **Kubernetes** cluster using isolated **Helm Charts**.

---

## 🛠️ Technology Stack

* **CI/CD Orchestration:** Jenkins (Declarative Pipeline)
* **Code Quality & Security:** SonarQube, Trivy, OWASP Dependency-Check
* **Containerization:** Docker
* **Orchestration & Deployment:** Kubernetes, Helm Charts
* **Source Control Management:** Git (GitFlow)

---

## 📁 Repository Structure

```
├── Jenkinsfile                  # Central declarative pipeline definition
├── Dockerfile                   # Multi-stage production Docker configuration
├── charts/                      # Helm charts for Kubernetes deployment
│   ├── microservice-app/
│   │   ├── Chart.yaml
│   │   ├── values.yaml
│   │   └── templates/
└── README.md                    # Project documentation

```
---

## 🚀 How to Run

### Prerequisites
* Jenkins server with Docker, Trivy, and Helm binaries installed.
* Configured webhooks and credentials for SonarQube, Docker Hub, and Kubernetes cluster access (`kubeconfig`).

### Execution
1. Create a new **Pipeline** job in Jenkins.
2. Under **Pipeline Definition**, select **Pipeline script from SCM**.
3. Set SCM to **Git**, paste this repository URL, and specify the script path as `Jenkinsfile`.
4. Run the build.
