### Conclusiones Codacy

Codacy es una herramienta que nos permite analizar nuestro código para mejorar la calidad de nuestro código, mostrando errores, duplicidades, brechas de seguridad, etc. permitiéndonos así corregirlos o ignorarlos según queramos. Todo esto lo muestra de una manera sencilla, que facilita la lectura de errores y la incorporación de filtros hace que podamos _ir al grano_.

Algunas de las ventajas de esta herramienta es que soporta un gran número de lenguajes y se integra con facilidad con repositorios como GitHub, GitLab o Bitbucket, permitiéndonos una cobertura bastante amplia.

A la hora de generar la cobertura hemos tenido que configurar workflows y habilitar variables de entorno tanto en GitHub como en la herramienta.

La herramienta nos permite configurar reglas para analizar código de multitud de lenguajes(pudiendo seleccionar varios a la vez para el proyecto).

No dispone de una forma de exportar los resultados fuera de su entorno(al menos en la versión gratuita), pero su interfaz es bastante intuitiva por lo que visualizarlos en ella es bastante cómodo.

Codacy es gratuito para proyectos públicos de código abierto y tiene un plan pago para repositorios privados (donde se aportan algunas caracteristicas adicionales).

### Conclusiones Codebeat

Se trata de una herramienta tipo web que no dispone de versión de escritorio. Soporta 9 lenguajes de forma oficial, aunque en fase beta ofrecen hasta 6 lenguajes más, también permite la integración con 3 tipos de repositorios, GitHub, Bitbucket y Gitlab. Además tiene integración con herramientas como Slack y HipChat para realizar notificaciones y SwiftLint para validación de estilos de código swift.  

En cuanto a las métricas que utiliza, a priori no son muy completas, pero pueden ser suficientes para proyectos que no requieran de mucho detalle, priorizando su facilidad de uso. Tenemos análisis de complejidad ciclomática , complejidad total, líneas de código, número de funciones y número de instancias de variables. Todo esto lo utiliza para reflejar una puntuación de calidad de referencia, el GPAs, que estará entre 0 y 5, siendo 0 lo peor y 5 lo mejor. También ofrece una medición de las funciones que realiza una pieza de código, el Assignment Branch Condition (ABC), número de asignaciones, número de funciones o métodos y número de condiciones |ABC| = sqrt((A*A)+(B*B)+(C*C)).  

Por defecto no trae reportes de cobertura de test, pero se pueden agregar mediante plugins para los siguientes lenguajes:
- **Ruby** - [ruby-test-reporter](https://github.com/codeclimate/ruby-test-reporter)
- **Javascript/Typescript** - [javascript-test-reporter.](https://github.com/codeclimate/javascript-test-reporter)
- **Golang** - Mediante el propio set de herramientas del lenguaje. Para subirlo a la plataforma requerirá hacer uso de la integración Javascript/Typescript. [Instrucciones detalladas](https://hub.codebeat.co/docs/test-coverage-reports#section-setting-up-for-go).

También permite añadir un badge al repositorio que indica el nivel de calidad, aunque esto se debe hacer de forma manual, no se integra con github.

### Conclusiones Code Climate
Code Climate es una herramienta basada en **cloud** que analiza nuestro código en busca de algunos problemas comunes, como la duplicidad, pudiendo resaltar puntos de mejora.

Se encuentra integrado con GitHub, pudiendo enlazar nuestras cuentas, así como seleccionar aquel que más nos interese. 
Desde la ventana principal, una vez compilado el código de nuestro repositorio, revisará el mismo otorgándonos una calificación de A-F, en función de los parámetros que hayamos configurado.

Las métricas por defecto son:
*  Número de argumentos en los métodos
*  Lógica difusa
*  Líneas de código.
*  Identificación de bloques idénticos de código
*  Complejidad de los métodos
*  Número de métodos
*  Tamaño de los métodos
*  Estructuras de control de flujo.
*  Número de sentencias de retorno.
*  Número de fragmentos de código similares.

Además de las características de **mantenibilidad** y análisis descritas, nos provee opcionalmente de un análisis de cobertura de código por parte de las pruebas - [Test Coverage](https://docs.codeclimate.com/docs/getting-started-test-coverage), así como de informes exhaustivos en el código acerca de los problemas encontrados y estadísticas que resumen la evolución de nuestro desarrollo en función de las medidas de calidad estudiadas.

De forma similar a otras herramientas, nos permite enlazar nuestro análisis con el fichero README.md del repositorio a partir de un _badge_, así como recurrir a herramientas de terceros (GitLab Merge, GitHub Issues, Campfire, Asana...).

En definitiva, nos encontramos con una herramienta completa y de fácil uso e integración, gratuita para distribuciones Open Source, aunque se agradecería compatibilidad con otros repositorios git (GitLab, BitBucket...) e implementación de otras características recogidas en el ISO 9126 (funcionalidad, confiabilidad, eficiencia, portabilidad y satisfacción).

Respecto a la exhaustiva conclusión y análisis de dicha herramienta me gustaría añadir que dicha herramienta  ofrece un servicio freenium el cual permite la integración de repositorios públicos de GitHub (únicamente repositorios nuestros por lo que si queremos analizar otro repositorio necesitaremos realizar un fork) pero que añadirá un coste para analizar los repositorios privados ya que estos normalmente se emplean para negocios. También ofrece una prueba de 14 días de la versión completa.

### Conclusiones SonarQube