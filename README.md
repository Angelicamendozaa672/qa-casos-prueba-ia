# Generador de casos de prueba con IA

Proyecto de Angélica Mendoza. Práctica basada en el curso «QA con IA: Automatiza tu trabajo como Tester», de Julián Mesa, ampliada con validaciones de salida y actualización por clave compuesta.

## Objetivo
Generar borradores de casos de prueba desde una historia de Jira, señalar definiciones faltantes y guardarlos en Google Sheets para revisión QA. El flujo no ejecuta pruebas contra la API.

## Flujo
Disparador manual → Jira (Get an issue) → AI Agent con Google Gemini → Limpiar respuestas → Code in JavaScript → Google Sheets.

- Jira aporta clave, resumen y descripción de la historia.
- El prompt exige JSON, acciones y verificaciones separadas, y evita inventar requisitos.
- Limpiar respuestas analiza el JSON y valida campos obligatorios, ausencia de campos extra, textos no vacíos, formato de identificadores, identificadores repetidos, estructura de pasos, prioridad y tipo.
- El siguiente nodo crea caseKey con la clave real de Jira y testCaseId, y une los pasos con saltos de línea.
- Sheets utiliza Append or Update Row con coincidencia por caseKey.

## Configuración de la copia
1. Importar workflow-qa-portfolio.json en n8n.
2. Asignar credenciales propias a Jira, Google Gemini y Google Sheets. Se retiraron las referencias de credenciales y el identificador del documento original.
3. En Get an issue, cambiar SCRUM-5 por una historia accesible. El prompt espera key, fields.summary y fields.description como texto.
4. Revisar la selección de modelo en Google Gemini Chat Model; el exportado no fija un modelo explícito.
5. Crear una hoja y pegar los encabezados de columnas.tsv en A1.
6. Seleccionar el documento y la pestaña en el nodo Google Sheets. Conservar mapeo automático y coincidencia por caseKey.
7. Ejecutar por etapas y revisar los casos antes de escribirlos. Para filas existentes, completar caseKey antes de usar esa columna como coincidencia.

## Pruebas realizadas durante la práctica
| Comprobación | Resultado observado |
| --- | --- |
| Lectura de SCRUM-5 desde Jira | Historia y criterios recibidos |
| Generación y transformación | Tres casos enviados a Sheets |
| Repetición con las mismas claves | Se mantuvieron tres filas, sin duplicados |
| Clave compuesta | SCRUM-5_TC-001, SCRUM-5_TC-002 y SCRUM-5_TC-003 |
| Salida con TC-01 | Rechazada por Limpiar respuestas con mensaje de formato |
| Nueva salida válida | Validación superada y actualización confirmada por la autora |

Estas observaciones corresponden al flujo local de la autora. La copia anonimizada se revisó estáticamente; no se ejecutó aquí contra Jira, Gemini o Sheets.

## Revisión QA y límites
- Los casos son borradores. El esquema de mascotas y el significado de campos vacíos requieren aclaración para ejecutar los casos de registro.
- La IA llegó a proponer valores nulos y afirmar unicidad de id sin criterios explícitos; esas afirmaciones requieren revisión.
- La validación estructural no comprueba cobertura, exactitud semántica, numeración de pasos, secuencia de identificadores ni coincidencia exacta de linkedUserStory con Jira.
- caseKey evita nuevas filas para una misma clave. No detecta duplicados semánticos: si el modelo cambia el orden o los identificadores, puede sobrescribir otro escenario o dejar filas antiguas. No elimina casos retirados.
- La escritura puede reemplazar contenido revisado manualmente. No hay aprobación humana incorporada como nodo.
- El flujo procesa una historia y una respuesta de IA por ejecución. No incluye reintentos automáticos ni notificaciones de errores.
- Las credenciales siguen siendo necesarias después de importar. Esta copia conserva nombres de nodos porque hay referencias por nombre en el código.

## Próximas mejoras
Probar deliberadamente las otras validaciones, definir identificadores estables con revisión humana, separar columnas generadas y revisadas, y añadir tratamiento de errores. Estas mejoras todavía no están implementadas.
