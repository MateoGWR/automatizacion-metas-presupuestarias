# Visualización de la Tabla Final – Metas Presupuestarias

Este directorio contiene la documentación visual de la **estructura de la tabla final** utilizada en el proyecto **Plataforma de Indicadores – Metas Presupuestarias**.

## 📄 Archivo incluido

- `estructura_tabla_repositorio_metas_presupuestarias.pdf`  
  Documento con la representación de la tabla `metas_presupuestarias`, que funciona como repositorio final de datos dentro del sistema.

## 🧩 Descripción de la tabla

La tabla `metas_presupuestarias` consolida los datos relevados por el formulario institucional. Sus campos incluyen:

| Campo                    | Tipo de dato           |
|--------------------------|------------------------|
| `id`                     | Número (entero)        |
| `nombre_completo`        | Texto                  |
| `correo_electronico`     | Texto                  |
| `fecha_registro`         | Fecha y hora           |
| `trimestre`              | Número (entero)        |
| `centro_regional`        | Texto                  |
| `estacion_experimental`  | Texto                  |
| `agencia_extension_rural`| Texto                  |
| `provincia`              | Texto                  |
| `asistencias_tecnicas`   | Número (entero)        |
| `capacitaciones`         | Número (entero)        |
| `personas_capacitadas`   | Número (entero)        |
| `proyectos_en_ejecucion` | Número (entero)        |
| `proyectos_ejecutados`   | Número (entero)        |

## 🔍 Utilidad

- Sirve como referencia visual de cómo deben estructurarse los archivos Excel de destino.
- Es fundamental para garantizar la coherencia entre el formulario, el flujo automatizado y las visualizaciones derivadas.
- Puede ser utilizado por quienes diseñen visualizaciones en Power BI o auditen el sistema.

## 🛑 Notas

- Esta estructura debe mantenerse homogénea en todos los Excel vinculados.
- Cualquier modificación en el nombre o tipo de campo debe ser replicada en el en el diccionario de datos.
