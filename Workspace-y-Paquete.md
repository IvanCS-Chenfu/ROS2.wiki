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

# 3. Paquete
## 3.1. Qué Es
Un paquete es el contenedor de todos los nodos de nuestra tarea. Es el directorio que se le introduce al robot con el fin de que realice la tarea dicha por sus nodos.

## 3.2. Creación

Los paquetes siempre se crearán dentro del directorio ```/src``` dentro del Workspace. Los paquetes pueden ser de dos tipos, paquetes de C++ o paquetes de Python. Crear un paquete C++ no significa que no pueda contener nodos escritos en Python en su interior (y en viceversa), la única diferencia es su método de compilación.

Con el fin de crear un paquete de C++, utilizaremos el siguiente comando.

```bash
cd ~/<NOMBRE_DEL_WORKSPACE>/src
ros2 pkg create <NOMBRE_DEL_PAQUETE> --build-type ament_cmake
```
El paquete creado tendrá una forma parecida a la siguiente.

<p align="center">
   <img width="150" alt="image" src="https://github.com/user-attachments/assets/ce8ab64f-9e42-4385-8f49-5431f83b686a" />
</p>

Todos los nodos se encontrarán en el directorio ```/src```.



Con el fin de crear un paquete de Python, utilizaremos el siguiente comando.

```bash
cd ~/<NOMBRE_DEL_WORKSPACE>/src
ros2 pkg create <NOMBRE_DEL_PAQUETE> --build-type ament_python
```

El paquete creado tendrá una forma parecida a la siguiente.

<p align="center">
   <img width="150" alt="image" src="https://github.com/user-attachments/assets/71e63fcb-7e50-4180-b994-93eee858bea6" />
</p>

Todos los nodos se encontrarán en el directorio ```/<NOMBRE_DEL_PAQUETE>``` que se encuentra dentro del paquete.

Aquí podemos ver una imagen de 2 paquetes (```paquete_cpp``` y ```paquete_python```) creados dentro de un Workspace (```ros2_tutorial```).

<p align="center">
   <img width="150" alt="image" src="https://github.com/user-attachments/assets/2e6660e2-7903-4150-a55d-6e3d383e4784" />
</p>

Recuerda utilizar el comando [```source install/setup.bash```](#23-Compilar) al crearlos.

## 3.3. Compilar

En del Workspace, si utilizando ```colcon build```, compilaremos todos los paquetes que se encuentren en su directorio ```/src```. Si queremos compilar solo un paquete escribiremos lo siguiente.

```bash
cd ~/<NOMBRE_DEL_WORKSPACE>
```