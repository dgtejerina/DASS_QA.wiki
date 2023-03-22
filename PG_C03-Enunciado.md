En el proceso de medición (ver Ilustración 1), la actividad de identificar entidades del sistema con medidas anómalas requiere de intervalos de valores recomendables también llamados valores umbrales. A partir de ellos, se puede identificar las entidades anómalas comprobando si los valores de sus medidas están dentro de esos intervalos.
La práctica consiste en realizar un experimento empírico, cuyo resultado será un intervalo de valores recomendables para cada una de las métricas de código calculadas por las herramientas recomendadas y que se exponen en clase de teoría.
<p align="center">
<img src="https://user-images.githubusercontent.com/38719093/226175688-23e11476-567d-4c89-8fa3-c1aa805d9633.png" width="450" height="250" />
</p>
La práctica consiste en realizar un experimento empírico, cuyo resultado será un intervalo de valores recomendables para cada una de las métricas propuestas en la Tabla 1. El proceso para realizar el experimento es el siguiente:
<ol>
<li>Conocer una herramienta de medición de código y las métricas que calcula <s>RefactorIt</s> o <a href="https://www.sourcemeter.com/">SourceMeter</a></li>
<li>Seleccionar un conjunto de proyectos del repositorio <a href="https://github.com/">GitHub</a>, <a href="https://sourceforge.net/">SourceForge</a>, o <a href="https://gitlab.com/explore">GitLab</a> , preferiblemente dentro del mismo área temática y desarrollados en el Java. Número mínimo cuatro. Utilizad algún criterio de selección de proyectos relacionado con datos medidas externas: número de instalaciones, estado de desarrollo estable o maduro, tipo de licencia…</li>
<li>Cargar e instalar los códigos fuentes de las aplicaciones seleccionadas obteniendo los datos a través de los repositorios de control de versiones.
<li>Crear un perfil de métricas con la herramienta de medición preferiblemente seleccionando alguna de las métricas disponibles en la Tabla 1.</li>
Para cada proyecto seleccionado, realizar la medición de sus entidades de código (paquetes, clases y métodos) y exportar los datos en formato <i>csv (comma separated value)</i>.</li>
<li>Importar los datos en formato csv a una hoja de cálculo y obtener los intervalos recomendados a través de un análisis estadístico descriptivo de los valores de las métricas.</li>
<ol type="a">
    <li>Calcular Q<sub>1</sub> (percentil 25 o cuartil primero) y Q<sub>3</sub> (percentil 75 o cuartil tercero) para cada métrica y para cada proyecto.</li>
    <li>Generar una tabla de análisis estadístico que relacione Q<sub>1</sub> y Q<sub>3</sub> de todos los proyectos.</li>
    <li>Obtener el intervalo recomendado calculando la media ponderada al valor NCLOC (ver Tabla 2)</li>
    <li>Añadir una fila a la tabla con los valores recomendados por la herramienta de medición y comparar con los resultados obtenidos.</li>
</ol>
</ol>


    
<p align="center">
<img src="https://user-images.githubusercontent.com/38719093/226174935-fbebe524-1876-435d-9cbf-4e0bc31ea414.png"/>

<img src="https://user-images.githubusercontent.com/38719093/226174920-b6b8e071-5a7d-4471-9c95-066e871ad8be.png"/>
</p>


