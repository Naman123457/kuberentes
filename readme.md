# Task Manager API with Kubernetes

A Spring Boot REST API for task management with MongoDB, deployed to Kubernetes with Docker containerization.

## Features

- RESTful API for task management
- MongoDB integration
- Docker containerization
- Kubernetes deployment
- Persistent volume for MongoDB data
- Kubernetes pod execution for task commands

## Project Structure


task-manager/
├── src/
│ └── main/java/com/kaiburr/taskmanager/
│ ├── controller/TaskController.java
│ ├── service/TaskService.java
│ ├── service/KubernetesService.java
│ ├── model/Task.java
│ ├── model/TaskExecution.java
│ └── repository/TaskRepository.java
├── k8s/
│ ├── mongo.yaml
│ └── app.yaml
├── Dockerfile
└── pom.xml



## API Endpoints

- `GET /api/tasks` - Get all tasks or specific task by ID
- `GET /api/tasks/search?name={name}` - Search tasks by name
- `PUT /api/tasks` - Create a new task
- `DELETE /api/tasks?id={id}` - Delete a task
- `PUT /api/tasks/execute?id={id}` - Execute task command in Kubernetes pod

## Kubernetes Deployment

### Prerequisites
- Docker Desktop with Kubernetes enabled
- kubectl
- Maven

### Deployment Steps

1. Build the application:
   ```bash
   mvn clean package -DskipTests


   docker build -t task-manager-api .
   kubectl apply -f k8s/mongo.yaml
kubectl apply -f k8s/app.yaml



Access the application using
curl http://localhost/api/tasks