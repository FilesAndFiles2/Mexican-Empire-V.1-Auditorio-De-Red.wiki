🇲🇽 Mexican Empire — Wiki & Documentation

Know your network. Protect your empire.

Bienvenido a la documentación oficial de Mexican Empire, una herramienta de auditoría y análisis de redes desarrollada en Python e integrada con Nmap.

🛡️ ¿Qué es Mexican Empire?

Mexican Empire es un proyecto orientado al análisis de redes y a la comprensión de la superficie de exposición de sistemas autorizados.

La herramienta está diseñada para facilitar tareas básicas de reconocimiento de red, análisis de puertos y detección de servicios.

Su objetivo principal es ofrecer una interfaz sencilla para estudiantes, administradores y personas que quieran aprender sobre seguridad de redes.

⚡ Características
🐍 Desarrollado en Python.
🔎 Integración con Nmap.
🐧 Compatible con Linux.
🪟 Preparado para Windows.
🌐 Introducción manual de IP o rangos.
🔌 Análisis de puertos.
🛠️ Detección de servicios y versiones.
📄 Generación de reportes.
💻 Interfaz de terminal.
🇲🇽 Identidad visual de Mexican Empire.
📋 Requisitos

Antes de utilizar Mexican Empire necesitas:

🐍 Python 3
🔎 Nmap
💻 Linux o Windows


En Kali Linux puedes instalar Nmap con:

sudo apt update
sudo apt install nmap


Comprueba Python:

python3 --version


Y Nmap:

nmap --version

🚀 Inicio rápido

Descarga o clona el repositorio y ejecuta:

Linux
python3 start.py

Windows
python start.py


Al iniciar aparecerá la interfaz de Mexican Empire y podrás seleccionar el sistema correspondiente.

🌐 Objetivo de auditoría

Mexican Empire no utiliza una IP objetivo predefinida.

Cuando una función requiere un objetivo, el usuario debe introducir manualmente una IP o un rango:

192.168.1.10


o:

192.168.1.0/24


La herramienta valida la entrada antes de iniciar el análisis.

📊 Reportes

Los resultados de las auditorías pueden almacenarse en:

reports/


Los archivos incluyen información como:

Fecha
Objetivo
Tipo de auditoría
Resultados obtenidos


Esto permite conservar los resultados para posteriores revisiones.

🧰 Tecnologías
Python
Nmap
TCP/IP
Linux
Windows
Network Security

🗂️ Estructura del proyecto
mexican-empire/
│
├── start.py
│
├── platforms/
│   ├── mexican_empire_linux.py
│   └── mexican_empire_windows.py
│
├── reports/
│
├── README.md
│
├── LICENSE
│
└── Wiki/

🔐 Uso responsable

Mexican Empire debe utilizarse únicamente para analizar redes, dispositivos y sistemas sobre los que tengas autorización.

No utilices la herramienta para acceder, escanear o interferir con sistemas de terceros sin permiso.

La seguridad informática comienza con el conocimiento y la responsabilidad.

🇲🇽 Filosofía

Mexican Empire nace con una idea sencilla:

Conocer una red es el primer paso para protegerla.

El proyecto busca combinar aprendizaje, tecnología y seguridad dentro de una herramienta accesible y fácil de utilizar.

╔══════════════════════════════════════════════╗
║                                              ║
║             🇲🇽 MEXICAN EMPIRE 🇲🇽           ║
║                                              ║
║          KNOW YOUR NETWORK.                   ║
║          PROTECT YOUR EMPIRE.                 ║
║                                              ║
╚══════════════════════════════════════════════╝


Versión actual: 1.0.0