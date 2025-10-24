# Índice
- [1. Tópico](#1-Tópico)

- [2. Publisher](#2-Publisher)
   - [2.1. C++](#21-C)
   - [2.2. Python](#22-Python)
   - [2.3. Llamar Nodo](#23-Llamar-Nodo)

- [3. Subscriber](#3-Subscriber)
   - [3.1. C++](#31-C)
   - [3.2. Python](#32-Python)
   - [3.3. Llamar Nodo](#33-Llamar-Nodo)

- [4. RQT Graph](#4-RQT-Graph)

- [5. Comandos](#5-Comandos)

# 1. Tópico
Pa enviar mensajes blablabla

El topico puede ser absoluto o relativo blablabla

# 2. Publisher
## 2.1. C++
Primero [crearemos un nuevo nodo](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos#2-Nodo-C) de la misma forma que vimos en la página aterior. 

En [este ejemplo](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/src/publisher.cpp), nuestro nodo publicará mensajes tipo [```Twist```](https://github.com/IvanCS-Chenfu/ROS2/wiki/Tipos-de-Mensaje#311-Twist), pero se puede utilizar [todo tipo de mensajes](https://github.com/IvanCS-Chenfu/ROS2/wiki/Tipos-de-Mensaje). No olvides añadir las dependencias.

Una vez creado el nodo y añadida la librería, creamos el objeto del publicador en la parte ```private:``` de la clase.

```c
rclcpp::Publisher<geometry_msgs::msg::Twist>::SharedPtr objeto_publisher;   // Creamos el objeto del publicador.
```

Añadiremos al objeto el tipo de mensaje (```<geometry_msgs::msg::Twist>```), el nombre del tópico (```/nombre_topico```) y el tamaño del buffer (```10```).

```c
// Le damos al objeto del publicador el tipo de mensaje, el tópico en el que se publicará y el tamaño del buffer.
objeto_publisher = this->create_publisher<geometry_msgs::msg::Twist>("/nombre_topico",10);
```

Crearemos el mensaje y le asignamos valores.

```c
geometry_msgs::msg::Twist msg;      // Creamos el mensaje tipo Twist.

// Damos valores
msg.linear.x = -1;
msg.linear.y = -2;
msg.linear.z = -3;
msg.angular.x = -4;
msg.angular.y = -5;
msg.angular.z = -6;
```

Finalmente publico el mensaje.
```cpp
objeto_publisher->publish(msg);     // Publicamos el mensaje tipo Twist en el tópico dicho anteriormente.
```

Para terminar, deberemos instalar en el script ```CMakeList.txt``` el nodo creado.

## 2.2. Python

Primero [crearemos un nuevo nodo](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos#3-Nodo-Python) de la misma forma que vimos en la página aterior. 

En [este ejemplo](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/paquete_python/publisher.py), nuestro nodo publicará mensajes tipo [```Twist```](https://github.com/IvanCS-Chenfu/ROS2/wiki/Tipos-de-Mensaje#311-Twist), pero se puede utilizar [todo tipo de mensajes](https://github.com/IvanCS-Chenfu/ROS2/wiki/Tipos-de-Mensaje). No olvides añadir las dependencias.

Una vez creado el nodo y añadida la librería, creamos el objeto del publicador, marcando el tipo de mensaje (```Twist```), el nombre del tópico (```/nombre_topico```) y el tamaño del buffer (```10```).

```python
# Creamos el objeto del publicador añadiendo el tipo de mensaje, el tópico en el que se publicará y el tamaño del buffer.
self.objeto_publisher = self.create_publisher(Twist,"/nombre_topico",10) 
```

Crearemos el mensaje y le asignamos valores.

```python
msg = Twist()   # Creamos el mensaje tipo Twist.
        
# Damos valores
msg.linear.x = 1.0
msg.linear.y = 2.0
msg.linear.z = 3.0
msg.angular.x = 4.0
msg.angular.y = 5.0
msg.angular.z = 6.0
```

Finalmente publico el mensaje.
```python
self.objeto_publisher.publish(msg)  # Publicamos el mensaje tipo Twist en el tópico dicho anteriormente.
```

Para terminar, deberemos instalar en el script ```CMakeList.txt``` o ```setup.py``` (dependiendo del tipo de paquete) el nodo creado.

# 3. Subscriber

## 3.1. C++

Primero [crearemos un nuevo nodo](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos#2-Nodo-C) de la misma forma que vimos en la página aterior. 

En [este ejemplo](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_cpp/src/subscriber.cpp), nuestro nodo obtendrá mensajes tipo [```Twist```](https://github.com/IvanCS-Chenfu/ROS2/wiki/Tipos-de-Mensaje#311-Twist), pero se puede utilizar [todo tipo de mensajes](https://github.com/IvanCS-Chenfu/ROS2/wiki/Tipos-de-Mensaje). No olvides añadir las dependencias.

Una vez creado el nodo y añadida la librería, creamos el objeto del subscriptor en la parte ```private:``` de la clase.
```c
rclcpp::Subscription<geometry_msgs::msg::Twist>::SharedPtr objeto_subscriber;   // Creamos el objeto del subscriptor.
```

Añadiremos al objeto el tipo de mensaje (```<geometry_msgs::msg::Twist>```), el nombre del tópico (```/nombre_topico```), la función callback (```subscriber_callback```) y el tamaño del buffer (```10```).

```python
// Al crear el objeto del subscriptor, a parte de lo añadido en el publicador, deberemos añadir la función callback.
// Esta función se llamará siempre que alguien publique algo en el tópico dado.
objeto_subscriber = this->create_subscription<geometry_msgs::msg::Twist>
("/nombre_topico", 10, std::bind(&Clase_Subscriber::subscriber_callback, this, std::placeholders::_1));
```

Finalmente crearemos la función callback la cual se llamará siempre que algún dato sea publicado en el tópico deseado.
```python
void subscriber_callback(const geometry_msgs::msg::Twist msg)
{
RCLCPP_INFO(this->get_logger(), "%f,%f,%f,%f,%f,%f",msg.linear.x,msg.linear.y,msg.linear.z,msg.angular.x,msg.angular.y,msg.angular.z);
}
```

Para terminar, deberemos instalar en el script ```CMakeList.txt``` el nodo creado.

## 3.2. Python

Primero [crearemos un nuevo nodo](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos#3-Nodo-Python) de la misma forma que vimos en la página aterior. 

En [este ejemplo](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/paquete_python/subscriber.py), nuestro nodo obtendrá mensajes tipo [```Twist```](https://github.com/IvanCS-Chenfu/ROS2/wiki/Tipos-de-Mensaje#311-Twist), pero se puede utilizar [todo tipo de mensajes](https://github.com/IvanCS-Chenfu/ROS2/wiki/Tipos-de-Mensaje). No olvides añadir las dependencias.

Una vez creado el nodo y añadida la librería, creamos el objeto del subscriptor, marcando el tipo de mensaje (```Twist```), el nombre del tópico (```/nombre_topico```), la función callback (```subscriber_callback```) y el tamaño del buffer (```10```).

```python
# Al crear el objeto del subscriptor, a parte de lo añadido en el publicador, deberemos añadir la función callback.
# Esta función se llamará siempre que alguien publique algo en el tópico dado.
self.objeto_subscriber = self.create_subscription(Twist,"/nombre_topico", self.subscriber_callback, 10) 
```

Finalmente crearemos la función callback la cual se llamará siempre que algún dato sea publicado en el tópico deseado.
```python
# Función Callback
def subscriber_callback(self, msg: Twist):
    self.get_logger().info(str(msg))
```

Para terminar, deberemos instalar en el script ```CMakeList.txt``` o ```setup.py``` (dependiendo del tipo de paquete) el nodo creado.

# 4. RQT Graph
Escribiendo el siguiente comando en la terminal, podemos ver como se comunican los nodos en una imágen.
```bash
rqt_graph
```
o
```bash
ros2 run rqt_graph rqt_graph 
```

<p align="center">
   <img width="996" height="280" alt="image" src="https://github.com/user-attachments/assets/c2f139df-55ad-4eb0-a505-39e850723642" />
</p>

En la imagen anterior vemos como los 6 nodos creados en la página ["Nodos"](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos) utilizan el mismo tópico para comunicarse todos con todos. Vemos como los nodos azules publican en el tópico y los verdes se suscriben al tópico.

# 5. Comandos
- ```ros2 topic bw <NOMBRE_TÓPICO>```:
- ```ros2 topic delay <NOMBRE_TÓPICO>```:
- ```ros2 topic echo <NOMBRE_TÓPICO>```: Muestra por pantalla lo que se está publicando en dicho tópico.
- ```ros2 topic find <TIPO_MENSAJE>```: Muestra una lista de todos los tópicos que utilizan dicho mensaje.
- ```ros2 topic hz <NOMBRE_TÓPICO>```: 
- ```ros2 topic info <NOMBRE_TÓPICO>```: Muestra el tipo de mensaje usado en el tópico y el número de publishers y subscribers que lo utilizan.
- ```ros2 topic list```: Muestra la lista con los nombres de todos los tópicos activos.
- ```ros2 topic pub <NOMBRE_TÓPICO> <MENSAJE>```: Publica un mensaje dado en el tópico deseado.
- ```ros2 topic type <NOMBRE_TÓPICO>```: Muestra el tipo de mensaje usado en el tópico.
