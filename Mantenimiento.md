# Mantenimiento

## Informe de diagnóstico
Tras la ejecución del comando `mvn site:site` obtenemos la siguiente [información](https://laurentiuzlt.github.io/), partiendo de aquí generamos un informe de diagnóstico con los respectivos cambios.

## Mantenimiento preventivo.
**Objetivo:** Modificar el software para mejorar sus propiedades sin alterar sus especificaciones funcionales.

| ID | Plugin  | Clase | Error                                                                                               | Impacto | Prioridad | Asignación       | Fecha Inicio | Fecha Fin  | Issue |
| -- | ------- | ----- | --------------------------------------------------------------------------------------------------- | ------- | --------- | ---------------- | ------------ | ---------- | ----- |
| 1  | imports | \-    | Using the '.\*' form of import should be avoided - ISOFT2\_2022\_ET.ISOFT2\_2022\_ET.exceptions.\*. | bajo    | 2         | Laurentiu Zlatar | 21/12/2022   | 21/12/2022 | [#1](https://github.com/AgustinESI/ISOFT2-2022-ET.03/issues/1)     |
| 2  | naming  | \-    | Name must match pattern '^\[a-z\]\[a-zA-Z0-9\]\*$'.                                                 | bajo    | 3         | Laurentiu Zlatar | 21/12/2022   | 21/12/2022 | [#2](https://github.com/AgustinESI/ISOFT2-2022-ET.03/issues/2)     |

## Mantenimiento Correctivo
**Objetivo:** Localizar y eliminar defectos que potencialmente pueden causar fallos.

| ID | Plugin   | Clase                                  | Error                                                                                                               | Impacto | Prioridad | Asignación    | Fecha inicio | Fecha fin  | Issue |
| -- | -------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------- | --------- | ------------- | ------------ | ---------- | ----- |
| 1  | FindBugs | ISOFT2\_2022\_ET.ISOFT2\_2022\_ET.Main | Found reliance on default encoding in ISOFT2\_2022\_ET.ISOFT2\_2022\_ET.Main.(): new java.util.Scanner(InputStream) | Alto    | 2         | Carlos Ordoño | 21/12/2022   | 21/12/2022 | #4    |

## Mantenimiento Adaptativo
**Objetivo:** Adaptarse a cambios en el entorno de trabajo.

| ID | Plugin | Clase   | Error                                                           | Impacto | Prioridad | Asignación    | Fecha inicio | Fecha fin  | Issue |
| -- | ------ | ------- | --------------------------------------------------------------- | ------- | --------- | ------------- | ------------ | ---------- | ----- |
| 1  | Maven  | pom.xml | Actualizar la versión de Junit por una [vulnerabilidad](https://nvd.nist.gov/vuln/detail/cve-2020-15250) existente | Alto    | 4         | Carlos Ordoño | 21/12/2022   | 21/12/2022 | #3    |

## Informe de Ejecución
Creada la rama [mantenimiento](https://github.com/AgustinESI/ISOFT2-2022-ET.03/tree/mantenimiento). Hemos pensado que no era necesario crear nuevas subramas para cada problema encontrado, ya que mediante las issues que hemos creado para cada problema, y asignando cada problema a un desarrollador, ha sido suficiente. Tras la realización de cambios hemos realizado un [Pull Request](https://github.com/AgustinESI/ISOFT2-2022-ET.03/pull/5). Después, hemos ejecutado otra vez el comando mvn site:site, obteniendo el siguiente [resultado](https://caarlos0311.github.io/).
| Pre-Mantenimiento | Post-Mantenimiento |
| ----------------- | ------------------ |
| [enlace 1](https://laurentiuzlt.github.io/)                 | [enlace 2](https://caarlos0311.github.io/)              |