# Docker Guide for Potion Game

## 1. What is Docker?
Docker is an open-source platform that lets developers build, ship, and run applications in portable containers, ensuring consistent behavior across environments, including mimicking production.

## 2. Installation
Follow the steps below to install Docker Desktop on your systems:

1. Visit the official Docker website: [Docker Get Started](https://www.docker.com/get-started)
2. Download the appropriate installer for your operating system (Windows, macOS, or Linux).
3. Follow the installation instructions provided for your system.

### Verifying Installation
After installation, verify Docker is installed correctly by running the following command in your terminal:
```bash
docker --version
```

## 3. Concepts

### Containers
A container is a lightweight, standalone, and executable software that includes everything to run an application.

### Images
Docker images are templates used to create containers. An image is a snapshot of an application and its dependencies.

### Dockerfile
A Dockerfile is a script containing a set of instructions that define how to build a Docker image, replicating the structure and environment of the production setup.

## 4. Basic Commands

### Build an Image from a DockerFile
```bash
docker build -t <image_name> .
```
Replace `<image_name>` with any name you want for the image.

### Run a Container
```bash
docker run <image_name>
```

### List Running Containers
```bash
docker ps
```

### Stop a Running Container
```bash
docker stop <container_id>
```
Replace `<container_id>` with the ID provided when running `docker ps`.

### SSH into a Running Container
```bash
docker run -it --entrypoint /bin/sh <image_name>
```

## 5. Development Workflow (For Potion Game)
1. First, run the Terraform scripts. Verify a .env file is created in the **server** package. If the .env file already exists, skip this step.

2. Install and build the project. In the root folder, run:
   ```bash
   pnpm install
   pnpm build
   ```

3. Navigate to the `auth-server` package:
   ```bash
   pnpm dev
   ```
4. Navigate to the root directory:
   ```bash
   cd /path/to/root-directory
   ```
5. Ensure Docker Desktop is open and running. Build the Docker image:
   ```bash
   docker build -t potion-server .
   ```
6. Run the Docker container:
   ```bash
   docker run potion-server
   ```
7. Navigate to the `client` package:
   ```bash
   pnpm start
   ```

## 6. Common Problems / Questions

### Potion Game Not Loading
Make sure Supabase is not paused.

### Errors running Docker commands
If the error message states the docker daemon is not running, verify Docker Desktop is open and running.

### Does This Process Replace the Server Running on My Local Machine?
No, it does not! You can either run the server on your local machine or run it through a Docker container. But you can have peace of mind that your code will work in the production environment.
