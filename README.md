# Drone Utility Inspection Platform

This is a full-stack project I built to learn how AI can be used in utility and power-line inspection workflows. The system allows workers to upload drone inspection images, supervisors to review defects, assign maintenance tasks, and verify repair work.

## What I built

* Login system with **Admin, Supervisor, and Worker** roles
* Upload and manage drone inspection images
* AI-based component detection using **YOLOv8**
* Image annotation and defect review
* Task assignment and status tracking
* Before/after repair image workflow
* Audit history of actions performed in the system

## Tech Stack

* Python
* FastAPI
* PostgreSQL
* SQLAlchemy
* OpenCV
* YOLOv8
* Bootstrap 5
* Docker

## Project Structure

* `app/api` – API routes
* `app/models` – Database models
* `app/services` – Business logic and AI processing
* `app/templates` – Frontend pages
* `uploads` – Uploaded images
* `outputs` – Annotated images and reports

## How to Run

```bash
docker compose up --build -d
docker compose exec web python -m scripts.seed_data
```

Open: `http://localhost:8000`

## Default Admin Account

* Username: `admin`
* Password: `admin123`

## What I Learned

Through this project I learned:

* building a role-based web application,
* designing relational database models,
* integrating AI inference into a backend service,
* handling image uploads and file storage,
* and containerizing a full-stack application with Docker.

## Current Status

This project is currently an **ongoing enterprise-style MVP**. I plan to improve the defect detection model, add background processing, and explore cloud deployment in future updates.
