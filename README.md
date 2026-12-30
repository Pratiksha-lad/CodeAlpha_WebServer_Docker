
# CodeAlpha - Web Server Using Docker

## Internship Project
CodeAlpha DevOps Internship

## Task 4: Web Server Using Docker

### Project Description
This project demonstrates how to deploy a simple web application using Docker and Nginx.

### Technologies Used
- Docker
- Dockerfile
- Nginx
- HTML
- Windows 11

### Project Structure
- Dockerfile
- index.html
- README.md

### Build Docker Image
```bash
docker build -t codealpha-webserver .
```

### Run Docker Container
```bash
docker run -d -p 8080:80 --name codealpha-server codealpha-webserver
```

### Access Web Application
Open the following URL in your browser:

http://localhost:8080

### Stop Container
```bash
docker stop codealpha-server
```

### Remove Container
```bash
docker rm codealpha-server
```

## Expected Result
The webpage should display the CodeAlpha Docker Web Server welcome message.
