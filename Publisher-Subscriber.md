# Índice
- [1. Tópico](#1-Tópico)

- [2. Publisher](#2-Publisher)
   - [2.1. C++](#21-C++)
        - [2.1.1. Código](#211-Código)
        - [2.1.2. Paquete C++](#212-Paquete-C)
        - [2.1.3. Paquete Python](#213-Paquete-Python)
   - [2.2. Python](#22-Python)
        - [2.2.1. Código](#221-Código)
        - [2.2.2. Paquete C++](#222-Paquete-C)
        - [2.2.3. Paquete Python](#223-Paquete-Python)
   - [2.3. Llamar Nodo](#23-Llamar-Nodo)

- [3. Subscriber](#3-Subscriber)
   - [3.1. C++](#31-C++)
        - [3.1.1. Código](#311-Código)
        - [3.1.2. Paquete C++](#312-Paquete-C)
        - [3.1.3. Paquete Python](#313-Paquete-Python)
   - [3.2. Python](#32-Python)
        - [3.2.1. Código](#321-Código)
        - [3.2.2. Paquete C++](#322-Paquete-C)
        - [3.2.3. Paquete Python](#323-Paquete-Python)
   - [3.3. Llamar Nodo](#33-Llamar-Nodo)

- [4. Comandos](#4-Comandos)

# 1. Tópico
Pa enviar mensajes blablabla

El topico puede ser absoluto o relativo blablabla

# 2. Publisher
## 2.1. C++
### 2.1.1. Código
### 2.1.2. Paquete C++
### 2.1.3. Paquete Python
## 2.2. Python
### 2.2.1. Código
Primero [crearemos un nuevo nodo](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos#3-Nodo-Python) de la misma forma que vimos en la página aterior. 

En [este ejemplo](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/paquete_python/publisher.py), nuestro nodo publicará mensajes tipo [```Twist```](https://github.com/IvanCS-Chenfu/ROS2/wiki/Tipos-de-Mensaje#311-Twist), pero se puede utilizar [todo tipo de mensajes](https://github.com/IvanCS-Chenfu/ROS2/wiki/Tipos-de-Mensaje). No olvides añadir las dependencias.

Una vez creado el nodo y añadida la librería, creamos el objeto del publicador, marcando el tipo de mensaje (```Twist```), el nombre del tópico (```/nombre_topico/publisher```)  el tamaño del buffer (```10```).

```python
# Creamos el objeto del publicador añadiendo el tipo de mensaje, el tópico en el que se publicará y el tamaño del buffer.
self.objeto_publisher = self.create_publisher(Twist,"/nombre_topico/publisher",10) 
```

Crearemos el mensaje y le asignamos valores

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

### 2.2.2. Paquete C++
### 2.2.3. Paquete Python

# 3. Subscriber
## 3.1. C++
### 3.1.1. Código
### 3.1.2. Paquete C++
### 3.1.3. Paquete Python
## 3.2. Python
### 3.2.1. Código
### 3.2.2. Paquete C++
### 3.2.3. Paquete Python

# 4. Comandos