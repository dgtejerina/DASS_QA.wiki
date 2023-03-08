### Conclusiones Codacy

Codacy es una herramienta que nos permite analizar nuestro código para mejorar la calidad de nuestro código, corrigiendo errores, limpiando duplicidades y facilitándonos de manera sencilla la lectura.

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

### Conclusiones SonarQube