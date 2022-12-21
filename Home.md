# Home
## Introducción
En esta documentación se desarrollará la documentación necesaria para las pruebas del **TERCER** ejercicio teórico.
Trabajo desarrollado por: `Laurentiu Zlatar` `Carlos Ordoño`


## Enunciado

### ET.02.00 Problema Segundo Trabajo Teórico

En este ejercicio, se pide que, en parejas, realicéis el testing correspondiente a cada uno de los tres 
problemas propuestos al final de este documento.
Para ello se pide:

* [1. Código](https://github.com/AgustinESI/ISOFT2-2022-ET.03/wiki/1.-Código). Escribir, al menos el pseudocódigo correspondiente al método o a los métodos identificados.

* [2. Variables de Interés](https://github.com/AgustinESI/ISOFT2-2022-ET.03/wiki/2.-Variables-de-Interés). Identificar las variables que se deben tener en cuenta para probar el método de interés.

* [3. Valores de Prueba Variables](https://github.com/AgustinESI/ISOFT2-2022-ET.03/wiki/3.-Valores-de-Prueba---Variables). Identificar los valores de pruebas para cada una de las variables anteriores usando las tres técnicas vistas en teoría, especificando para cada una cual es la que ha sido usada.

* [4. Número Máximo de Casos de Prueba](https://github.com/AgustinESI/ISOFT2-2022-ET.03/wiki/4.-Número-Máximo-de-Casos-de-Prueba). Calcular el número máximo posible de casos de pruebas que se podrían generar a partir de los valores de pruebas (combinatoria).

* [5. Conjunto de casos de prueba Each Use](https://github.com/AgustinESI/ISOFT2-2022-ET.03/wiki/5.-Conjunto-de-casos-de-prueba---Each-Use). Defina un conjunto de casos de pruebas para cumplir con each use (cada valor una vez)

* [6. Conjunto de casos de prueba PairWaise](https://github.com/AgustinESI/ISOFT2-2022-ET.03/wiki/6.-Conjunto-de-casos-de-prueba---PairWaise). Defina conjuntos de pruebas para alcanzar cobertura pairwaise usando el algoritmo explicado en clase. Se pueden comprobar los resultados con el programa PICT2

* [7. Conjunto de casos de prueba Cobertura de Decisiones](https://github.com/AgustinESI/ISOFT2-2022-ET.03/wiki/7.-Conjunto-de-casos-de-prueba---Cobertura-de-Decisiones). Para los trozos de código que incluyan decisiones, proponga conjunto de casos de prueba para alcanzar cobertura de decisiones

* [8. Conjunto de casos de prueba Cobertura MC DC](https://github.com/AgustinESI/ISOFT2-2022-ET.03/wiki/8.-Conjunto-de-casos-de-prueba---Cobertura-MC-DC). Para los trozos de código que incluyan decisiones, proponga conjunto de casos de prueba para alcanzar cobertura MC/DC.

* [9. Comentarios Apartados 4, 5 y 6](https://github.com/AgustinESI/ISOFT2-2022-ET.03/wiki/9.-Comentarios-Apartados-4,-5-y-6). Comente los resultados del número de los casos de pruebas conseguidos en los apartados 4, 5 y 6 ¿qué podría decirse algo de la cobertura alcanzada?

### ET.02.01 Aspectos generales

En los siguientes problemas (todos de dificultad similar) se trata de desarrollar una aplicación con al 
menos tres clases (la que tenga el main y otra que contenga al menos el método o los métodos que se
pretenden probar) y una última que contenga las clases de prueba.
La idea es hacer para el trabajo teórico los apartados que se piden y para las prácticas de laboratorio la 
implementación de las pruebas obtenidas (apartados 5 a 8 con jUnit), creando los informes con Maven 
más los plugins especificados en el enunciado de las prácticas (Jacoco y Surefire). El Software producido 
tiene que subirse a repositorios en GitHub que se llamarán de la siguiente forma: ISO2-2022-GrupoTesting-Pn, donde Grupo será vuestro grupo de trabajo (p.ej., BC01, A02, …) y n será el problema elegido
(1 a 3). Importante: cada pareja crea su propio repositorio. Los tres repositorios se enlazarán en la wiki 
del proyecto principal y se les dará acceso a los profesores de prácticas.
Como recomendación en general, en aquellos casos en lo que sea preciso puede considerarse que los 
datos vienen encapsulados en las correspondientes clases (para facilitar la testabilidad y la 
mantenibilidad) y que se disparan las excepciones correspondientes. Se recomienda que se asuma el 
mayor nivel de generalidad posible, y sin caer en complicaciones excesivas, que se cubran la mayor parte 
de los aspectos. No obstante, deben presentarse los ejercicios teóricos y de laboratorios por separado
usando los mecanismos correspondientes y además solo una entrega por cada equipo en cada caso.

### ET.02.04 Tercer Problema

Escribir y probar un método que permita determinar qué tipo de cuenta bancaria se le puede 
ofrecer a un cliente joven potencial (el método aceptará un objeto de tipo cliente con tantos 
atributos como sean necesarios – use los métodos set y get-). La decisión se toma en función de 
unas determinadas reglas de negocio que nuestro departamento de marketing usando las más 
poderosas técnicas de ML/IA ha establecido:
1. Si es menor de edad, está estudiando, y vive habitualmente en casa de sus padres, el 
tipo de producto que se le ofrecerá será la “Cuenta Confort”.
2. Si tiene menos de 25 años y está estudiando, pero desplazado del domicilio familiar, se 
le ofrecerá la “Cuenta Vamos que tú puedes”.
3. Si es mayor de edad, y si ha empezado a trabajar, pero vive con sus padres, se le ofrecerá 
la “Cuenta Ahorra ahora que puedes”; por el contrario, si ya no vive con sus padres, se 
le ofrecerá la “Cuenta Saltando del Nido”
4. Si es mayor de 25 años, y está trabajando, pero vive con sus padres, se le ofrecerá el 
producto “Cuenta Independízate que va siendo hora”
5. Si es mayor de 25 años, está trabajando y ya no vive en el domicilio familiar, se le 
ofrecerá la “Cuenta Bienvenido a la Vida Adulta”.

Se supone que no puede haber ambigüedades en el tipo de cuenta que se le puede ofrecer a un 
determinado cliente. Si las encontrara, escriba las suposiciones y excepciones que considere más 
adecuadas.