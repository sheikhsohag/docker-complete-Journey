🚀 Step-by-Step Guide: Dockerizing a Full-Stack App

Follow these steps to containerize your Laravel (Backend) + Next.js (Frontend) + Nginx + MySQL stack.

Step 1: Create a Dockerfile for Laravel (Backend)

The backend needs a PHP environment with extensions like pdo_mysql. This file goes in your Laravel root directory.

Step 2: Create a Dockerfile for Next.js (Frontend)

The frontend needs a Node.js environment. This file goes in your book-shop directory.

Step 3: Configure Nginx

Nginx acts as the web server for the Laravel API. You need a default.conf to tell Nginx how to talk to the PHP container.

Step 4: Create the Orchestrator (Docker Compose)

Instead of running 5 commands to start 5 containers, we use docker-compose.yml to define how the Backend, Frontend, Database, and Web Server work together.

Step 5: Build and Run

Execute the following commands in your terminal:

# 1. Build all images
docker-compose build

# 2. Start the containers in the background
docker-compose up -d

# 3. Setup Laravel (One-time only)
docker exec laravel_app composer install
docker exec laravel_app php artisan key:generate
docker exec laravel_app php artisan migrate


Step 6: Verify

Frontend: http://localhost:3000

API (via Nginx): http://localhost:8000

Database (Adminer): http://localhost:8080