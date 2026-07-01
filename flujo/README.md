# Flujo de Power Automate – Metas Presupuestarias

Este directorio contiene la definición técnica del flujo automatizado creado en Power Automate para el proyecto **Plataforma de Indicadores – Metas Presupuestarias**.

## 📄 Archivos incluidos

- `etl_metas_presupuestarias_definition.json`:  
  Archivo con la definición estructural del flujo en formato JSON.  
  Contiene:
  - Disparador de formulario (Microsoft Forms)
  - Extracción de respuestas
  - Lógica de concatenación y segmentación por Estación Experimental Agropecuaria (EEA)
  - Inserción condicional en Excel de destino según EEA

> **⚠️ Importante:**  
> Este archivo **no puede ser importado directamente** en Power Automate.  
> Fue extraído con fines de documentación y análisis técnico.  
> Para exportar un flujo reutilizable, usar la opción "Exportar como paquete (.zip)" desde el portal de Power Automate.

## ✅ Utilidad

- Revisión técnica de la lógica del flujo
- Auditoría de condiciones, acciones y rutas
- Base para replicación manual del flujo en otros entornos

## 🛠️ Herramientas utilizadas

- Microsoft Forms (como origen de datos)
- Power Automate (para orquestación)
- Excel Online / OneDrive (como destino de datos)
