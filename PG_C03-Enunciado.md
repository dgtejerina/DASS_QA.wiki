En el proceso de medición (ver Ilustración 1), la actividad de identificar entidades del sistema con medidas anómalas requiere de intervalos de valores recomendables también llamados valores umbrales. A partir de ellos, se puede identificar las entidades anómalas comprobando si los valores de sus medidas están dentro de esos intervalos.
La práctica consiste en realizar un experimento empírico, cuyo resultado será un intervalo de valores recomendables para cada una de las métricas propuestas en la Tabla 1. El proceso para realizar el experimento es el siguiente:
1. Conocer una herramienta de medición de código y las métricas que calcula ~~RefactorIt~~ o [SourceMeter](https://www.sourcemeter.com/)
2. Seleccionar un conjunto de proyectos del repositorio GitHub, SourceForge, o GitLab , preferiblemente dentro del mismo área temática y desarrollados en el Java. Número mínimo cuatro. Utilizad algún criterio de selección de proyectos relacionado con datos medidas externas: número de instalaciones, estado de desarrollo estable o maduro, tipo de licencia…
3. Cargar e instalar los códigos fuentes de las aplicaciones seleccionadas obteniendo los datos a través de los repositorios de control de versiones.
4. Crear un perfil de métricas con la herramienta de medición preferiblemente seleccionando alguna de las métricas disponibles en la Tabla 1.
Para cada proyecto seleccionado, realizar la medición de sus entidades de código (paquetes, clases y métodos) y exportar los datos en formato csv (comma separated value).
5. Importar los datos en formato csv a una hoja de cálculo y obtener los intervalos recomendados a través de un análisis estadístico descriptivo de los valores de las métricas.

> *  Calcular Q1 (percentil 25 o cuartil primero) y Q3 (percentil 75 o cuartil tercero) para cada métrica y para cada proyecto.
> * Generar una tabla de análisis estadístico que relacione Q1 y Q3 de todos los proyectos.
> * Obtener el intervalo recomendado calculando la media ponderada al valor NCLOC (ver Tabla 2)
> * Añadir una fila a la tabla con los valores recomendados por la herramienta de medición y comparar con los resultados obtenidos.


