
<div align="center">

# ☁️ CLOUD INFRASTRUCTURE

### Cloud Computing · Containerization · Virtualization

![Cloud](https://img.shields.io/badge/CLOUD-INFRASTRUCTURE-8B5CF6?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-111827?style=for-the-badge&logo=linux&logoColor=white)

**Diseño, administración y despliegue de infraestructuras cloud y servicios virtualizados.**

[🌐 Technical Portfolio](https://laurasalasarrabal.github.io/) · [📚 Knowledge Base](https://github.com/laurasalasarrabal/asir-knowledge-base)

</div>

---

## 01 · About this repository

Este repositorio reúne proyectos desarrollados durante mi formación en Administración de Sistemas Informáticos en Red (ASIR), centrados en la computación en la nube, la virtualización y el despliegue de aplicaciones mediante contenedores.

El objetivo es adquirir experiencia en la administración de infraestructuras, automatización de despliegues y gestión de servicios.

---

## 02 · Technical projects

### 🐳 P09 — Virtualización Docker en instancias OCI

Despliegue de infraestructuras contenerizadas sobre instancias Linux alojadas en Oracle Cloud Infrastructure.

El proyecto incluye la instalación de Docker, organización de stacks y despliegue de aplicaciones mediante Docker Compose.

**Servicios trabajados:**

- Nginx.
- Nextcloud.
- PostgreSQL.
- Uptime Kuma.
- Portainer.
- Nginx Proxy Manager.

**Competencias adquiridas:**

- Administración de instancias cloud.
- Virtualización mediante contenedores.
- Gestión de redes y volúmenes Docker.
- Despliegue de aplicaciones multicontenedor.
- Automatización mediante scripts Bash.
- Monitorización de servicios.

**Tecnologías:** Oracle Cloud · Ubuntu · Docker · Docker Compose · Bash

---

### 🌐 P10 — VPS en la nube y dominios

Administración de un servidor privado virtual alojado en un proveedor externo, incluyendo la gestión de dominios y la publicación de servicios.

**Competencias adquiridas:**

- Administración de servidores VPS.
- Configuración de acceso remoto seguro.
- Gestión de dominios y registros DNS.
- Despliegue de servicios en Internet.
- Administración de infraestructuras Linux.

**Tecnologías:** OVHcloud · Linux · SSH · DNS · Docker

---

### 🖥️ ASO — Virtualización con Proxmox

Creación y administración de máquinas virtuales mediante Proxmox Virtual Environment.

Trabajo con diferentes sistemas operativos y entornos virtualizados para reproducir infraestructuras informáticas.

**Competencias adquiridas:**

- Creación de máquinas virtuales.
- Administración de recursos virtualizados.
- Instalación de sistemas operativos.
- Gestión de entornos Linux y Windows.
- Administración de plataformas de virtualización.

**Tecnologías:** Proxmox VE · Linux · Ubuntu · Windows

---

## 03 · Infrastructure architecture

```mermaid
flowchart TD
    A[Cloud Provider] --> B[Linux VPS]
    B --> C[Docker Engine]
    C --> D[Nginx Proxy Manager]
    D --> E[Nextcloud]
    D --> F[Uptime Kuma]
    D --> G[Portainer]
    E --> H[PostgreSQL]

    style A fill:#312e81,color:#fff
    style B fill:#4338ca,color:#fff
    style C fill:#2563eb,color:#fff
    style D fill:#7c3aed,color:#fff
    style E fill:#0284c7,color:#fff
    style F fill:#047857,color:#fff
    style G fill:#0891b2,color:#fff
    style H fill:#1e293b,color:#fff
```

Arquitectura conceptual de una infraestructura cloud basada en contenedores y proxy inverso.

---

## 04 · Technology stack

<div align="center">

![Oracle Cloud](https://img.shields.io/badge/Oracle_Cloud-F80000?style=for-the-badge)
![OVHcloud](https://img.shields.io/badge/OVHcloud-123F6D?style=for-the-badge)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=for-the-badge&logo=proxmox&logoColor=white)
![VMware](https://img.shields.io/badge/VMware-607078?style=for-the-badge&logo=vmware&logoColor=white)

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Portainer](https://img.shields.io/badge/Portainer-13BEF9?style=for-the-badge&logo=portainer&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

---

## 05 · Technical competencies

| Competencia | Área de aplicación |
| :--- | :--- |
| Cloud Computing | Oracle Cloud Infrastructure |
| Virtualización | Proxmox y VMware |
| Containerization | Docker |
| Application Deployment | Docker Compose |
| Server Administration | Linux y VPS |
| Networking | DNS y redes virtuales |
| Reverse Proxy | Nginx Proxy Manager |
| Monitoring | Uptime Kuma |
| Automation | Bash Scripting |

---

## 06 · Deployment methodology

```mermaid
flowchart LR
    A[Provisioning] --> B[Configuration]
    B --> C[Deployment]
    C --> D[Security]
    D --> E[Monitoring]
    E --> F[Documentation]

    style A fill:#312e81,color:#fff
    style B fill:#4338ca,color:#fff
    style C fill:#6d28d9,color:#fff
    style D fill:#7c3aed,color:#fff
    style E fill:#2563eb,color:#fff
    style F fill:#047857,color:#fff
```

---

## 07 · Related repositories

- [Network Security](https://github.com/laurasalasarrabal/network-security)
- [ASIR Knowledge Base](https://github.com/laurasalasarrabal/asir-knowledge-base)
- [Technical Portfolio](https://laurasalasarrabal.github.io/)

---

<div align="center">

### CLOUD · SYSTEMS · AUTOMATION

**Building scalable and secure infrastructure.**

![Projects](https://img.shields.io/badge/PROJECTS-03-8B5CF6?style=for-the-badge)
![Status](https://img.shields.io/badge/STATUS-ACTIVE-10B981?style=for-the-badge)

</div>

