<a id="inicio-comunicacion-2"></a>

# Comunicación en ROS 2 (2)

> Continuación de la hoja **Comunicación en ROS 2**. Esta página desarrolla el apartado **4. Services y Clients** con semántica, interfaz, ciclo de petición/respuesta, asincronía, CLI y una lectura guiada del código `legacy`.

## ⬅️ Páginas anteriores

- [Volver a Comunicación en ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2)

## ➡️ Páginas siguientes

- [Ir a Comunicación en ROS 2 (3)](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(3))

<a id="indice-local"></a>

## 📑 Índice de esta segunda página

4. [Services y Clients](#4-servicios-y-clientes)
   - [4.1. Modelo petición/respuesta](#4-1-modelo-peticionrespuesta)
   - [4.2. Interfaz `.srv`](#4-2-interfaz-srv)
   - [4.3. Servidor](#4-3-servidor)
   - [4.4. Cliente y asincronía](#4-4-cliente-y-asincronia)
   - [4.5. CLI](#4-5-cli)
   - [4.6. Lectura guiada C++](#4-6-lectura-guiada-c)
   - [4.7. Lectura guiada Python](#4-7-lectura-guiada-python)
   - [4.8. Diseño y errores frecuentes](#4-8-diseno-y-errores-frecuentes)

---

<a id="4-servicios-y-clientes"></a>

# 4. Services y Clients

## 📚 Bibliografía y enlaces de interés

- [About ROS 2 services](https://docs.ros.org/en/iron/Concepts/Basic/About-Services.html) — Modelo conceptual.
- [Understanding services](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Services/Understanding-ROS2-Services.html) — Inspección desde terminal.
- [Writing a simple service and client — C++](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Cpp-Service-And-Client.html) — Ejemplo oficial.
- [Writing a simple service and client — Python](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Service-And-Client.html) — Ejemplo oficial.

## 🧠 Mapa del apartado 4

```mermaid
flowchart LR
    C["Client"] -->|"Request"| S["Service Server"]
    S -->|"Response"| C
    I["Interfaz .srv"] --> C
    I --> S
    E["Executor"] --> S
```

<a id="4-1-modelo-peticionrespuesta"></a>

## 4.1. Modelo petición/respuesta

Un service representa una operación **remota y breve**. El cliente construye una petición de un tipo conocido, la envía al nombre del servicio y obtiene una respuesta correlacionada con esa petición. El servidor puede atender peticiones de distintos clientes; el cliente no necesita conocer el proceso o lenguaje que implementa el servidor.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RQ["Construir Request"] --> SEND["Enviar"] --> CB["Callback servidor"] --> RP["Construir Response"] --> FUT["Future / resultado cliente"]
```

No debe confundirse un service con una llamada de función local. Entre cliente y servidor existe middleware, serialización, discovery, scheduling y posibilidad de fallo.

### Cuándo usarlo

Buenos ejemplos:

- resetear un estado;
- activar/desactivar una función que responde rápido;
- consultar una propiedad puntual;
- pedir un cálculo breve.

Mal ejemplo: una maniobra de 30 segundos con progreso. En ese caso una action expresa mejor la semántica.

<a id="4-2-interfaz-srv"></a>

## 4.2. Interfaz `.srv`

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM1_4_2["4.2. Interfaz `.srv`"]
    RM1_4_2 --> RM1_4_2_1["Request"]
    RM1_4_2 --> RM1_4_2_2["---"]
    RM1_4_2 --> RM1_4_2_3["Response"]
    RM1_4_2 --> RM1_4_2_4["rosidl"]
```


La interfaz histórica es:

```srv
int64 a
geometry_msgs/Twist twist
---
float64 media_twist
geometry_msgs/Twist new_twist
```

El separador `---` divide **Request** y **Response**. La interfaz es independiente del lenguaje: el mismo contrato puede generar tipos C++ y Python.

> [!NOTE]
> En la reorganización futura del repositorio, conviene que las interfaces personalizadas vivan en un paquete canónico compartido, no duplicadas en paquetes de implementación C++ y Python.

<a id="4-3-servidor"></a>

## 4.3. Servidor

El servidor registra un callback mediante `create_service`. El callback recibe la petición y construye la respuesta. El trabajo del callback debe ser apropiado para el modelo de servicio y para la estrategia del executor: bloquear durante mucho tiempo puede impedir atender otros callbacks en un executor de un solo hilo.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    CS["create_service"] --> DISC["Service visible"] --> REQ["Request"] --> CB["Callback"] --> RESP["Response"]
```

<a id="4-4-cliente-y-asincronia"></a>

## 4.4. Cliente y asincronía

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM2_4_4["4.4. Cliente y asincronía"]
    RM2_4_4 --> RM2_4_4_1["Disponibilidad"]
    RM2_4_4 --> RM2_4_4_2["Request"]
    RM2_4_4 --> RM2_4_4_3["Future"]
    RM2_4_4 --> RM2_4_4_4["Response"]
```


Un cliente debe comprobar disponibilidad o gestionar el caso en que el servidor aún no exista. En ROS 2 es habitual enviar la petición de forma asíncrona y recibir un `future`/callback en lugar de bloquear ciegamente el hilo.

### Idea fundamental

“Asíncrono” no significa “mágicamente paralelo”. Significa que la API devuelve un objeto/estado pendiente y el resultado se completará cuando el sistema procese la respuesta. El executor y el contexto de callbacks siguen importando.

<a id="4-5-cli"></a>

## 4.5. CLI

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM3_4_5["4.5. CLI"]
    RM3_4_5 --> RM3_4_5_1["list"]
    RM3_4_5 --> RM3_4_5_2["type"]
    RM3_4_5 --> RM3_4_5_3["interface show"]
    RM3_4_5 --> RM3_4_5_4["call"]
```


```bash
ros2 service list
ros2 service list -t
ros2 service type /Nombre_Servicio
ros2 interface show interfaces_paquete_python/srv/VarServicio
```

Llamada manual, adaptando los campos al tipo exacto:

```bash
ros2 service call /Nombre_Servicio interfaces_paquete_python/srv/VarServicio "{a: 2, twist: {linear: {x: 1.0, y: 2.0, z: 3.0}, angular: {x: 0.1, y: 0.2, z: 0.3}}}"
```

Antes de copiar un YAML complejo, usa `ros2 interface show` para comprobar estructura y tipos.

<a id="4-6-lectura-guiada-c"></a>

## 4.6. Lectura guiada C++

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM4_4_6["4.6. Lectura guiada C++"]
    RM4_4_6 --> RM4_4_6_1["Includes"]
    RM4_4_6 --> RM4_4_6_2["API"]
    RM4_4_6 --> RM4_4_6_3["Flujo"]
    RM4_4_6 --> RM4_4_6_4["Mejoras"]
```


### Servidor histórico

```cpp
#include "rclcpp/rclcpp.hpp"

#include "paquete_cpp/srv/var_servicio.hpp"         // Añadir interfaz usada en el servicio.
#include <geometry_msgs/msg/twist.hpp>              // Añadir dependencia de la interfaz.

class Clase_Servicio : public rclcpp::Node
{
    public:
        using VarServicio = paquete_cpp::srv::VarServicio;
        
        Clase_Servicio() : rclcpp::Node("nombre_servicio_cpp")
        {
            // Le damos al objeto del servidor el tipo de interfaz a utilizar, el nombre del servicio el cual
            // el cliente debe llamar para acceder a él, y el nombre de la función callback.
            // Esta función se llamará siempre que alguien llame al servicio
           objeto_servicio = this->create_service<VarServicio>
           ("Nombre_Servicio", std::bind(&Clase_Servicio::servicio_callback, this, std::placeholders::_1, std::placeholders::_2, std::placeholders::_3));
        }
    private:

    // Función Callback
    void servicio_callback(
        const std::shared_ptr<rmw_request_id_t>,
        const std::shared_ptr<VarServicio::Request> request,
        std::shared_ptr<VarServicio::Response> response)
    {   
        // Recibe los datos "twist" dados por el cliente y hace la media).
        response->media_twist = (request->twist.linear.x + request->twist.linear.y + request->twist.linear.z 
                                 + request->twist.angular.x + request->twist.angular.y + request->twist.angular.z) / 6.0;

        RCLCPP_INFO(this->get_logger(), "Se ha recibido: (l_x = %f, l_y = %f, l_z = %f, a_x = %f, a_y = %f, a_z = %f)\nLa media: (media = %f)",
                                        request->twist.linear.x, request->twist.linear.y, request->twist.linear.z,
                                        request->twist.angular.x, request->twist.angular.y, request->twist.angular.z,
                                        response->media_twist);
        
        // Recibe los datos dados por el cliente y multiplica a * twist).
        // "response" se devuelve al cliente cuando el callback finaliza
        response->new_twist.linear.x  = request->a * request->twist.linear.x;
        response->new_twist.linear.y  = request->a * request->twist.linear.y;
        response->new_twist.linear.z  = request->a * request->twist.linear.z;
        response->new_twist.angular.x = request->a * request->twist.angular.x;
        response->new_twist.angular.y = request->a * request->twist.angular.y;
        response->new_twist.angular.z = request->a * request->twist.angular.z;
        
        RCLCPP_INFO(this->get_logger(), "Se ha recibido: (a = %ld)", request->a);   
    }

    // Creamos el objeto del servicio.
    rclcpp::Service<VarServicio>::SharedPtr objeto_servicio;

};

int main(int argc, char * argv[])
{
    rclcpp::init(argc, argv);

    auto objeto_nodo = std::make_shared<Clase_Servicio>();
    rclcpp::spin(objeto_nodo); 

    rclcpp::shutdown(); 
    return 0;
}
```

Puntos que deben entenderse:

1. `using VarServicio = ...` simplifica nombres de tipos generados.
2. `create_service<VarServicio>` asocia tipo + nombre + callback.
3. `Request` es de solo lectura en el callback; `Response` se rellena para devolverla.
4. El ejemplo calcula una media y construye un `Twist` escalado; esa lógica es demostrativa, no una API robótica recomendada.
5. El primer parámetro `rmw_request_id_t` contiene metadatos de la petición y puede omitirse con sobrecargas distintas cuando la API lo permita.

### Cliente histórico

```cpp
#include "rclcpp/rclcpp.hpp"

#include "paquete_cpp/srv/var_servicio.hpp"      // Añadir interfaz usada en el servicio.
#include <geometry_msgs/msg/twist.hpp>           // Añadir dependencia de la interfaz.

#include <chrono>                       // Necesario para poner 1s
using namespace std::chrono_literals;   // <-- habilita 500ms, 1s, etc.

class Clase_Cliente : public rclcpp::Node 
{
    public:
        using VarServicio = paquete_cpp::srv::VarServicio;

        Clase_Cliente() : rclcpp::Node("nombre_cliente_cpp")  
        {
            // Creamos el objeto del cliente añadiendo el tipo de interfaz a utilizar, el nombre del servicio al que llamar.
            objeto_cliente = this->create_client<VarServicio>("Nombre_Servicio");

            // Bucle del que no sale hasta que el cliente encuentre al servidor querido. Se repite cada 1 segundo.
            while (!objeto_cliente->wait_for_service(1s)) 
            {
                RCLCPP_INFO(this->get_logger(), "Servicio no disponible");
            }

            request = std::make_shared<VarServicio::Request>();   // Creamos el objeto de la datos a enviar.
        }

        auto enviar_datos(int64_t a, double twist_1, double twist_2)
        {
            RCLCPP_INFO(this->get_logger(), "Datos obtenidos");

            // Declaramos los valores a enviar al servicio
            request->a = a;
            request->twist.linear.x = twist_1;
            request->twist.linear.y = twist_1;
            request->twist.linear.z = twist_1;

            request->twist.angular.x = twist_2;
            request->twist.angular.y = twist_2;
            request->twist.angular.z = twist_2;

            auto future_result = objeto_cliente->async_send_request(request);   // Enviamos los valores al servicio y obtenemos una respuesta.

            rclcpp::spin_until_future_complete(this->get_node_base_interface(), future_result);     // Nos quedamos en bucle esperando hasta recibir la respuesta.
      
            return future_result.get();
        }
    private:
        
        rclcpp::Client<VarServicio>::SharedPtr objeto_cliente;
        std::shared_ptr<VarServicio::Request> request;
};

int main(int argc, char * argv[])
{
    rclcpp::init(argc, argv);

    auto objeto_nodo = std::make_shared<Clase_Cliente>();

    auto response = objeto_nodo->enviar_datos(std::stoll(argv[1]), std::stod(argv[2]), std::stod(argv[3]));

    RCLCPP_INFO(objeto_nodo->get_logger(), "Resultado del Servicio: (Media = %f) y (Nuevo Twist = [%f, %f, %f], [%f, %f, %f])",
      response->media_twist,
      response->new_twist.linear.x, response->new_twist.linear.y, response->new_twist.linear.z,
      response->new_twist.angular.x, response->new_twist.angular.y, response->new_twist.angular.z);

    rclcpp::spin(objeto_nodo);  

    rclcpp::shutdown();
    return 0;
}
```

El cliente muestra varios conceptos a separar mentalmente: esperar al servicio, construir Request, enviar asíncronamente y procesar respuesta. En código nuevo conviene evitar patrones que puedan provocar deadlocks al mezclar waits síncronos, callbacks y executors sin entender el callback group.

<a id="4-7-lectura-guiada-python"></a>

## 4.7. Lectura guiada Python

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM5_4_7["4.7. Lectura guiada Python"]
    RM5_4_7 --> RM5_4_7_1["Imports"]
    RM5_4_7 --> RM5_4_7_2["API"]
    RM5_4_7 --> RM5_4_7_3["Flujo"]
    RM5_4_7 --> RM5_4_7_4["Mejoras"]
```


### Servidor histórico

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node

from interfaces_paquete_python.srv import VarServicio       # Añadir interfaz usada en el servicio.
from geometry_msgs.msg import Twist                         # Añadir dependencia de la interfaz

class Clase_Servicio(Node):

    def __init__(self):
        super().__init__("nombre_servicio_python")
        
        # Creamos el objeto del servidor añadiendo el tipo de interfaz a utilizar, el nombre del servicio el cual
        # el cliente debe llamar para acceder a él, y el nombre de la función callback.
        # Esta función se llamará siempre que alguien llame al servicio
        self.objeto_servicio = self.create_service(VarServicio, 'Nombre_Servicio', self.servicio_callback)

    # Función Callback
    def servicio_callback(self, request, response):
        
        # Recibe los datos "twist" dados por el cliente y hace la media).
        response.media_twist = (request.twist.linear.x + request.twist.linear.y + request.twist.linear.z 
                                + request.twist.angular.x + request.twist.angular.y + request.twist.angular.z)/6.0
        
        self.get_logger().info("Se ha recibido: (l_x = %f, l_y = %f, l_z = %f, a_x = %f, a_y = %f, a_z = %f)\nLa media: (media = %f)" %
                               (request.twist.linear.x, request.twist.linear.y, request.twist.linear.z,
                                request.twist.angular.x, request.twist.angular.y, request.twist.angular.z,
                                response.media_twist))
        
        # Recibe los datos dados por el cliente y multiplica a * twist).
        response.new_twist = Twist()
        response.new_twist.linear.x = request.a * request.twist.linear.x
        response.new_twist.linear.y = request.a * request.twist.linear.y
        response.new_twist.linear.z = request.a * request.twist.linear.z
        
        response.new_twist.angular.x = request.a * request.twist.angular.x
        response.new_twist.angular.y = request.a * request.twist.angular.y
        response.new_twist.angular.z = request.a * request.twist.angular.z
        
        self.get_logger().info("Se ha recibido: (a = %d)" % (request.a))
        
        return response     # Devuelve al cliente la respuesta.

def main(args=None):
    rclpy.init(args=args)
    
    objeto_nodo = Clase_Servicio()
    rclpy.spin(objeto_nodo)
    
    rclpy.shutdown()
    
if __name__ == '__main__':
    main()
```

### Cliente histórico

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node

import sys              # Es solo para el ejemplo, sirve para enviar datos por la terminal.
from interfaces_paquete_python.srv import VarServicio       # Añadir interfaz usada en el servicio.
from geometry_msgs.msg import Twist                         # Añadir dependencia de la interfaz

class Clase_Cliente(Node):

    def __init__(self):
        super().__init__("nombre_cliente_python")
        
        # Creamos el objeto del cliente añadiendo el tipo de interfaz a utilizar, el nombre del servicio al que llamar.
        self.objeto_cliente = self.create_client(VarServicio, 'Nombre_Servicio')  

        # Bucle del que no sale hasta que el cliente encuentre al servidor querido. Se repite cada 1 segundo.
        while not self.objeto_cliente.wait_for_service(timeout_sec=1.0):
            self.get_logger().info("Servicio no disponible")
            
        self.request = VarServicio.Request()    # Creamos el objeto de la datos a enviar.
        
    def enviar_datos(self, a, twist_1, twist_2):
        self.get_logger().info("Datos Obtenidos")
        
        # Declaramos los valores a enviar al servicio
        self.request.a = a
        
        self.request.twist = Twist()
        self.request.twist.linear.x = twist_1
        self.request.twist.linear.y = twist_1
        self.request.twist.linear.z = twist_1
        
        self.request.twist.angular.x = twist_2
        self.request.twist.angular.y = twist_2
        self.request.twist.angular.z = twist_2
        
        self.future = self.objeto_cliente.call_async(self.request)  # Enviamos los valores al servicio y obtenemos una respuesta.
        
        rclpy.spin_until_future_complete(self,self.future)  # Nos quedamos en bucle esperando hasta recibir la respuesta.
        
        return self.future.result()
        

def main():
    rclpy.init()
    
    objeto_nodo = Clase_Cliente()
    
    response = objeto_nodo.enviar_datos(int(sys.argv[1]), float(sys.argv[2]), float(sys.argv[3]))
    objeto_nodo.get_logger().info("Resultado del Servicio: (Media =  %f) y (Nuevo Twist = [%f, %f, %f], [%f, %f, %f])" % 
                                  (response.media_twist, 
                                   response.new_twist.linear.x, response.new_twist.linear.y, response.new_twist.linear.z,
                                   response.new_twist.angular.x, response.new_twist.angular.y, response.new_twist.angular.z))
    rclpy.spin(objeto_nodo)
    
    rclpy.shutdown()
```

Python hace visible el mismo contrato con menos sintaxis de tipos, pero los problemas distribuidos son los mismos: el servicio puede no existir, la respuesta puede tardar, la interfaz debe coincidir y el executor debe procesar eventos.

<a id="4-8-diseno-y-errores-frecuentes"></a>

## 4.8. Diseño y errores frecuentes

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM6_4_8["4.8. Diseño y errores frecuentes"]
    RM6_4_8 --> RM6_4_8_1["Semántica"]
    RM6_4_8 --> RM6_4_8_2["Dependencias"]
    RM6_4_8 --> RM6_4_8_3["Executor"]
    RM6_4_8 --> RM6_4_8_4["Diagnóstico"]
```


### 💡 Ideas importantes

- El `.srv` es el contrato; servidor y cliente son implementaciones.
- La petición/respuesta debe ser breve si se modela como service.
- C++ y Python pueden interoperar si comparten interfaz y middleware compatible.
- Esperar a un servidor no debe confundirse con ejecutar el servidor.

### ⚠️ Errores comunes

| Error | Por qué ocurre | Solución / aclaración |
|---|---|---|
| usar `.src` en documentación | confusión tipográfica histórica | la extensión es `.srv` |
| interfaz duplicada en varios paquetes | no existe fuente canónica | crear un paquete compartido de interfaces |
| dependencia de interfaz no declarada | el código importa un paquete que `package.xml` no declara | añadir dependencia explícita al rehacer el repositorio |
| bloquear mucho tiempo el callback | service mal elegido o executor mal entendido | usar action o rediseñar trabajo |
| cliente no encuentra servicio | nombre/namespace/discovery | `ros2 service list -t` y revisar FQN |
| request CLI falla | YAML o tipo incorrecto | `ros2 interface show` antes de llamar |

## 📝 Mini resumen del apartado 4

Un service modela una interacción puntual de petición/respuesta. La robustez depende tanto del contrato `.srv` como de la gestión de disponibilidad, asincronía y callbacks.

---

## ➡️ Continuación de la hoja

### [Comunicación en ROS 2 (3) →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(3))

- **5. Actions**
- **6. Comparación y diseño**
- **7. Errores y diagnóstico**

[⬆️ Volver al índice de esta página](#indice-local)  
[🏠 Volver al índice principal de Comunicación en ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2#indice)
