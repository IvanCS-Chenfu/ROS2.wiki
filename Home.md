<a id="inicio"></a>

# 🤖 ROS 2

> Wiki de **ROS 2 Iron Irwini sobre Ubuntu 22.04** orientada a aprender desde los fundamentos hasta la construcción, configuración, comunicación, lanzamiento, inspección y transformación de un sistema robótico distribuido.

> [!WARNING]
> **ROS 2 Iron Irwini está EOL.** Iron fue una distribución de soporte estándar y su soporte terminó en 2024. Esta wiki mantiene **Iron + Ubuntu 22.04** deliberadamente porque es el entorno de referencia del proyecto; no debe interpretarse como recomendación para iniciar un proyecto nuevo en 2026.

> **TODO — elemento visual destacado:** añadir una captura o GIF del futuro robot móvil diferencial ejecutándose en Gazebo y siendo inspeccionado desde ROS 2/RViz cuando el Proyecto Final sea desarrollado.

---

## 🧭 Qué encontrarás en esta wiki

La documentación está organizada para que el lector pueda pasar de una instalación vacía a entender cómo se construye un sistema ROS 2 completo:

- 📦 **Primeros pasos:** instalación, entorno, workspaces, paquetes y construcción.
- 🧠 **Arquitectura:** nodos, ROS Graph e interfaces.
- 📡 **Comunicación:** topics, QoS, services y actions.
- ⚙️ **Configuración y ejecución:** parámetros, YAML, namespaces, remapping y Launch.
- 🔎 **Inspección:** CLI, RQt, rosbag2, `ros2 doctor`, discovery y diagnóstico.
- 🧭 **Transformaciones:** TF2 y conexión con la teoría matemática de transformaciones.
- 🚀 **Proyecto Final:** diseño de un futuro robot diferencial en Gazebo que integrará gran parte de la disciplina, sin implementarlo todavía.

---

## 📚 Explorar la wiki

### 📦 Primeros pasos

| Hoja | Qué encontrarás | Nivel | Enlace |
|---|---|---|---|
| Introducción a ROS 2 | Arquitectura general, ROS Graph, RMW/DDS y modelo mental de la disciplina | Básico | [Abrir →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Introduccion-a-ROS2) |
| Instalación | Iron + Ubuntu 22.04, entorno, herramientas y validación | Básico | [Abrir →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Instalacion) |
| Workspace y Paquete | underlay/overlay, `colcon`, `ament`, paquetes y dependencias | Básico | [Abrir →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete) |

### 🧠 Arquitectura

| Hoja | Qué encontrarás | Nivel | Enlace |
|---|---|---|---|
| Nodos | ciclo de vida básico, nombres, callbacks, executors, timers y logging | Básico–Intermedio | [Abrir →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos) |
| Interfaces y Tipos de Datos | `.msg`, `.srv`, `.action`, interfaces estándar y personalizadas | Básico–Intermedio | [Abrir →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos) |

### 📡 Comunicación

| Hoja | Qué encontrarás | Nivel | Enlace |
|---|---|---|---|
| Comunicación en ROS 2 | Topics, Publisher/Subscriber, QoS, Services, Actions y criterios de diseño | Básico–Avanzado | [Abrir →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2) |

### ⚙️ Configuración y ejecución

| Hoja | Qué encontrarás | Nivel | Enlace |
|---|---|---|---|
| Parámetros | declaración, lectura, YAML, callbacks y uso desde Launch | Intermedio | [Abrir →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Par%C3%A1metros) |
| Archivo Launch | Python/XML, substitutions, remapping, namespaces, includes, eventos y composición | Intermedio | [Abrir →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch) |

### 🔎 Herramientas y transformaciones

