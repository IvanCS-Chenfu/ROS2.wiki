<a id="inicio-comunicacion-3"></a>

# Comunicación en ROS 2 (3)

> Tercera y última página física de **Comunicación en ROS 2**. Desarrolla Actions, compara los tres mecanismos de comunicación y reúne un procedimiento de diagnóstico.

## ⬅️ Páginas anteriores

- [Volver a Comunicación en ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2)
- [Volver a Comunicación en ROS 2 (2)](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2-(2))

<a id="indice-local"></a>

## 📑 Índice de esta tercera página

5. [Actions](#5-actions)
   - [5.1. Modelo Goal/Feedback/Result](#5-1-modelo-goalfeedbackresult)
   - [5.2. Interfaz `.action`](#5-2-interfaz-action)
   - [5.3. Servidor de acciones](#5-3-servidor-de-acciones)
   - [5.4. Cliente de acciones](#5-4-cliente-de-acciones)
   - [5.5. Cancelación y concurrencia](#5-5-cancelacion-y-concurrencia)
   - [5.6. Lectura guiada del código legacy](#5-6-lectura-guiada-del-codigo-legacy)
6. [Comparación y diseño](#6-comparacion-y-diseno)
7. [Errores y diagnóstico](#7-errores-y-diagnostico)

---

<a id="5-actions"></a>

# 5. Actions

## 📚 Bibliografía y enlaces de interés

- [About ROS 2 actions](https://docs.ros.org/en/iron/Concepts/Basic/About-Actions.html) — Semántica de actions.
- [Understanding actions](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Actions/Understanding-ROS2-Actions.html) — CLI.
- [Writing an action server/client — C++](https://docs.ros.org/en/iron/Tutorials/Intermediate/Writing-an-Action-Server-Client/Cpp.html) — Ejemplo oficial.
- [Writing an action server/client — Python](https://docs.ros.org/en/iron/Tutorials/Intermediate/Writing-an-Action-Server-Client/Py.html) — Ejemplo oficial.

## 🧠 Mapa del apartado 5

```mermaid
flowchart LR
    CL["Action Client"] -->|"Goal"| AS["Action Server"]
    AS -->|"Feedback"| CL
    AS -->|"Result"| CL
    CL -->|"Cancel request"| AS
```

<a id="5-1-modelo-goalfeedbackresult"></a>

## 5.1. Modelo Goal/Feedback/Result

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM1_5_1["5.1. Modelo Goal/Feedback/Result"]
    RM1_5_1 --> RM1_5_1_1["Goal"]
    RM1_5_1 --> RM1_5_1_2["Feedback"]
    RM1_5_1 --> RM1_5_1_3["Result"]
    RM1_5_1 --> RM1_5_1_4["Estado"]
```


Una action representa una operación que dura lo suficiente como para que tenga sentido hablar de **aceptación del objetivo, progreso, resultado y cancelación**. Internamente utiliza varios mecanismos ROS 2, pero el programador trabaja con una abstracción unificada.

Ejemplo conceptual para el futuro robot diferencial:

```text
Goal:     distancia_objetivo = 2.0 m
Feedback: distancia_recorrida = 0.8 m
Result:   exito = true, distancia_final = 2.01 m
```

<a id="5-2-interfaz-action"></a>

## 5.2. Interfaz `.action`

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM2_5_2["5.2. Interfaz `.action`"]
    RM2_5_2 --> RM2_5_2_1["Goal"]
    RM2_5_2 --> RM2_5_2_2["---"]
    RM2_5_2 --> RM2_5_2_3["Result"]
    RM2_5_2 --> RM2_5_2_4["Feedback"]
```


Interfaz histórica:

```action
int32 a
int32 b
---
float64[] valores
---
geometry_msgs/Vector3 entre
```

Una interfaz action contiene tres partes separadas por `---`: Goal, Result y Feedback. Al rehacer los ejemplos, conviene elegir nombres de campos que expresen unidades y semántica con mayor claridad.

<a id="5-3-servidor-de-acciones"></a>

## 5.3. Servidor de acciones

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM3_5_3["5.3. Servidor de acciones"]
    RM3_5_3 --> RM3_5_3_1["create_service"]
    RM3_5_3 --> RM3_5_3_2["Callback"]
    RM3_5_3 --> RM3_5_3_3["Response"]
    RM3_5_3 --> RM3_5_3_4["Executor"]
```


El servidor debe tomar decisiones distintas:

1. ¿Acepto o rechazo el goal?
2. Si acepto, ¿lo ejecuto inmediatamente o lo difiero?
3. ¿Acepto una petición de cancelación?
4. Durante la ejecución, ¿compruebo realmente que el goal está cancelándose?
5. ¿Termino con `succeed`, `canceled` o `abort` según corresponda?

Aceptar un goal **no implementa automáticamente preemption** ni una cola de goals. Esa política pertenece al diseño del servidor.

<a id="5-4-cliente-de-acciones"></a>

## 5.4. Cliente de acciones

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM4_5_4["5.4. Cliente de acciones"]
    RM4_5_4 --> RM4_5_4_1["list"]
    RM4_5_4 --> RM4_5_4_2["type"]
    RM4_5_4 --> RM4_5_4_3["interface show"]
    RM4_5_4 --> RM4_5_4_4["call"]
```


El cliente construye opciones/callbacks para observar:

- respuesta al envío del goal;
- feedback periódico;
- resultado final;
- opcionalmente cancelación.

Un cliente robusto debe gestionar que el servidor no esté disponible o que el goal sea rechazado.

<a id="5-5-cancelacion-y-concurrencia"></a>

## 5.5. Cancelación y concurrencia

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM5_5_5["5.5. Cancelación y concurrencia"]
    RM5_5_5 --> RM5_5_5_1["Cancel request"]
    RM5_5_5 --> RM5_5_5_2["is_canceling"]
    RM5_5_5 --> RM5_5_5_3["canceled"]
    RM5_5_5 --> RM5_5_5_4["Concurrencia"]
```


El código histórico acepta cancelación en el callback correspondiente, pero eso **no basta**. La función que realiza el trabajo debe consultar periódicamente el estado del goal y terminar como cancelada si corresponde.

Pseudocódigo:

```cpp
while (trabajo_pendiente) {
    if (goal_handle->is_canceling()) {
        // construir resultado parcial si aplica
        goal_handle->canceled(result);
        return;
    }

    // hacer una unidad pequeña de trabajo
    // publicar feedback
}

goal_handle->succeed(result);
```

Si una única iteración bloquea durante muchos segundos, la cancelación seguirá siendo poco reactiva aunque exista la comprobación.

<a id="5-6-lectura-guiada-del-codigo-legacy"></a>

## 5.6. Lectura guiada del código `legacy`

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM6_5_6["5.6. Lectura guiada del código `legacy`"]
    RM6_5_6 --> RM6_5_6_1["Servidor"]
    RM6_5_6 --> RM6_5_6_2["Cliente"]
    RM6_5_6 --> RM6_5_6_3["Problemas reales"]
    RM6_5_6 --> RM6_5_6_4["Mejoras"]
```


### Servidor C++ histórico

```cpp
#include "rclcpp/rclcpp.hpp"
#include <rclcpp_action/rclcpp_action.hpp>                      // Librería necesaria para crear la acción.
#include <memory>
#include <thread>

#include "paquete_cpp/action/var_action.hpp"        // Añadir interfaz usada en el servicio.
#include <geometry_msgs/msg/vector3.hpp>            // Añadir dependencia de la interfaz

// Para el Ejemplo
#include <vector>
#include <chrono>


class Clase_Servicio_Accion : public rclcpp::Node
{
    public:
        using VarAction = paquete_cpp::action::VarAction;
        using GoalHandleVarAction = rclcpp_action::ServerGoalHandle<VarAction>;

        Clase_Servicio_Accion() : rclcpp::Node("nombre_servicio_accion_cpp")
        {
            // Añadimos al objeto del servidor de la acción el tipo de interfaz a utilizar, el nombre de la acción el cual
            // el cliente de la acción debe llamar para acceder a él, y el nombre de las función callback (explicadas después).
            objeto_servicio_accion = rclcpp_action::create_server<VarAction>(this, "Nombre_Accion",
                std::bind(&Clase_Servicio_Accion::handle_goal, this, std::placeholders::_1, std::placeholders::_2),
                std::bind(&Clase_Servicio_Accion::handle_cancel, this, std::placeholders::_1),
                std::bind(&Clase_Servicio_Accion::handle_accepted, this, std::placeholders::_1));

        }
    private:

        // Se llama cuando el cliente de la acción realiza la petición
        rclcpp_action::GoalResponse handle_goal(const rclcpp_action::GoalUUID &, std::shared_ptr<const VarAction::Goal> goal)
        {
            (void)goal;
            RCLCPP_INFO(this->get_logger(), "Goal recibido: a=%d, b=%d", goal->a, goal->b);

            // Si devolvemos (ACCEPT_AND_EXECUTE) se llama a la función "handle_accepted" (y se interrumpe la acción anterior)
            // Si devolvemos (ACCEPT_AND_DEFER) se espera a que termine la acción anterior y se llama a "handle_accepted"
            // Si devolvemos (REJECT) rechazamos el goal y no se llama a "handle_accepted"
            return rclcpp_action::GoalResponse::ACCEPT_AND_EXECUTE;
        }

        // Se llama cuando el cliente cancela la acción (por ejemplo: goal_handle.cancel_goal_async()).
        rclcpp_action::CancelResponse handle_cancel(const std::shared_ptr<GoalHandleVarAction> /*goal_handle*/)
        {
            RCLCPP_INFO(this->get_logger(), "Petición de cancelación recibida");

            // Si devolvemos (ACCEPT), la acción se cancela.
            // Si devolvemos (REJECT), la acción sigue.
            return rclcpp_action::CancelResponse::ACCEPT;
        }

        // Se llama cuando se acepta la petición en "handle_goal"
        void handle_accepted(const std::shared_ptr<GoalHandleVarAction> goal_handle)
        {
            // Llama a la función "execute" como hilo (en segundo plano) con el fin de no bloquear la acción ante otras posibles llamadas
            std::thread(&Clase_Servicio_Accion::execute, this, goal_handle).detach();
        }


        void execute(const std::shared_ptr<GoalHandleVarAction> goal_handle)
        {
            auto feedback_msg = std::make_shared<VarAction::Feedback>();     // Creamos el objeto de nuestra interfaz que utilizaremos como feedback de la acción
            
            auto result = std::make_shared<VarAction::Result>();    // Creamos el objeto de nuestra interfaz que devolveremos al cliente al final del callback.
            result->valores.clear();                                // Hacemos de tipo "array" la variable "valores" de nuestra interfaz

            // Obtenemos los valores del cliente de la acción para utilizarlos en el bucle
            auto goal = goal_handle->get_goal();

            double x = static_cast<double>(goal->a);
            const double b = static_cast<double>(goal->b);

            rclcpp::Rate rate(2.0);     // Delay para verlo más claro en el tópico feedback (junto a rate.sleep())

            while (rclcpp::ok() && x <= b) 
            {
                feedback_msg->entre.x = x - 0.2;
                feedback_msg->entre.y = x - 0.1;
                feedback_msg->entre.z = x;

                goal_handle->publish_feedback(feedback_msg);    // Envía periódicamente los valores al tópico /feedback

                result->valores.push_back(x);

                x += 0.1;

                rate.sleep();
            }

            goal_handle->succeed(result);   // "result" se devuelve al cliente cuando el callback finaliza
        }

        rclcpp_action::Server<VarAction>::SharedPtr objeto_servicio_accion;     // Creamos el objeto del servicio de la acción

};

int main(int argc, char * argv[])
{
    rclcpp::init(argc, argv);

    auto objeto_nodo = std::make_shared<Clase_Servicio_Accion>();
    rclcpp::spin(objeto_nodo); 

    rclcpp::shutdown(); 
    return 0;
}
```

#### Aspectos que conservar como aprendizaje

- alias de tipos `VarAction` y `GoalHandle`;
- separación entre `handle_goal`, `handle_cancel`, `handle_accepted` y `execute`;
- publicación de feedback;
- finalización con resultado.

#### Aspectos que no deben copiarse sin revisión

- aceptar cancelación sin comprobar `is_canceling()` en el bucle de trabajo;
- asumir que `ACCEPT_AND_DEFER` crea por sí solo una cola o que `ACCEPT_AND_EXECUTE` “interrumpe” otro goal;
- crear un `std::thread` por goal sin definir una política de concurrencia y lifetime;
- nombres de interfaces/nodos orientados solo a demostración.

### Cliente C++ histórico

```cpp
#include "rclcpp/rclcpp.hpp"
#include <rclcpp_action/rclcpp_action.hpp>          // Librería necesaria para crear la acción.

#include "paquete_cpp/action/var_action.hpp"        // Añadir interfaz usada en el servicio.
#include <geometry_msgs/msg/vector3.hpp>            // Añadir dependencia de la interfaz

#include <chrono>                       // Necesario para poner 1s
using namespace std::chrono_literals;   // <-- habilita 500ms, 1s, etc.

using VarAction = paquete_cpp::action::VarAction;
using GoalHandleVarAction = rclcpp_action::ClientGoalHandle<VarAction>;

class Clase_Cliente_Accion : public rclcpp::Node 
{
    public:
        Clase_Cliente_Accion() : rclcpp::Node("nombre_cliente_accion_cpp")
        {
            // Añadimos al objeto del cliente de la acción el tipo de interfaz a utilizar y el nombre de la acción al que llamar.
            objeto_cliente_accion = rclcpp_action::create_client<VarAction>(this, "Nombre_Accion");

            // Bucle del que no sale hasta que el cliente encuentre la acción querida. Se repite cada 1 segundo.
            while (!objeto_cliente_accion->wait_for_action_server(1s)) 
            {
                RCLCPP_INFO(get_logger(), "Servicio no disponible");
            }
        }

        void enviar_datos(int a, int b) 
        {
            RCLCPP_INFO(get_logger(), "Datos Obtenidos");

            VarAction::Goal goal;   // Creamos el objeto de la datos a enviar.
            goal.a = a;
            goal.b = b;

            // Creamos los callbacks
            rclcpp_action::Client<VarAction>::SendGoalOptions opts;

            opts.goal_response_callback = std::bind(&Clase_Cliente_Accion::on_goal_response, this, std::placeholders::_1);

            opts.feedback_callback = std::bind(&Clase_Cliente_Accion::on_feedback, this, std::placeholders::_1, std::placeholders::_2);

            opts.result_callback = std::bind(&Clase_Cliente_Accion::on_result, this, std::placeholders::_1);

            objeto_cliente_accion->async_send_goal(goal, opts);   // Se envía el goal al servidor de la acción
        }

    private:
        
        // Callback que se llama cuando el servidor acepta o rechaza el goal.
        void on_goal_response(std::shared_ptr<GoalHandleVarAction> goal_handle) 
        {
            if (!goal_handle) 
            {
                RCLCPP_WARN(get_logger(), "Goal rechazado");
                return;
            }
            RCLCPP_INFO(get_logger(), "Goal aceptado, esperando resultado…");
        }

        // Callback que se llama cuando el servidor publica en el feedback
        void on_feedback(std::shared_ptr<GoalHandleVarAction>, const std::shared_ptr<const VarAction::Feedback> feedback) 
        {
            const auto & e = feedback->entre;
            RCLCPP_INFO(get_logger(), "Feedback: [%.3f, %.3f, %.3f]", e.x, e.y, e.z);
        }

        // Callback que se llama al terminar el feedback (con exito, con cancelación o al abortar)
        void on_result(const GoalHandleVarAction::WrappedResult & future) 
        {
            const auto & vals = future.result->valores;
            std::string s = "[";

            for (size_t i = 0; i < vals.size(); ++i) 
            {
                s += std::to_string(vals[i]);
                if (i + 1 < vals.size()) s += ", ";
            }

            s += "]";

            RCLCPP_INFO(get_logger(), "Resultado: %s", s.c_str());
        }
        rclcpp_action::Client<VarAction>::SharedPtr objeto_cliente_accion;  // Creamos el objeto del cliente de la acción 
};

int main(int argc, char * argv[])
{
    rclcpp::init(argc, argv);

    auto objeto_nodo = std::make_shared<Clase_Cliente_Accion>(); 

    objeto_nodo->enviar_datos(std::stoi(argv[1]), std::stoi(argv[2]));

    rclcpp::spin(objeto_nodo); 

    rclcpp::shutdown();
    return 0;
}
```

El cliente ilustra los callbacks de goal response, feedback y result. Al escribir una versión nueva debe comprobarse cuidadosamente la disponibilidad del servidor, la captura/lifetime de objetos y la lógica de cancelación.

### Servidor Python histórico

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from rclpy.action import ActionServer       # Librería necesaria para crear la acción.

from interfaces_paquete_python.action import VarAction      # Añadir interfaz usada en el servicio.
from geometry_msgs.msg import Vector3                       # Añadir dependencia de la interfaz
  

import time         # Para el Ejemplo

class Clase_Servicio_Accion(Node):

    def __init__(self):
        super().__init__("nombre_servicio_accion_python")
        
        # Creamos el objeto del servidor de la acción añadiendo el tipo de interfaz a utilizar, el nombre de la acción el cual
        # el cliente de la acción debe llamar para acceder a él, y el nombre de la función callback.
        # Esta función se llamará siempre que alguien llame al servicio de la acción
        self.objeto_servicio_accion = ActionServer(self, VarAction, "Nombre_Accion", self.accion_callback)

    # Función Callback
    def accion_callback(self, goal):
        
        feedback_msg = VarAction.Feedback()     # Creamos el objeto de nuestra interfaz que utilizaremos como feedback de la acción
        feedback_msg.entre = Vector3()          # Hacemos de tipo "Vector3" la variable "entre" de nuestra interfaz.
        
        result = VarAction.Result()             # Creamos el objeto de nuestra interfaz que devolveremos al cliente al final del callback.
        result.valores = []                     # Hacemos de tipo "array" la variable "valores" de nuestra interfaz
        
        x = float(goal.request.a)
        b = goal.request.b
        
        # En nuestro feedback devolveremos una variable "Vector3" con los 3 ultimos valores actuales del bucle.
        while x <= b:
            
            feedback_msg.entre.x = x-0.2
            feedback_msg.entre.y = x-0.1
            feedback_msg.entre.z = x
            
            goal.publish_feedback(feedback_msg)     # Envía periódicamente los valores al tópico /feedback
            
            result.valores.append(x)
            
            x += 0.1
            
            time.sleep(0.5)     # Delay para verlo más claro en el tópico feedback
            
        goal.succeed()       # Se ha cumplido el objetivo
        
        return result       # Devuelve result al cliente de la acción
            
        
    
def main(args=None):
    rclpy.init(args=args)
    
    objeto_nodo = Clase_Servicio_Accion()
    rclpy.spin(objeto_nodo)
    
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

### Cliente Python histórico

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from rclpy.action import ActionClient       # Librería necesaria para crear la acción.

from interfaces_paquete_python.action import VarAction      # Añadir interfaz usada en el servicio.
from geometry_msgs.msg import Vector3                         # Añadir dependencia de la interfaz
  

import sys         # Para el Ejemplo

class Clase_Cliente_Accion(Node):

    def __init__(self):
        super().__init__("nombre_cliente_accion_python")
        
        # Creamos el objeto del cliente de la acción añadiendo el tipo de interfaz a utilizar y el nombre de la acción al que llamar.
        self.objeto_cliente_accion = ActionClient(self, VarAction, "Nombre_Accion")

        # Bucle del que no sale hasta que el cliente encuentre la acción querida. Se repite cada 1 segundo.
        while not self.objeto_cliente_accion.wait_for_server(timeout_sec=1.0):
            self.get_logger().info("Servicio no disponible")
            
        self.goal_msg = VarAction.Goal()    # Creamos el objeto de la datos a enviar.

    def enviar_datos(self, goal_0, goal_fin):
        self.get_logger().info("Datos Obtenidos")
        
        # Declaramos los valores a enviar al servicio
        self.goal_msg.a = goal_0
        self.goal_msg.b = goal_fin
        
        # Enviamos los valores al servicio de la acción y obtenemos el feedback en la función callback.
        self.future = self.objeto_cliente_accion.send_goal_async(self.goal_msg, feedback_callback=self.feedback_callback)  
        
        # Este callback nos dice si el servidor de la acción ha aceptado nuestra petición o no.
        self.future.add_done_callback(self.goal_response_callback)
    
    def feedback_callback(self, feedback_msg):
        self.get_logger().info("Feedback: [%f,%f,%f]" % (feedback_msg.feedback.entre.x, feedback_msg.feedback.entre.y, feedback_msg.feedback.entre.z))
    
    def goal_response_callback(self, future):
        
        goal_handle = future.result()
        
        if not goal_handle.accepted:
            self.get_logger().warn("Goal rechazado")
            return
        
        # Si acepta la petición obtenemos el resultado en el siguiente feedback
        self.get_logger().info("Goal aceptado, esperando resultado…")
        
        result_future = goal_handle.get_result_async()
        result_future.add_done_callback(self.result_callback)
        
    def result_callback(self, future):
        result = future.result().result
        
        self.get_logger().info("Resultado: [{0}]".format(result.valores))
        
        
def main():
    rclpy.init()
    
    objeto_nodo = Clase_Cliente_Accion()
    
    objeto_nodo.enviar_datos(int(sys.argv[1]), int(sys.argv[2]))
    
    rclpy.spin(objeto_nodo)
    
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

La implementación Python hace la secuencia más compacta, pero no elimina las decisiones de concurrencia, cancelación o feedback.

### 💡 Ideas importantes

- Una action no es un “service largo”; añade goal state, feedback y cancelación.
- Aceptar cancelación no cancela el algoritmo si éste nunca revisa el estado.
- La política de goals simultáneos debe definirse explícitamente.
- El feedback debe representar progreso útil, no mensajes decorativos.

## 📝 Mini resumen del apartado 5

Actions son el mecanismo apropiado para tareas largas controlables. Su correcta implementación requiere pensar en estado del goal, cancelación, concurrencia y resultado.

---

<a id="6-comparacion-y-diseno"></a>

# 6. Comparación y diseño

## 📚 Bibliografía y enlaces de interés

- [Topics](https://docs.ros.org/en/iron/Concepts/Basic/About-Topics.html)
- [Services](https://docs.ros.org/en/iron/Concepts/Basic/About-Services.html)
- [Actions](https://docs.ros.org/en/iron/Concepts/Basic/About-Actions.html)
- [QoS](https://docs.ros.org/en/iron/Concepts/Intermediate/About-Quality-of-Service-Settings.html)

## 🧠 Mapa del apartado 6

```mermaid
flowchart LR
    P["Problema"] --> F["Flujo continuo?"]
    F -->|"Sí"| T["Topic"]
    F -->|"No"| R["Respuesta inmediata?"]
    R -->|"Sí"| S["Service"]
    R -->|"No; necesita progreso/cancelación"| A["Action"]
```

| Propiedad | Topic | Service | Action |
|---|---|---|---|
| Patrón | publish/subscribe | request/response | goal/feedback/result |
| Cardinalidad típica | muchos-a-muchos | clientes ↔ servidor | clientes ↔ servidor de actions |
| Duración | continua | breve | potencialmente larga |
| Feedback integrado | no | no | sí |
| Cancelación integrada | no | no | sí |
| QoS visible para el usuario | central | existe en comunicaciones subyacentes, pero semántica diferente | existe en mecanismos subyacentes |
| Ejemplo | LiDAR, odometría | reset | recorrer distancia |

### Regla de diseño

No elijas el mecanismo por cuál API parece más sencilla. Elige por **semántica temporal y acoplamiento**.

### 🌐 Relación con el futuro Proyecto Final

El robot diferencial utilizará los tres mecanismos únicamente cuando exista una necesidad natural para cada uno. [Ver diseño →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Proyecto-Final)

## 📝 Mini resumen del apartado 6

La decisión correcta suele aparecer al preguntar si la información es un flujo, una operación breve o una tarea larga con progreso.

---

<a id="7-errores-y-diagnostico"></a>

# 7. Errores y diagnóstico

## 📚 Bibliografía y enlaces de interés

- [ROS 2 CLI tools](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools.html)
- [QoS settings](https://docs.ros.org/en/iron/Concepts/Intermediate/About-Quality-of-Service-Settings.html)
- [ros2doctor](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Getting-Started-With-Ros2doctor.html)

## 🧠 Mapa del apartado 7

```mermaid
flowchart LR
    E["No funciona"] --> G["¿Entidad aparece en el grafo?"] --> T["¿Tipo correcto?"] --> Q["¿QoS compatible?"] --> EX["¿Executor procesa callbacks?"] --> L["¿Lógica de aplicación correcta?"]
```

### Procedimiento recomendado

1. **Comprueba que los nodos existen:** `ros2 node list`.
2. **Comprueba la entidad:** `ros2 topic/service/action list -t`.
3. **Comprueba el tipo:** `ros2 topic type`, `ros2 service type`, `ros2 action type`.
4. **Inspecciona la interfaz:** `ros2 interface show ...`.
5. **Para topics, inspecciona endpoints/QoS:** `ros2 topic info -v`.
6. **Prueba desde CLI** para aislar un cliente o servidor propio.
7. **Revisa executor/callbacks** si la entidad existe pero la aplicación no responde.
8. **Revisa namespaces/remappings** si los nombres no coinciden.
9. **Revisa discovery/domain/RMW** si dos procesos no se ven.

### ⚠️ Errores comunes

| Síntoma | Causa posible | Herramienta |
|---|---|---|
| topic existe pero `echo` no recibe | QoS incompatible o no hay publisher activo | `ros2 topic info -v` |
| service aparece pero cliente espera indefinidamente | nombre distinto, callback bloqueado o servidor caído | `ros2 service list -t`, logs |
| action acepta goal pero no cancela | ejecución ignora estado de cancelación | logs + revisión del loop |
| C++ funciona y Python no encuentra interfaz | dependencia/instalación/source | `ros2 interface show`, `ros2 pkg prefix` |
| nombres diferentes a los esperados | namespace/remapping/launch | `ros2 node list`, `ros2 node info` |

## 📝 Mini resumen del apartado 7

Diagnosticar comunicación significa recorrer capas de forma ordenada: grafo → tipo → QoS → executor → lógica.

---

[⬆️ Volver al índice de esta página](#indice-local)  
[🏠 Volver al índice principal de Comunicación en ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2#indice)
