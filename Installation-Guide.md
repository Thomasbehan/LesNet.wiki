# Installation Guide

This guide will help you set up the SkinVestigatorAI project on your local machine for development and testing purposes. Follow the instructions below for either Docker-based installation or non-Docker installation.

## Running the Application with Docker and Docker Compose

### Prerequisites

1. Docker: [Install Docker](https://docs.docker.com/get-docker/)
2. Docker Compose: [Install Docker Compose](https://docs.docker.com/compose/install/)
3. NVIDIA drivers and NVIDIA Container Toolkit (only required for GPU support): [Install NVIDIA Docker](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html)
4. Download Pretrained Model: Put the latest h5 file in the `models` folder. [Download Model](https://github.com/your_username/your_project/releases)

### Steps

1. Clone the repository:
```bash
git clone https://github.com/your_username/your_project.git
cd your_project
```

2. Build the Docker image:

```bash
docker-compose build
```

3. Run the application using Docker Compose:

```bash
docker-compose up
```

4. Access the application in your web browser by navigating to:
```
http://localhost:6543/
```

5. To stop the application, press `Ctrl+C` in the terminal where you ran `docker-compose up`.

6. (Optional) If you need to remove the containers, networks, and volumes defined in `docker-compose.yml`, run:

```bash
docker-compose down --remove-orphans --volumes
```

## Running the Application without Docker

### Prerequisites

- Python 3.9+

### Installing

1. Clone the repository:
```bash
git clone https://github.com/Thomasbehan/SkinVestigatorAI.git
```

2. Change directory into your newly created project if not already there. Your current directory should be the same as this `README.txt` file and `setup.py`.
```bash
cd SkinVestigatorAI
```

3. Create a Python virtual environment, if not already created:
```bash
python3 -m venv env
```

4. Upgrade packaging tools, if necessary:
```bash
env/bin/pip install --upgrade pip setuptools
```

5. Install the project in editable mode with its testing requirements:
```bash
env/bin/pip install -e ".[testing]"
```

6. Run your project's tests:
```bash
env/bin/pytest
```
or
```bash
python3.9 -m pytest
```

7. Run your project:

```bash
env/bin/pserve development.ini
```






