\# DVWA Deployment and Security Testing on Kubernetes



\## 1. Project Overview



This project demonstrates the deployment of Damn Vulnerable Web Application (DVWA) on a local Kubernetes cluster using Minikube.



The objective is to deploy a vulnerable web application, configure its database, and demonstrate three common web application security vulnerabilities.



\## 2. Technologies Used



\- Kubernetes

\- Minikube

\- Docker Desktop

\- DVWA

\- MariaDB

\- YAML

\- Windows PowerShell



\## 3. Architecture



The application runs inside a local Minikube Kubernetes cluster.

### Kubernetes Architecture Diagram

```mermaid
flowchart TB
    A[Windows 10 Host]
    B[Docker Desktop + WSL2]
    C[Minikube Kubernetes Cluster]
    D[DVWA Namespace]

    A --> B
    B --> C
    C --> D

    D --> E[DVWA Deployment]
    D --> F[MariaDB Deployment]

    E --> G[DVWA ClusterIP Service]
    F --> H[Database ClusterIP Service]
    F --> I[Persistent Volume Claim - 1Gi]

    J[Browser - localhost:8080]
    J --> K[kubectl port-forward]
    K --> G

    E --> H
```



Components:



\- \*\*DVWA Deployment:\*\* Hosts the vulnerable PHP web application.

\- \*\*MariaDB Deployment:\*\* Stores application data.

\- \*\*DVWA Service:\*\* Exposes the application internally.

\- \*\*Database Service:\*\* Enables communication between DVWA and MariaDB.

\- \*\*Persistent Volume Claim:\*\* Provides persistent database storage.

\- \*\*Kubernetes Secret:\*\* Stores database credentials.



\## 4. Project Structure



```text

dvwa-kubernetes-security/

├── DVWA/

├── k8s/

│   └── dvwa-stack.yaml

├── screenshots/

│   ├── 01-sqli-normal-input.png

│   ├── 02-sqli-normal-result.png

│   ├── 03-sqli-injection-result.png

│   ├── 01-command-injection-input.png

│   ├── 02-command-injection-normal-result.png

│   ├── 03-command-injection-result.png

│   ├── 01-csrf-input-page.png

│   ├── 02-csrf-normal-password-change.png

│   └── 03-csrf-demonstration-result.png

├── csrf-demo.html

└── README.md

```



\## 5. Kubernetes Deployment



\### Prerequisites



\- Docker Desktop

\- Minikube

\- kubectl

\- Windows PowerShell



\### Start the Kubernetes cluster



```powershell

minikube start

```



Verify cluster status:



```powershell

minikube status

kubectl get nodes

```



### Create the namespace

```powershell
kubectl create namespace dvwa
kubectl config set-context --current --namespace=dvwa
```

If the namespace already exists, skip the first command.

### Create database credentials

```powershell
kubectl create secret generic dvwa-db-secret `
  --namespace=dvwa `
  --from-literal=MYSQL_ROOT_PASSWORD='your-strong-root-password' `
  --from-literal=MYSQL_PASSWORD='your-strong-database-password'
```



\### Deploy the application



```powershell

kubectl apply -f k8s/dvwa-stack.yaml

```



\### Verify deployment



```powershell

kubectl get pods -n dvwa

kubectl get services -n dvwa

kubectl get pvc -n dvwa

```



\### Access DVWA



```powershell

kubectl port-forward service/dvwa 8080:80

```



Open the application:



http://localhost:8080



Default DVWA credentials:



\- Username: admin

\- Password: password



\## 6. Security Demonstrations



All demonstrations were conducted in the locally deployed DVWA environment at the Low security level.



\### 6.1 SQL Injection



\*\*Objective:\*\* Demonstrate how improperly handled user input can manipulate SQL queries.



\*\*Demonstration:\*\* Used the DVWA SQL Injection module to retrieve multiple database records through manipulated input.



\*\*Evidence:\*\*

\- `01-sqli-normal-input.png`

\- `02-sqli-normal-result.png`

\- `03-sqli-injection-result.png`



\*\*Mitigation:\*\*

\- Use parameterized queries and prepared statements.

\- Validate and sanitize input.

\- Apply least-privilege database permissions.



\### 6.2 Command Injection



\*\*Objective:\*\* Demonstrate how untrusted user input can influence operating system commands executed by an application.



\*\*Demonstration:\*\* Used the DVWA Command Injection module and observed command execution output.



\*\*Evidence:\*\*

\- `01-command-injection-input.png`

\- `02-command-injection-normal-result.png`

\- `03-command-injection-result.png`



\*\*Mitigation:\*\*

\- Avoid passing user input directly to shell commands.

\- Use safe APIs instead of shell execution.

\- Validate input against strict allowlists.

\- Run applications with restricted privileges.



\### 6.3 Cross-Site Request Forgery (CSRF)



\*\*Objective:\*\* Demonstrate how an authenticated user's browser can be induced to submit an unwanted request.



\*\*Demonstration:\*\* Used the DVWA CSRF module and a local HTML demonstration page to showcase the password-change workflow.



\*\*Evidence:\*\*

\- `01-csrf-input-page.png`

\- `02-csrf-normal-password-change.png`

\- `03-csrf-demonstration-result.png`



\*\*Mitigation:\*\*

\- Implement anti-CSRF tokens.

\- Configure SameSite cookie attributes.

\- Validate request origins.

\- Require appropriate authentication for sensitive actions.



\## 7. Kubernetes Security Considerations



The deployment uses Kubernetes Secrets for database credentials, resource requests and limits for containers, and persistent storage for MariaDB.



Additional production security improvements would include:



\- Network Policies to restrict pod communication.

\- Non-root containers.

\- Read-only root filesystems where supported.

\- Restricted RBAC permissions.

\- Image vulnerability scanning.

\- Secure secret management.



\## 8. Conclusion



This project demonstrates the deployment of DVWA on a local Kubernetes cluster and the practical execution of three web application security demonstrations: SQL Injection, Command Injection, and Cross-Site Request Forgery.



It provides practical exposure to containerised application deployment, Kubernetes resource management, database connectivity, persistent storage, and common web security vulnerabilities.



\*\*Note:\*\* DVWA is intentionally vulnerable and must only be used in an isolated testing environment. This deployment is intended for educational and security testing purposes, not production use.

