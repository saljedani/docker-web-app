# Dockerized Flask Web App

cloud project that demonstrates how to build, containerize, and run a Python Flask web application using Docker. This project highlights practical skills in Python development, containers, and deployment workflows.
## Tech Stack
- Python
- Flask
- Docker
- GitHub

## Features
- Simple Flask website
- Containerized with Docker
- Runs locally on port 5000

## Project Structure
docker-web-app/
├── app.py
├── requirements.txt
├── Dockerfile
└── README.md

## Run Locally
pip install -r requirements.txt
python app.py

## Run with Docker
docker build -t docker-web-app .
docker run -p 5000:5000 docker-web-app

## Author
Sultan Aljedani