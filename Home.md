<a id="inicio"></a>

# ROS 2

> Guía progresiva de **ROS 2 Iron Irwini sobre Ubuntu 22.04**, orientada a comprender cómo se estructura, comunica, configura y depura un sistema robótico con ROS 2. La programación en C++, Python y Linux se explica solo cuando es imprescindible para entender ROS 2 y se deriva a las wikis de programación cuando corresponde.

> [!WARNING]
> **ROS 2 Iron Irwini alcanzó su fin de vida (EOL) el 4 de diciembre de 2024.** Esta wiki lo utiliza deliberadamente porque es la distribución de referencia del proyecto. Los ejemplos y comandos principales están escritos para **Iron + Ubuntu 22.04**; no debe interpretarse como recomendación para un proyecto nuevo en 2026.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Disciplina | Robótica / Middleware robótico |
| Tema | ROS 2 |
| Distribución | Iron Irwini |
| Sistema operativo | Ubuntu 22.04 Jammy |
| Nivel | Introducción → Intermedio |
| Requisitos | Uso básico de terminal; lectura básica de código |
| Lenguajes usados | C++ (`rclcpp`), Python (`rclpy`), Bash, XML, YAML |
| Repositorio de ejemplos | [https://github.com/IvanCS-Chenfu/ROS2](https://github.com/IvanCS-Chenfu/ROS2) |
| Aplicaciones | Robots móviles, manipuladores, percepción, navegación, control, simulación |

---

## 🧭 Antes de leer esta wiki

No es necesario dominar C++, Python o Linux para comenzar ROS 2, pero algunos fragmentos utilizan conceptos de programación que **no se desarrollan aquí en profundidad**:

- [Python](https://github.com/IvanCS-Chenfu/Programacion/wiki/Python) — sintaxis, funciones, clases, objetos e imports.
- [C++](https://github.com/IvanCS-Chenfu/Programacion/wiki/Cpp) — clases, objetos, cabeceras, punteros inteligentes y STL.
- [Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux) — terminal, rutas, permisos, variables de entorno y Bash.

Cuando uno de esos conceptos sea necesario se dará una explicación de una o dos frases y se enlazará a la wiki correspondiente.

---

<a id="indice"></a>

## 📑 Índice general de ROS 2

1. [Instalación](https://github.com/IvanCS-Chenfu/ROS2/wiki/Instalacion)
2. [Workspace y Paquete](https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete)
3. [Nodos](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos)
4. [Interfaces y Tipos de Datos](https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos)
5. [Comunicación en ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2)
6. [Parámetros](https://github.com/IvanCS-Chenfu/ROS2/wiki/Par%C3%A1metros)
7. [Archivo Launch](https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch)
8. [Herramientas e Inspección](https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion)
9. [TF2](https://github.com/IvanCS-Chenfu/ROS2/wiki/TF2)

---

## 🧠 Mapa general de aprendizaje

```mermaid
flowchart LR
    R[ROS 2]
    I[1. Instalación]
    W[2. Workspace y Paquetes]
    N[3. Nodos]
    D[4. Interfaces y Datos]
    C[5. Comunicación]
    P[6. Parámetros]
    L[7. Launch]
    H[8. Herramientas]
    T[9. TF2]

    R --> I --> W --> N --> D --> C --> P --> L --> H --> T

    C --> Q[QoS]
    C --> TOP[Topics]
    C --> SRV[Services]
    C --> ACT[Actions]
    T --> M[Matrices de Transformación]

    click I "https://github.com/IvanCS-Chenfu/ROS2/wiki/Instalacion" "Ir a Instalación"
    click W "https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete" "Ir a Workspace y Paquete"
    click N "https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos" "Ir a Nodos"
    click D "https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos" "Ir a Interfaces"
    click C "https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2" "Ir a Comunicación"
    click P "https://github.com/IvanCS-Chenfu/ROS2/wiki/Par%C3%A1metros" "Ir a Parámetros"
    click L "https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch" "Ir a Launch"
    click H "https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion" "Ir a Herramientas"
    click T "https://github.com/IvanCS-Chenfu/ROS2/wiki/TF2" "Ir a TF2"
    click M "https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n" "Ir a Matrices de Transformación"
```

---

<a id="1-que-es-ros-2"></a>

# 1. ¿Qué es ROS 2?

## Bibliografía y enlaces de interés

- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/index.html) — Documentación oficial de la distribución usada en esta wiki.
- [ROS 2 Concepts](https://docs.ros.org/en/iron/Concepts.html) — Índice conceptual de la arquitectura y mecanismos de ROS 2.
- [ROS 2 design, architecture and uses](https://arxiv.org/abs/2211.07752) — Visión general de las decisiones de diseño y uso de ROS 2.

ROS 2 significa **Robot Operating System 2**, pero no es un sistema operativo en el sentido de Ubuntu o Windows. Es un conjunto de librerías, herramientas, convenciones y middleware que permite construir un robot como un sistema de componentes independientes que se comunican entre sí.

> **Idea clave:**  
> ROS 2 permite dividir un robot complejo en programas pequeños y especializados, conectarlos mediante interfaces conocidas y observar su estado durante la ejecución.

<a id="1-1-sistema-distribuido"></a>

## 1.1. Un robot como sistema distribuido

Un robot puede contener procesos separados para cámara, LiDAR, localización, planificación, control o interfaz de usuario. ROS 2 proporciona un **grafo de computación** donde esos procesos y sus mecanismos de comunicación pueden descubrirse y relacionarse.

```mermaid
flowchart LR
    CAM[Nodo cámara] -->|Image| VIS[Nodo percepción]
    LID[Nodo LiDAR] -->|LaserScan| LOC[Nodo localización]
    VIS --> PLAN[Nodo planificación]
    LOC --> PLAN
    PLAN -->|Twist| CTRL[Nodo control]
```

<a id="1-2-client-libraries"></a>

## 1.2. `rclcpp` y `rclpy`

ROS 2 puede utilizarse desde distintos lenguajes mediante **client libraries**. En esta wiki se trabajan principalmente:

| Lenguaje | Librería ROS 2 | Uso en el repositorio |
|---|---|---|
| C++ | `rclcpp` | `paquete_cpp/src/*.cpp` |
| Python | `rclpy` | `paquete_python/paquete_python/*.py` |

Los conceptos ROS 2 son los mismos: un publisher sigue siendo un publisher y un servicio sigue siendo un servicio. Lo que cambia es la sintaxis de la API.

<a id="1-3-rmw-dds"></a>

## 1.3. RMW y DDS: qué hay debajo

ROS 2 define una capa **RMW (ROS Middleware)** que permite utilizar diferentes implementaciones de middleware. Muchas distribuciones se apoyan en DDS para descubrimiento y transporte de datos.

Para empezar no es necesario aprender DDS. Lo importante es comprender que mecanismos como descubrimiento, transporte o políticas de **QoS** no dependen de un servidor maestro central como ocurría en ROS 1.

> **Más adelante:**  
> [Comunicación en ROS 2 → QoS](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2#3-quality-of-service-qos)

---

<a id="2-recorrido-recomendado"></a>

# 2. Recorrido recomendado

## Bibliografía y enlaces de interés

- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Tutorials.html) — Tutoriales oficiales organizados por dificultad.
- [ROS 2 Concepts — Iron](https://docs.ros.org/en/iron/Concepts.html) — Referencia conceptual para profundizar en cada mecanismo.

La wiki está ordenada para que cada hoja utilice conceptos de las anteriores:

1. **Instalación** prepara el entorno Iron.
2. **Workspace y Paquete** enseña dónde vive el software ROS 2 y cómo se construye.
3. **Nodos** introduce las unidades de ejecución.
4. **Interfaces** define la estructura de los datos que intercambian.
5. **Comunicación** conecta nodos mediante topics, services y actions.
6. **Parámetros** configura nodos sin recompilarlos.
7. **Launch** describe y arranca sistemas completos.
8. **Herramientas** permite inspeccionar y depurar lo anterior.
9. **TF2** aplica ROS 2 a sistemas de referencia, pieza fundamental de la robótica.

---

<a id="3-repositorio-de-ejemplos"></a>

# 3. Repositorio de ejemplos

## Bibliografía y enlaces de interés

- [Repositorio ROS2 del proyecto](https://github.com/IvanCS-Chenfu/ROS2) — Código que acompaña a las explicaciones de esta wiki.

El repositorio actual contiene tres bloques principales:

```text
ROS2/
├── paquete_cpp/
│   ├── src/                  # Nodos C++
│   ├── paquete_cpp/          # Nodos Python instalados desde ament_cmake
│   ├── config/
│   ├── launch/
│   ├── srv/
│   └── action/
├── paquete_python/
│   ├── paquete_python/       # Nodos Python de ament_python
│   ├── config/
│   └── launch/
└── interfaces_paquete_python/
    ├── srv/
    └── action/
```

La wiki utilizará fragmentos pequeños para explicar una idea y enlazará el archivo completo en GitHub.

> [!NOTE]
> Algunos ejemplos actuales contienen detalles que se corregirán en una segunda fase. Cuando eso ocurra, la wiki los marcará como **mejora pendiente** en lugar de presentar el comportamiento como correcto.

---

<a id="4-convenciones-de-la-wiki"></a>

# 4. Convenciones de esta wiki

## Bibliografía y enlaces de interés

- [Guía de hojas explicativas del proyecto](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/blob/main/03_guia_hoja_explicativa.md) — Reglas de estructura, navegación, enlaces, código y recursos.

- La numeración representa **conceptos del temario**, no una plantilla artificial de “teoría/código/resultado”.
- Los ejemplos largos viven en el repositorio; la wiki enseña la parte relevante.
- Las imágenes existentes se conservan cuando siguen aportando información.
- Los recursos nuevos que todavía no existen se indican con `TODO` y se crearán página por página en la segunda fase.
- Las dudas puramente lingüísticas se derivan a las wikis de C++, Python o Linux.
- Los conceptos matemáticos de TF2 se derivan a [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n).

---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [1. Instalación →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Instalacion)

> **Siguiente lectura recomendada:**  
> [1. Instalación](https://github.com/IvanCS-Chenfu/ROS2/wiki/Instalacion)

---

[⬆️ Volver al índice](#indice)  
[🏠 Volver a ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki)
