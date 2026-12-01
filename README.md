# JPetStore – Java Web Application

A Java-based web application built using MyBatis, Spring, and Stripes. This project uses the MyBatis JPetStore application as the base application and includes containerisation and deployment configuration.

## Project Overview

JPetStore 6 is a sample e-commerce web application that demonstrates a traditional Java web application architecture.

The application is built using:

- Java
- MyBatis 3
- Spring Framework 5
- Stripes Framework
- Maven
- Apache Tomcat

This repository contains the application source code along with configuration files for building, running, and deploying the application.

## Repository Structure

```text
jpetstore-java-devops-cicd/
│
├── .github/
│   └── workflows/
│       └── GitHub Actions workflows
│
├── Ansible/
│   ├── docker.yaml
│   ├── k8s.yaml
│   └── kube.yaml
│
├── src/
│   ├── main/
│   ├── site/
│   └── test/
│
├── Dockerfile
├── docker-compose.yaml
├── deployment.yaml
├── pom.xml
├── mvnw
├── mvnw.cmd
└── README.md
```

## Application Build

The application uses Maven for dependency management, compilation, and packaging.

Clone the repository:

```bash
git clone https://github.com/SatishPolaka/jpetstore-java-devops-cicd.git
```

Navigate to the project directory:

```bash
cd jpetstore-java-devops-cicd
```

Build the application:

```bash
./mvnw clean package
```

On Windows:

```bash
mvnw.cmd clean package
```

## Run with Docker

Build the Docker image:

```bash
docker build -t jpetstore .
```

Run the container:

```bash
docker run -d -p 8080:8080 --name jpetstore jpetstore
```

Access the application:

```text
http://localhost:8080/jpetstore/
```

## Run with Docker Compose

Start the application:

```bash
docker compose up -d
```

Check running containers:

```bash
docker ps
```

Stop the application:

```bash
docker compose down
```

## Kubernetes Deployment

The repository includes a Kubernetes deployment manifest.

Apply the deployment configuration:

```bash
kubectl apply -f deployment.yaml
```

Check the deployment:

```bash
kubectl get deployments
```

Check the application pods:

```bash
kubectl get pods
```

## Ansible Automation

The repository includes Ansible configuration files for automation related to Docker and Kubernetes.

These files provide a foundation for automating application deployment and environment configuration.

## CI Workflows

The repository includes GitHub Actions workflow configurations under:

```text
.github/workflows/
```

These workflows support automated project checks and CI activities.

## Project Purpose

This project provides a Java application environment for practising:

- Java application build and packaging
- Docker containerisation
- Docker Compose
- Kubernetes deployment
- Ansible automation
- CI workflow configuration

The project can be extended with additional DevOps automation and cloud deployment components.

## Original Project

This project is based on the open-source MyBatis JPetStore 6 application.

Original repository:

https://github.com/mybatis/jpetstore-6

## License

The original MyBatis JPetStore project is licensed under the Apache License 2.0.
