# sprint7-final-project-juandavid

El objetivo de este proyecto fue explorar, limpiar y analizar las bases de datos de una empresa llamada ConnectaTel, para construir una visión clara, confiable y accionable sobre el comportamiento de uso de sus clientes y cómo varía entre diferentes grupos de usuarios.

Se quiere lograr identificar patrones de uso, detectar comportamientos atípicos y comprender qué segmentos de clientes muestran necesidades diferenciadas, con el fin de optimizar la oferta comercial y mejorar la experiencia del usuario.

Las preguntas del negocio que se quieren contestar son las siguientes:
¿Qué segmentos de clientes muestran mayor o menor uso de llamadas y mensajes?
¿Qué usuarios presentan valores atípicos que puedan indicar comportamientos inusuales, fraude o errores de registro?
¿Cómo varía el uso según la edad y el tipo de plan contratado?
¿Qué patrones pueden ayudar a diseñar mejores planes, optimizar la oferta y mejorar la satisfacción del cliente?

Los dataframes utilizados para el estudio fueron: 
1. plans.csv: los planes actuales (precio, minutos incluidos, GB incluidos, costo por extra).
2. users_latam.csv: información de clientes: edad, ciudad, fecha de registro, plan contratado.
3. usage.csv: el detalle de uso real: llamadas (duración) y mensajes (longitud).

Las etapas del desarrollo de analisis fueron:
1. Cargar y explorar los 3 dataframes (plans, users_latam, usage).
2. Identificar problemas iniciales de calidad (Contando nulos, detectando sentinels, revisando fechas fuera de rango).
3. Realizar una limpieza basica (reemplazando los sentinels, convirtiendo las fechas, imputando o marcando NA según las diferente reglas).
4. Revisar las medidas clave en variables categóricas y numéricas, mediante un calculo de medidas estadisticas.
5. Creación de histogramas y boxplots, para identificar distribucion y outliers.
6. Crear segmentaciones basadas en reglas claras y visualizar las proporciones con countplots.
7. 	Redactar conclusiones y recomendaciones comerciales basadas en los pasos anteriores.

Este notebook se puede ejecutar en Jupyter Notebook. 
