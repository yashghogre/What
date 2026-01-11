
### Chapter 1: Introduction to Docker

- **What is Docker?**
    
    - Docker is an open-source tool that develops, ships, and runs applications using "containers".
        
    - It solves the "it works on my machine, but not on yours" problem.
        
- **How does it work?**
    
    - Docker bundles the application and all its dependencies, like libraries and settings, into a package called a "container".
        
    - This container runs identically on any machine, whether it's Windows, Mac, or Linux.
        
- **History:**
    
    - Docker was launched in 2013 by a company called `.cloud` (at the PyCon conference).
        
    - In 2017, it became part of the CNCF (Cloud Native Computing Foundation). Today, almost every major company uses it.
        

---

### Chapter 2: Virtualization vs. Containerization

- **Virtual Machines (VMs) - Virtualization:**
    
    - VMs use a "Hypervisor".
        
    - They run an entire Guest Operating System (Guest OS) on top of the hardware (e.g., running Linux on a Windows machine).
        
    - They are heavyweight and take more time and resources (like RAM) to start.
        
- **Containers - Containerization:**
    
    - Containers (like Docker, Podman) share the Host Operating System's (Host OS) kernel.
        
    - They are very lightweight, start in seconds, and use very few resources.
        
    - On an 8GB RAM machine, you can run 1-2 VMs, but you can run hundreds of containers.
        

---

### Chapter 3: Docker Architecture

Docker has three main components:

1. **Docker Engine:**
    
    - This is the main application where everything runs.
        
2. **Docker Daemon (`dockerd`):**
    
    - This is the background service that manages containers.
        
    - It actually uses another tool called `containerd` to create and manage containers.
        
3. **Docker CLI:**
    
    - This is the Command Line Interface you use to give commands to the Docker Daemon (e.g., `docker run`, `docker ps`).
        
4. **Docker Client:**
    
    - Such as Docker Desktop, which gives you a Graphical Interface (GUI) and talks to the Docker Engine via an API.
        

---

### Chapter 4: Docker Installation and Setup

- **Local Setup:**
    
    - Search for "Download Docker Desktop".
        
    - Create an account on Docker Hub (this is necessary for storing images).
        
    - Install Docker Desktop.
        
- **AWS Setup:**
    
    1. Launch an EC2 instance (Choose Ubuntu).
        
    2. **Instance Type:** `t2.micro` (for free tier) or `t2.medium` (4GB RAM, better for projects).
        
    3. **Key Pair:** Choose or create a `.pem` file.
        
    4. **Storage:** Choose 15GB (free tier gives up to 30GB).
        
    5. Connect to the instance via `ssh`.
        
    6. Update the system: `sudo apt-get update`
        
    7. Install Docker: `sudo apt-get install docker.io`
        
    8. Check status: `sudo systemctl status docker`
        
- **Important: Running Docker without `sudo`:**
    
    - Running `docker ps` will give a "permission denied" error.
        
    - To fix this, add your user to the 'docker' group:
        
        - `sudo usermod -aG docker $USER`
            
        - `newgrp docker` (to refresh the terminal)
            
    - Now `docker ps` will work without `sudo`.
        

---

### Chapter 5: Docker Images & Containers

- **What is an Image?**
    
    - An image is a blueprint or a "cheat sheet".
        
    - It contains everything needed to run an application (code, libraries, environment).
        
    - Images are built from a "Dockerfile".
        
- **What is a Container?**
    
    - A container is a running instance of an image (like an "answer script" made from the "cheat sheet").
        
    - You can create many containers from the same image.
        
