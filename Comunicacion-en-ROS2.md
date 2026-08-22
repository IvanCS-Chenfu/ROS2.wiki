<a id="inicio"></a>

# Comunicación en ROS 2

> Hoja lógica dedicada a **cómo intercambian información los nodos ROS 2**. Se estudian Topics y Publisher/Subscriber, QoS, Services y Actions desde la semántica del problema hasta la implementación, inspección y diagnóstico.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Disciplina | ROS 2 |
| Tema | Comunicación entre nodos |
| Nivel | Básico → Avanzado |
| Requisitos | Nodos; Interfaces y Tipos de Datos |
| APIs | `rclcpp`, `rclpy` |
| Mecanismos | Topics, Services, Actions |
| Transversal | QoS, discovery, namespaces, remapping, executors |
| Código histórico | `legacy/` del repositorio ROS2 |

---

## 🧭 Antes de leer esta página

Conviene haber leído:

- [Nodos](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos)
- [Interfaces y Tipos de Datos](https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos)

Un mensaje define **qué datos** se intercambian; topic/service/action define **cómo y con qué semántica temporal** se intercambian.

---

<a id="indice"></a>

## 📑 Índice maestro

1. [Elegir el mecanismo de comunicación](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2#1-elegir-el-mecanismo-de-comunicacion)
2. [Topics y Publisher/Subscriber](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2#2-topics-y-publisher-subscriber)
   - [2.1. Publisher C++](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2#2-1-publisher-cpp)
   - [2.2. Publisher Python](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2#2-2-publisher-python)
   - [2.3. Subscriber C++](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2#2-3-subscriber-cpp)
   - [2.4. Subscriber Python](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2#2-4-subscriber-python)
   - [2.5. Observar el grafo](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2#2-5-rqt-graph)
   - [2.6. Inspección rápida](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2#2-6-comandos-topic)
   - [2.7. Lectura guiada del código legacy](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2#2-7-lectura-guiada-legacy)
3. [Quality of Service — QoS](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2#3-quality-of-service-qos)
   - [3.1. History y Depth](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2#3-1-history-depth)
   - [3.2. Reliability](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2#3-2-reliability)
   - [3.3. Durability](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2#3-3-durability)
   - [3.4. Deadline, Lifespan y Liveliness](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2#3-4-deadline-lifespan-liveliness)
   - [3.5. Compatibilidad](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2#3-5-compatibilidad)
   - [3.6. Ejemplo Python](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2#3-6-qos-python)
   - [3.7. Ejemplo C++](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2#3-7-qos-cpp)
4. [Services y Clients](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(2)#4-servicios-y-clientes)
   - [4.1. Modelo petición/respuesta](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(2)#4-1-modelo-peticionrespuesta)
   - [4.2. Interfaz `.srv`](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(2)#4-2-interfaz-srv)
   - [4.3. Servidor](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(2)#4-3-servidor)
   - [4.4. Cliente y asincronía](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(2)#4-4-cliente-y-asincronia)
   - [4.5. CLI](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(2)#4-5-cli)
   - [4.6. Lectura guiada C++](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(2)#4-6-lectura-guiada-c)
   - [4.7. Lectura guiada Python](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(2)#4-7-lectura-guiada-python)
   - [4.8. Diseño y errores frecuentes](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(2)#4-8-diseno-y-errores-frecuentes)
5. [Actions](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(3)#5-actions)
   - [5.1. Modelo Goal/Feedback/Result](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(3)#5-1-modelo-goalfeedbackresult)
   - [5.2. Interfaz `.action`](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(3)#5-2-interfaz-action)
   - [5.3. Servidor de acciones](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(3)#5-3-servidor-de-acciones)
   - [5.4. Cliente de acciones](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(3)#5-4-cliente-de-acciones)
   - [5.5. Cancelación y concurrencia](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(3)#5-5-cancelacion-y-concurrencia)
   - [5.6. Lectura guiada del código legacy](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(3)#5-6-lectura-guiada-del-codigo-legacy)
6. [Comparación y diseño](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(3)#6-comparacion-y-diseno)
7. [Errores y diagnóstico](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(3)#7-errores-y-diagnostico)

> **Continuación:**  
> Los apartados **4. Services y Clients** se desarrollan en [Comunicación en ROS 2 (2) →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(2)); los apartados **5–7** se desarrollan en [Comunicación en ROS 2 (3) →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(3)).

---

## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    C["Comunicación ROS 2"]
    T["Topics"]
    Q["QoS"]
    S["Services"]
    A["Actions"]
    D["Diseño y diagnóstico"]

    C --> T --> Q
    C --> S
    C --> A
    T --> D
    Q --> D
    S --> D
    A --> D

    click T "https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2#2-topics-y-publisher-subscriber" "Topics"
    click Q "https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2#3-quality-of-service-qos" "QoS"
    click S "https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(2)#4-servicios-y-clientes" "Services"
    click A "https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(3)#5-actions" "Actions"
```

---

<a id="1-elegir-el-mecanismo-de-comunicacion"></a>

# 1. Elegir el mecanismo de comunicación

## 📚 Bibliografía y enlaces de interés

- [ROS 2 topics](https://docs.ros.org/en/iron/Concepts/Basic/About-Topics.html) — Concepto de comunicación por topics.
- [ROS 2 services](https://docs.ros.org/en/iron/Concepts/Basic/About-Services.html) — Concepto request/response.
- [ROS 2 actions](https://docs.ros.org/en/iron/Concepts/Basic/About-Actions.html) — Concepto goal/feedback/result.


## 🧠 Mapa del apartado 1

```mermaid
flowchart LR
    S1["1. Elegir el mecanismo de comunicación"]
    S1 --> S1_1["Concepto"]
    S1 --> S1_2["Configuración"]
    S1 --> S1_3["Ejecución"]
    S1 --> S1_4["Verificación"]
```
La primera decisión no es “¿qué API uso?”, sino **qué semántica necesita el robot**.

```mermaid
flowchart LR
    Q{"¿Qué necesito?"}
    Q -->|datos continuos / eventos| T["Topic"]
    Q -->|petición corta con respuesta| S["Service"]
    Q -->|tarea larga + progreso/cancelación| A["Action"]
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



---

## 📝 Mini resumen del apartado 1

- **Topics** modelan flujos o eventos sin una respuesta directa integrada.
- **Services** modelan peticiones breves con una respuesta asociada.
- **Actions** modelan tareas largas con feedback, resultado y cancelación.
- La elección debe partir de la semántica del problema, no de qué API resulte más corta.

<a id="2-topics-y-publisher-subscriber"></a>

# 2. Topics y Publisher/Subscriber

## 📚 Bibliografía y enlaces de interés

- [Understanding ROS 2 topics](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html) — Topics, tipos y CLI.
- [Writing a C++ publisher/subscriber](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Cpp-Publisher-And-Subscriber.html) — Ejemplo `rclcpp`.
- [Writing a Python publisher/subscriber](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html) — Ejemplo `rclpy`.


## 🧠 Mapa del apartado 2

```mermaid
flowchart LR
    S2["2. Topics y Publisher/Subscriber"]
    S2 --> S2_1["2.1. Publisher C++"]
    S2 --> S2_2["2.2. Publisher Python"]
    S2 --> S2_3["2.3. Subscriber C++"]
    S2 --> S2_4["2.4. Subscriber Python"]
    S2 --> S2_5["2.5. Observar el grafo"]
    S2 --> S2_6["2.6. Inspección rápida"]
    S2 --> S2_7["2.7. Lectura guiada del código `legacy`"]
```
Un **topic** es un canal identificado por nombre y tipo. Uno o más publishers escriben mensajes; uno o más subscribers reciben mensajes compatibles.

```mermaid
flowchart LR
    P1["Publisher A"] -->|Twist| T["/nombre_topico"]
    P2["Publisher B"] -->|Twist| T
    T --> S1["Subscriber A"]
    T --> S2["Subscriber B"]
```

<a id="2-1-publisher-cpp"></a>

## 2.1. Publisher C++

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    COMMSUB1["2.1. Publisher C++"]
    COMMSUB1 --> COMMSUB1_1["Tipo de mensaje"]
    COMMSUB1 --> COMMSUB1_2["Nombre del topic"]
    COMMSUB1 --> COMMSUB1_3["QoS"]
    COMMSUB1 --> COMMSUB1_4["publish()"]
```


Código completo:

- [`legacy/paquete_cpp/src/publisher.cpp`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/paquete_cpp/src/publisher.cpp)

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

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    COMMSUB2["2.2. Publisher Python"]
    COMMSUB2 --> COMMSUB2_1["Tipo de mensaje"]
    COMMSUB2 --> COMMSUB2_2["Nombre del topic"]
    COMMSUB2 --> COMMSUB2_3["QoS"]
    COMMSUB2 --> COMMSUB2_4["publish()"]
```


- [`legacy/paquete_python/paquete_python/publisher.py`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/paquete_python/paquete_python/publisher.py)

```python
self.publisher = self.create_publisher(Twist, '/nombre_topico', 10)

msg = Twist()
msg.linear.x = 1.0
self.publisher.publish(msg)
```

<a id="2-3-subscriber-cpp"></a>

## 2.3. Subscriber C++

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    COMMSUB3["2.3. Subscriber C++"]
    COMMSUB3 --> COMMSUB3_1["Tipo de mensaje"]
    COMMSUB3 --> COMMSUB3_2["Nombre del topic"]
    COMMSUB3 --> COMMSUB3_3["QoS"]
    COMMSUB3 --> COMMSUB3_4["Callback"]
```


- [`legacy/paquete_cpp/src/subscriber.cpp`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/paquete_cpp/src/subscriber.cpp)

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

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    COMMSUB4["2.4. Subscriber Python"]
    COMMSUB4 --> COMMSUB4_1["Tipo de mensaje"]
    COMMSUB4 --> COMMSUB4_2["Nombre del topic"]
    COMMSUB4 --> COMMSUB4_3["QoS"]
    COMMSUB4 --> COMMSUB4_4["Callback"]
```


- [`legacy/paquete_python/paquete_python/subscriber.py`](https://github.com/IvanCS-Chenfu/ROS2/blob/main/legacy/paquete_python/paquete_python/subscriber.py)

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

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    COMMSUB5["2.5. Observar el grafo"]
    COMMSUB5 --> COMMSUB5_1["Nodos"]
    COMMSUB5 --> COMMSUB5_2["Topic"]
    COMMSUB5 --> COMMSUB5_3["Endpoints"]
    COMMSUB5 --> COMMSUB5_4["rqt_graph"]
```


La wiki anterior ya contenía esta captura de `rqt_graph`, que se conserva porque muestra visualmente la relación publisher-topic-subscriber:

<p align="center">
  <img width="996" alt="RQt Graph con publishers y subscribers" src="https://github.com/user-attachments/assets/c2f139df-55ad-4eb0-a505-39e850723642" />
</p>

> `rqt_graph` y las herramientas de introspección se desarrollan en [Herramientas e Inspección](https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion).

<a id="2-6-comandos-topic"></a>

## 2.6. Inspección rápida

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    COMMSUB6["2.6. Inspección rápida"]
    COMMSUB6 --> COMMSUB6_1["list"]
    COMMSUB6 --> COMMSUB6_2["type"]
    COMMSUB6 --> COMMSUB6_3["info -v"]
    COMMSUB6 --> COMMSUB6_4["echo/pub"]
```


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


<a id="2-7-lectura-guiada-legacy"></a>

## 2.7. Lectura guiada del código `legacy`

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    COMMSUB7["2.7. Lectura guiada del código `legacy`"]
    COMMSUB7 --> COMMSUB7_1["Concepto"]
    COMMSUB7 --> COMMSUB7_2["Configuración"]
    COMMSUB7 --> COMMSUB7_3["Uso"]
    COMMSUB7 --> COMMSUB7_4["Verificación"]
```


El repositorio antiguo se conservará bajo `legacy/`. No se presenta como API canónica: se utiliza para entender un ejemplo real y detectar qué puede mejorarse cuando se escriba el código nuevo.

### 2.7.1. Publisher C++ completo

Código histórico previsto en `legacy/paquete_cpp/src/publisher.cpp`:

```cpp
#include "rclcpp/rclcpp.hpp"
#include <geometry_msgs/msg/twist.hpp>
#include <chrono>                       // Necesario para poner 500ms
using namespace std::chrono_literals;   // <-- habilita 500ms, 1s, etc.

class Clase_Publisher : public rclcpp::Node
{
    public:
        Clase_Publisher() : rclcpp::Node("nodo_publisher_cpp")
        {
            // Le damos al objeto del publicador el tipo de mensaje, el tópico en el que se publicará y el tamaño del buffer.
            objeto_publisher = this->create_publisher<geometry_msgs::msg::Twist>("/nombre_topico",10);
            
            // Cada 0.5 segundos se llama a la función "enviar_twist".
            objeto_timer = this->create_wall_timer(500ms, std::bind(&Clase_Publisher::enviar_twist, this));
        }
    private:

        void enviar_twist()
        {
            geometry_msgs::msg::Twist msg;      // Creamos el mensaje tipo Twist.

            // Damos valores
            msg.linear.x = -1;
            msg.linear.y = -2;
            msg.linear.z = -3;
            msg.angular.x = -4;
            msg.angular.y = -5;
            msg.angular.z = -6;

            objeto_publisher->publish(msg);     // Publicamos el mensaje tipo Twist en el tópico dicho anteriormente.
        }
        
        rclcpp::Publisher<geometry_msgs::msg::Twist>::SharedPtr objeto_publisher;   // Creamos el objeto del publicador.
        rclcpp::TimerBase::SharedPtr objeto_timer;                                  // Creamos el objeto del timer.
};

int main(int argc, char * argv[])
{
    rclcpp::init(argc, argv);

    auto objeto_nodo = std::make_shared<Clase_Publisher>();
    rclcpp::spin(objeto_nodo);

    rclcpp::shutdown();
    return 0;
}
```

#### Paso 1 — cabeceras y tipo de mensaje

`rclcpp/rclcpp.hpp` proporciona la API de nodos C++; `geometry_msgs/msg/twist.hpp` aporta el tipo `Twist`. El tipo forma parte del contrato del topic: un subscriber que espere otro tipo no podrá conectarse correctamente a ese endpoint.

#### Paso 2 — herencia de `rclcpp::Node`

`Clase_Publisher` hereda de `rclcpp::Node`. El constructor base registra el nombre del nodo. En código nuevo conviene elegir nombres semánticos y seguir una convención consistente, evitando que el nombre del ejecutable y el nombre del nodo se confundan.

#### Paso 3 — `create_publisher`

```cpp
objeto_publisher = this->create_publisher<geometry_msgs::msg::Twist>("/nombre_topico", 10);
```

El primer argumento es el nombre del topic. El segundo **no debe explicarse simplemente como “tamaño del buffer”**. La sobrecarga con un entero construye una configuración QoS basada en una profundidad de historial; para comprender el comportamiento real hay que pensar en `History`, `Depth`, `Reliability`, `Durability` y compatibilidad entre endpoints.

#### Paso 4 — timer

El timer no pertenece al publisher; es una fuente de eventos que llama periódicamente a `enviar_twist`. El executor ejecutará el callback cuando corresponda. Esta distinción es importante: un publisher puede publicar desde un timer, desde un subscriber, desde un service, desde una action o desde cualquier lógica del nodo.

#### Paso 5 — construir y publicar el mensaje

`Twist` contiene `linear` y `angular`, ambos `Vector3`. El ejemplo rellena seis componentes y llama a `publish(msg)`. En un robot diferencial real normalmente interesarían sobre todo `linear.x` y `angular.z`, no los seis campos arbitrariamente.

### 2.7.2. Publisher Python completo

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist

class Clase_Publisher(Node):
    def __init__(self):
        super().__init__("nodo_publisher_python")
        
        # Creamos el objeto del publicador añadiendo el tipo de mensaje, el tópico en el que se publicará y el tamaño del buffer.
        self.objeto_publisher = self.create_publisher(Twist,"/nombre_topico",10) 
        
        self.timer_ = self.create_timer(0.5,self.enviar_twist)  # Cada 0.5 segundos se llama a la función "enviar_twist".
        
    def enviar_twist(self):
        msg = Twist()   # Creamos el mensaje tipo Twist.
        
        # Damos valores
        msg.linear.x = 1.0
        msg.linear.y = 2.0
        msg.linear.z = 3.0
        msg.angular.x = 4.0
        msg.angular.y = 5.0
        msg.angular.z = 6.0
        
        self.objeto_publisher.publish(msg)  # Publicamos el mensaje tipo Twist en el tópico dicho anteriormente.
    
def main(args=None):
    rclpy.init(args=args)
    
    objeto_nodo = Clase_Publisher()
    rclpy.spin(objeto_nodo) 
    
    rclpy.shutdown()
```

La secuencia conceptual es idéntica: crear nodo → crear publisher → crear timer → construir mensaje → publicar. La sintaxis cambia, pero el grafo ROS 2 resultante puede ser equivalente.

### 2.7.3. Subscriber C++ completo

```cpp
#include "rclcpp/rclcpp.hpp"
#include <geometry_msgs/msg/twist.hpp>
#include <chrono>                       // Necesario para poner 500ms
using namespace std::chrono_literals;   // <-- habilita 500ms, 1s, etc.

class Clase_Subscriber : public rclcpp::Node
{
    public:
        Clase_Subscriber() : rclcpp::Node("nodo_subscriber_cpp")
        {
            // Al crear el objeto del subscriptor, a parte de lo añadido en el publicador, deberemos añadir la función callback.
            // Esta función se llamará siempre que alguien publique algo en el tópico dado.
            objeto_subscriber = this->create_subscription<geometry_msgs::msg::Twist>
            ("/nombre_topico", 10, std::bind(&Clase_Subscriber::subscriber_callback, this, std::placeholders::_1));
        }
    private:
        void subscriber_callback(const geometry_msgs::msg::Twist msg)
        {
            RCLCPP_INFO(this->get_logger(), "%f,%f,%f,%f,%f,%f",msg.linear.x,msg.linear.y,msg.linear.z,msg.angular.x,msg.angular.y,msg.angular.z);
        }

        
        rclcpp::Subscription<geometry_msgs::msg::Twist>::SharedPtr objeto_subscriber;   // Creamos el objeto del subscriptor.
};

int main(int argc, char * argv[])
{
    rclcpp::init(argc, argv);

    auto objeto_nodo = std::make_shared<Clase_Subscriber>();
    rclcpp::spin(objeto_nodo);

    rclcpp::shutdown();
    return 0;
}
```

El subscriber añade un elemento esencial: **callback**. `create_subscription` registra una función que el executor podrá invocar cuando haya mensajes disponibles y compatibles con QoS.

En código C++ nuevo conviene recibir mensajes mediante una firma adecuada para evitar copias innecesarias; la API admite distintas formas y debe elegirse con criterio según versión y necesidades.

### 2.7.4. Subscriber Python completo

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist

class Clase_Subscriber(Node):
    def __init__(self):
        super().__init__("nodo_subscriber_python")
        
        # Al crear el objeto del subscriptor, a parte de lo añadido en el publicador, deberemos añadir la función callback.
        # Esta función se llamará siempre que alguien publique algo en el tópico dado.
        self.objeto_subscriber = self.create_subscription(Twist,"/nombre_topico", self.subscriber_callback, 10) 
        
    # Función Callback
    def subscriber_callback(self, msg: Twist):
        self.get_logger().info(str(msg))
        
def main(args=None):
    rclpy.init(args=args) 
    
    objeto_nodo = Clase_Subscriber() 
    rclpy.spin(objeto_nodo) 
    
    rclpy.shutdown()
```

La referencia retornada por `create_subscription` se guarda en `self.objeto_subscriber`. Mantener la referencia como atributo evita que el objeto deje de estar disponible por alcance/recogida de basura.

### 💡 Ideas importantes

- Publisher y subscriber comparten **nombre de topic, tipo e interacción QoS**, no una referencia directa entre sí.
- `spin()` permite al executor procesar callbacks; sin procesamiento de eventos un subscriber puede existir pero no ejecutar su función.
- Un timer es solo una fuente de callbacks; no es requisito de un publisher.
- El código `legacy` es útil para aprender, pero el futuro código nuevo puede mejorar nombres, QoS explícito, firmas de callbacks y separación de responsabilidades.

### ⚠️ Errores comunes

| Error | Por qué ocurre | Diagnóstico / corrección |
|---|---|---|
| interpretar `10` solo como “buffer” | se oculta la semántica QoS | estudiar `QoS`, `History` y `Depth` |
| publisher y subscriber no intercambian datos | nombre, tipo o QoS no compatibles | `ros2 topic info -v /topic` |
| callback no se ejecuta | executor no procesa eventos | comprobar `spin()`/executor |
| topic funciona en una máquina pero no otra | discovery/red/domain | revisar `ROS_DOMAIN_ID`, RMW y red |
| usar un topic para una petición que exige respuesta única | patrón equivocado | valorar service |

### 📝 Mini resumen

El ejemplo histórico permite reconocer todas las piezas mínimas de publish/subscribe, pero la nueva explicación separa claramente **tipo**, **nombre**, **QoS**, **callback** y **executor**.



---

## 📝 Mini resumen del apartado 2

- Publisher y subscriber se acoplan mediante **nombre, tipo y QoS**, no mediante referencias directas.
- El executor procesa callbacks; un subscriber necesita procesamiento de eventos para reaccionar.
- `rqt_graph` y la CLI permiten verificar el grafo real.
- El código `legacy` se conserva como ejemplo histórico, acompañado de correcciones conceptuales.

<a id="3-quality-of-service-qos"></a>

# 3. Quality of Service — QoS

## 📚 Bibliografía y enlaces de interés

- [QoS settings](https://docs.ros.org/en/iron/Concepts/Intermediate/About-Quality-of-Service-Settings.html) — Políticas y compatibilidad QoS.
- [DDS QoS background](https://design.ros2.org/articles/qos.html) — Motivación de QoS en ROS 2.
- [About ROS 2 topics](https://docs.ros.org/en/iron/Concepts/Basic/About-Topics.html) — Contexto oficial de endpoints y QoS en comunicación por topics.


## 🧠 Mapa del apartado 3

```mermaid
flowchart LR
    S3["3. Quality of Service — QoS"]
    S3 --> S3_1["3.1. History y Depth"]
    S3 --> S3_2["3.2. Reliability"]
    S3 --> S3_3["3.3. Durability"]
    S3 --> S3_4["3.4. Deadline, Lifespan y Liveliness"]
    S3 --> S3_5["3.5. Compatibilidad"]
    S3 --> S3_6["3.6. Ejemplo Python"]
    S3 --> S3_7["3.7. Ejemplo C++"]
```
QoS define **cómo** debe comportarse la comunicación, no qué datos contiene el mensaje.

> **Idea intuitiva:** una cámara puede preferir perder una imagen antes que acumular latencia; un comando crítico puede preferir reintentar la entrega. QoS permite expresar esas prioridades.

<a id="3-1-history-depth"></a>

## 3.1. History y Depth

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    COMMSUB8["3.1. History y Depth"]
    COMMSUB8 --> COMMSUB8_1["History"]
    COMMSUB8 --> COMMSUB8_2["KEEP_LAST"]
    COMMSUB8 --> COMMSUB8_3["Depth"]
    COMMSUB8 --> COMMSUB8_4["Cola"]
```


- `KEEP_LAST`: conservar las últimas muestras.
- `depth`: número máximo de muestras en esa cola.
- `KEEP_ALL`: intentar conservar todas dentro de límites del middleware.

<a id="3-2-reliability"></a>

## 3.2. Reliability

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    COMMSUB9["3.2. Reliability"]
    COMMSUB9 --> COMMSUB9_1["RELIABLE"]
    COMMSUB9 --> COMMSUB9_2["BEST_EFFORT"]
    COMMSUB9 --> COMMSUB9_3["Pérdidas"]
    COMMSUB9 --> COMMSUB9_4["Compatibilidad"]
```


| Política | Comportamiento típico |
|---|---|
| `RELIABLE` | intenta garantizar entrega; puede retransmitir |
| `BEST_EFFORT` | envía sin exigir retransmisión; útil para datos rápidos/sensores |

<a id="3-3-durability"></a>

## 3.3. Durability

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    COMMSUB10["3.3. Durability"]
    COMMSUB10 --> COMMSUB10_1["VOLATILE"]
    COMMSUB10 --> COMMSUB10_2["TRANSIENT_LOCAL"]
    COMMSUB10 --> COMMSUB10_3["Historial"]
    COMMSUB10 --> COMMSUB10_4["Late joiner"]
```


| Política | Idea |
|---|---|
| `VOLATILE` | un subscriber nuevo recibe datos futuros |
| `TRANSIENT_LOCAL` | el publisher puede conservar muestras para subscribers tardíos |

<a id="3-4-deadline-lifespan-liveliness"></a>

## 3.4. Deadline, Lifespan y Liveliness

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    COMMSUB11["3.4. Deadline, Lifespan y Liveliness"]
    COMMSUB11 --> COMMSUB11_1["Deadline"]
    COMMSUB11 --> COMMSUB11_2["Lifespan"]
    COMMSUB11 --> COMMSUB11_3["Liveliness"]
    COMMSUB11 --> COMMSUB11_4["Eventos"]
```


- **Deadline:** expectativa de frecuencia máxima entre muestras.
- **Lifespan:** tiempo durante el cual una muestra sigue siendo válida.
- **Liveliness:** mecanismo para determinar si un publisher continúa activo.

<a id="3-5-compatibilidad"></a>

## 3.5. Compatibilidad

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    COMMSUB12["3.5. Compatibilidad"]
    COMMSUB12 --> COMMSUB12_1["Requested"]
    COMMSUB12 --> COMMSUB12_2["Offered"]
    COMMSUB12 --> COMMSUB12_3["Endpoint"]
    COMMSUB12 --> COMMSUB12_4["Comunicación"]
```


Publisher y subscriber deben negociar políticas compatibles. Un caso clásico es un subscriber que exige `RELIABLE` frente a un publisher que solo ofrece `BEST_EFFORT`: pueden no conectarse.

Cuando un topic “existe” pero no llegan datos, comprobar QoS con:

```bash
ros2 topic info /nombre_topico -v
```

<a id="3-6-qos-python"></a>

## 3.6. Ejemplo Python

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    COMMSUB13["3.6. Ejemplo Python"]
    COMMSUB13 --> COMMSUB13_1["QoSProfile"]
    COMMSUB13 --> COMMSUB13_2["History"]
    COMMSUB13 --> COMMSUB13_3["Reliability"]
    COMMSUB13 --> COMMSUB13_4["Publisher"]
```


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

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    COMMSUB14["3.7. Ejemplo C++"]
    COMMSUB14 --> COMMSUB14_1["rclcpp::QoS"]
    COMMSUB14 --> COMMSUB14_2["KeepLast"]
    COMMSUB14 --> COMMSUB14_3["best_effort"]
    COMMSUB14 --> COMMSUB14_4["Publisher"]
```


```cpp
auto qos = rclcpp::QoS(rclcpp::KeepLast(10));
qos.best_effort();

objeto_publisher =
    this->create_publisher<geometry_msgs::msg::Twist>("/nombre_topico", qos);
```

> **TODO — código futuro:** ejemplo grande que permita alternar `RELIABLE/BEST_EFFORT` y provocar deliberadamente una incompatibilidad para observarla con CLI.

> **TODO — imagen futura:** matriz visual de compatibilidad QoS con casos compatibles/incompatibles.

---


---

## 📝 Mini resumen del apartado 3

- QoS describe cómo se almacena, entrega y supervisa la comunicación.
- `Depth` solo tiene sentido dentro de una política de historial; no debe reducirse a la palabra “buffer”.
- `Reliability` y `Durability` cambian el comportamiento observable y pueden impedir compatibilidad entre endpoints.
- Para depurar QoS, `ros2 topic info -v` es una de las herramientas principales.

## ➡️ Continuación de la hoja

### [Comunicación en ROS 2 (2) →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(2))

- **4. Services y Clients**
- servidor, cliente, asincronía, CLI y lectura guiada de los ejemplos `legacy`

[⬆️ Volver al índice principal](#indice)  
[🏠 Volver a ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki)
