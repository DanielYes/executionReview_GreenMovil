<h1 align="center">
  📥 Módulo 01: Obtención de Archivos (Obtaining File)
</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Módulo-01%20Obtención-FF9800?style=for-the-badge&logo=minutemailer&logoColor=white" alt="Módulo" />
  <img src="https://img.shields.io/badge/Integración-Slack%20Workflow-E01E5A?style=for-the-badge&logo=slack&logoColor=white" alt="Slack" />
  <img src="https://img.shields.io/badge/Almacenamiento-Local/Files-00BCD4?style=for-the-badge&logo=folder&logoColor=white" alt="Files" />
</p>

---

## 📖 Descripción del Módulo

Este directorio contiene la lógica correspondiente a la **primera etapa** del proceso de automatización: la recolección, estandarización y almacenamiento seguro de los archivos de ejecución reportados por el área de mantenimiento.

El objetivo principal de este módulo es asegurar que toda la información ingrese al sistema con un formato predecible y se guarde de forma estructurada para facilitar su posterior análisis.

## ⚙️ Explicación del Proceso

El flujo de trabajo automatizado dentro de este módulo se divide en tres pasos fundamentales:

### 1. 💬 Estandarización del Mensaje en Slack
Para evitar errores humanos y formatos inconsistentes, se ha creado un **Flujo de Trabajo (Workflow)** directamente en Slack. 
* Cuando el personal de mantenimiento necesita reportar una ejecución, utilizan este flujo.
* El Workflow obliga a llenar campos predefinidos y estandarizados, garantizando que el mensaje de entrega siempre tenga la misma estructura y adjunte correctamente el documento de ejecución.

### 2. ⬇️ Recepción y Extracción
El sistema está a la escucha de estos mensajes estructurados provenientes del Workflow de Slack. Una vez detectado un nuevo envío:
* Extrae los metadatos relevantes del mensaje.
* Procede a descargar el archivo de ejecución adjunto de forma automática y segura.

### 3. 📂 Almacenamiento Segmentado
Para mantener un historial ordenado, auditable y de fácil acceso, los archivos descargados no se guardan en una única carpeta genérica. En su lugar, el sistema los organiza dinámicamente:
* Los archivos se guardan dentro del directorio principal `files/`.
* Se crea de forma automática una subestructura de carpetas segmentada por **Año** y **Mes** correspondiente a la fecha de la ejecución o recepción.
  
  *Ejemplo de estructura de almacenamiento:*
  ```text
  📂 files/
  └── 📂 2026/
      ├── 📂 03/
      │   └── 📄 ejecucion_turno_manana.xlsx
      └── 📂 04/
          └── 📄 ejecucion_turno_tarde.xlsx
  ```

---
<p align="center">
  <i>Este módulo asegura el ingreso de datos limpios y ordenados para la posterior validación en <b>Maximo</b>.</i>
</p>
