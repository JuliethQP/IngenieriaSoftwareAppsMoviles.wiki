### Reflexión de la estimación de la iteración 1: 

Durante la iteración 1 del proyecto, realizamos una estimación cuidadosa y detallada de las tareas que teníamos que completar, asignando antes en la etapa de inception puntos de historias de usuario a cada HU, tomando como base la historia HU06 Consultar información detallada de un coleccionista, teniendo en cuenta las siguientes tareas:

* Diseño de mockup
* Integración con API
* Creación vistas frontend
* Estrategia de pruebas

Inicialmente se tenía planeada una HU para este Sprint, pero debido a que algunas tareas se completaron más rápido de lo esperado, se incluyó otra historia de usuario, siendo entonces para esta HU01 y HU03, Consultar listado de álbumes y de artistas respectivamente. Una de las actividades que se gastó menos tiempo del esperado fue la aplicación de la estrategia de pruebas, ya que para este sprint solo se incluyeron pruebas manuales. 

En retrospectiva, el primer sprint del proyecto fue una oportunidad valiosa para aprender. Aprendimos la importancia de hacer estimaciones realistas al determinar el tiempo y la dificultad de las tareas, pero también reconocimos que pueden surgir imprevistos durante el desarrollo del proyecto. En el futuro, aplicaremos estas lecciones para mejorar la planificación y estimación de los siguientes sprints.

### Gráfica de velocidad Iteración 1: 

![image](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/54257496/4fe3e389-ad49-405d-9f30-39022d03b6bf)

Se tomó como base la siguiente plantilla para realizar el burndown chart: 
https://docs.google.com/spreadsheets/d/15mfILU4ymZid0UKYsWq8JhHZfA6G7RRJHQtaTlaU3Aw/edit?usp=sharing

### Retrospectiva iteración 1:

https://uniandes-my.sharepoint.com/:p:/g/personal/m_guapacha_uniandes_edu_co/EW6NxvfGJSpMhE82ZU4nuvsBmXGyr7AGnoaDmwTAe0Mrow?e=TDz9HW

## Documento de arquitectura

### Contexto del problema:

Se desea desarrollar la versión móvil de la aplicación Vinilos, en la cual tanto visitantes como coleccionistas puedan observar álbumes, artistas y canciones y que de igual manera los coleccionistas puedan agregar y crear nuevos álbumes a su colección.  

### Requerimientos:

Los requerimientos a desarrollar se pueden observar en el backlog, accediendo a este link:

https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/wiki/Inception

#### Documento:

Los diagramas de arquitectura relacionados con la aplicación móvil se encuentran en el siguiente documento:

[Documento_arquitectura_sprint_1_grupo_13.docx](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/files/11363335/Documento_arquitectura_entrega_1_grupo_13.docx)

### Estrategia de arquitectura: 

## Estrategia de pruebas

### 1. Aplicación bajo pruebas:

#### 1.1. Nombre aplicación: 
Vinilos
#### 1.2. Descripción: 
Aplicación móvil enfocada en que visitantes puedan ver listas de álbumes con su detalle, lista de canciones, artistas y coleccionistas, y así mismo cuando se acceda como coleccionista, estos puedan crear un álbum, añadir canciones a sus álbumes y agregar álbumes favoritos a sus listas. 

#### 1.3. Funcionalidades Core:

* Crear álbum como coleccionista.
* Visualizar lista de álbumes como visitante.
* Visualizar lista de canciones como visitante.
* Visualizar lista de artistas como visitante.
* Visualizar detalle de un álbum como visitante.
* Visualizar detalle de un coleccionista como visitante. 
* Asociar tracks a un álbum como coleccionista.
* Agregar álbum a la lista como coleccionista. 

#### 1.4. Diagrama de arquitectura: 

