# Forsis 2.0 🚀

Sistema integral para la gestión operativa, administrativa y financiera de Forsis.

---

## 🧠 Descripción

Forsis 2.0 es una reconstrucción completa del sistema SICRET, con una arquitectura modular, escalable y mantenible.

---

## 🧱 Stack Tecnológico

- PHP 8.2 (Backend)
- Nginx (Servidor web)
- MariaDB (Base de datos)
- Docker (Entorno de desarrollo y producción)

---

## 📁 Estructura del Proyecto


forsis/
├── app/
├── config/
├── public/
├── resources/
├── routes/
├── storage/
├── database/
├── docker/
├── .env
├── docker-compose.yml
└── README.md


---

## ⚙️ Requisitos

- Docker
- Docker Compose

---

## 🚀 Levantar entorno de desarrollo

```bash
docker-compose up -d --build

Acceder en:
http://localhost:8000

🔐 Variables de entorno

Archivo .env:

APP_ENV=local
APP_DEBUG=true

DB_HOST=db
DB_NAME=forsis
DB_USER=root
DB_PASS=root
🧪 Estado del proyecto

🚧 En desarrollo — fase de arquitectura

👨‍💻 Autor

Cesar Luis Soto Gonzalez