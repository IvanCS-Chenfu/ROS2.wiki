<a id="inicio"></a>

# Instalación

> Instalación de **ROS 2 Iron Irwini** sobre **Ubuntu 22.04 Jammy**, preparación de las herramientas de desarrollo y comprobación del entorno.

> [!WARNING]
> Iron está EOL. Esta hoja documenta el entorno histórico utilizado por el proyecto. Si los repositorios binarios de Iron dejan de estar disponibles en una instalación futura, será necesario recurrir a archivos históricos, contenedores o migrar la distribución; no se deben sustituir comandos por los de otra distro sin indicarlo.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Tema | Instalación de ROS 2 |
| Distribución | Iron Irwini |
| SO | Ubuntu 22.04 Jammy |
| Arquitectura objetivo | amd64 / arm64 según disponibilidad de paquetes |
| Instalación recomendada | Paquetes Debian (`apt`) |
| Paquete principal | `ros-iron-desktop` |
| Herramientas de desarrollo | `ros-dev-tools`, `colcon`, `rosdep` |

---

## 🧭 Antes de leer esta página

- [Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux) — terminal, `sudo`, gestores de paquetes, variables de entorno y `.bashrc`.

No se explicará aquí cómo funciona `apt` internamente; se explicará **qué necesita ROS 2** y cómo verificarlo.

---

<a id="indice"></a>

## 📑 Índice

