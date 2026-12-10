Docker User Registration Using FastAPI

Project Description

This project is a User Registration application developed using Python and FastAPI. It uses Docker for containerization.

Technologies Used

- Python
- FastAPI
- SQLAlchemy
- Alembic
- Docker

Features

- User Registration
- User Management
- Database Integration
- Docker Containerization

Project Structure

- "main.py" - Main application
- "models.py" - Database models
- "database.py" - Database connection
- "Dockerfile" - Docker configuration
- "docker-compose.yml" - Docker Compose configuration

  How To Run.

  1. Build Docker Image :
     https://hub.docker.com/r/deborah25/docker-user-registration

  2. Run Docker Container :
       docker run -d -p 8000:8000 --name user-registration-container deborah25/docker-user-registration:tagname

  3. Open Application :
     http://localhost:8000

  4. Open API Documentation :
      http://localhost:8000/docs

  Author

  Deborah Nadar
  
