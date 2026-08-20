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
3. [Instalar ROS 2 Iron](#3-instalar-ros-2-iron)
4. [Configurar el entorno](#4-configurar-el-entorno)
5. [Herramientas de desarrollo](#5-herramientas-de-desarrollo)
6. [Comprobar la instalación](#6-comprobar-la-instalacion)
7. [Errores habituales](#7-errores-habituales)
8. [Desinstalación](#8-desinstalacion)

---

<a id="1-entorno-objetivo"></a>

# 1. Entorno objetivo

## Bibliografía y enlaces de interés

- [ROS 2 Iron — Installation](https://docs.ros.org/en/iron/Installation.html) — Opciones de instalación y plataformas objetivo de Iron.
- [REP 2000](https://www.ros.org/reps/rep-2000.html) — Plataformas objetivo de las distribuciones ROS 2.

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

<a id="2-preparar-ubuntu"></a>

# 2. Preparar Ubuntu

## Bibliografía y enlaces de interés

- [Ubuntu deb packages — Iron](https://docs.ros.org/en/iron/Installation/Ubuntu-Install-Debs.html) — Procedimiento oficial histórico de instalación mediante paquetes Debian.
- [ROS 2 apt repository](https://packages.ros.org/ros2/ubuntu) — Repositorio binario utilizado por las distribuciones ROS 2 en Ubuntu.

<a id="2-1-locale"></a>

## 2.1. Locale UTF-8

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

```bash
sudo apt install software-properties-common
sudo add-apt-repository universe
```

<a id="2-3-clave-y-repositorio-ros"></a>

## 2.3. Clave y repositorio ROS 2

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

<a id="3-instalar-ros-2-iron"></a>

# 3. Instalar ROS 2 Iron

## Bibliografía y enlaces de interés

- [ROS 2 Iron Ubuntu install](https://docs.ros.org/en/iron/Installation/Ubuntu-Install-Debs.html) — Paquetes `ros-iron-desktop` y `ros-iron-ros-base`.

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

<a id="4-configurar-el-entorno"></a>

# 4. Configurar el entorno

## Bibliografía y enlaces de interés

- [Configuring ROS 2 Environment](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Configuring-ROS2-Environment.html) — Variables y `source` necesarios para utilizar la distribución.

<a id="4-1-source-opt-ros"></a>

## 4.1. Activar Iron en una terminal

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

Si Iron va a utilizarse siempre en esa cuenta:

```bash
echo "source /opt/ros/iron/setup.bash" >> ~/.bashrc
```

> **Concepto de Linux:** `~/.bashrc` se ejecuta al iniciar una shell Bash interactiva. Para profundizar en shell, rutas y variables de entorno consulta [Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux).

> [!CAUTION]
> Si trabajas con varias distribuciones ROS 2, añadir todos los `source` al `.bashrc` puede mezclar entornos. En ese caso es mejor activar explícitamente la distribución que corresponda en cada terminal.

---

<a id="5-herramientas-de-desarrollo"></a>

# 5. Herramientas de desarrollo

## Bibliografía y enlaces de interés

- [ROS development tools](https://docs.ros.org/en/iron/Installation/Ubuntu-Install-Debs.html) — Paquetes de desarrollo recomendados por la instalación de Iron.
- [colcon documentation](https://colcon.readthedocs.io/) — Herramienta de construcción usada por workspaces ROS 2.
- [rosdep](https://docs.ros.org/en/independent/api/rosdep/html/) — Resolución de dependencias del sistema.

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

<a id="6-comprobar-la-instalacion"></a>

# 6. Comprobar la instalación

## Bibliografía y enlaces de interés

- [Demo nodes](https://docs.ros.org/en/iron/Tutorials.html) — Ejemplos oficiales disponibles en una instalación Desktop.
- [ros2doctor](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Getting-Started-With-Ros2doctor.html) — Herramienta de diagnóstico del entorno ROS 2.

<a id="6-1-ros2-cli"></a>

## 6.1. CLI

```bash
ros2 --help
```

Si aparece `ros2: command not found`, normalmente el entorno no se ha activado con `source` o la instalación no está disponible.

<a id="6-2-talker-listener"></a>

## 6.2. Talker y listener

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

<a id="7-errores-habituales"></a>

# 7. Errores habituales

## Bibliografía y enlaces de interés

- [ROS 2 troubleshooting](https://docs.ros.org/en/iron/How-To-Guides.html) — Guías oficiales para problemas frecuentes.

| Síntoma | Causa probable | Comprobación / solución |
|---|---|---|
| `ros2: command not found` | No se ha hecho `source` | `source /opt/ros/iron/setup.bash` |
| `ROS_DISTRO` no es `iron` | Otra distro está activa | abrir una shell limpia y sourcear Iron |
| `Unable to locate package ros-iron-*` | repositorio ausente/EOL | revisar `/etc/apt/sources.list.d/ros2.list` y disponibilidad histórica |
| `rosdep init` dice que ya existe | ya fue inicializado | ejecutar solo `rosdep update` |
| dos nodos no se descubren | entorno/red/domain distintos | revisar `ROS_DOMAIN_ID`, red y RMW en Herramientas |

---

<a id="8-desinstalacion"></a>

# 8. Desinstalación

## Bibliografía y enlaces de interés

- [Uninstall Iron deb packages](https://docs.ros.org/en/iron/Installation/Ubuntu-Install-Debs.html) — Procedimiento oficial de desinstalación de paquetes Debian.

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

## ➡️ Continuación de la hoja

### [2. Workspace y Paquete →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete)

> **Siguiente lectura recomendada:**  
> [2. Workspace y Paquete](https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete)

---

[⬅️ Página anterior](https://github.com/IvanCS-Chenfu/ROS2/wiki)  
[⬆️ Volver al índice](#indice)  
[🏠 Volver a ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki)
