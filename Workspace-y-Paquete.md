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
Con el fin de organizarnos de la mejor manera, se crean distintos directorios (Workspaces) los cuales albergarán todos los paquetes de ROS2.
Estos Workspaces, a parte de los paquetes, tendrán más directorios los cuales contendrán archivos necesarios para la ejecución de los nodos ROS2 internos de los paquetes.

Para poder compilar nuestro Workspace (será necesario cuando se realicen cambios en los nodos internos), deberemos instalar el compilador ```colcon```. Para ello ejecutamos el siguiente comando.

```bash
sudo apt update
sudo apt install python3-colcon-common-extensions
```

## 2.2. Creación
Para crearlo, lo realizamos como si de un directorio se tratase. Será necesario que dentro de dicho directorio exista el directorio ```/src```, el cual contendrá todos los paquetes de ROS2.

```bash
mkdir <NOMBRE_DEL_WORKSPACE>
cd <NOMBRE_DEL_WORKSPACE>
mkdir src
```

## 2.3. Compilar

Con el comando ```colcon build``` compilamos nuestro workspace. Este comando siempre se ejecutará en el Workspace, nunca en directorios internos ni externos. Esto creará dentro del Workspace los directorios ```/build```, ```/install``` y ```/log```.

```bash
cd ~/<NOMBRE_DEL_WORKSPACE>
colcon build
ls
```

Con el fin de instalar paquetes, nodos y archivos nuevos dentro de los paquetes, se ejecutará el siguiente comando.

```bash
cd ~/<NOMBRE_DEL_WORKSPACE>
source install/setup.bash
```