| Hoja | Qué encontrarás | Nivel | Enlace |
|---|---|---|---|
| Herramientas e Inspección | CLI, RQt, rosbag2, `ros2 doctor`, discovery y metodología de depuración | Básico–Intermedio | [Abrir →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion) |
| TF2 | frames, árbol TF, broadcasters, listeners, buffer y tiempo | Intermedio | [Abrir →](https://github.com/IvanCS-Chenfu/ROS2/wiki/TF2) |

### 🚀 Proyectos

| Hoja | Qué encontrarás | Nivel | Enlace |
|---|---|---|---|
| Proyecto Final | diseño del futuro robot diferencial ROS 2 + Gazebo y mapa de conceptos integrados | Avanzado | [Abrir →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Proyecto-Final) |

---

## 🧠 Mapa de la wiki

```mermaid
flowchart LR
    R["ROS 2"]
    I["Introducción"]
    INS["Instalación"]
    W["Workspace y paquetes"]
    N["Nodos"]
    D["Interfaces"]
    C["Comunicación"]
    P["Parámetros"]
    L["Launch"]
    H["Herramientas"]
    T["TF2"]
    PF["Proyecto Final"]
    GZ["Gazebo"]
    MM["Matrices de Transformación"]

    R --> I --> INS --> W --> N --> D --> C
    C --> P --> L --> H --> T
    W --> PF
    N --> PF
    D --> PF
    C --> PF
    P --> PF
    L --> PF
    H --> PF
    T --> PF
    GZ --> PF
    MM --> T

    click I "https://github.com/IvanCS-Chenfu/ROS2/wiki/Introduccion-a-ROS2" "Abrir Introducción"
    click INS "https://github.com/IvanCS-Chenfu/ROS2/wiki/Instalacion" "Abrir Instalación"
    click W "https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete" "Abrir Workspace y Paquete"
    click N "https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos" "Abrir Nodos"
    click D "https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos" "Abrir Interfaces"
    click C "https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2" "Abrir Comunicación"
    click P "https://github.com/IvanCS-Chenfu/ROS2/wiki/Par%C3%A1metros" "Abrir Parámetros"
    click L "https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch" "Abrir Launch"
    click H "https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion" "Abrir Herramientas"
    click T "https://github.com/IvanCS-Chenfu/ROS2/wiki/TF2" "Abrir TF2"
    click PF "https://github.com/IvanCS-Chenfu/ROS2/wiki/Proyecto-Final" "Abrir Proyecto Final"
    click GZ "https://github.com/IvanCS-Chenfu/Gazebo/wiki" "Abrir Gazebo"
    click MM "https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n" "Abrir Matrices de Transformación"
```

El índice anterior responde **qué hojas existen**; este mapa muestra **cómo dependen unas de otras** y cómo confluyen en el futuro proyecto integrador.

---

## 🚀 Proyecto Final

### Robot móvil diferencial ROS 2 + Gazebo

El Proyecto Final **no se implementa en esta versión de la wiki**. Su función actual es definir una meta integradora que permita orientar ejemplos, conexiones y futuras ampliaciones.

El sistema previsto utilizará, cuando se desarrolle:

- un robot móvil diferencial simulado en Gazebo;
- nodos propios en C++ y/o Python;
- topics de sensores y comandos;
- QoS escogido conscientemente;
- al menos un servicio;
- al menos una acción con feedback y cancelación;
- parámetros cargados desde YAML;
- uno o varios launch files;
- TF2 entre `map`, `odom`, `base_link` y sensores;
- herramientas de inspección, grabación y diagnóstico.

[📘 Ver diseño del Proyecto Final →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Proyecto-Final)

---

<a id="ruta-aprendizaje"></a>

## 🛣️ Cómo recorrer esta wiki

```mermaid
flowchart LR
    A["Introducción"] --> B["Instalación"] --> C["Workspace"] --> D["Nodos"] --> E["Interfaces"] --> F["Comunicación"] --> G["Parámetros"] --> H["Launch"] --> I["Herramientas"] --> J["TF2"] --> K["Proyecto Final"]

    click A "https://github.com/IvanCS-Chenfu/ROS2/wiki/Introduccion-a-ROS2" "Empezar"
    click B "https://github.com/IvanCS-Chenfu/ROS2/wiki/Instalacion" "Instalación"
    click C "https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete" "Workspace"
    click D "https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos" "Nodos"
    click E "https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos" "Interfaces"
    click F "https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2" "Comunicación"
    click G "https://github.com/IvanCS-Chenfu/ROS2/wiki/Par%C3%A1metros" "Parámetros"
    click H "https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch" "Launch"
    click I "https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion" "Herramientas"
    click J "https://github.com/IvanCS-Chenfu/ROS2/wiki/TF2" "TF2"
    click K "https://github.com/IvanCS-Chenfu/ROS2/wiki/Proyecto-Final" "Proyecto Final"
```

La ruta es recomendada, no obligatoria. Un lector que ya conozca ROS 2 puede entrar directamente en una hoja concreta y utilizar su ficha rápida, requisitos, índice, mapas y conexiones.

---

## 🌐 Conexiones con otras wikis

```mermaid
flowchart LR
    R["ROS 2"]
    G["Gazebo"]
    M["Métodos Matemáticos"]
    P["Programación"]
    V["Visión por Computador"]
    MR["Robot Manipulador"]

    R --> G
    R --> M
    R --> P
    R --> V
    R --> MR

    click G "https://github.com/IvanCS-Chenfu/Gazebo/wiki" "Abrir Gazebo"
    click M "https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki" "Abrir Métodos Matemáticos"
    click P "https://github.com/IvanCS-Chenfu/Programacion/wiki" "Abrir Programación"
    click V "https://github.com/IvanCS-Chenfu/OpenCV/wiki" "Abrir Visión por Computador"
    click MR "https://github.com/IvanCS-Chenfu/Manipulator-Robot/wiki" "Abrir Robot Manipulador"
```

| Wiki | Relación con ROS 2 |
|---|---|
| [Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki) | Simulación del robot, sensores, actuadores y futuro Proyecto Final |
| [Métodos Matemáticos](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki) | Base matemática de transformaciones, rotaciones y geometría empleada por TF2 |
| [Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki) | C++, Python y Linux necesarios para implementar nodos y herramientas |
| [Visión por Computador](https://github.com/IvanCS-Chenfu/OpenCV/wiki) | Integración de cámaras y algoritmos de percepción mediante nodos ROS 2 |
| [Robot Manipulador](https://github.com/IvanCS-Chenfu/Manipulator-Robot/wiki) | Aplicación de comunicación, TF2, control y simulación a manipuladores |

---

## 🔗 Accesos rápidos

- 📚 [Empezar por Introducción a ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki/Introduccion-a-ROS2)
- 🛣️ [Seguir la ruta de aprendizaje](#ruta-aprendizaje)
- 🚀 [Ver el diseño del Proyecto Final](https://github.com/IvanCS-Chenfu/ROS2/wiki/Proyecto-Final)
- 🏠 [Volver a la Wiki Principal](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