- **Main Commands:**
    
    - **Log in to Docker Hub:**
        
        - `docker login` (Enter username and password/token).
            
        - Tip: Use a "Personal Access Token" from Docker Hub settings for security.
            
    - **Download an Image (Pull):**
        
        - `docker pull hello-world` (Fetches the `hello-world` image from Docker Hub).
            
        - `docker pull mysql` (Fetches the MySQL database image).
            
    - **View all local images:**
        
        - `docker images`
            
    - **Run a container (Run):**
        
        - `docker run hello-world` (First pulls, then creates and runs the container).
            
    - **View running containers:**
        
        - `docker ps`
            
    - **View all containers (including stopped):**
        
        - `docker ps -a`
            
    - **Run in background (Detached Mode):**
        
        - `docker run -d ...` (Runs the container in the background and doesn't block the terminal).
            
    - **Stop a container (Stop):**
        
        - `docker stop <container_id>`
            
    - **Start a stopped container (Start):**
        
        - `docker start <container_id>`
            

---

### Chapter 6: Dockerfile - Building Your Own Image

A Dockerfile is a text file that contains instructions for building an image.

- **Project 1: Java App:**
    
    - `FROM openjdk:17-jdk-alpine` (Sets the base image).
        
    - `WORKDIR /app` (Sets the working directory inside the container).
        
    - `COPY . /app` (Copies files from the host to the container).
        
    - `RUN javac Main.java` (The `RUN` command executes while _building_ the image).
        
    - `CMD ["java", "Main"]` (The `CMD` command executes when the container _runs_).
        
- **Build an image:**
    
    - `docker build -t java-app .` (`-t` means tag/name, `.` means the Dockerfile is in the current directory).
        
- **Project 2: Python Flask App:**
    
    - `FROM python:3.7`
        
    - `WORKDIR /app`
        
    - `COPY . /app`
        
    - `RUN pip install -r requirements.txt` (Installs dependencies).
        
    - `CMD ["python", "run.py"]`
        
- **Port Mapping:**
    
    - To connect the app running inside the container (e.g., port 80) to the outside world (host).
        
    - `docker run -p 8080:80 <image_name>` (Maps the host's port 8080 to the container's port 80).
        
    - _On AWS:_ You must also open the port (e.g., 80) in the EC2 Security Group.
        
- **Running commands inside a container (Exec):**
    
    - `docker exec -it <container_id> bash` (Starts a new terminal (bash shell) inside the running container).
        
    - Example: Checking the database by exec-ing into the MySQL container.
        

---

### Chapter 7: Docker Networking

- **Problem:** Containers are isolated by default. A Flask container cannot talk directly to a MySQL container.
    
- **Solution:** Put them on the same custom Docker network.
    
- **Network Types:** bridge (default), host, none, custom bridge (user-defined).
    
- **Commands:**
    
    - `docker network ls` (View all networks).
        
    - `docker network create two-tier --driver bridge` (Creates a new 'two-tier' network).
        
- **Two-Tier App Project (Flask + MySQL):**
    
    1. First, run the MySQL container with the network:
        
        - `docker run --name mysql --network two-tier -e MYSQL_ROOT_PASSWORD=root -d mysql`
            
    2. Then, run the Flask container on the same network, and use the MySQL container's _name_ as the host:
        
        - `docker run --network two-tier -e MYSQL_HOST=mysql -p 5000:5000 -d two-tier-backend`
            
    
    - Now the Flask app will be able to find the database using the name `mysql`.
        

---

### Chapter 8: Docker Volumes & Storage

- **Problem:** When a container is removed (`docker rm`), all the data inside it (like the MySQL database) is destroyed.
    
- **Solution:** Volumes. Volumes store container data safely on the host machine.
    
- **Commands:**
    
    - `docker volume create mysql-data` (Creates a 'managed' volume).
        
    - **Mount a Volume:**
        
        - `docker run ... -v mysql-data:/var/lib/mysql ... mysql`
            
        - This maps the `mysql-data` volume to the container's `/var/lib/mysql` directory (where MySQL stores data).
            
    - Now if you delete the container and start a new one with the same volume, your data will be safe.
        
- **Bind Mount:**
    
    - This maps a specific folder on the host (e.g., `/home/ubuntu/my-data`).
        
    - `docker run ... -v /home/ubuntu/my-data:/var/lib/mysql ... mysql`
        

---

### Chapter 9: Docker Compose

- **Problem:** Running a two-tier app requires multiple long `docker run` commands (for network, volumes, environment variables).
    
- **Solution:** The `docker-compose.yml` file.
    
- This is a YAML file that defines a multi-container application.
    
- **Installation:** `sudo apt-get install docker-compose-v2`
    
- **Example `docker-compose.yml` file:**
    
    YAML
    
    ```
    version: '3.8'
    services:
      mysql-db:
        image: mysql
        container_name: mysql
        environment:
          MYSQL_ROOT_PASSWORD: root
          MYSQL_DATABASE: devops
        volumes:
          - mysql-data:/var/lib/mysql
        networks:
          - two-tier
    
      flask-app:
        build: .
        container_name: two-tier-backend
        ports:
          - "5000:5000"
        environment:
          MYSQL_HOST: mysql-db
        networks:
          - two-tier
        depends_on:
          - mysql-db
    
    volumes:
      mysql-data:
    
    networks:
      two-tier:
    ```
    
- **Commands:**
    
    - `docker-compose up` (Builds and starts the application).
        
    - `docker-compose up -d` (Starts in detached mode).
        
    - `docker-compose down` (Stops and removes containers, networks).
        
    - `docker-compose up --build` (Forces the images to be rebuilt).
        

---

### Chapter 10: Docker Registry

- **What is a Registry?** It is a place to store Docker images (like Docker Hub).
    
- **System Cleanup:**
    
    - `docker system prune` (Removes stopped containers, unused networks, and dangling images).
        
- **Pushing an Image to the Hub:**
    
    1. **Tag:** Re-tag the image with your username.
        
        - `docker tag <local-image-name> <username>/<new-image-name>:<tag>`
            
        - e.g.: `docker tag two-tier-backend trainwithshubham/two-tier-backend:latest`
            
    2. **Push:**
        
        - `docker push trainwithshubham/two-tier-backend:latest`
            
- Now you can use `image: trainwithshubham/two-tier-backend:latest` in your `docker-compose.yml` instead of `build: .`.
    

---

### Chapter 11: Multi-stage Docker Builds

- **Problem:** Docker images can be very large (e.g., 1.01 GB) because the base image (like `python:3.7`) contains build-tools that are not needed at runtime.
    
- **Solution:** Using multiple `FROM` statements in the Dockerfile.
    
- **Example:**
    
    Dockerfile
    
    ```
    # --- Stage 1: Builder ---
    # Large image with build tools
    FROM python:3.7 AS builder
    WORKDIR /app
    COPY requirements.txt .
    RUN pip install -r requirements.txt
    
    # --- Stage 2: Final ---
    # Lightweight (slim) runtime image
    FROM python:3.7-slim
    WORKDIR /app
    
    # Copy only the installed packages from the builder stage
    COPY --from=builder /usr/local/lib/python3.7/site-packages /usr/local/lib/python3.7/site-packages
    
    COPY . .
    CMD ["python", "run.py"]
    ```
    
- **Result:** The image size was reduced from 1.01 GB to 142 MB.
    

---

### Chapter 12: Monitoring & Logging

- **View logs:**
    
    - `docker logs <container_id>`
        
- **Live Logs (Attach):**
    
    - `docker attach <container_id>`
        
- **Saving logs to a file:**
    
    - `nohup docker attach <container_id> &` (Saves logs to the `nohup.out` file).
        

---

### Chapter 13: Introduction to Kubernetes (K8s)

- **Docker's Limitation:** Docker containers can crash.
    
- **What is Kubernetes (K8s)?** It is an "orchestration" tool.
    
- It manages large groups of Docker containers.
    
- **Key Features:**
    
    - **Auto-healing:** Automatically restarts crashed containers.
        
    - **Auto-scaling:** Increases or decreases the number of containers based on traffic.
        
- **K8s Concepts:** Pods, Deployments, Services, Ingress.
    

---

### Chapter 14: Projects

Two main projects were deployed using `docker-compose` in the video:

1. **Project 1: Django Web App with Nginx and MySQL:**
    
    - **Architecture:** 3 containers (Nginx, Django, MySQL).
        
    - **Nginx:** Acts as a reverse proxy (sends traffic from port 80 to Django's port 8000).
        
    - **Django:** Application logic (runs migrations (`manage.py migrate`) and Gunicorn server).
        
    - **MySQL:** Database.
        
    - **Troubleshooting:** The main problem was that the Django container was not connected to the network without a `networks:` definition in the `docker-compose.yml`.
        
2. **Project 2: Java Spring Boot App (Expense Tracker):**
    
    - **Architecture:** 2 containers (Spring Boot, MySQL).
        
    - **Spring Boot:** Built using a multi-stage build with Maven. (Uses Thymeleaf for UI).
        
    - **MySQL:** Database.
        
    - **Troubleshooting:** The main problem was the missing `allowPublicKeyRetrieval=true` parameter in the Java JDBC connection string.
        
    - **Bonus:** Nginx was added to this project and mapped to a custom domain (e.g., `docker.trainwithshubham.com`).
        

---

### Chapter 15: Bonus Content

- **Docker Scout:**
    
    - A tool built into Docker Desktop that scans images for security vulnerabilities (CVEs).
        
    - `docker scout quickview <image_name>` (Shows a summary of vulnerabilities).
        
    - `docker scout cves <image_name>` (Lists specific vulnerabilities).
        
- **Docker Init:**
    
    - A command that automatically generates `Dockerfile`, `docker-compose.yml`, and `.dockerignore` files.
        
    - Run `docker init` and it will ask you questions about your project (e.g., Go, Python, Node) and create the files for you.