1. [Entorno objetivo](#1-entorno-objetivo)
2. [Preparar Ubuntu](#2-preparar-ubuntu)
   - [2.1. Locale UTF-8](#2-1-locale)
   - [2.2. Repositorio Universe](#2-2-universe)
   - [2.3. Clave y repositorio ROS 2](#2-3-clave-y-repositorio-ros)
3. [Instalar ROS 2 Iron](#3-instalar-ros-2-iron)
4. [Configurar el entorno](#4-configurar-el-entorno)
   - [4.1. Activar Iron en una terminal](#4-1-source-opt-ros)
   - [4.2. Activarlo automáticamente](#4-2-bashrc)
5. [Herramientas de desarrollo](#5-herramientas-de-desarrollo)
6. [Comprobar la instalación](#6-comprobar-la-instalacion)
   - [6.1. CLI](#6-1-ros2-cli)
   - [6.2. Talker y listener](#6-2-talker-listener)
   - [6.3. Diagnóstico](#6-3-ros2-doctor)
7. [Errores habituales](#7-errores-habituales)
8. [Desinstalación](#8-desinstalacion)
9. [Reproducibilidad de un entorno EOL](#entorno-reproducible)

---

## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    H["Instalación"]
    H --> A1["1. Entorno objetivo"]
    click A1 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Instalacion#1-entorno-objetivo" "Ir a 1"
    H --> A2["2. Preparar Ubuntu"]
    click A2 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Instalacion#2-preparar-ubuntu" "Ir a 2"
    H --> A3["3. Instalar ROS 2 Iron"]
    click A3 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Instalacion#3-instalar-ros-2-iron" "Ir a 3"
    H --> A4["4. Configurar el entorno"]
    click A4 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Instalacion#4-configurar-el-entorno" "Ir a 4"
    H --> A5["5. Herramientas de desarrollo"]
    click A5 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Instalacion#5-herramientas-de-desarrollo" "Ir a 5"
    H --> A6["6. Comprobar la instalación"]
    click A6 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Instalacion#6-comprobar-la-instalacion" "Ir a 6"
    H --> A7["7. Errores habituales"]
    click A7 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Instalacion#7-errores-habituales" "Ir a 7"
    H --> A8["8. Desinstalación"]
    click A8 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Instalacion#8-desinstalacion" "Ir a 8"
    H --> A9["9. Reproducibilidad de un entorno EOL"]
    click A9 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Instalacion#entorno-reproducible" "Ir a 9"
```
---


<a id="1-entorno-objetivo"></a>

# 1. Entorno objetivo

## 📚 Bibliografía y enlaces de interés

- [ROS 2 Iron — Installation](https://docs.ros.org/en/iron/Installation.html) — Opciones de instalación y plataformas objetivo de Iron.
- [REP 2000](https://www.ros.org/reps/rep-2000.html) — Plataformas objetivo de las distribuciones ROS 2.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/index.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 1

```mermaid
flowchart LR
    S1["1. Entorno objetivo"]
    S1 --> S1_1["Ubuntu 22.04"]
    S1 --> S1_2["ROS 2 Iron"]
    S1 --> S1_3["Arquitectura"]
    S1 --> S1_4["Validación"]
```
El entorno de esta wiki es:

```text
Ubuntu 22.04 Jammy
        │
        └── ROS 2 Iron Irwini
             ├── rclcpp
             ├── rclpy
             ├── ros2cli
             ├── RViz / RQt
             └── herramientas de desarrollo
```

Comprobar Ubuntu:

```bash
lsb_release -a
```

o:

```bash
cat /etc/os-release
```

Debe aparecer Ubuntu 22.04 / Jammy.

---


## 📝 Mini resumen del apartado 1

En este apartado se ha desarrollado **Entorno objetivo**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="2-preparar-ubuntu"></a>

# 2. Preparar Ubuntu

## 📚 Bibliografía y enlaces de interés

- [Ubuntu deb packages — Iron](https://docs.ros.org/en/iron/Installation/Ubuntu-Install-Debs.html) — Procedimiento oficial histórico de instalación mediante paquetes Debian.
- [ROS 2 apt repository](https://packages.ros.org/ros2/ubuntu) — Repositorio binario utilizado por las distribuciones ROS 2 en Ubuntu.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/index.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 2

```mermaid
flowchart LR
    S2["2. Preparar Ubuntu"]
    S2 --> S2_1["2.1. Locale UTF-8"]
    S2 --> S2_2["2.2. Repositorio Universe"]
    S2 --> S2_3["2.3. Clave y repositorio ROS 2"]
```
<a id="2-1-locale"></a>

## 2.1. Locale UTF-8

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    SUB2_1_1["2.1. Locale UTF-8"]
    SUB2_1_1 --> SUB2_1_1_1["Comprobar locale"]
    SUB2_1_1 --> SUB2_1_1_2["Generar UTF-8"]
    SUB2_1_1 --> SUB2_1_1_3["Exportar"]
    SUB2_1_1 --> SUB2_1_1_4["Verificar"]
```


ROS 2 espera un entorno con soporte UTF-8.

```bash
locale
sudo apt update
sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8
locale
```

<a id="2-2-universe"></a>

## 2.2. Repositorio Universe

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    SUB2_2_2["2.2. Repositorio Universe"]
    SUB2_2_2 --> SUB2_2_2_1["Habilitar repositorio"]
    SUB2_2_2 --> SUB2_2_2_2["Actualizar índice"]
    SUB2_2_2 --> SUB2_2_2_3["Verificar paquetes"]
```


```bash
sudo apt install software-properties-common
sudo add-apt-repository universe
```

<a id="2-3-clave-y-repositorio-ros"></a>

## 2.3. Clave y repositorio ROS 2

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    SUB2_3_3["2.3. Clave y repositorio ROS 2"]
    SUB2_3_3 --> SUB2_3_3_1["Clave"]
    SUB2_3_3 --> SUB2_3_3_2["Repositorio APT"]
    SUB2_3_3 --> SUB2_3_3_3["Arquitectura"]
    SUB2_3_3 --> SUB2_3_3_4["Codename"]
```


Procedimiento utilizado por la documentación de Iron:

```bash
sudo apt update
sudo apt install curl -y
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key   -o /usr/share/keyrings/ros-archive-keyring.gpg
```

Añadir el repositorio:

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main"   | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```

> [!NOTE]
> Como Iron está EOL, una instalación realizada años después de su soporte oficial puede encontrarse con paquetes retirados o repositorios históricos. Antes de modificar la configuración para “hacerlo funcionar”, comprobar qué repositorio de Iron sigue disponible.

---


## 📝 Mini resumen del apartado 2

En este apartado se ha desarrollado **Preparar Ubuntu**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **2.1. Locale UTF-8:** debe poder relacionarse con el objetivo general de **Preparar Ubuntu** y verificarse mediante el procedimiento o herramienta explicada en el subapartado.
- **2.2. Repositorio Universe:** debe poder relacionarse con el objetivo general de **Preparar Ubuntu** y verificarse mediante el procedimiento o herramienta explicada en el subapartado.
- **2.3. Clave y repositorio ROS 2:** debe poder relacionarse con el objetivo general de **Preparar Ubuntu** y verificarse mediante el procedimiento o herramienta explicada en el subapartado.

<a id="3-instalar-ros-2-iron"></a>

# 3. Instalar ROS 2 Iron

## 📚 Bibliografía y enlaces de interés

- [ROS 2 Iron Ubuntu install](https://docs.ros.org/en/iron/Installation/Ubuntu-Install-Debs.html) — Paquetes `ros-iron-desktop` y `ros-iron-ros-base`.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/index.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Installation.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 3

```mermaid
flowchart LR
    S3["3. Instalar ROS 2 Iron"]
    S3 --> S3_1["Plataforma objetivo"]
    S3 --> S3_2["Paquetes"]
    S3 --> S3_3["Entorno"]
    S3 --> S3_4["Verificación"]
```
Actualizar Ubuntu antes de instalar:

```bash
sudo apt update
sudo apt upgrade
```

Para esta wiki se recomienda la instalación **Desktop**, porque incluye herramientas visuales que se utilizarán más adelante:

```bash
sudo apt install ros-iron-desktop
```

Alternativa mínima:

```bash
sudo apt install ros-iron-ros-base
```

| Variante | Incluye | Uso típico |
|---|---|---|
| `ros-iron-desktop` | ROS 2 + RViz + demos + herramientas | Desarrollo y aprendizaje |
| `ros-iron-ros-base` | Núcleo sin herramientas GUI principales | Sistemas mínimos / despliegue |

---


## 📝 Mini resumen del apartado 3

En este apartado se ha desarrollado **Instalar ROS 2 Iron**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="4-configurar-el-entorno"></a>

# 4. Configurar el entorno

## 📚 Bibliografía y enlaces de interés

- [Configuring ROS 2 Environment](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Configuring-ROS2-Environment.html) — Variables y `source` necesarios para utilizar la distribución.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/index.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Installation.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 4

```mermaid
flowchart LR
    S4["4. Configurar el entorno"]
    S4 --> S4_1["4.1. Activar Iron en una terminal"]
    S4 --> S4_2["4.2. Activarlo automáticamente"]
```
<a id="4-1-source-opt-ros"></a>

## 4.1. Activar Iron en una terminal

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    SUB4_1_4["4.1. Activar Iron en una terminal"]
    SUB4_1_4 --> SUB4_1_4_1["Qué representa"]
    SUB4_1_4 --> SUB4_1_4_2["Cómo se configura"]
    SUB4_1_4 --> SUB4_1_4_3["Cómo se utiliza"]
    SUB4_1_4 --> SUB4_1_4_4["Cómo se verifica"]
```


```bash
source /opt/ros/iron/setup.bash
```

Este comando modifica el entorno de la shell actual para que encuentre ejecutables, librerías, interfaces y paquetes de Iron.

Comprobar:

```bash
printenv ROS_DISTRO
```

Resultado esperado:

```text
iron
```

<a id="4-2-bashrc"></a>

## 4.2. Activarlo automáticamente

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    SUB4_2_5["4.2. Activarlo automáticamente"]
    SUB4_2_5 --> SUB4_2_5_1["Qué representa"]
    SUB4_2_5 --> SUB4_2_5_2["Cómo se configura"]
    SUB4_2_5 --> SUB4_2_5_3["Cómo se utiliza"]
    SUB4_2_5 --> SUB4_2_5_4["Cómo se verifica"]
```


Si Iron va a utilizarse siempre en esa cuenta:

```bash
echo "source /opt/ros/iron/setup.bash" >> ~/.bashrc
```

> **Concepto de Linux:** `~/.bashrc` se ejecuta al iniciar una shell Bash interactiva. Para profundizar en shell, rutas y variables de entorno consulta [Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux).

> [!CAUTION]
> Si trabajas con varias distribuciones ROS 2, añadir todos los `source` al `.bashrc` puede mezclar entornos. En ese caso es mejor activar explícitamente la distribución que corresponda en cada terminal.

---


## 📝 Mini resumen del apartado 4

En este apartado se ha desarrollado **Configurar el entorno**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **4.1. Activar Iron en una terminal:** debe poder relacionarse con el objetivo general de **Configurar el entorno** y verificarse mediante el procedimiento o herramienta explicada en el subapartado.
- **4.2. Activarlo automáticamente:** debe poder relacionarse con el objetivo general de **Configurar el entorno** y verificarse mediante el procedimiento o herramienta explicada en el subapartado.

<a id="5-herramientas-de-desarrollo"></a>

# 5. Herramientas de desarrollo

## 📚 Bibliografía y enlaces de interés

- [ROS development tools](https://docs.ros.org/en/iron/Installation/Ubuntu-Install-Debs.html) — Paquetes de desarrollo recomendados por la instalación de Iron.
- [colcon documentation](https://colcon.readthedocs.io/) — Herramienta de construcción usada por workspaces ROS 2.
- [rosdep](https://docs.ros.org/en/independent/api/rosdep/html/) — Resolución de dependencias del sistema.


## 🧠 Mapa del apartado 5

```mermaid
flowchart LR
    S5["5. Herramientas de desarrollo"]
    S5 --> S5_1["CLI"]
    S5 --> S5_2["Inspección"]
    S5 --> S5_3["Registro"]
    S5 --> S5_4["Diagnóstico"]
```
Instalar herramientas habituales:

```bash
sudo apt install ros-dev-tools
sudo apt install python3-colcon-common-extensions
```

Inicializar `rosdep` si todavía no se ha hecho:

```bash
sudo rosdep init
rosdep update
```

`rosdep` se utilizará más adelante para instalar dependencias declaradas por paquetes:

```bash
rosdep install --from-paths src --ignore-src -r -y --rosdistro iron
```

> **Siguiente concepto:**  
> [Workspace y Paquete → Dependencias y rosdep](https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete#7-dependencias-y-rosdep)

---


## 📝 Mini resumen del apartado 5

En este apartado se ha desarrollado **Herramientas de desarrollo**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="6-comprobar-la-instalacion"></a>

# 6. Comprobar la instalación

## 📚 Bibliografía y enlaces de interés

- [Demo nodes](https://docs.ros.org/en/iron/Tutorials.html) — Ejemplos oficiales disponibles en una instalación Desktop.
- [ros2doctor](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Getting-Started-With-Ros2doctor.html) — Herramienta de diagnóstico del entorno ROS 2.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/index.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 6

```mermaid
flowchart LR
    S6["6. Comprobar la instalación"]
    S6 --> S6_1["6.1. CLI"]
    S6 --> S6_2["6.2. Talker y listener"]
    S6 --> S6_3["6.3. Diagnóstico"]
```
<a id="6-1-ros2-cli"></a>

## 6.1. CLI

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    SUB6_1_6["6.1. CLI"]
    SUB6_1_6 --> SUB6_1_6_1["list"]
    SUB6_1_6 --> SUB6_1_6_2["show/info"]
    SUB6_1_6 --> SUB6_1_6_3["invocar"]
    SUB6_1_6 --> SUB6_1_6_4["validar"]
```


```bash
ros2 --help
```

Si aparece `ros2: command not found`, normalmente el entorno no se ha activado con `source` o la instalación no está disponible.

<a id="6-2-talker-listener"></a>

## 6.2. Talker y listener

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    SUB6_2_7["6.2. Talker y listener"]
    SUB6_2_7 --> SUB6_2_7_1["Ejecutar publisher"]
    SUB6_2_7 --> SUB6_2_7_2["Ejecutar listener"]
    SUB6_2_7 --> SUB6_2_7_3["Discovery"]
    SUB6_2_7 --> SUB6_2_7_4["Validar datos"]
```


Terminal 1:

```bash
source /opt/ros/iron/setup.bash
ros2 run demo_nodes_cpp talker
```

Terminal 2:

```bash
source /opt/ros/iron/setup.bash
ros2 run demo_nodes_py listener
```

Si el listener recibe los mensajes publicados por el talker, se ha probado a la vez:

- ejecución de nodos;
- descubrimiento;
- comunicación por topic;
- APIs C++ y Python.

<a id="6-3-ros2-doctor"></a>

## 6.3. Diagnóstico

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    SUB6_3_8["6.3. Diagnóstico"]
    SUB6_3_8 --> SUB6_3_8_1["Qué representa"]
    SUB6_3_8 --> SUB6_3_8_2["Cómo se configura"]
    SUB6_3_8 --> SUB6_3_8_3["Cómo se utiliza"]
    SUB6_3_8 --> SUB6_3_8_4["Cómo se verifica"]
```


```bash
ros2 doctor
```

Informe más completo:

```bash
ros2 doctor --report
```

> **TODO — imagen futura:** captura limpia de la instalación verificada mostrando `ROS_DISTRO=iron`, `ros2 --help` y `ros2 doctor`.

> **TODO — vídeo opcional:** instalación completa en una máquina/VM Ubuntu 22.04 y validación con talker/listener. Es útil si se quiere documentar también qué salida debe observarse durante `apt` y `rosdep`.

---


## 📝 Mini resumen del apartado 6

En este apartado se ha desarrollado **Comprobar la instalación**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **6.1. CLI:** debe poder relacionarse con el objetivo general de **Comprobar la instalación** y verificarse mediante el procedimiento o herramienta explicada en el subapartado.
- **6.2. Talker y listener:** debe poder relacionarse con el objetivo general de **Comprobar la instalación** y verificarse mediante el procedimiento o herramienta explicada en el subapartado.
- **6.3. Diagnóstico:** debe poder relacionarse con el objetivo general de **Comprobar la instalación** y verificarse mediante el procedimiento o herramienta explicada en el subapartado.

<a id="7-errores-habituales"></a>

# 7. Errores habituales

## 📚 Bibliografía y enlaces de interés

- [ROS 2 troubleshooting](https://docs.ros.org/en/iron/How-To-Guides.html) — Guías oficiales para problemas frecuentes.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/index.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Installation.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 7

```mermaid
flowchart LR
    S7["7. Errores habituales"]
    S7 --> S7_1["Síntoma"]
    S7 --> S7_2["Causa"]
    S7 --> S7_3["Diagnóstico"]
    S7 --> S7_4["Solución"]
```
| Síntoma | Causa probable | Comprobación / solución |
|---|---|---|
| `ros2: command not found` | No se ha hecho `source` | `source /opt/ros/iron/setup.bash` |
| `ROS_DISTRO` no es `iron` | Otra distro está activa | abrir una shell limpia y sourcear Iron |
| `Unable to locate package ros-iron-*` | repositorio ausente/EOL | revisar `/etc/apt/sources.list.d/ros2.list` y disponibilidad histórica |
| `rosdep init` dice que ya existe | ya fue inicializado | ejecutar solo `rosdep update` |
| dos nodos no se descubren | entorno/red/domain distintos | revisar `ROS_DOMAIN_ID`, red y RMW en Herramientas |

---


## 📝 Mini resumen del apartado 7

En este apartado se ha desarrollado **Errores habituales**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="8-desinstalacion"></a>

# 8. Desinstalación

## 📚 Bibliografía y enlaces de interés

- [Uninstall Iron deb packages](https://docs.ros.org/en/iron/Installation/Ubuntu-Install-Debs.html) — Procedimiento oficial de desinstalación de paquetes Debian.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/index.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Installation.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 8

```mermaid
flowchart LR
    S8["8. Desinstalación"]
    S8 --> S8_1["Plataforma objetivo"]
    S8 --> S8_2["Paquetes"]
    S8 --> S8_3["Entorno"]
    S8 --> S8_4["Verificación"]
```
Eliminar paquetes Iron:

```bash
sudo apt remove '~nros-iron-*'
sudo apt autoremove
```

Eliminar el repositorio si ya no se usará:

```bash
sudo rm /etc/apt/sources.list.d/ros2.list
sudo apt update
```

No olvidar retirar del `~/.bashrc` la línea de `source` si se añadió manualmente.

---

<a id="continuacion"></a>

---

## 📝 Mini resumen del apartado 8

En este apartado se ha desarrollado **Desinstalación**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="entorno-reproducible"></a>


# 9. Reproducibilidad de un entorno EOL

## 📚 Bibliografía y enlaces de interés

- [Iron Ubuntu installation (archived documentation)](https://docs.ros.org/en/iron/Installation/Ubuntu-Install-Debs.html)
- [Iron release information](https://docs.ros.org/en/humble/Releases/Release-Iron-Irwini.html)
- [REP 2000](https://www.ros.org/reps/rep-2000.html)

## 🧠 Mapa del apartado 9

```mermaid
flowchart LR
    E["Entorno histórico"] --> U["Ubuntu 22.04"] --> I["ROS 2 Iron"] --> D["Dependencias fijadas"] --> V["Validación"]
```

Iron fue publicado para Ubuntu 22.04, pero ya no recibe soporte. Esto cambia la forma de documentar una instalación: el objetivo no es prometer que un repositorio EOL permanecerá disponible indefinidamente, sino dejar una receta verificable y registrar alternativas de preservación.

Para trabajos reproducibles a largo plazo conviene conservar, cuando se decida hacerlo en una fase posterior:

- versión exacta de Ubuntu;
- lista de paquetes instalados;
- repositorios y claves utilizados;
- un contenedor/imagen o instrucciones de VM si los paquetes dejan de estar servidos;
- salida de `ros2 doctor --report` de una instalación conocida como buena.

> **Importante:** esta wiki no mezcla comandos de Humble/Jazzy/Kilted para “arreglar” Iron. Cualquier migración futura debe documentarse como migración explícita.

## 📝 Mini resumen del apartado 9

Documentar software EOL exige separar **entorno histórico reproducible** de **recomendación para proyectos nuevos**.

## ➡️ Siguiente lectura recomendada

### [2. Workspace y Paquete →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete)

> [2. Workspace y Paquete](https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete)

---

[⬅️ Página anterior](https://github.com/IvanCS-Chenfu/ROS2/wiki)  
[⬆️ Volver al índice](#indice)  
[🏠 Volver a ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki)
