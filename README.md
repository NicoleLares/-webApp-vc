# 🖐️ Control por Gestos

Sistema de reconocimiento de gestos en tiempo real utilizando visión por computadora para ejecutar comandos mediante movimientos de la mano frente a la cámara.

El proyecto está desarrollado con **HTML, CSS y JavaScript**, utilizando el modelo de detección de manos de MediaPipe.

---

## 📸 Descripción

Esta aplicación web permite controlar acciones mediante gestos detectados por la cámara.  
El sistema reconoce posiciones específicas de los dedos y las traduce en comandos como:

- Avanzar
- Retroceder
- Detener
- Girar 90°
- Girar 360°
- Vuelta derecha / izquierda

La interfaz tiene un estilo **Synthwave / Miami Vice**, con efectos neón y animaciones dinámicas.

---

## 🚀 Tecnologías Utilizadas

- HTML5
- CSS3 (estilo Synthwave personalizado)
- JavaScript (ES Modules)
- MediaPipe Tasks Vision
- Bootstrap 5.3

---

## 🎯 Gestos Disponibles

| Gesto | Acción Ejecutada |
|-------|-----------------|
| 👍 Pulgar arriba | Avanzar |
| 🤙 Shaka | Retroceder |
| ✋ Palma abierta | Detener |
| 👉 Índice derecha | Vuelta derecha |
| 👈 Índice izquierda | Vuelta izquierda |
| ✌ Dos dedos | 90° derecha / izquierda |
| 👌 OK | 360° derecha / izquierda |

---

## 🧠 Lógica del Sistema

El reconocimiento funciona mediante:

1. Detección de landmarks de la mano.
2. Evaluación de qué dedos están extendidos.
3. Confirmación del gesto durante un tiempo mínimo (`TIEMPO_CONFIRMACION`).
4. Aplicación de un sistema de cooldown para evitar repeticiones rápidas.
5. Suspensión automática tras inactividad.

### ⏱️ Parámetros configurables

```js
const TIEMPO_SUSPENSION = 5000;
const TIEMPO_CONFIRMACION = 600;
const TIEMPO_COOLDOWN = 1000;
```

---

## 📂 Estructura del Proyecto

```
📁 control-gestos/
│
├── index.html
├── styles.css
├── app.js
└── README.md
```

---

## ▶️ Cómo Ejecutarlo

1. Clona el repositorio:
   ```bash
   git clone https://github.com/tuusuario/control-gestos.git
   ```

2. Abre `index.html` en tu navegador.

3. Permite el acceso a la cámara cuando el navegador lo solicite.

⚠️ Importante:  
Debe ejecutarse en un entorno que permita acceso a cámara (recomendado usar un servidor local como Live Server).

---

## 🎨 Características Visuales

- Estilo retro-futurista Synthwave
- Efectos glow animados
- Tabla interactiva tipo HUD
- Diseño responsivo con Bootstrap
- Animación pulsante en el panel de video

---

## 🔮 Posibles Mejoras Futuras

- Integración con hardware (Arduino / ESP32 / Robot móvil)
- Control de videojuegos
- Modo entrenamiento de gestos personalizados
- Reconocimiento de ambas manos
- Panel de calibración

---

## 👩‍💻 Autora

Nicole Esparza Lares  
Proyecto 2026