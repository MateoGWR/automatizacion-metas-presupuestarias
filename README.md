# Plataforma de Indicadores – Metas Presupuestarias

## 📌 Objetivo del proyecto

Este repositorio documenta una automatización institucional desarrollada para **relevar, organizar y distribuir los datos enviados por las agencias del sistema de extensión de INTA**, específicamente sobre el conjunto de indicadores **“Metas Presupuestarias”**, en el marco de la herramienta **Plataforma de Indicadores**.

El objetivo funcional es que la información ingresada por cada agencia:
- Se **divida automáticamente** en función de la Estación Experimental Agropecuaria (EEA) a la que pertenece.
- Sea **visible únicamente** dentro de la estructura del mismo Centro Regional.
- **Evite visibilidad cruzada** entre diferentes centros regionales.

## ⚙️ Herramientas utilizadas

- **Microsoft Forms** – Captura de datos desde un formulario accesible en SharePoint
- **Power Automate** – Orquestación de la lógica de derivación
- **Excel Online (con tablas)** – Almacenamiento segmentado de los datos según la EEA
- **SharePoint** – Plataforma de acceso al formulario institucional

## 🧩 Flujo automatizado

El flujo "ETL Metas Presupuestarias Por EEA" realiza las siguientes acciones:

1. **Disparo del flujo** al enviarse un formulario.
2. **Extracción de datos** del formulario con `Get_response_details`.
3. **Concatenación** de los campos correspondientes a:
   - Estación Experimental (EEA)
   - Agencia de Extensión Rural (AER)
4. Evaluación de la EEA y **derivación condicional** al Excel correspondiente usando acciones `If`.
5. **Inserción automática** de los datos en la tabla del archivo Excel de la EEA detectada.

## 📝 Datos capturados

- `ID`
- `Fecha de carga`
- `Centro Regional`
- `Estación Experimental`
- `Agencia de Extensión Rural`
- `Cantidad de Asistencias Técnicas Brindadas`
- `Cantidad de Capacitaciones`
- `Cantidad de Personas Capacitadas`
- `Cantidad de Proyectos en Ejecución`
- `Cantidad de Proyectos Ejecutados`

## 📁 Estructura del repositorio

El repositorio se organiza en tres carpetas principales, más el archivo de documentación:

- `/flujo/`: contiene el archivo `.json` exportado directamente desde Power Automate, que define la lógica de automatización implementada.
- `/visualizacion/`: incluye un diagrama (esquema, imagen o archivo editable) que representa la estructura de la tabla de destino donde se insertan los datos.
- `/diccionario_datos/`: archivo con el diccionario de datos, que detalla cada campo del formulario (nombre, tipo, descripción y ejemplo).
- `README.md`: este documento, que describe el propósito del proyecto y su uso.
