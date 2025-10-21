# Índice
- [1. Entorno](#1-Entorno)
   - [1.1. Utilidad](#11-Qué-Es)
   - [1.2. Source](#12-Source)
- [2. Workspace](#2-Workspace)
   - [2.1. Qué Es](#21-Qué-Es)
   - [2.2. Creación](#22-Creación)
   - [2.3. Compilar](#23-Compilar)
- [3. Paquete](#3-Paquete)
   - [3.1. Qué Es](#31-Qué-Es)
   - [3.2. Creación](#32-Creación)
   - [3.3. Compilar](#33-Compilar)

# 1. Entorno
## 1.1. Utilidad
Correr el entorno de ROS2 en tu terminal es necesario para poder utilizar los comandos de ROS2.

## 1.2. Source
Para poder utilzarlo, cada vez que se inicie una terminal se escribirá lo siguiente.

```bash
source /opt/ros/<DISTRO>/setup.bash
```

Siendo ```<DISTRO>``` la distribución. En este tutorial: ```source /opt/ros/iron/setup.bash```.

Con el fin de evitarnos escribir el comando siempre que abramos una terminal, podemos editar el archivo ```~/.bashrc```. Los comandos de este archivo se ejecutan siempre que se abra una nueva terminal.
Por ello, escribimos el comando anterior en dicho archivo.

Para comprobar que se ha realizado en condiciones, podemos ejecutar el comando ```ros2``` en la terminal. Si obtenemos algo parecido a ```ros2: command not found``` es que el entorno no está aplicado.

# 2. Workspace
## 2.1. Qué Es
