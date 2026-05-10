# 🥽 Roadmap AR — De cero a Unity en 12 semanas

![Status](https://img.shields.io/badge/status-in%20progress-yellow)
![Level](https://img.shields.io/badge/level-beginner%20→%20intermediate-blue)
![Duration](https://img.shields.io/badge/duration-12%20weeks-orange)
![Effort](https://img.shields.io/badge/effort-4--8h%2Fweek-lightgrey)
![License](https://img.shields.io/badge/license-MIT-green)

> Roadmap personal para aprender Realidad Aumentada de forma progresiva: fundamentos en Python, despliegue rápido en Web AR y salto profesional a Unity. Cada fase termina con un proyecto entregable y grabable en vídeo. 🎬

---

## 📑 Tabla de contenidos

- [Filosofía](#-filosofía)
- [Stack por fase](#-stack-por-fase)
- [Fase 0 — Preparación](#-fase-0--preparación)
- [Fase 1 — Fundamentos con Python + OpenCV](#-fase-1--fundamentos-con-python--opencv-semanas-1-3)
- [Fase 2 — Web AR](#-fase-2--web-ar-semanas-4-6)
- [Fase 3 — Proyecto puente: AR para BIM](#-fase-3--proyecto-puente-ar-para-bim-semanas-7-8)
- [Fase 4 — Salto a Unity + AR Foundation](#-fase-4--salto-a-unity--ar-foundation-semanas-9-12)
- [Después de las 12 semanas](#-después-de-las-12-semanas)
- [Reglas del juego](#-reglas-del-juego)

---

## 🧭 Filosofía

**Fundamentos primero, herramientas después.** Sin entender qué es una matriz de proyección o una pose, Unity y AR.js son cajas negras. Con los fundamentos, son herramientas.

```
Python (entender) ──▶ Web (distribuir rápido) ──▶ Unity (liga profesional)
```

---

## 🛠️ Stack por fase

| Fase | Tecnología principal | Lenguaje | ¿Para qué? |
|------|---------------------|----------|------------|
| 0 | Setup | — | Entorno y conceptos |
| 1 | OpenCV + MediaPipe + moderngl | 🐍 Python | Fundamentos |
| 2 | A-Frame, MindAR, Three.js, WebXR | 🟨 JS/TS | Distribución rápida |
| 3 | IfcOpenShell + MindAR/WebXR | 🐍 Python + 🟨 JS | Proyecto profesional |
| 4 | Unity + AR Foundation | 🟦 C# | Liga profesional |

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-4.x-5C3EE8?logo=opencv&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-latest-00A4E4)
![Three.js](https://img.shields.io/badge/Three.js-r160+-000000?logo=three.js&logoColor=white)
![A-Frame](https://img.shields.io/badge/A--Frame-1.5+-EF2D5E)
![MindAR](https://img.shields.io/badge/MindAR-1.2+-FF6B6B)
![Unity](https://img.shields.io/badge/Unity-2022%20LTS-000000?logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-10-239120?logo=csharp&logoColor=white)

---

## 🏁 Fase 0 — Preparación

![Phase](https://img.shields.io/badge/phase-0-lightgrey)
![Duration](https://img.shields.io/badge/duration-1--2%20tardes-blue)
![Output](https://img.shields.io/badge/entregable-ninguno-lightgrey)

Antes de tocar código, deja el entorno listo y entiende cuatro conceptos.

### 📦 Instalar

- [ ] Python 3.11+ con `opencv-python`, `mediapipe`, `numpy`, `trimesh`, `pyopengl`
- [ ] Node 20+
- [ ] VS Code + extensiones Python y glTF Tools
- [ ] Imprimir marcadores ArUco `DICT_4X4_50` (IDs 0–5) en folios

```bash
pip install opencv-python opencv-contrib-python mediapipe numpy trimesh pyopengl pyrender moderngl
```

### 🧠 Conceptos a interiorizar (sin código)

1. 📐 **Matriz de proyección** — cómo un punto 3D se convierte en píxel.
2. 🎯 **Calibración de cámara** — parámetros intrínsecos (focal, distorsión).
3. 📍 **Pose estimation** — dado un objeto conocido, dónde está la cámara.
4. 🔄 **Sistemas de coordenadas** — world / camera / screen, Y-up vs Y-down.

📚 **Recurso único**: tutorial oficial de OpenCV *"Camera Calibration and 3D Reconstruction"*. Una hora.

---

## 🐍 Fase 1 — Fundamentos con Python + OpenCV (semanas 1-3)

![Phase](https://img.shields.io/badge/phase-1-3776AB)
![Duration](https://img.shields.io/badge/duration-3%20semanas-blue)
![Difficulty](https://img.shields.io/badge/difficulty-⭐⭐-yellow)

> ⚠️ **No saltes esta fase.** La tentación de irse directo a Unity es fuerte. Resístela. Sin esto, todo lo demás son cajas negras.

### 🗓️ Semana 1 — ArUco y pose estimation

- [ ] Detectar marcadores ArUco con la webcam y dibujar ejes (X rojo, Y verde, Z azul)
- [ ] Calibrar la webcam con un tablero de ajedrez
- [ ] Dibujar un cubo wireframe sobre el marcador con `cv2.projectPoints`

🎁 **Entregable:** script Python con cubo 3D pegado a marcador en tiempo real. Vídeo + repo.

### 🗓️ Semana 2 — Renderizado 3D real

- [ ] Cargar un `.obj` o `.glb` con `trimesh`
- [ ] Renderizarlo sobre el marcador con `moderngl` o `pyrender`
- [ ] Pelearse con la conversión pose OpenCV ↔ matriz view OpenGL 😤
- [ ] Añadir iluminación básica

🎁 **Entregable:** un modelo 3D con texturas anclado al marcador.

### 🗓️ Semana 3 — MediaPipe y tracking sin marcadores

- [ ] **Face Mesh** → 468 puntos faciales, pegar gafas o bigote 2D
- [ ] **Hands** → detectar dedos, pizarra AR con el índice
- [ ] 🎁 *Bonus*: face mesh + gafas 3D con moderngl

🎁 **Entregable:** filtro facial básico con dos modos (gafas + dibujo).

---

## 🌐 Fase 2 — Web AR (semanas 4-6)

![Phase](https://img.shields.io/badge/phase-2-F7DF1E)
![Duration](https://img.shields.io/badge/duration-3%20semanas-blue)
![Difficulty](https://img.shields.io/badge/difficulty-⭐⭐-yellow)

> 📱 Ahora algo que la gente puede abrir desde el móvil sin instalar nada.

### 🗓️ Semana 4 — A-Frame + AR.js

- [ ] "Hello cube" sobre marcador Hiro en el móvil
- [ ] Cargar un `.glb` desde Sketchfab
- [ ] Animaciones + sonido al detectar el marcador

🎁 **Entregable: Tarjeta de visita AR** 💼  
Marcador imprimible que muestra tu nombre flotando, modelo 3D y botón a LinkedIn. Deploy en GitHub Pages o Vercel.

### 🗓️ Semana 5 — MindAR con image tracking

- [ ] Saltar de marcadores feos a tracking de imágenes naturales
- [ ] Usar una foto cualquiera como marcador
- [ ] Combinar con Three.js para más control que A-Frame

🎁 **Entregable: Mini-tarot AR** 🔮  
Tres cartas físicas. Al apuntar a cada una, animación 3D del arcano + texto del significado.

### 🗓️ Semana 6 — WebXR + Three.js (sin marcador)

- [ ] **Hit testing** — detectar el suelo y colocar objetos con un tap
- [ ] **Anchors** — clavar objetos aunque muevas el móvil
- [ ] Solo Android Chrome, pero es el futuro real de la web AR

🎁 **Entregable: Visor de muebles** 🪑  
Tap → silla 3D a escala real, rotable y movible. IKEA cutre.

---

## 🏗️ Fase 3 — Proyecto puente: AR para BIM (semanas 7-8)

![Phase](https://img.shields.io/badge/phase-3-FF6B35)
![Duration](https://img.shields.io/badge/duration-2%20semanas-blue)
![Difficulty](https://img.shields.io/badge/difficulty-⭐⭐⭐-orange)
![Portfolio](https://img.shields.io/badge/portfolio-✅-success)

> 💼 Aquí coges todo lo aprendido y haces algo defendible profesionalmente.

### 🗓️ Semana 7 — IFC → glTF

- [ ] Instalar `IfcOpenShell` en Python
- [ ] Cargar un IFC de muestra (no uno de producción)
- [ ] Convertir a glTF optimizado, decimación de mallas si pesa
- [ ] Extraer metadatos por elemento (familia, propiedades) a JSON paralelo

### 🗓️ Semana 8 — Visor AR de modelos BIM

Elige una rama según hacia dónde quieras ir:

#### 🌐 Opción Web (más rápido)
MindAR + image tracking. Imprimes el plano de planta, lo apuntas, se levanta el modelo 3D encima. Tap sobre un elemento → propiedades.

#### 📱 Opción Móvil (más potente)
WebXR + plane detection. Colocas el modelo en una mesa real y caminas alrededor.

🎁 **Entregable: Visor BIM AR** 🏢  
Vídeo grabado + repo público + README con arquitectura. Va al portfolio y se enseña en el trabajo.

---

## 🎮 Fase 4 — Salto a Unity + AR Foundation (semanas 9-12)

![Phase](https://img.shields.io/badge/phase-4-000000)
![Duration](https://img.shields.io/badge/duration-4%20semanas-blue)
![Difficulty](https://img.shields.io/badge/difficulty-⭐⭐⭐⭐-red)
![Industry](https://img.shields.io/badge/industry-standard-success)

> 🚀 Liga profesional. Curva más alta pero ya tienes los conceptos.

### 🗓️ Semana 9 — Unity desde cero

- [ ] Instalar Unity Hub + Unity 2022 LTS o superior
- [ ] GameObjects, Components, Inspector, Prefabs, Scenes
- [ ] Tutorial *"Roll a ball"* para soltarse
- [ ] C# ya lo sabes ✅

### 🗓️ Semana 10 — AR Foundation

- [ ] Paquete AR Foundation + ARCore XR Plugin (Android) / ARKit (iOS)
- [ ] Plane detection sample
- [ ] Tap to place sample
- [ ] Image tracking sample
- [ ] Conectar el móvil y compilar (paciencia con firmas, permisos, gradle 😅)

### 🗓️ Semanas 11-12 — Proyecto final

Elige uno:

| Proyecto | Descripción | Vibe |
|----------|-------------|------|
| 🗺️ **Caza del tesoro por Sevilla** | AR Foundation + GPS. 5 puntos en el mapa, en cada uno un objeto 3D que recoger | Jugable |
| 🏢 **Visor BIM nativo** | Versión Unity de la Fase 3. Carga glTF en runtime, image tracking, UI con propiedades | Profesional |
| 🛋️ **Probador AR** | Plane detection + catálogo de 5 modelos a escala real | Compartible |

🎁 **Entregable final:** APK instalable + vídeo demo + repo limpio.

---

## 🚀 Después de las 12 semanas

Si has llegado, ya no eres principiante. Direcciones posibles:

- 🎮 **Unity avanzado** — shaders, oclusión real con depth API, multiplayer AR (Photon, Netcode)
- 🥽 **Vision Pro / Quest** — visionOS con Swift+RealityKit, Quest con Unity
- 🤖 **Computer Vision avanzada** — entrenar modelos propios de detección
- ✨ **Gaussian Splatting / NeRF** — capturar escenas reales en 3D (frontera actual)
- 🌐 **WebGPU** — cuando madure, comerá parte de lo que hoy hace Unity en web

---

## 📏 Reglas del juego

> Estas reglas hacen la diferencia entre terminar y abandonar.

1. 🎬 **Cada fase termina con algo grabable en vídeo.** Si no puedes enseñarlo, no cuenta.
2. 📂 **Repo público desde el día 1.** Aunque sea cutre. Commits pequeños.
3. 🚫 **No saltes la Fase 1.** Sin fundamentos de OpenCV, en Unity todo son cajas negras.
4. 🎨 **No persigas la perfección visual.** Modelos feos de Sketchfab gratis están bien. Lo importante es el sistema.
5. ⏱️ **Si algo no funciona en 30 minutos → busca.** Stack Overflow e issues de GitHub son tus amigos.

---

## 📊 Progreso

![Progress](https://img.shields.io/badge/progress-0%25-red)

- [ ] Fase 0 — Preparación
- [ ] Fase 1 — Python + OpenCV
- [ ] Fase 2 — Web AR
- [ ] Fase 3 — Visor BIM AR
- [ ] Fase 4 — Unity + AR Foundation

---

## 📝 Licencia

MIT — haz con esto lo que quieras.

---

<p align="center">
  <i>Made with ☕ and 🥽 in Sevilla</i>
</p>