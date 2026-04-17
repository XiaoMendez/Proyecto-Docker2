<div align="center">

# 🐳 Proyecto MERN con Docker

### MongoDB + Express + React + Nginx

[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactjs.org/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)](https://nginx.org/)

<p align="center">
  <strong>Aplicación fullstack MERN completamente dockerizada.</strong><br>
  Ejecuta todo el entorno de desarrollo con un solo comando.
</p>

---

</div>

## 📋 Tabla de Contenidos

- [🚀 Características](#-características)
- [📦 Requisitos Previos](#-requisitos-previos)
- [⚡ Inicio Rápido](#-inicio-rápido)
- [🌐 Acceso a la Aplicación](#-acceso-a-la-aplicación)
- [🏗️ Arquitectura](#️-arquitectura)
- [📁 Estructura del Proyecto](#-estructura-del-proyecto)
- [🛠️ Comandos Útiles](#️-comandos-útiles)

---

## 🚀 Características

- ✅ **Entorno completamente dockerizado** - Sin necesidad de instalar dependencias localmente
- ✅ **Hot Reload** - Cambios en tiempo real durante el desarrollo
- ✅ **Base de datos persistente** - MongoDB con volúmenes Docker
- ✅ **Proxy inverso** - Nginx para servir el frontend
- ✅ **API RESTful** - Backend con Express.js
- ✅ **Un solo comando** - Levanta todo el stack con `docker compose up`

---

## 📦 Requisitos Previos

Antes de comenzar, asegúrate de tener instalado:

| Herramienta | Descripción |
|-------------|-------------|
| [Docker Desktop](https://www.docker.com/products/docker-desktop/) | Incluye Docker Engine y Docker Compose |

> 💡 **Nota:** Docker Desktop está disponible para Windows, macOS y Linux.

---

## ⚡ Inicio Rápido

### 1️⃣ Clonar el repositorio

```bash
git clone https://github.com/TU-USUARIO/Proyecto-Docker.git
cd ProyectoDocker
```

### 2️⃣ Ejecutar el proyecto

```bash
docker compose up --build
```

> Este comando:
> - 🔨 Construye las imágenes del backend y frontend
> - 📥 Descarga MongoDB si no está disponible
> - 🚀 Levanta todos los servicios automáticamente

### 3️⃣ ¡Listo!

La aplicación estará corriendo en tu máquina local.

---

## 🌐 Acceso a la Aplicación

| Servicio | URL | Descripción |
|----------|-----|-------------|
| 🖥️ **Frontend** | [http://localhost:3000](http://localhost:3000) | Aplicación React |
| 🔌 **Backend API** | [http://localhost:5000/items](http://localhost:5000/items) | API REST con Express |
| 🗄️ **MongoDB** | `mongodb://localhost:27017` | Base de datos |

---

## 🏗️ Arquitectura

```
┌─────────────────────────────────────────────────────────────┐
│                        DOCKER NETWORK                        │
│                                                              │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐  │
│  │              │    │              │    │              │   │
│  │    NGINX     │───▶│   EXPRESS    │───▶│   MONGODB    │   │
│  │   (React)    │    │   (API)      │    │   (Database) │   │
│  │              │    │              │    │              │   │
│  │  Port: 3000  │    │  Port: 5000  │    │  Port: 27017 │   │
│  └──────────────┘    └──────────────┘    └──────────────┘   │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 📁 Estructura del Proyecto

```
ProyectoDocker/
├── 📂 backend/
│   ├── 📄 Dockerfile
│   ├── 📄 package.json
│   └── 📄 server.js
├── 📂 frontend/
│   ├── 📂 src/
│   ├── 📄 Dockerfile
│   ├── 📄 nginx.conf
│   └── 📄 package.json
├── 📄 docker-compose.yml
└── 📄 README.md
```

---

## 🛠️ Comandos Útiles

| Comando | Descripción |
|---------|-------------|
| `docker compose up --build` | Construir e iniciar todos los servicios |
| `docker compose up -d` | Iniciar en modo detached (background) |
| `docker compose down` | Detener y eliminar contenedores |
| `docker compose logs -f` | Ver logs en tiempo real |
| `docker compose ps` | Ver estado de los contenedores |
| `docker compose restart` | Reiniciar todos los servicios |

### Comandos específicos por servicio

```bash
# Ver logs del backend
docker compose logs -f backend

# Reiniciar solo el frontend
docker compose restart frontend

# Acceder al shell de MongoDB
docker compose exec mongodb mongosh
```

<div align="center">

**⭐ Si este proyecto te fue útil, considera darle una estrella ⭐**

Hecho con ❤️ y mucho ☕

</div>
