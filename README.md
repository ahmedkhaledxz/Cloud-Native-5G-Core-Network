# Cloud-Native 5G Core Network

## Project Overview

This project focuses on deploying and managing a **Cloud-Native 5G Core Network** using open-source technologies, virtualization, containerization, and automation.

The project uses [Free5GC](https://github.com/free5gc/free5gc), an open-source 5G Core Network implementation, and explores different deployment approaches to simplify installation and manage 5G Core Network Functions.

Two deployment approaches are included in this repository:

1. Automated installation using Bash scripting.
2. Containerized deployment using Docker and Docker Compose.

## Project Architecture

The project is designed around the following technologies and components:

- **Proxmox:** Virtualization and infrastructure management.
- **OpenStack:** Private cloud infrastructure and compute resources.
- **Ubuntu:** Operating system for deployment environments.
- **Docker:** Containerization of 5G Core Network Functions.
- **Docker Compose:** Orchestration and management of multiple containers.
- **Free5GC:** Open-source 5G Core Network implementation.

## Repository Structure

The repository contains two main deployment approaches:

```text
Cloud-Native-5G-Core-Network/
│
├── Installation/
│   ├── free5gc.sh
│   └── README.md
│
├── Docker-Compose/
│   ├── docker-compose.yaml
│   ├── docker-compose-build.yaml
│   ├── config/
│   ├── base/
│   ├── cert/
│   └── README.md
│
└── README.md
```

*Note: The directory structure above is a suggested organization. Adjust it to match the actual files in your repository.*

---

## 1. Automated Free5GC Installation

This approach uses a Bash installation script to automate the installation of Free5GC and its required dependencies.

### Features

- Automated installation process.
- Installation of required dependencies.
- Reduced manual configuration.
- Simplified deployment on Linux environments.

### Requirements

- Ubuntu/Linux operating system.
- Bash shell.
- Internet connection.
- Sudo privileges.

### Installation Steps

**Step 1: Clone the repository**

```bash
git clone https://github.com/ahmedkhaledxz/Cloud-Native-5G-Core-Network.git
```

**Step 2: Navigate to the installation directory**

```bash
cd Cloud-Native-5G-Core-Network/Installation
```

**Step 3: Give execution permissions**

```bash
sudo chmod +x free5gc.sh
```

**Step 4: Run the installation script**

```bash
sudo bash free5gc.sh
```

---

## 2. Free5GC Deployment Using Docker Compose

The second approach uses Docker and Docker Compose to deploy Free5GC as a collection of independent containerized Network Functions.

Instead of installing and managing each component manually, Docker Compose defines and manages the services through YAML configuration files.

### Network Functions

The deployment includes different 5G Core Network Functions, such as:

| Network Function | Description |
|---|---|
| AMF | Access and Mobility Management Function |
| SMF | Session Management Function |
| UPF | User Plane Function |
| NRF | Network Repository Function |
| AUSF | Authentication Server Function |
| UDM | Unified Data Management |
| UDR | Unified Data Repository |
| PCF | Policy Control Function |
| NSSF | Network Slice Selection Function |

### Requirements

- Linux operating system.
- Docker Engine.
- Docker Compose V2.
- Internet connection.
- Required kernel modules and network configuration for UPF operation.

### Deployment Steps

**Step 1: Clone the repository**

```bash
git clone https://github.com/ahmedkhaledxz/Cloud-Native-5G-Core-Network.git
```

**Step 2: Navigate to the Docker Compose directory**

```bash
cd Cloud-Native-5G-Core-Network/Docker-Compose
```

**Step 3: Build the Docker images**

```bash
docker compose -f docker-compose-build.yaml build
```

**Step 4: Start the deployment**

```bash
docker compose up -d
```

**Step 5: Check running containers**

```bash
docker compose ps
```

**Step 6: View container logs**

```bash
docker compose logs -f
```

**Step 7: Stop the deployment**

```bash
docker compose down
```

*Note: These commands assume the Compose configuration and build file are located in the same directory. Follow the specific configuration instructions if additional profiles, environment variables, or kernel modules are required.*

---

## 3. Deployment Approaches Comparison

| Feature | Bash Installation | Docker Compose |
|---|---|---|
| Deployment | Automated script | Containerized services |
| Management | Linux environment | Docker containers |
| Orchestration | Installation script | Docker Compose |
| Isolation | Depends on environment | Container isolation |
| Configuration | Installation script and system configuration | YAML and mounted configuration files |

## 4. Technologies Used

- Linux / Ubuntu
- Proxmox
- OpenStack
- Docker
- Docker Compose
- Bash Scripting
- Free5GC
- 5G Core Network Architecture

## 5. Future Work

The planned improvements and extensions include:

- Implementing the Radio Access Network (RAN).
- Integrating EDGE computing.
- Exploring distributed deployment of 5G Core Network Functions.
- Improving automation and deployment workflows.
- Exploring monitoring and observability solutions.

## 6. Author

**Ahmed Khaled**

Junior DevOps Engineer | Cloud Computing | 5G Technologies

GitHub: [@ahmedkhaledxz](https://github.com/ahmedkhaledxz)

---

*This project is part of my journey in exploring cloud-native technologies, DevOps practices, private cloud infrastructure, and next-generation 5G networks.*
