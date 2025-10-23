# Índice
- [1. Qué Es](#1-Qué-Es)
- [2. Nodo C++](#2-Nodo-C)
   - [2.1. Código](#21-Código) 
   - [2.2. Paquete C++](#22-Paquete-C)
   - [2.3. Paquete Python](#23-Paquete-Python)
- [3. Nodo Python](#3-Nodo-Python)
   - [3.1. Código](#31-Código) 
   - [3.2. Paquete C++](#32-Paquete-C)
   - [3.3. Paquete Python](#33-Paquete-Python)

# 1. Qué Es
# 2. Nodo C++
## 2.1. Código
## 2.2. Paquete C++
## 2.3. Paquete Python
# 3. Nodo Python
## 3.1. Código
En cada nodo de Python deveremos poner el siguiente comentario al principio indicando el entorno ```python3```.

```python
#!/usr/bin/env python3
```

A continuación, importaremos la librería de ROS2 para nodos de Python ```rclpy```. De dicha librería necesitaremos importar la función ```Node```.

```python
import rclpy
from rclpy.node import Node
```

Utilizaremos la función ```Node``` para crear una clase la cual nos ayude a inicializar el nodo dándole un nombre.

```python
class Clase_Nodo(Node):             # Clase que creamos heredando una clase de rclpy

    def __init__(self):
        super().__init__("nombre_nodo")     # Aquí insertamos el nombre del nodo
        
        self.get_logger().info("Baboleiro")
```

Finlamente en la fución ```main``` de nuestro programa se iniciará ROS2, se creará el objeto del nodo (el cual será necesario en un futuro para realizar operaciones de ROS2) y se cerrará ROS2.

```python
def main(args=None):
    rclpy.init(args=args)       # Inicia ROS2
    
    objeto_nodo = Clase_Nodo()  # Creamos el objeto del Nodo
    
    rclpy.shutdown()            # Cierra ROS2

if __name__ == '__main__':
    main()
```

## 3.2. Paquete C++
## 3.3. Paquete Python
El script que observaremos es el de [nodo.py](https://github.com/IvanCS-Chenfu/ROS2/blob/main/paquete_python/paquete_python/nodo.py).