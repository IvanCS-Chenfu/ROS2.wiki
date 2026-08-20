<a id="inicio"></a>

# Comunicación en ROS 2

> Los nodos se conectan mediante distintos patrones. Esta hoja reúne **topics (publisher/subscriber), QoS, services/clients y actions**, de forma que pueda elegirse el mecanismo correcto antes de escribir código.

---

## 📌 Ficha rápida

| Mecanismo | Patrón | Duración típica | Respuesta |
|---|---|---|---|
| Topic | flujo many-to-many | continuo | no directa |
| Service | request/response | corta | una respuesta |
| Action | goal/feedback/result | media/larga | feedback + resultado |
| QoS | políticas de transporte | — | modifica comportamiento de topics y otras entidades |

---

## 🧭 Antes de leer esta página

- [Nodos](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos)
- [Interfaces y Tipos de Datos](https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos)

---

<a id="indice"></a>

## 📑 Índice

1. [Elegir el mecanismo de comunicación](#1-elegir-el-mecanismo-de-comunicacion)
2. [Topics y Publisher/Subscriber](#2-topics-y-publisher-subscriber)
3. [Quality of Service — QoS](#3-quality-of-service-qos)
4. [Servicios y Clientes](#4-servicios-y-clientes)
5. [Acciones](#5-acciones)
6. [Comparación y diseño](#6-comparacion-y-diseno)
7. [Errores y diagnóstico](#7-errores-y-diagnostico)

---

<a id="1-elegir-el-mecanismo-de-comunicacion"></a>

# 1. Elegir el mecanismo de comunicación

## Bibliografía y enlaces de interés

- [ROS 2 topics](https://docs.ros.org/en/iron/Concepts/Basic/About-Topics.html) — Concepto de comunicación por topics.
- [ROS 2 services](https://docs.ros.org/en/iron/Concepts/Basic/About-Services.html) — Concepto request/response.
- [ROS 2 actions](https://docs.ros.org/en/iron/Concepts/Basic/About-Actions.html) — Concepto goal/feedback/result.

La primera decisión no es “¿qué API uso?”, sino **qué semántica necesita el robot**.

```mermaid
flowchart LR
    Q{¿Qué necesito?}
    Q -->|datos continuos / eventos| T[Topic]
    Q -->|petición corta con respuesta| S[Service]
    Q -->|tarea larga + progreso/cancelación| A[Action]
```

Ejemplos:

| Situación | Mecanismo recomendado | Motivo |
|---|---|---|
| cámara publica imágenes | Topic | flujo continuo |
| LiDAR publica `LaserScan` | Topic | flujo continuo |
| cambiar un modo puntual | Service | petición/respuesta corta |
| solicitar un cálculo inmediato | Service | resultado único |
| navegar a una pose | Action | puede tardar, informar progreso y cancelarse |
| mover un brazo a una configuración | Action | operación de duración no trivial |

---

<a id="2-topics-y-publisher-subscriber"></a>

# 2. Topics y Publisher/Subscriber

## Bibliografía y enlaces de interés

- [Understanding ROS 2 topics](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html) — Topics, tipos y CLI.
- [Writing a C++ publisher/subscriber](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Cpp-Publisher-And-Subscriber.html) — Ejemplo `rclcpp`.
- [Writing a Python publisher/subscriber](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html) — Ejemplo `rclpy`.

Un **topic** es un canal identificado por nombre y tipo. Uno o más publishers escriben mensajes; uno o más subscribers reciben mensajes compatibles.

```mermaid
flowchart LR
    P1[Publisher A] -->|Twist| T[/nombre_topico]
    P2[Publisher B] -->|Twist| T
    T --> S1[Subscriber A]
    T --> S2[Subscriber B]
```

<a id="2-1-publisher-cpp"></a>

## 2.1. Publisher C++

Código completo:

- [`paquete_cpp/src/publisher.cpp`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/src/publisher.cpp)

Parte esencial:

```cpp
objeto_publisher = this->create_publisher<geometry_msgs::msg::Twist>(
    "/nombre_topico", 10);

geometry_msgs::msg::Twist msg;
msg.linear.x = -1.0;
objeto_publisher->publish(msg);
```

Parámetros principales:

1. tipo (`Twist`);
2. nombre del topic (`/nombre_topico`);
3. QoS o profundidad (`10` en esta forma abreviada).

<a id="2-2-publisher-python"></a>

## 2.2. Publisher Python

- [`paquete_python/paquete_python/publisher.py`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/paquete_python/publisher.py)

```python
self.publisher = self.create_publisher(Twist, '/nombre_topico', 10)

msg = Twist()
msg.linear.x = 1.0
self.publisher.publish(msg)
```

<a id="2-3-subscriber-cpp"></a>

## 2.3. Subscriber C++

- [`paquete_cpp/src/subscriber.cpp`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/src/subscriber.cpp)

Patrón:

```cpp
objeto_subscriber = this->create_subscription<geometry_msgs::msg::Twist>(
    "/nombre_topico",
    10,
    std::bind(&Clase_Subscriber::callback, this, std::placeholders::_1)
);
```

El callback se ejecuta cuando el executor procesa un mensaje recibido.

<a id="2-4-subscriber-python"></a>

## 2.4. Subscriber Python

- [`paquete_python/paquete_python/subscriber.py`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/paquete_python/subscriber.py)

```python
self.subscription = self.create_subscription(
    Twist,
    '/nombre_topico',
    self.subscriber_callback,
    10)

def subscriber_callback(self, msg):
    self.get_logger().info(str(msg))
```

<a id="2-5-rqt-graph"></a>

## 2.5. Observar el grafo

La wiki anterior ya contenía esta captura de `rqt_graph`, que se conserva porque muestra visualmente la relación publisher-topic-subscriber:

<p align="center">
  <img width="996" alt="RQt Graph con publishers y subscribers" src="https://github.com/user-attachments/assets/c2f139df-55ad-4eb0-a505-39e850723642" />
</p>

> `rqt_graph` y las herramientas de introspección se desarrollan en [Herramientas e Inspección](https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion).

<a id="2-6-comandos-topic"></a>

## 2.6. Inspección rápida

```bash
ros2 topic list
ros2 topic list -t
ros2 topic type /nombre_topico
ros2 topic info /nombre_topico -v
ros2 topic echo /nombre_topico
ros2 topic hz /nombre_topico
ros2 topic bw /nombre_topico
```

Publicación manual de ejemplo:

```bash
ros2 topic pub --once /nombre_topico geometry_msgs/msg/Twist "{linear: {x: 1.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.2}}"
```

---

<a id="3-quality-of-service-qos"></a>

# 3. Quality of Service — QoS

## Bibliografía y enlaces de interés

- [QoS settings](https://docs.ros.org/en/iron/Concepts/Intermediate/About-Quality-of-Service-Settings.html) — Políticas y compatibilidad QoS.
- [DDS QoS background](https://design.ros2.org/articles/qos.html) — Motivación de QoS en ROS 2.

QoS define **cómo** debe comportarse la comunicación, no qué datos contiene el mensaje.

> **Idea intuitiva:** una cámara puede preferir perder una imagen antes que acumular latencia; un comando crítico puede preferir reintentar la entrega. QoS permite expresar esas prioridades.

<a id="3-1-history-depth"></a>

## 3.1. History y Depth

- `KEEP_LAST`: conservar las últimas muestras.
- `depth`: número máximo de muestras en esa cola.
- `KEEP_ALL`: intentar conservar todas dentro de límites del middleware.

<a id="3-2-reliability"></a>

## 3.2. Reliability

| Política | Comportamiento típico |
|---|---|
| `RELIABLE` | intenta garantizar entrega; puede retransmitir |
| `BEST_EFFORT` | envía sin exigir retransmisión; útil para datos rápidos/sensores |

<a id="3-3-durability"></a>

## 3.3. Durability

| Política | Idea |
|---|---|
| `VOLATILE` | un subscriber nuevo recibe datos futuros |
| `TRANSIENT_LOCAL` | el publisher puede conservar muestras para subscribers tardíos |

<a id="3-4-deadline-lifespan-liveliness"></a>

## 3.4. Deadline, Lifespan y Liveliness

- **Deadline:** expectativa de frecuencia máxima entre muestras.
- **Lifespan:** tiempo durante el cual una muestra sigue siendo válida.
- **Liveliness:** mecanismo para determinar si un publisher continúa activo.

<a id="3-5-compatibilidad"></a>

## 3.5. Compatibilidad

Publisher y subscriber deben negociar políticas compatibles. Un caso clásico es un subscriber que exige `RELIABLE` frente a un publisher que solo ofrece `BEST_EFFORT`: pueden no conectarse.

Cuando un topic “existe” pero no llegan datos, comprobar QoS con:

```bash
ros2 topic info /nombre_topico -v
```

<a id="3-6-qos-python"></a>

## 3.6. Ejemplo Python

```python
from rclpy.qos import QoSProfile, ReliabilityPolicy, HistoryPolicy

qos = QoSProfile(
    history=HistoryPolicy.KEEP_LAST,
    depth=10,
    reliability=ReliabilityPolicy.BEST_EFFORT,
)

self.publisher = self.create_publisher(Twist, '/nombre_topico', qos)
```

<a id="3-7-qos-cpp"></a>

## 3.7. Ejemplo C++

```cpp
auto qos = rclcpp::QoS(rclcpp::KeepLast(10));
qos.best_effort();

objeto_publisher =
    this->create_publisher<geometry_msgs::msg::Twist>("/nombre_topico", qos);
```

> **TODO — código futuro:** ejemplo grande que permita alternar `RELIABLE/BEST_EFFORT` y provocar deliberadamente una incompatibilidad para observarla con CLI.

> **TODO — imagen futura:** matriz visual de compatibilidad QoS con casos compatibles/incompatibles.

---

<a id="4-servicios-y-clientes"></a>

# 4. Servicios y Clientes

## Bibliografía y enlaces de interés

- [Understanding ROS 2 services](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Services/Understanding-ROS2-Services.html) — Modelo request/response y CLI.
- [Writing a simple C++ service/client](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Cpp-Service-And-Client.html) — Ejemplo C++.
- [Writing a simple Python service/client](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Service-And-Client.html) — Ejemplo Python.

Un servicio representa una operación remota de duración normalmente corta:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Service server
    C->>S: Request
    S-->>C: Response
```

La interfaz usada en el repositorio es [VarServicio.srv](https://github.com/IvanCS-Chenfu/ROS2/blob/main/interfaces_paquete_python/srv/VarServicio.srv).

<a id="4-1-servidor-python"></a>

## 4.1. Servidor Python

- [`paquete_python/paquete_python/servicio.py`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/paquete_python/servicio.py)

```python
self.servicio = self.create_service(
    VarServicio,
    'Nombre_Servicio',
    self.servicio_callback)

def servicio_callback(self, request, response):
    response.media_twist = (...)/6.0
    return response
```

<a id="4-2-cliente-python"></a>

## 4.2. Cliente Python

- [`paquete_python/paquete_python/cliente.py`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/paquete_python/cliente.py)

```python
self.cliente = self.create_client(VarServicio, 'Nombre_Servicio')
self.future = self.cliente.call_async(self.request)
rclpy.spin_until_future_complete(self, self.future)
response = self.future.result()
```

<a id="4-3-servidor-cliente-cpp"></a>

## 4.3. C++

Código completo:

- [`paquete_cpp/src/servicio.cpp`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/src/servicio.cpp)
- [`paquete_cpp/src/cliente.cpp`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/src/cliente.cpp)

Creación:

```cpp
objeto_servicio = this->create_service<VarServicio>(
    "Nombre_Servicio",
    std::bind(&Clase_Servicio::servicio_callback, this,
              std::placeholders::_1,
              std::placeholders::_2,
              std::placeholders::_3));

objeto_cliente = this->create_client<VarServicio>("Nombre_Servicio");
```

<a id="4-4-comandos-servicios"></a>

## 4.4. CLI

```bash
ros2 service list
ros2 service type /Nombre_Servicio
ros2 service find interfaces_paquete_python/srv/VarServicio
ros2 interface show interfaces_paquete_python/srv/VarServicio
```

Una llamada manual debe respetar exactamente los campos del Request.

> [!NOTE]
> Los clientes del repositorio están diseñados como ejemplos. Después de recibir la respuesta vuelven a hacer `spin` indefinidamente, aunque ya no tengan trabajo útil. En la fase de revisión del código se simplificarán o convertirán en clientes asíncronos más representativos.

---

<a id="5-acciones"></a>

# 5. Acciones

## Bibliografía y enlaces de interés

- [Understanding ROS 2 actions](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Actions/Understanding-ROS2-Actions.html) — Uso e introspección de acciones.
- [Writing an action server/client C++](https://docs.ros.org/en/iron/Tutorials/Intermediate/Writing-an-Action-Server-Client/Cpp.html) — Servidor y cliente de acciones en C++.
- [Writing an action server/client Python](https://docs.ros.org/en/iron/Tutorials/Intermediate/Writing-an-Action-Server-Client/Py.html) — Servidor y cliente de acciones en Python.

Las acciones están pensadas para objetivos que pueden tardar y para los que interesa recibir progreso o cancelar.

```mermaid
sequenceDiagram
    participant C as Action Client
    participant S as Action Server
    C->>S: Goal
    S-->>C: Goal accepted/rejected
    loop mientras se ejecuta
        S-->>C: Feedback
    end
    C->>S: Cancel (opcional)
    S-->>C: Result
```

Interfaz real: [`VarAction.action`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/interfaces_paquete_python/action/VarAction.action).

<a id="5-1-action-server-python"></a>

## 5.1. Action Server Python

- [`paquete_python/paquete_python/serv_accion.py`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/paquete_python/serv_accion.py)

```python
self.action_server = ActionServer(
    self,
    VarAction,
    'Nombre_Accion',
    self.accion_callback)
```

Dentro de la ejecución actual se publica feedback y finalmente se llama:

```python
goal.publish_feedback(feedback_msg)
goal.succeed()
return result
```

<a id="5-2-action-client-python"></a>

## 5.2. Action Client Python

- [`paquete_python/paquete_python/cli_accion.py`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/paquete_python/cli_accion.py)

```python
self.action_client = ActionClient(self, VarAction, 'Nombre_Accion')
future = self.action_client.send_goal_async(
    self.goal_msg,
    feedback_callback=self.feedback_callback)
future.add_done_callback(self.goal_response_callback)
```

<a id="5-3-action-cpp"></a>

## 5.3. Action Server/Client C++

- [`paquete_cpp/src/serv_accion.cpp`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/src/serv_accion.cpp)
- [`paquete_cpp/src/cli_accion.cpp`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/src/cli_accion.cpp)

El servidor C++ actual separa correctamente la recepción del goal, solicitud de cancelación y aceptación:

```cpp
rclcpp_action::create_server<VarAction>(
    this,
    "Nombre_Accion",
    handle_goal,
    handle_cancel,
    handle_accepted);
```

> [!WARNING]
> **Mejora pendiente del repositorio:** el servidor C++ acepta una petición de cancelación (`CancelResponse::ACCEPT`), pero su bucle `execute()` no comprueba `goal_handle->is_canceling()` ni finaliza con `goal_handle->canceled(...)`. Por tanto, aceptar la cancelación no implica actualmente que el trabajo se detenga como debería. El ejemplo Python tampoco desarrolla todavía cancelación.

<a id="5-4-cli-acciones"></a>

## 5.4. CLI

```bash
ros2 action list
ros2 action list -t
ros2 action info /Nombre_Accion
ros2 action type /Nombre_Accion
ros2 interface show interfaces_paquete_python/action/VarAction
```

La llamada desde terminal puede solicitar feedback:

```bash
ros2 action send_goal --feedback   /Nombre_Accion   interfaces_paquete_python/action/VarAction   "{a: 1, b: 3}"
```

> **TODO — vídeo importante:** ejecutar Action Server y Client mostrando aceptación del goal, feedback progresivo, resultado y cancelación real tras corregir los ejemplos.

---

<a id="6-comparacion-y-diseno"></a>

# 6. Comparación y diseño

## Bibliografía y enlaces de interés

- [ROS 2 communication concepts](https://docs.ros.org/en/iron/Concepts.html) — Referencia conjunta de topics, services y actions.

| Pregunta | Topic | Service | Action |
|---|---:|---:|---:|
| ¿flujo continuo? | ✅ | ❌ | ❌ |
| ¿respuesta directa? | ❌ | ✅ | ✅ |
| ¿feedback durante la operación? | manual | ❌ | ✅ |
| ¿cancelación integrada? | ❌ | ❌ | ✅ |
| ¿many-to-many natural? | ✅ | no es su objetivo | no es su objetivo |
| ¿QoS visible para flujo de datos? | ✅ | middleware interno | middleware interno |

> **Regla práctica:** no uses un servicio para transmitir datos continuos y no uses una acción para una operación que puede resolverse inmediatamente con request/response.

---

<a id="7-errores-y-diagnostico"></a>

# 7. Errores y diagnóstico

## Bibliografía y enlaces de interés

- [ROS 2 CLI introspection](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools.html) — Comandos oficiales de inspección.
- [QoS settings](https://docs.ros.org/en/iron/Concepts/Intermediate/About-Quality-of-Service-Settings.html) — Diagnóstico de incompatibilidades QoS.

| Síntoma | Comprobar |
|---|---|
| topic existe pero no llegan mensajes | tipo + QoS + publishers/subscribers con `ros2 topic info -v` |
| cliente espera para siempre | nombre/tipo del servicio y servidor activo |
| action client no recibe result | estado del goal, executor y callbacks |
| cancelación no detiene tarea | implementación real del servidor y comprobación de `is_canceling()` |
| callbacks se congelan entre sí | trabajo bloqueante y executor usado |

> **TODO — código grande futuro:** demo única con tres nodos que permita comparar topic, service y action sobre el mismo problema robótico.

> **TODO — imagen importante:** diagrama de decisión Topic vs Service vs Action con ejemplos de robótica.

---

<a id="continuacion"></a>

## ➡️ Continuación de la hoja

### [6. Parámetros →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Par%C3%A1metros)

> **Siguiente lectura recomendada:**  
> [6. Parámetros](https://github.com/IvanCS-Chenfu/ROS2/wiki/Par%C3%A1metros)

---

[⬅️ Página anterior](https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos)  
[⬆️ Volver al índice](#indice)  
[🏠 Volver a ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki)
