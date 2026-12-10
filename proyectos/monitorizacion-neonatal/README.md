# Monitorización neonatal

### Investigación aplicada y preparación de series temporales fisiológicas

**EDA diagnóstico en curso** · **Python, DuckDB y JupyterLab** · **Modelado posterior**

Se estudia información fisiológica neonatal y se preparan herramientas para explorar y procesar registros temporales. El trabajo se encuentra en la fase de análisis exploratorio de datos, o **EDA**, que orienta la limpieza y la construcción del pipeline.

[Flujo de trabajo](#flujo-de-trabajo) · [Tecnologías y ventajas](#tecnologías-y-ventajas) · [Validación y estado](#validación-y-estado) · [Aporte profesional](#aporte-profesional)

## Qué problema aborda

Los registros de monitorización pueden contener períodos sin observaciones, diferencias de adquisición y valores que requieren revisión. Esas características afectan qué datos se pueden comparar y qué significado se puede atribuir a las salidas de un modelo. Se documentan antes de definir reglas de preparación.

## Flujo de trabajo

| Etapa | Pregunta que se comprueba | Avance |
| --- | --- | --- |
| EDA diagnóstico | ¿Qué cobertura tienen los registros originales y dónde aparecen huecos? | Hay una primera exploración de muestra ejecutada. El cuaderno de cobertura y huecos está preparado para su ejecución |
| Ensayo de limpieza | ¿Qué cambia al probar una regla de preparación? | Se ensayó el remuestreo sobre una muestra. La revisión de las reglas sigue en curso |
| Partición y preparación reproducible | ¿Se pueden aplicar las reglas de forma consistente manteniendo a cada paciente en una sola partición? | Se planifica trasladar las transformaciones a módulos y comprobar la separación con pruebas |
| Comprobación posterior | ¿Qué pasó con la cobertura, los huecos y la distribución al aplicar las reglas? | Se prevé comparar el antes y después en los conjuntos de desarrollo |
| EDA poblacional | ¿Qué patrones aparecen en los datos de entrenamiento ya preparados? | Se realizará después de comprobar el pipeline |
| Modelado y evaluación | ¿Qué desempeño alcanza el enfoque seleccionado? | Se realizará en una etapa posterior, con el conjunto de prueba reservado para la evaluación final |

Se vuelve a explorar después de limpiar porque las reglas pueden conservar, modificar o excluir observaciones. Primero se comprueba el efecto de las reglas. Luego se exploran patrones sobre la partición de entrenamiento. Si la comprobación detecta un efecto indeseado, se revisa la regla y se repite el control.

## Tecnologías y ventajas

| Tecnología | Uso | Ventaja práctica |
| --- | --- | --- |
| Python y pandas | Transformación y análisis de registros | Se expresan las reglas como pasos que se pueden revisar y repetir |
| PyArrow y Parquet | Lectura de archivos por columnas | Se trabaja con las variables que requiere cada análisis |
| DuckDB | Consultas sobre archivos Parquet | Se auditan registros sin cargar el conjunto completo en memoria |
| JupyterLab, Matplotlib y Seaborn | Exploración y comparación visual | Se inspeccionan muestras y transformaciones junto con sus salidas |
| uv, pytest y Ruff | Gestión del entorno, pruebas y control de estilo | Se prepara el paso desde el cuaderno a un proceso reproducible |

## Validación y estado

Se registró la ejecución de un primer cuaderno exploratorio y se dispone de herramientas de auditoría. El siguiente paso es ejecutar el cuaderno de cobertura y huecos, revisar las reglas de limpieza y trasladar las transformaciones acordadas a código comprobable.

Se prevé estudiar redes convolucionales para series temporales en la fase de modelado. El proyecto se documenta como investigación en curso. Los registros, las fuentes de datos, los parámetros de preparación y los resultados inéditos se mantienen privados.

## Aporte profesional

Se combinan la experiencia neonatal, la auditoría de datos y el diseño de un flujo reproducible. Se aporta criterio clínico para formular preguntas de exploración y distinguir la calidad del registro de su posible interpretación.

[Volver al portafolio](../../README.md)
