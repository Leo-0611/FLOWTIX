# FLOWTIX

FLOWTIX — Automatización de Constancias de Actividad Complementaria

Sistema automatizado desarrollado en Python para la generación de constancias de cumplimiento de actividades complementarias del Instituto Tecnológico de Matehuala (TecNM), incorporando validación digital mediante hash SHA-256 y código QR.
![Uploading Gemini_Generated_Image_unts2hunts2hunts.jpg…]()


Características principales

Generación dinámica de PDF: Creación de constancias oficiales bajo el formato TecNM-VI-PO-003-02 sin depender de editores externos.

Validación digital: Cálculo automático de firma criptográfica (SHA-256) a partir del folio, número de control, nombre del estudiante y taller acreditado.

Código QR integrado: Inserción automática de un código QR en cada documento para verificación rápida.

Procesamiento de datos: Compatible con lectura de registros desde archivos Excel/CSV y construcción de interfaz gráfica de escritorio.

Requisitos previos

Python 3.10 o superior (probado en Python 3.14 en Windows).

Git instalado para control de versiones.

Instalación

Clona este repositorio en tu equipo:

git clone https://github.com/Leo-0611/TU-REPOSITORIO.git
cd TU-REPOSITORIO


Instala las dependencias necesarias usando el lanzador py (recomendado en Windows):

py -m pip install reportlab qrcode pillow customtkinter pandas openpyxl


Uso

Ejecuta el script principal desde la terminal en la carpeta del proyecto:

py automatizacion.py


El sistema procesará los datos del estudiante y generará el archivo PDF correspondiente con su folio único, tabla de evaluación de desempeño y bloque de validación digital.

Estructura del proyecto

proyecto-garza/
├── automatizacion.py    # Script principal de generación de constancias y validación
├── README.md            # Documentación del proyecto
└── .gitignore           # Exclusión de archivos temporales y PDFs de prueba


Autor

Francisco Leonardo Hernández Orozco — @Leo-0611