![arquitectura](https://user-images.githubusercontent.com/98714375/235401219-c2f4ce1d-d0a7-49b4-843f-708eed341a6d.png)

#### 1.5. Diagrama de contexto: 

![contexto](https://user-images.githubusercontent.com/60898371/233876624-dcb12be6-b390-4de8-a00b-402a16daea1c.png)

#### 1.6. Diagrama de paquetes:
Hace referencia al sprint 1, en el que se implementa la HU01 y la HU03

![diagrama paquetes parte](https://user-images.githubusercontent.com/60898371/235389184-f2f7614e-bf20-468e-a339-4b4f1c6775c6.png)

#### 1.7. Modelo de datos:

![Diagrama_de_clases_Vynils](https://user-images.githubusercontent.com/98714375/235287051-51aaf991-1082-4b91-baec-be4d3f8d11f9.jpeg)

#### 1.8. Diagrama de despliegue:

![despliegue](https://user-images.githubusercontent.com/98714375/235403261-5dd90eef-443b-4208-9653-f25a140da1e5.png)

#### 1.9. Modelo de GUI: 

![GUI Vinilos](https://user-images.githubusercontent.com/54257496/233892771-c702dcbf-dc3d-4d3e-a6cc-9d5d857d66e9.png)

### 2. Contexto de la estrategia de pruebas

#### 2.1. Objetivos: 

2.1.1. Objetivo principal:
	
Realizar pruebas exploratorias manuales y automatizadas sobre la totalidad de las funcionalidades definidas previamente, por medio de la verificación y 	validación, enfocándose en la 	detección de errores para garantizar una alta calidad 	de la aplicación en el tiempo y con el presupuesto definido. 

2.1.2. Objetivos específicos:

* Llevar a cabo pruebas de extremo a extremo para funcionalidades de la aplicación.
* Ejecutar pruebas automatizadas en la interfaz gráfica de usuario. 
* Validar los requerimientos funcionales con base a las historias de usuario definidas en el backlog. 
* Detectar defectos de forma manual en la aplicación. 
* Ejecutar pruebas aleatorias automatizadas en la interfaz gráfica de usuario.  
* Ejecutar pruebas de accesibilidad sobre la aplicación para realizar mejoras en esta.

#### 2.2. Duración de la iteración de pruebas : 

|Iteración No. | Objetivo | Duración | Semana de realización | Esfuerzo |
|-- | -- | -- | -- | --|
|1 | Pruebas manuales. | 2 horas. | Semana # 4 | 0.5 horas hombre para cada uno de los testers.|
|1 | Pruebas e2e con Espresso. | 8 horas. | Semana # 4. | 2 horas hombre para cada uno de los testers.|
|2 | Pruebas manuales.  | 2 horas | Semana # 6 | 0.5 horas hombre para cada uno de los testers.|
|2 | Pruebas e2e con Espresso.  | 8 horas | Semana # 6 | 2 horas hombre para cada uno de los testers.|
|3 | Pruebas manuales. | 1 hora | Semana # 7 | 0.25 horas hombre para cada uno de los testers.|
|3| Pruebas e2e con Espresso. | 7 horas | Semana # 8 | 1.75 horas hombre para cada uno de los testers.|
|3| Pruebas de reconocimiento aleatorias con Monkeys | 1 hora | Semana # 8 | 0.25 horas hombre para cada uno de los testers |
|3| Pruebas de accesibilidad | 1 hora | Semana # 8 | 0.25 horas hombre para cada uno de los testers |

#### 2.3. Presupuesto de las pruebas:

* Recursos humanos: 
Para la ejecución de las pruebas se tendrán 4 testers seniors, los cuales tendrán disponibilidad de 6 semanas, con 2.5 horas por persona para cada iteración, es decir 30 horas en total.

* Recursos computacionales:

Se cuenta con 4 máquinas destinadas para realizar las pruebas, las cuales cuentan con: 

* Cada uno con 16 gb de RAM, 1Tb de disco duro ssd, procesador intel core 7- 10ma generación. 
* OS: Windows 11, Browsers: Chrome 106.0.52.49.119, Mozilla Firefox 107.0.1 y View Point: 1920 x 1080  

Herramientas usadas para realizar pruebas: 

* Espresso Versión 2.2.1
* Firebase/Testlab
* AccesibilityScanner

#### 2.4 TNT 

|Nivel | Tipo | Técnica | Objetivo | 
|-- | -- | -- | -- | 
|Sistema | Funcionales | Manuales | Detectar defectos de forma manual en la aplicación.| 
|Sistema | Funcionales | Manuales | Validar los requerimientos funcionales con base a las historias de usuario. | 
|Aceptación | Funcionales | Manuales | Validar los requerimientos funcionales con base a las historias de usuario. | 
| Sistema  | Positivas | Pruebas e2e automatizadas con Espresso. | Llevar a cabo pruebas de extremo a extremo para funcionalidades de la aplicación.| 
| Sistema  | Funcionales | Pruebas e2e automatizadas con Espresso. | Llevar a cabo pruebas de extremo a extremo para funcionalidades de la aplicación.| 
| Sistema | Positivas | Pruebas de reconocimiento aleatorias con Monkey. | Ejecutar pruebas aleatorias automatizadas en la interfaz gráfica de usuario.| 
| Sistema | Negativas | Pruebas de reconocimiento aleatorias con Monkey. | Ejecutar pruebas aleatorias automatizadas en la interfaz gráfica de usuario.|
| Sistema | Caja Negra | Pruebas de reconocimiento aleatorias con Monkey. | Ejecutar pruebas aleatorias automatizadas en la interfaz gráfica de usuario.|
| Sistema | Funcionales | Pruebas de accesibilidad con AccesibilityScanner | Ejecutar pruebas de accesibilidad sobre la aplicación para realizar mejoras en esta.|

#### Distribución de esfuerzo: 

El modelo que se seleccionara para la distribución de esfuerzos es la pirámide de automatización ya que es requerido dedicar el mayor esfuerzo a las pruebas automatizadas y a los niveles de mayor granularidad, esta distribución es la más adecuada de acuerdo al presupuesto con el que contamos.  

![image](https://user-images.githubusercontent.com/54257496/233883577-2dcd0404-2802-4c5d-861c-dc8ed11f5747.png)

De acuerdo a los recursos dados se desarrollan pruebas automatizadas, a través de las herramientas mencionadas anteriormente y pruebas exploratorias manuales, como se muestra en el diagrama de Gantt a continuación: 

![image](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/54257496/8e948f9f-ae6e-4ebe-85bb-3b6aff433f51)

## Resultados de las pruebas:

| Prueba | Enlace |
|-- | -- | 
| Pruebas manuales | https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/wiki/Escenarios-de-pruebas |
| Pruebas e2e | https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/wiki/Sprint-2#pruebas-realizadas-con-espresso |
| Pruebas de reconocimiento | https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/wiki/Sprint-3#pruebas-de-reconocimiento |
| Pruebas de accesibilidad | https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/wiki/Sprint-3#accesibilidad |

## Weekly Meeting Semana 3: 

https://uniandes-my.sharepoint.com/personal/m_guapacha_uniandes_edu_co/_layouts/15/stream.aspx?id=%2Fpersonal%2Fm%5Fguapacha%5Funiandes%5Fedu%5Fco%2FDocuments%2FWeekly%20S3%2Emp4&ga=1

### Reunión semana 4
https://uniandes-my.sharepoint.com/:v:/g/personal/m_guapacha_uniandes_edu_co/EYiWpICAQ8dMgQFnRSYJH0UBF7aDlDqdDm3j19PMFyIqzw?e=MYBq66