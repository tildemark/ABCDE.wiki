# Installation Guide

## Prerequisites

Before setting up the ABCDE API, ensure that you have the following installed on your system:

- **Docker** (Recommended: latest stable version)
- **Docker Compose**
- **Git**

## Cloning the Repository

First, clone the repository from GitHub:

```sh
 git clone https://github.com/yourusername/abcde.git
 cd abcde
```

## Setting Up Docker

Since the API runs inside a Docker container, you need to build and run the container:

1. **Build the Docker image:**

   ```sh
   docker build -t abcde_api .
   ```

2. **Run the container:**

   ```sh
   docker run -d --name abcde_app -p 8000:80 -v $(pwd):/var/www/html abcde_api
   ```

3. **Check if the container is running:**

   ```sh
   docker ps
   ```

## Installing Composer Inside the Docker Container

If you encounter errors related to missing dependencies (e.g., `vendor/` folder not found), install Composer inside the container:

1. Access the running container:
   ```sh
   docker exec -it abcde_app bash
   ```

2. Inside the container, install Composer:
   ```sh
   apt update && apt install -y curl unzip
   curl -sS https://getcomposer.org/installer | php
   mv composer.phar /usr/local/bin/composer
   composer --version
   ```

3. Install dependencies:
   ```sh
   composer install
   ```

4. Verify the `vendor/` directory exists:
   ```sh
   ls -l /var/www/html/vendor
   ```

## Environment Configuration

Copy the example environment file and configure it as needed:

```sh
cp .env.example .env
```

Modify `.env` to match your local setup, such as database credentials and environment settings.

## Running Migrations

If this is your first setup, run the database migrations:

```sh
docker exec -it abcde_app php spark migrate
```

## Testing the API

After the setup, access the API by opening your browser and navigating to:

```
http://localhost:8080
```

Or use Postman to send a test request.

## Troubleshooting

If you encounter issues, check the logs:

```sh
docker logs abcde_app
```

For debugging inside the container:

```sh
docker exec -it abcde_app bash
```

## Next Steps

Once the API is up and running, the next phase will be developing individual ERP modules and structuring the API properly under the `api/` directory.

## Placeholders for Future Setup

- **Frontend Setup (Next.js)** - Instructions for setting up the frontend will be added later.
- **Database Migrations** - Future updates will include more details on structuring and running migrations.
- **Authentication & Authorization** - A security module will be integrated as the project progresses.
- **CI/CD Pipeline** - Plans for automating deployment with GitHub Actions or another CI/CD tool.

Stay tuned for updates as new components are developed!
