# 🚀 Torneo Mexicano de Robótica (TMR) 2027 · Campus Puebla

¡Bienvenidos a la organización oficial de desarrollo de software e ingeniería mecatrónica del **Tecnológico de Monterrey, Campus Puebla**, para el **TMR 2027**! Este espacio centraliza nuestros esfuerzos algorítmicos, entornos de simulación y arquitecturas de control basados en el ecosistema **ROS 2** y la filosofía *"Software First"*.

Nuestros desarrollos se consolidan en gemelos digitales realistas antes de realizar despliegues físicos en plataformas embebidas y robóticas, garantizando la robustez científica y competitiva de nuestras delegaciones.

---

## 🏛️ Estructura de Competencia (Canales y Categorías)

La organización se divide en dos grandes frentes técnicos enfocados en resolver los desafíos de autonomía, percepción y control dictados por la Federación Mexicana de Robótica (FMR):

### 🌕 1. Apex: Rover Lunar (`🌕-apex-rover-lunar`)
Enfocado en la exploración planetaria autónoma y la recolección de muestras minerales en terrenos no estructurados.
*   **Enfoque Técnico:** SLAM 3D, mapas de elevación local, odometría a ciegas (*dead reckoning*) e inferencia de intenciones.
*   **Plataformas de Validación:** Entornos virtuales dinámicos en Gazebo y pruebas de software físicas empleando la plataforma **Interbotix LoCoBot** (base móvil Kobuki, cámara Intel RealSense y brazo WX250s de 6-DOF).

### 🚗 2. Categoría AutoModelCar (`🚗-automodelcar`)
Dedicado al desarrollo y programación integral de vehículos autónomos a escala 1:10 que emulan las condiciones de operación de un vehículo real.
*   **Enfoque Técnico:** Percepción semántica basada en Deep Learning para reconocimiento de señales de tránsito (como STOP) y cruces peatonales; control dinámico de carril con señalización obligatoria de direccionales; maniobras de rebase reactivo; y planificación local para estacionamiento autónomo en batería.
*   **Plataformas de Validación:** Pista virtual de $12\times8$ m en Gazebo y despliegue a bordo de vehículos autónomos con servovisión y procesamiento local embebido.

### 🏖️ 3. Robots Limpiadores de Playa (`🏖️-robots-limpiadores-de-playa`)
Dedicado al diseño, manufactura y control de un robot de servicio autónomo para recolección y clasificación ecológica de residuos en entornos naturales.
* **Enfoque Técnico:** Detección y clasificación visual de latas de 355 ml (inorgánicas vs. orgánicas con franja amarilla) bajo iluminación solar directa variable; navegación y tracción sobre arena irregular con montículos de hasta 10 cm sin sufrir atascos; delimitación perimetral para evitar la franja del "mar"; y evasión estricta de obstáculos humanos (maniquí).
* **Plataformas de Validación:** Escenario virtual de isla tropical ($11\times5\text{ m}$ de arena sobre lona de $12\times6\text{ m}$) en Gazebo y prototipo físico contenido en $50\times50\times50\text{ cm}$ con procesamiento 100% a bordo.

---

## 📂 Mapa del Repositorio de Código

Para mantener el orden y la confidencialidad de las estrategias antes de la competencia, el código se distribuye bajo la siguiente arquitectura:

| Repositorio | Visibilidad | Descripción |
| :--- | :---: | :--- |
| [🔬 tmr-gazebo-worlds](https://github.com/TMR-2027-Campus-Puebla/tmr-gazebo-worlds) | `Public` 🔓 | Modelos 3D y entornos `.sdf` de simulación (Arena lunar y pista de asfalto de $12\times8$ m). |
| [🔒 rover-lunar-core](https://github.com/TMR-2027-Campus-Puebla/rover-lunar-core) | `Private` 🔒 | Workspace de ROS 2 propietario con la lógica de navegación, mapeo y cinemática del brazo para el Rover. |
| [🔒 automodelcar-core](https://github.com/TMR-2027-Campus-Puebla/automodelcar-core) | `Private` 🔒 | Workspace de ROS 2 con los nodos de visión artificial, control dinámico de trayectorias y estacionamiento inteligente. |
| [🔒 beach-cleaner-core](https://github.com/TMR-2027-Campus-Puebla/beach-cleaner-core) | `Private` 🔒 | Workspace de ROS 2 con algoritmos de visión adaptativa, evasión del maniquí, tracción en arena y clasificación de residuos. |
> ⚠️ *Nota: Los repositorios marcados como `Private` se abrirán al público general (Open Source) bajo licencia académica unos días antes de comenzar el torneo nacional.*

---

## 🛠️ Stack Tecnológico Común

Para asegurar la interoperabilidad de nuestro software, todos los equipos desarrollan bajo un entorno estandarizado:

$$\text{Ubuntu 22.04/24.04 LTS} \longrightarrow \text{ROS 2 Humble Hawksbill/Jazzy Jalisco} \longrightarrow \text{Gazebo Ignition Fortress / Harmonic}$$

*   **Lenguajes principales:** ![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=flat-square&logo=c%2B%2B&logoColor=white) ![Python](https://img.shields.io/badge/python-3670A0?style=flat-square&logo=python&logoColor=ffdd54)
*   **Middleware & Control:** ![ROS 2](https://img.shields.io/badge/ros2-%230A0A0A.svg?style=flat-square&logo=ros&logoColor=white) ![Linux](https://img.shields.io/badge/linux-%23FCC624.svg?style=flat-square&logo=linux&logoColor=black)
*   **Visión & Simulación:** ![OpenCV](https://img.shields.io/badge/opencv-%23white.svg?style=flat-square&logo=opencv&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=flat-square&logo=PyTorch&logoColor=white)
*   **Gestión de Entornos:** ![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=flat-square&logo=docker&logoColor=white)

---

## 👥 Gobernanza y Equipos Académicos

El acceso y los permisos de edición dentro de los repositorios de esta organización se gestionan jerárquicamente mediante **GitHub Teams**:

*   **`Claustro-Mentores`:** Profesores, mentores e investigadores del Tec de Monterrey. Administran la organización y auditan los *Pull Requests*.
*   **`Equipo-Rover-Lunar`:** Desarrolladores asignados a la categoría de exploración espacial.
*   **`Equipo-AutoModelCar`:** Desarrolladores asignados a la categoría de conducción autónoma escala 1:10.
*   **`Equipo-Beach-Cleaner`:** Desarrolladores asignados a la vertical de robots limpiadores de playa (mecánica, percepción y control).
*   **`Todos-Alumnos`:** Comunidad general de estudiantes con accesos de lectura mutua para potenciar la transferencia de conocimiento interna antes de la liberación pública del código.

---
🔬 *Desarrollado con el respaldo del Laboratorio HARMONI (Human-centered Automation, Robotics, Mechatronics, and Neuro-Informatics) · Tecnológico de Monterrey, Campus Puebla.*
