# 🏓 GUILLE vs BEER — Pong Multijugador en Tiempo Real

Videojuego web multijugador en tiempo real inspirado en Pong, mezclando la jugabilidad clásica con estética retro arcade de los 80s, visuales synthwave/vaporwave y humor argentino.

El proyecto está diseñado para funcionar en un entorno local y listo para ser desplegado directamente en producción sin modificaciones importantes.

---

## 🚀 Requisitos Técnicos Obligatorios

* **Frontend:** React + Vite + TypeScript
* **Backend:** Node.js + Express
* **Networking:** Socket.IO (WebSockets bidireccionales en tiempo real)
* **Arquitectura:** Servidor autoritativo (el servidor calcula la física, el movimiento de la pelota, las colisiones y el marcador; los clientes solo envían inputs de teclado).

---

## 🎨 Características Estéticas

* **Fondo Star Nest Shader:** Animación continua en tiempo real renderizada mediante un fragment shader WebGL ("Kali Star Nest"). El fondo se encuentra sutilmente oscurecido para no perjudicar la jugabilidad.
* **Filtros Retro:** Capa visual CRT que añade scanlines, viñeta, aberración cromática suave y ruido analógico analógico (efecto VHS).
* **Sprites Personalizados:** 
  * Jugador 1 (Paleta izquierda): Cara de Guille Aquino (`guille.png`).
  * Jugador 2 (Paleta derecha): Cerveza fría (`beer.png`).
* **Marcador Synthwave:** Visible de forma permanente, usando tipografía pixel art de 8 bits y efecto neón (glow).

---

## 🕹️ Controles

| Jugador | Teclas |
| :--- | :--- |
| **Jugador 1 (Guille - Izquierda)** | `W` (Arriba) / `S` (Abajo) |
| **Jugador 2 (Beer - Derecha)** | `ArrowUp` (Arriba) / `ArrowDown` (Abajo) |

---

## ⚙️ Flujo del Juego y Mecánicas

1. **Creación de Sala:** Un jugador hace clic en "Crear Sala". Se genera un código único de 6 caracteres (ej. `/room/ABC123`).
2. **Acceso:** El primer jugador comparte el enlace. El segundo jugador ingresa mediante la URL o escribiendo el código en el lobby.
3. **Inicio:** Una vez que ambos jugadores están en la sala, se reproduce el jingle retro y comienza una cuenta regresiva de 3 segundos antes del saque.
4. **Velocidad Incremental:** Con cada rebote en las paletas, la velocidad de la pelota aumenta ligeramente para añadir dinamismo, hasta un máximo predefinido.
5. **Goles:**
   * Gol de Guille: Reproduce `yeyeye.mp3`, muestra "YE YE YE" en grande y hace un destello cian en la pantalla.
   * Gol de Beer: Reproduce `beer-time.mp3`, muestra "IT'S BEER TIME" en grande y hace un destello dorado en la pantalla.
6. **Victoria:** Partida a **3 goles**. Al llegar a 3, la simulación se detiene, el fondo se oscurece y se hace un zoom dramático sobre el sprite del ganador en el centro, junto con el texto "GANASTE" / "PERDISTE" y estadísticas detalladas.
7. **Estadísticas Finales:** Muestra el ganador, duración total de la partida, número de rebotes totales y el marcador final.
8. **Rematch:** Botón de revancha. La partida se reinicia cuando **ambos** jugadores lo aceptan.

---

## 💻 Instalación y Ejecución Local

### 1. Clonar o descargar el repositorio
Asegúrate de que la carpeta del proyecto contenga la siguiente estructura:
```
Clase 3 Pong/
├── client/          # Frontend React + Vite
├── server/          # Backend Node.js + Express + Socket.IO
├── shared/          # Interfaces TypeScript y constantes compartidas
├── assets/          # Sprites y sonidos del juego
├── package.json     # Configuración y postinstall hooks globales
└── README.md
```

### 2. Instalar todas las dependencias
Desde la raíz del proyecto (`Clase 3 Pong/`), ejecuta:
```bash
npm install
```
*Nota: Gracias al hook `postinstall` configurado en el `package.json` raíz, este comando instalará automáticamente todas las dependencias de desarrollo e implementación tanto en el servidor como en el cliente.*

### 3. Iniciar el entorno de desarrollo
Para levantar concurrentemente el servidor de desarrollo del backend y el cliente Vite, ejecuta:
```bash
npm run dev
```

* **Cliente:** [http://localhost:5173](http://localhost:5173)
* **Servidor backend:** [http://localhost:3001](http://localhost:3001)

Abriendo dos pestañas en [http://localhost:5173](http://localhost:5173) podrás probar el flujo multijugador local de forma completa.

---

## 🧪 Pruebas y Compilación para Producción

Para compilar el proyecto a código listo para producción (TypeScript compilado a JavaScript nativo y frontend empaquetado por Vite), ejecuta:
```bash
npm run build
```
Esto creará las carpetas `dist/` tanto en el cliente como en el servidor. Luego, puedes iniciar el servidor en producción con:
```bash
npm start
```

---

## 📁 Arquitectura de Código

* **`/shared`:** Centraliza las constantes del juego (dimensiones del canvas, velocidad de la pelota, incrementos, tiempo de retraso) y los tipos TypeScript que manejan tanto el cliente como el servidor. Evita desincronizaciones físicas.
* **`/server`:** Servidor autoritativo de físicas a 60 FPS (ticks cada 16.6ms). Valida colisiones usando AABB (Bounding Box) y actualiza el estado del juego para transmitirlo a través de Socket.IO.
* **`/client`:** React SPA con rendering fluido en Canvas 2D enlazado al `requestAnimationFrame` del navegador. Sistema sintetizador Web Audio API para reproducir efectos de rebote, inicio y victoria sin requerir dependencias pesadas.
