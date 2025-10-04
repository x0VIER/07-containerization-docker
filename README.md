# Lab 07: Containerization with Docker

## Overview

This lab introduces the fundamental concepts of containerization using Docker. Participants will learn to Dockerize a simple web application, create Dockerfiles, build images, and manage containers, demonstrating their ability to package and deploy applications efficiently and consistently across different environments.

## Technologies Used

*   Docker Engine
*   Docker CLI
*   A simple web application (e.g., Flask, Node.js Express, or a static HTML site)
*   Git & GitHub

## Learning Objectives

Upon completion of this lab, you will be able to:

*   Understand the core concepts of Docker (images, containers, Dockerfile).
*   Write a Dockerfile to define an application's environment and dependencies.
*   Build Docker images from a Dockerfile.
*   Run and manage Docker containers.
*   Map ports and volumes for container interaction and data persistence.
*   Push Docker images to a container registry (e.g., Docker Hub - optional).

## Lab Structure

```
.gitignore
README.md
app/
├── app.py          # Example Flask application
├── requirements.txt
└── Dockerfile
```

## Setup Instructions

1.  **Install Docker:** Follow the official Docker installation guide for your operating system ([docs.docker.com/get-docker/](https://docs.docker.com/get-docker/)).
2.  **Clone the Repository:**
    ```bash
    git clone https://github.com/your-username/07-containerization-docker.git
    cd 07-containerization-docker
    ```

## Lab Tasks

### Task 1: Create a Simple Web Application

*   Inside the `app/` directory, create a basic web application. For example, a Python Flask app:
    *   `app.py`:
        ```python
        from flask import Flask
        app = Flask(__name__)

        @app.route('/')
        def hello():
            return "Hello from Dockerized Flask App!"

        if __name__ == '__main__':
            app.run(debug=True, host='0.0.0.0')
        ```
    *   `requirements.txt`:
        ```
        flask
        ```

### Task 2: Write a Dockerfile

*   Create a `Dockerfile` in the `app/` directory to containerize your application. It should:
    *   Use an appropriate base image (e.g., `python:3.9-slim-buster`).
    *   Set the working directory.
    *   Copy `requirements.txt` and install dependencies.
    *   Copy the application code.
    *   Expose the application's port.
    *   Define the command to run the application.

### Task 3: Build and Run the Docker Image

*   Navigate to the `app/` directory.
*   Build your Docker image:
    ```bash
    docker build -t my-flask-app .
    ```
*   Run the container, mapping a host port to the container's exposed port:
    ```bash
    docker run -p 5000:5000 my-flask-app
    ```
*   Verify the application is accessible in your browser at `http://localhost:5000`.

### Task 4: Docker Commands and Management

*   Experiment with basic Docker commands:
    *   `docker ps`: List running containers.
    *   `docker stop <container_id>`: Stop a running container.
    *   `docker rm <container_id>`: Remove a container.
    *   `docker images`: List images.
    *   `docker rmi <image_id>`: Remove an image.
*   (Optional) Push your image to Docker Hub:
    *   Create a Docker Hub account.
    *   Tag your image: `docker tag my-flask-app your-dockerhub-username/my-flask-app:latest`
    *   Log in: `docker login`
    *   Push: `docker push your-dockerhub-username/my-flask-app:latest`

## Expected Outcome

By the end of this lab, you will have a Dockerized web application that can be built and run consistently. Your `README.md` should document the Dockerfile, build commands, run commands, and demonstrate successful access to the application. If pushed to Docker Hub, include the link to your image.

## Contribution

Feel free to fork this repository, implement your solutions, and submit pull requests. Constructive feedback and improvements are always welcome.

## License

This project is licensed under the MIT License - see the `LICENSE` file for details.

