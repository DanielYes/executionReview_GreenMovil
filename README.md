<h1 align="center">
  🚀 Automatización de Revisión de Ejecución (Greenmovil)
</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Estado-En%20Desarrollo-blue?style=for-the-badge&logo=codeigniter" alt="Estado" />
  <img src="https://img.shields.io/badge/Integración-Slack-E01E5A?style=for-the-badge&logo=slack&logoColor=white" alt="Slack" />
  <img src="https://img.shields.io/badge/Integración-IBM%20Maximo-052FAD?style=for-the-badge&logo=ibm&logoColor=white" alt="Maximo" />
  <img src="https://img.shields.io/badge/Mantenimiento-Greenmovil-4CAF50?style=for-the-badge&logo=aerlingus&logoColor=white" alt="Greenmovil" />
</p>

---

## 📌 Descripción General

Este repositorio contiene la arquitectura y el código fuente diseñados específicamente para el **Proyecto de Automatización de Revisión y Aprobación de la Ejecución** del área de mantenimiento de **Greenmovil**. 

El propósito central de este sistema es agilizar, auditar y validar de manera automatizada las programaciones de mantenimiento realizadas, asegurando que los archivos de ejecución reportados coincidan fielmente con los registros oficiales almacenados en **IBM Maximo**.

## 🔄 Flujo de Automatización (End-to-End)

El sistema opera de forma autónoma abarcando desde la captura de datos hasta la emisión del veredicto final. El flujo de trabajo se divide en las siguientes etapas clave:

<details open>
<summary><b>1. 📥 Obtención del Archivo (Trigger)</b></summary>
<blockquote>
  El proceso se inicia automáticamente cuando un operario o supervisor del área de mantenimiento envía el archivo de ejecución correspondiente a un canal específico o directamente mediante un bot en <b>Slack</b>.
</blockquote>
</details>

<details open>
<summary><b>2. ⚙️ Extracción y Procesamiento</b></summary>
<blockquote>
  El sistema descarga de forma segura el archivo recibido en Slack, extrae los datos de la programación realizada y los normaliza para prepararlos para el análisis cruzado.
</blockquote>
</details>

<details open>
<summary><b>3. 🔍 Validación contra IBM Maximo</b></summary>
<blockquote>
  Este es el núcleo del sistema. Se cruza la información procesada extraída del archivo contra los datos reales y oficiales registrados en <b>Maximo</b>. Se buscan y reportan de inmediato discrepancias, omisiones o incongruencias respecto a la programación esperada.
</blockquote>
</details>

<details open>
<summary><b>4. 📤 Emisión de Respuesta (Aprobación/Rechazo)</b></summary>
<blockquote>
  Una vez concluida la validación, el sistema compila un reporte automatizado y envía una respuesta directamente a través de <b>Slack</b>. Esta respuesta notifica claramente si la revisión de la ejecución fue <b>Aprobada</b> o <b>Rechazada</b> (incluyendo el detalle de los errores encontrados en caso de un rechazo).
</blockquote>
</details>

## 🎯 Objetivos del Proyecto

- ⏱️ **Eficiencia:** Reducir drásticamente el tiempo empleado en revisiones manuales.
- 🎯 **Precisión:** Eliminar el error humano durante la auditoría y el cruce de grandes volúmenes de datos.
- 📈 **Trazabilidad:** Mantener un registro histórico auditable de todas las ejecuciones reportadas y sus respectivos resultados de evaluación.
- 💬 **Integración Fluida:** Operar sobre las herramientas de comunicación ya adoptadas por el equipo (Slack), facilitando la transición y evitando la curva de aprendizaje de nuevos sistemas.

---

<p align="center">
  <i>Diseñado y desarrollado para optimizar y asegurar la calidad de las operaciones de mantenimiento en <b>Greenmovil</b>.</i>
</p>
