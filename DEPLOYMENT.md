# Deployment Guide

## 1. Frontend Deployment (Vercel)

The frontend is a React application and can be easily deployed on Vercel.

### Steps:
1.  **Log in to Vercel**: Go to [vercel.com](https://vercel.com) and log in.
2.  **Add New Project**: Click on the **"Add New..."** button and select **"Project"**.
3.  **Import Repository**:
    *   Find `student-jagat/spring_blog` in the list (you may need to configure GitHub permissions if you don't see it).
    *   Click the **Import** button next to it.
    *   **IMPORTANT**: Do *not* use the "Clone Template" flow. Use "Import".
4.  **Configure Project**:
    *   **Root Directory**: This is crucial. Locate the "Root Directory" section, click **Edit**, and select the `frontend` folder.
    *   **Framework Preset**: It should automatically select "Create React App".
5.  **Environment Variables**:
    *   Expand the "Environment Variables" section.
    *   Add the following variable:
        *   **Name**: `REACT_APP_BASE_API_URL_PROD`
        *   **Value**: The URL of your deployed backend (e.g., `https://my-spring-blog-backend.onrender.com`).
        *   *Note*: If you haven't deployed the backend yet, the frontend will load but won't be able to fetch data or login.
6.  **Deploy**: Click "Deploy".

## 2. Backend Deployment

The backend is a Java Spring Boot application requiring a MySQL database. Vercel is optimized for frontend and serverless, so it is **not recommended** for hosting the Spring Boot backend directly.

### Recommended Platforms for Backend:
*   **Railway.app** (Great for Java + MySQL support)
*   **Render.com** (Offers Docker deployment)
*   **Heroku** (Classic choice for Java)
*   **AWS Elastic Beanstalk**

### General Backend Deployment Steps:
1.  Create a MySQL database on the hosted platform.
2.  Update `application.properties` (or use Environment Variables) to point to the production database:
    *   `SPRING_DATASOURCE_URL`
    *   `SPRING_DATASOURCE_USERNAME`
    *   `SPRING_DATASOURCE_PASSWORD`
3.  Deploy the Spring Boot JAR file or Docker image.
