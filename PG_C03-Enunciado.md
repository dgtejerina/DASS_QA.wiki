En el proceso de medición (ver Ilustración 1), la actividad de identificar entidades del sistema con medidas anómalas requiere de intervalos de valores recomendables también llamados valores umbrales. A partir de ellos, se puede identificar las entidades anómalas comprobando si los valores de sus medidas están dentro de esos intervalos.
<p align="center">
<img src="https://user-images.githubusercontent.com/38719093/226173754-1e65663a-1009-4f27-b42f-991f39fffcc5.png" width="450" height="250" />
</p>
La práctica consiste en realizar un experimento empírico, cuyo resultado será un intervalo de valores recomendables para cada una de las métricas propuestas en la Tabla 1. El proceso para realizar el experimento es el siguiente:
1. Conocer una herramienta de medición de código y las métricas que calcula ~~RefactorIt~~ o [SourceMeter](https://www.sourcemeter.com/)

2. Seleccionar un conjunto de proyectos del repositorio GitHub, SourceForge, o GitLab , preferiblemente dentro del mismo área temática y desarrollados en el Java. Número mínimo cuatro. Utilizad algún criterio de selección de proyectos relacionado con datos medidas externas: número de instalaciones, estado de desarrollo estable o maduro, tipo de licencia…
Cargar e instalar los códigos fuentes de las aplicaciones seleccionadas obteniendo los datos a través de los repositorios de control de versiones.
Crear un perfil de métricas con la herramienta de medición preferiblemente seleccionando alguna de las métricas disponibles en la Tabla 1.
Para cada proyecto seleccionado, realizar la medición de sus entidades de código (paquetes, clases y métodos) y exportar los datos en formato csv (comma separated value).
Importar los datos en formato csv a una hoja de cálculo y obtener los intervalos recomendados a través de un análisis estadístico descriptivo de los valores de las métricas.
(a) Calcular Q1 (percentil 25 o cuartil primero) y Q3 (percentil 75 o cuartil tercero) para cada métrica y para cada proyecto.
(b) Generar una tabla de análisis estadístico que relacione Q1 y Q3 de todos los proyectos.
(c) Obtener el intervalo recomendado calculando la media ponderada al valor NCLOC (ver Tabla 2)
(d) Añadir una fila a la tabla con los valores recomendados por la herramienta de medición y comparar con los resultados obtenidos.
<p align="center">
<img src="https://user-images.githubusercontent.com/38719093/226173772-a8acf23b-5009-4a3c-b84c-bd17ced136d2.png"/>
<img src="https://user-images.githubusercontent.com/38719093/226173784-908996f4-b06a-47e9-b3b5-6057b004006a.png"/>
</p>

