# 🌐 Guía de Despliegue en Producción — Guille vs Beer

Esta guía contiene instrucciones paso a paso para desplegar el videojuego en internet en plataformas PaaS modernas (Render, Railway, Fly.io) o mediante Docker.

---

## 🏗️ Cómo Funciona en Producción

El servidor Node.js Express está configurado para servir dos cosas en un solo puerto en el entorno de producción:
1. **API y WebSockets:** Escucha las conexiones de Socket.IO.
2. **Archivos Estáticos:** Sirve el frontend compilado en la carpeta `client/dist` y los recursos multimedia de `assets/`.

Esto significa que **solo necesitas desplegar el backend (servidor)** y este se encargará de servir el frontend automáticamente.

---

## ⚙️ Variables de Entorno

Configura las siguientes variables en tu plataforma de hosting:

* `NODE_ENV`: `production`
* `PORT`: `3001` (o el puerto asignado automáticamente por el servicio de hosting)

---

## 🚀 Despliegue en Plataformas PaaS

### Opción A: Render.com
1. Crea un **Web Service** y conéctalo a tu repositorio de GitHub.
2. Configura los siguientes parámetros:
   * **Runtime:** `Node`
   * **Build Command:** `npm install && npm run build`
   * **Start Command:** `npm start`
3. Agrega la variable de entorno `NODE_ENV=production`.
4. Render expondrá una URL HTTPS (ej. `https://guille-vs-beer.onrender.com`).

### Opción B: Railway.app
1. Crea un nuevo proyecto en Railway y selecciona **Deploy from GitHub repo**.
2. Railway detectará el `package.json` raíz y configurará los scripts automáticamente.
3. Asegúrate de configurar los comandos en las configuraciones del servicio si es necesario:
   * **Build Command:** `npm install && npm run build`
   * **Start Command:** `npm start`
4. Agrega la variable de entorno `NODE_ENV=production`.
5. Genera un dominio público en la pestaña **Settings** del servicio.

---

## 🐳 Despliegue con Docker

El proyecto cuenta con compatibilidad total con contenedores. Puedes crear una imagen Docker utilizando el siguiente archivo de configuración:

### `Dockerfile`
Crea un archivo llamado `Dockerfile` en la raíz del proyecto (`Clase 3 Pong/`):

```dockerfile
# 1. Usar una imagen oficial de Node.js
FROM node:20-alpine

# 2. Definir el directorio de trabajo
WORKDIR /usr/src/app

# 3. Copiar los descriptores de dependencias y código fuente
COPY package*.json ./
COPY client/package*.json ./client/
COPY server/package*.json ./server/

# 4. Instalar dependencias en el workspace
COPY . .
RUN npm install
RUN npm run build

# 5. Configurar el puerto y entorno
EXPOSE 3001
ENV NODE_ENV=production

# 6. Comando de inicio
CMD ["npm", "start"]
```

### Comandos para compilar y ejecutar localmente con Docker:
```bash
# Construir la imagen
docker build -t guille-vs-beer .

# Ejecutar el contenedor mapeando el puerto 3001
docker run -p 3001:3001 --env NODE_ENV=production guille-vs-beer
```
Luego, accede a [http://localhost:3001](http://localhost:3001) para jugar.
