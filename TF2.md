<a id="inicio"></a>

# TF2

> TF2 mantiene y consulta las relaciones entre **sistemas de referencia (frames)** a lo largo del tiempo. Es la infraestructura de ROS 2 que permite responder preguntas como “¿dónde está el LiDAR respecto a `base_link`?” o “¿cuál era la pose de la cámara respecto a `map` en este instante?”.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Tema | Transformaciones entre frames |
| Librería | `tf2`, `tf2_ros` |
| Topics internos | `/tf`, `/tf_static` |
| Mensaje habitual | `geometry_msgs/msg/TransformStamped` |
| Matemáticas relacionadas | rotaciones, traslaciones, matrices homogéneas, composición |

---

## 🧭 Antes de leer esta página

Para entender TF2 no hace falta rederivar toda la matemática dentro de ROS 2. La base geométrica está documentada en:

- [Matrices de Transformación — Rotación 3D](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n#32-rotación-en-3d)
- [Matrices de Transformación — Matrices homogéneas 3D](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n#56-matrices-homogéneas-en-3d)
- [Matrices de Transformación — Concatenación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n#57-concatenación-de-transformaciones-homogéneas)
- [Matrices de Transformación — Transformación rígida](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n#61-transformación-euclídea-o-rígida)

Esta hoja se centra en **cómo ROS 2 representa, publica, almacena y consulta esas relaciones**.

---

<a id="indice"></a>

## 📑 Índice

1. [¿Por qué necesita TF2 un robot?](#1-por-que-necesita-tf2-un-robot)
2. [Frames y árbol TF](#2-frames-y-arbol-tf)
3. [`TransformStamped`](#3-transformstamped)
4. [Transformaciones estáticas y dinámicas](#4-transformaciones-estaticas-y-dinamicas)
   - [4.1. Estáticas](#4-1-estaticas)
   - [4.2. Dinámicas](#4-2-dinamicas)
5. [Broadcasters](#5-broadcasters)
6. [Buffer y `TransformListener`](#6-buffer-y-transformlistener)
7. [Tiempo en TF2](#7-tiempo-en-tf2)
8. [Herramientas de inspección](#8-herramientas-de-inspeccion)
9. [Convenciones y errores habituales](#9-convenciones-y-errores-habituales)
10. [Ejemplo futuro del repositorio](#10-ejemplo-futuro-del-repositorio)
11. [Conexión con el futuro robot diferencial](#conexion-proyecto-final)

---

## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    H["TF2"]
    H --> A1["1. ¿Por qué necesita TF2 un robot?"]
    click A1 "https://github.com/IvanCS-Chenfu/ROS2/wiki/TF2#1-por-que-necesita-tf2-un-robot" "Ir a 1"
    H --> A2["2. Frames y árbol TF"]
    click A2 "https://github.com/IvanCS-Chenfu/ROS2/wiki/TF2#2-frames-y-arbol-tf" "Ir a 2"
    H --> A3["3. `TransformStamped`"]
    click A3 "https://github.com/IvanCS-Chenfu/ROS2/wiki/TF2#3-transformstamped" "Ir a 3"
    H --> A4["4. Transformaciones estáticas y dinámicas"]
    click A4 "https://github.com/IvanCS-Chenfu/ROS2/wiki/TF2#4-transformaciones-estaticas-y-dinamicas" "Ir a 4"
    H --> A5["5. Broadcasters"]
    click A5 "https://github.com/IvanCS-Chenfu/ROS2/wiki/TF2#5-broadcasters" "Ir a 5"
    H --> A6["6. Buffer y `TransformListener`"]
    click A6 "https://github.com/IvanCS-Chenfu/ROS2/wiki/TF2#6-buffer-y-transformlistener" "Ir a 6"
    H --> A7["7. Tiempo en TF2"]
    click A7 "https://github.com/IvanCS-Chenfu/ROS2/wiki/TF2#7-tiempo-en-tf2" "Ir a 7"
    H --> A8["8. Herramientas de inspección"]
    click A8 "https://github.com/IvanCS-Chenfu/ROS2/wiki/TF2#8-herramientas-de-inspeccion" "Ir a 8"
    H --> A9["9. Convenciones y errores habituales"]
    click A9 "https://github.com/IvanCS-Chenfu/ROS2/wiki/TF2#9-convenciones-y-errores-habituales" "Ir a 9"
    H --> A10["10. Ejemplo futuro del repositorio"]
    click A10 "https://github.com/IvanCS-Chenfu/ROS2/wiki/TF2#10-ejemplo-futuro-del-repositorio" "Ir a 10"
    H --> A11["11. Conexión con el futuro robot diferencial"]
    click A11 "https://github.com/IvanCS-Chenfu/ROS2/wiki/TF2#conexion-proyecto-final" "Ir a 11"
```
---


<a id="1-por-que-necesita-tf2-un-robot"></a>

# 1. ¿Por qué necesita TF2 un robot?

## 📚 Bibliografía y enlaces de interés

- [Introduction to tf2](https://docs.ros.org/en/iron/Tutorials/Intermediate/Tf2/Introduction-To-Tf2.html) — Introducción oficial a TF2.
- [tf2 package](https://docs.ros.org/en/iron/p/tf2/) — Referencia del paquete base.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Tutorials/Intermediate/Tf2/Tf2-Main.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 1

```mermaid
flowchart LR
    S1["1. ¿Por qué necesita TF2 un robot?"]
    S1 --> S1_1["Frames"]
    S1 --> S1_2["Broadcasters"]
    S1 --> S1_3["Buffer"]
    S1 --> S1_4["Tiempo"]
```
Un robot puede medir el mismo entorno desde muchos frames:

```text
map
└── odom
    └── base_link
        ├── laser_link
        ├── camera_link
        └── imu_link
```

Si un obstáculo está expresado en `laser_link` pero el planificador trabaja en `map`, necesitamos transformar sus coordenadas.

> **Idea clave:** TF2 no “mueve físicamente” objetos; mantiene relaciones geométricas entre sistemas de coordenadas y permite transformar datos de uno a otro.

---


## 📝 Mini resumen del apartado 1

En este apartado se ha desarrollado **¿Por qué necesita TF2 un robot?**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="2-frames-y-arbol-tf"></a>

# 2. Frames y árbol TF

## 📚 Bibliografía y enlaces de interés

- [tf2 tutorials](https://docs.ros.org/en/iron/Tutorials/Intermediate/Tf2/Tf2-Main.html) — Tutoriales oficiales de broadcasters/listeners.
- [REP 105](https://www.ros.org/reps/rep-0105.html) — Convenciones de frames para robots móviles.


- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/p/tf2/) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 2

```mermaid
flowchart LR
    S2["2. Frames y árbol TF"]
    S2 --> S2_1["Padre"]
    S2 --> S2_2["Hijo"]
    S2 --> S2_3["Transformación"]
    S2 --> S2_4["Cadena"]
```
Cada relación tiene un frame padre y uno hijo:

```text
parent: base_link
child:  laser_link
```

Una relación expresa la pose del frame hijo respecto al padre. Las relaciones forman un árbol para que exista un camino coherente entre frames.

Ejemplo típico de robot móvil:

```mermaid
flowchart LR
    MAP["map"] --> ODOM["odom"]
    ODOM --> BASE["base_link"]
    BASE --> LASER["laser_link"]
    BASE --> CAM["camera_link"]
    BASE --> IMU["imu_link"]
```

La semántica matemática de composición se encuentra en [Matrices de Transformación → Concatenación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n#57-concatenación-de-transformaciones-homogéneas).

---


## 📝 Mini resumen del apartado 2

En este apartado se ha desarrollado **Frames y árbol TF**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="3-transformstamped"></a>

# 3. `TransformStamped`

## 📚 Bibliografía y enlaces de interés

- [geometry_msgs TransformStamped](https://docs.ros.org/en/iron/p/geometry_msgs/msg/TransformStamped.html) — Mensaje usado para una transformación con timestamp y frames.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Tutorials/Intermediate/Tf2/Tf2-Main.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/p/tf2/) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 3

```mermaid
flowchart LR
    S3["3. `TransformStamped`"]
    S3 --> S3_1["Traslación"]
    S3 --> S3_2["Rotación"]
    S3 --> S3_3["Timestamp"]
    S3 --> S3_4["Frames"]
```
Una transformación ROS 2 contiene conceptualmente:

```text
header.stamp
header.frame_id       # frame padre
child_frame_id        # frame hijo
transform.translation # x y z
transform.rotation    # quaternion x y z w
```

TF2 usa cuaterniones para representar orientación en mensajes. La wiki de ROS 2 no desarrollará desde cero álgebra de rotaciones; se enlaza la base matemática y, cuando exista una hoja específica de cuaterniones, podrá referenciarse también.

---


## 📝 Mini resumen del apartado 3

En este apartado se ha desarrollado **`TransformStamped`**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="4-transformaciones-estaticas-y-dinamicas"></a>

# 4. Transformaciones estáticas y dinámicas

## 📚 Bibliografía y enlaces de interés

- [Static broadcaster Python](https://docs.ros.org/en/iron/Tutorials/Intermediate/Tf2/Writing-A-Tf2-Static-Broadcaster-Py.html) — Publicación de transformaciones constantes.
- [Broadcaster Python](https://docs.ros.org/en/iron/Tutorials/Intermediate/Tf2/Writing-A-Tf2-Broadcaster-Py.html) — Publicación de transformaciones variables.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Tutorials/Intermediate/Tf2/Tf2-Main.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 4

```mermaid
flowchart LR
    S4["4. Transformaciones estáticas y dinámicas"]
    S4 --> S4_1["4.1. Estáticas"]
    S4 --> S4_2["4.2. Dinámicas"]
```
<a id="4-1-estaticas"></a>

## 4.1. Estáticas

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    SUB4_1_1["4.1. Estáticas"]
    SUB4_1_1 --> SUB4_1_1_1["frame padre"]
    SUB4_1_1 --> SUB4_1_1_2["frame hijo"]
    SUB4_1_1 --> SUB4_1_1_3["transform"]
    SUB4_1_1 --> SUB4_1_1_4["/tf_static"]
```


Relaciones que no cambian durante la ejecución, por ejemplo:

```text
base_link → laser_link
```

si el LiDAR está atornillado al robot.

Se distribuyen normalmente mediante `/tf_static` y un `StaticTransformBroadcaster`.

<a id="4-2-dinamicas"></a>

## 4.2. Dinámicas

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    SUB4_2_2["4.2. Dinámicas"]
    SUB4_2_2 --> SUB4_2_2_1["frame padre"]
    SUB4_2_2 --> SUB4_2_2_2["frame hijo"]
    SUB4_2_2 --> SUB4_2_2_3["timestamp"]
    SUB4_2_2 --> SUB4_2_2_4["/tf"]
```


Relaciones que evolucionan, por ejemplo:

```text
odom → base_link
```

cuando el robot se desplaza.

Se publican de forma periódica y se transportan por `/tf`.

---


## 📝 Mini resumen del apartado 4

En este apartado se ha desarrollado **Transformaciones estáticas y dinámicas**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **4.1. Estáticas:** debe poder relacionarse con el objetivo general de **Transformaciones estáticas y dinámicas** y verificarse mediante el procedimiento o herramienta explicada en el subapartado.
- **4.2. Dinámicas:** debe poder relacionarse con el objetivo general de **Transformaciones estáticas y dinámicas** y verificarse mediante el procedimiento o herramienta explicada en el subapartado.

<a id="5-broadcasters"></a>

# 5. Broadcasters

## 📚 Bibliografía y enlaces de interés

- [Writing a tf2 broadcaster C++](https://docs.ros.org/en/iron/Tutorials/Intermediate/Tf2/Writing-A-Tf2-Broadcaster-Cpp.html) — Broadcaster C++.
- [Writing a tf2 broadcaster Python](https://docs.ros.org/en/iron/Tutorials/Intermediate/Tf2/Writing-A-Tf2-Broadcaster-Py.html) — Broadcaster Python.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Tutorials/Intermediate/Tf2/Tf2-Main.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 5

```mermaid
flowchart LR
    S5["5. Broadcasters"]
    S5 --> S5_1["Concepto"]
    S5 --> S5_2["Configuración"]
    S5 --> S5_3["Ejecución"]
    S5 --> S5_4["Verificación"]
```
Python conceptual:

```python
from tf2_ros import TransformBroadcaster
from geometry_msgs.msg import TransformStamped

self.tf_broadcaster = TransformBroadcaster(self)

t = TransformStamped()
t.header.frame_id = 'odom'
t.child_frame_id = 'base_link'
# completar translation, rotation y stamp
self.tf_broadcaster.sendTransform(t)
```

C++ conceptual:

```cpp
#include <tf2_ros/transform_broadcaster.h>
#include <geometry_msgs/msg/transform_stamped.hpp>
```

> **TODO — código completo futuro:** broadcaster C++ y Python usando una pose variable del ejemplo del repositorio.

---


## 📝 Mini resumen del apartado 5

En este apartado se ha desarrollado **Broadcasters**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="6-buffer-y-transformlistener"></a>

# 6. Buffer y `TransformListener`

## 📚 Bibliografía y enlaces de interés

- [Writing a tf2 listener Python](https://docs.ros.org/en/iron/Tutorials/Intermediate/Tf2/Writing-A-Tf2-Listener-Py.html) — Consulta de transformaciones en Python.
- [Writing a tf2 listener C++](https://docs.ros.org/en/iron/Tutorials/Intermediate/Tf2/Writing-A-Tf2-Listener-Cpp.html) — Consulta de transformaciones en C++.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Tutorials/Intermediate/Tf2/Tf2-Main.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 6

```mermaid
flowchart LR
    S6["6. Buffer y `TransformListener`"]
    S6 --> S6_1["Traslación"]
    S6 --> S6_2["Rotación"]
    S6 --> S6_3["Timestamp"]
    S6 --> S6_4["Frames"]
```
El listener recibe transformaciones y las guarda en un **Buffer**. El programa consulta el buffer cuando necesita una relación.

```mermaid
flowchart LR
    B1["Broadcaster odom→base_link"] --> TF["/tf"]
    B2["Static broadcaster base_link→laser"] --> TFS["/tf_static"]
    TF --> L["TransformListener"]
    TFS --> L
    L --> BUF["Buffer"]
    APP["Aplicación"] -->|lookupTransform| BUF
```

Python conceptual:

```python
from tf2_ros import Buffer, TransformListener

self.tf_buffer = Buffer()
self.tf_listener = TransformListener(self.tf_buffer, self)

transform = self.tf_buffer.lookup_transform(
    'map',
    'base_link',
    rclpy.time.Time())
```

> **Idea importante:** el orden target/source importa. Es uno de los errores más habituales al empezar TF2.

---


## 📝 Mini resumen del apartado 6

En este apartado se ha desarrollado **Buffer y `TransformListener`**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="7-tiempo-en-tf2"></a>

# 7. Tiempo en TF2

## 📚 Bibliografía y enlaces de interés

- [tf2 time travel tutorial](https://docs.ros.org/en/iron/Tutorials/Intermediate/Tf2/Time-Travel-With-Tf2-Py.html) — Consultas de transformaciones en distintos instantes.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Tutorials/Intermediate/Tf2/Tf2-Main.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/p/tf2/) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 7

```mermaid
flowchart LR
    S7["7. Tiempo en TF2"]
    S7 --> S7_1["Frames"]
    S7 --> S7_2["Broadcasters"]
    S7 --> S7_3["Buffer"]
    S7 --> S7_4["Tiempo"]
```
TF2 no guarda solo “la última matriz”. Mantiene un historial temporal de transformaciones dinámicas durante una ventana.

Esto permite formular preguntas como:

> ¿Dónde estaba `base_link` respecto a `map` cuando se capturó esta imagen?

El timestamp de los datos del sensor y el de TF deben considerarse conjuntamente. Consultar el “último TF” para un dato antiguo puede introducir errores geométricos.

---


## 📝 Mini resumen del apartado 7

En este apartado se ha desarrollado **Tiempo en TF2**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="8-herramientas-de-inspeccion"></a>

# 8. Herramientas de inspección

## 📚 Bibliografía y enlaces de interés

- [tf2 tools](https://docs.ros.org/en/iron/Tutorials/Intermediate/Tf2/Introduction-To-Tf2.html) — Herramientas de línea de comandos y visualización.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Tutorials/Intermediate/Tf2/Tf2-Main.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/p/tf2/) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 8

```mermaid
flowchart LR
    S8["8. Herramientas de inspección"]
    S8 --> S8_1["CLI"]
    S8 --> S8_2["Inspección"]
    S8 --> S8_3["Registro"]
    S8 --> S8_4["Diagnóstico"]
```
Consultar una relación:

```bash
ros2 run tf2_ros tf2_echo map base_link
```

Publicar una transformación estática desde terminal:

```bash
ros2 run tf2_ros static_transform_publisher   --x 0.2 --y 0.0 --z 0.1   --yaw 0.0 --pitch 0.0 --roll 0.0   --frame-id base_link   --child-frame-id laser_link
```

Generar un diagrama del árbol:

```bash
ros2 run tf2_tools view_frames
```

RViz2 permite activar el display **TF** y observar ejes y relaciones en 3D.

> **TODO — imagen importante:** árbol `map → odom → base_link → sensores` generado con `view_frames` y captura equivalente en RViz2.

---


## 📝 Mini resumen del apartado 8

En este apartado se ha desarrollado **Herramientas de inspección**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="9-convenciones-y-errores-habituales"></a>

# 9. Convenciones y errores habituales

## 📚 Bibliografía y enlaces de interés

- [REP 103](https://www.ros.org/reps/rep-0103.html) — Unidades y convenciones de coordenadas.
- [REP 105](https://www.ros.org/reps/rep-0105.html) — Frames estándar de robots móviles.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Tutorials/Intermediate/Tf2/Tf2-Main.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 9

```mermaid
flowchart LR
    S9["9. Convenciones y errores habituales"]
    S9 --> S9_1["Síntoma"]
    S9 --> S9_2["Causa"]
    S9 --> S9_3["Diagnóstico"]
    S9 --> S9_4["Solución"]
```
| Problema | Causa típica |
|---|---|
| `Lookup would require extrapolation` | se consulta un tiempo fuera del buffer disponible |
| `frame does not exist` | broadcaster no activo, nombre incorrecto o discovery |
| árbol separado | no existe camino entre dos subárboles de frames |
| transformación invertida | target/source o interpretación padre-hijo incorrectos |
| orientación extraña | convención de ejes/cuaternion incorrecta |
| ciclos conceptuales | diseño incoherente del árbol |

Convenciones frecuentes de robótica móvil:

```text
map → odom → base_link → sensores
```

No deben aplicarse de forma ciega: el significado de cada frame debe documentarse para el robot concreto.

---


## 📝 Mini resumen del apartado 9

En este apartado se ha desarrollado **Convenciones y errores habituales**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="10-ejemplo-futuro-del-repositorio"></a>

# 10. Ejemplo futuro del repositorio

## 📚 Bibliografía y enlaces de interés

- [tf2 tutorials — Iron](https://docs.ros.org/en/iron/Tutorials/Intermediate/Tf2/Tf2-Main.html) — Secuencia completa de tutoriales oficiales.


- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/p/tf2/) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Concepts / referencia complementaria](https://www.ros.org/reps/rep-0105.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 10

```mermaid
flowchart LR
    S10["10. Ejemplo futuro del repositorio"]
    S10 --> S10_1["Concepto"]
    S10 --> S10_2["Configuración"]
    S10 --> S10_3["Ejecución"]
    S10 --> S10_4["Verificación"]
```
El repositorio todavía no contiene un ejemplo TF2 propio. En la segunda fase se añadirá un ejemplo diseñado para conectar esta hoja con el resto de la wiki.

### Requisitos del ejemplo futuro

1. `base_link` como frame del robot.
2. `laser_link` como transformación estática.
3. `odom → base_link` como transformación dinámica.
4. broadcaster C++ y/o Python.
5. listener que consulte la pose de un punto/sensor en otro frame.
6. launch file que arranque todos los nodos.
7. `view_frames`, `tf2_echo` y RViz2 como resultado visual.
8. código enlazado al repositorio.

> **TODO — vídeo importante:** mover el frame del robot, observar TF en RViz2, ejecutar `tf2_echo` y demostrar cómo un punto expresado en `laser_link` cambia al transformarlo a `map`.

### Conexiones

| Concepto | Relación |
|---|---|
| [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) | base matemática de traslación/rotación/composición |
| [Nodos](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos) | broadcaster y listener son nodos o entidades dentro de nodos |
| [Comunicación](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2) | TF utiliza comunicación ROS 2 internamente |
| [Launch](https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch) | arranque del árbol TF completo |
| [Herramientas](https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion) | RViz, CLI y diagnóstico |

---

---

## 📝 Mini resumen del apartado 10

En este apartado se ha desarrollado **Ejemplo futuro del repositorio**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="conexion-proyecto-final"></a>


# 11. Conexión con el futuro robot diferencial

## 📚 Bibliografía y enlaces de interés

- [REP 105](https://www.ros.org/reps/rep-0105.html)
- [tf2 tutorials](https://docs.ros.org/en/iron/Tutorials/Intermediate/Tf2/Tf2-Main.html)
- [Proyecto Final ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki/Proyecto-Final)

## 🧠 Mapa del apartado 11

```mermaid
flowchart LR
    MAP["map"] --> ODOM["odom"] --> BASE["base_link"]
    BASE --> LASER["laser_link"]
    BASE --> CAM["camera_link"]
    GZ["Gazebo"] --> ODOM
    GZ --> BASE
```

Cuando el Proyecto Final se implemente, TF2 será uno de los mejores puntos para conectar ROS 2 con Gazebo de forma visual. La wiki no inventa ahora código de broadcaster/listener: define únicamente los requisitos que deberá cumplir el ejemplo futuro.

### Requisitos previstos

- relación coherente entre `odom` y `base_link`;
- transforms estáticos para sensores fijos;
- timestamps correctos;
- `tf2_echo` y `view_frames` como pruebas mínimas;
- visualización en RViz;
- explicación matemática referenciada a la wiki de Métodos Matemáticos, sin duplicarla.

### ⚠️ Errores comunes que deberá validar el futuro ejemplo

| Error | Consecuencia |
|---|---|
| invertir padre/hijo | transformaciones con semántica incorrecta |
| publicar el mismo child desde dos fuentes | árbol inconsistente/conflictos |
| timestamp antiguo o cero cuando no corresponde | extrapolation errors |
| confundir pose de un objeto con relación entre frames | diseño conceptual incorrecto |
| duplicar toda la teoría de matrices en ROS 2 | documentación redundante |

## 📝 Mini resumen del apartado 11

TF2 debe enseñarse como infraestructura temporal de frames. Gazebo hará visible su resultado, mientras Métodos Matemáticos seguirá siendo la fuente canónica de la teoría geométrica.

[⬆️ Volver al índice](#indice)  
[⬅️ Página anterior — Herramientas e Inspección](https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion)  
[🏠 Volver a ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki)
