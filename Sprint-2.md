### Reflexión de la estimación de la iteración 2: 

Durante la iteración 2 del proyecto, se mantuvo la estimación de las tareas que teníamos que completar propuesta en la iteración 1 y en la etapa de inception, teniendo en cuenta las siguientes subtareas:

* Diseño de mockup
* Integración con API
* Creación vistas frontend
* Estrategia de pruebas

Se establecieron las siguientes historias de usuario para este Sprint: 

* HU01 Consultar catálogo de álbumes
* HU02 Consultar la información detallada de un álbum
* HU03 Consultar el listado de artistas
* HU05 Consultar listado de coleccionistas
* HU07 Crear álbum

Teniendo en cuenta que durante el primer Sprint se desarrollaron dos Historias de Usuario, se establecieron que para este Sprint se realizaran las otras tres HU, más las pruebas extremo a extremo, pero debido a que no tuvimos en cuenta muchas de las optimizaciones y modificaciones propuestas para implementar en el desarrollo, no contamos con el tiempo suficiente para realizar todas las historias de usuario, por lo cual se realizaron cuatro en total, y una de estas, HU07, quedó pendiente para algunos ajustes para el próximo sprint. Esto generó que una de las HU, HU02 no se pudiera realizar en este Sprint. 

En retrospectiva, durante el segundo sprint se tuvo varios impedimentos, especificamente relacionados con el tiempo estimado versus el ejecutado, sin embargo se aprendió de esto y se propone una mejor planeación de tiempo para el siguiente Sprint.

### Gráfica de velocidad Iteración 2: 

![image](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/54257496/dfba2487-3443-4614-84d2-49fbf67aed4a)

Se tomó como base la siguiente plantilla para realizar el burndown chart: 

https://docs.google.com/spreadsheets/d/1NX8J4ClbVUBL2hkKrOqq89JhO3l94HS7mIj3TvHa6i8/edit?usp=sharing

### Retrospectiva Sprint 2

https://uniandes-my.sharepoint.com/:p:/g/personal/m_guapacha_uniandes_edu_co/EafHXGKamOVCpAJtmz8XuesBuxB8x-vCcHq9wzDlyrFxUA?e=xF4hGv

### Apk semana 6
https://uniandes-my.sharepoint.com/:u:/g/personal/j_quinchia_uniandes_edu_co/EQri5MxYn9JHm4z1s2CkLF0BpCWD5dosqkbD9UF7X-jWtQ?e=zskcN0
### Bitácora Semana 5
https://uniandes-my.sharepoint.com/:b:/g/personal/m_guapacha_uniandes_edu_co/EWE41i7tjDVIlfo_MQos2hcBmWloFa68wfjkbmqxJW3h7A?e=USSLvN

### Weekly Semana 6

https://uniandes-my.sharepoint.com/:v:/g/personal/m_guapacha_uniandes_edu_co/EWnaUBCSa7hCkrtxeIWCKSsBFo2BUA23drOx14RNWG6xtA?e=17OaeW

## Pruebas realizadas con Espresso: 

Después de realizar la estrategia de pruebas, que se encuentra en el Sprint 1, se definen los escenarios de pruebas a realizar sobre cada una de las pantallas generadas, explorando que cada uno de los botones redirecciones a sus respectivas pantallas, y que también los botones para dirigirse a las pantallas de atrás sean realizadas con éxito. 

![image](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/60898371/89783015-8b1c-468a-8df9-dd340baa9fe2)

Se observa entonces los anteriores resultados exitosos para los escenarios  con id 1,2,3,4,5,6,7 establecidos en https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/wiki/Escenarios-de-pruebas

Se determina que las pruebas son exitosas para la navegación de la aplicación. 

## Micro optimizaciones y Perfilamiento

### 1. Resultados previos optimizaciones:

#### 1.1. SAMSUNG GALAXY S22 ULTRA
![Captura de pantalla 2023-05-14 a la(s) 8 15 02 p m](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/ff35112b-0f72-407a-aa59-d43871d8198b)

En este dispositivo se evidencia un aumento lineal de memoria consumida que es mantenido durante la prueba, adicionalmente en CPU se evidencia picos ed 7% de uso, sin embargo, estos oscilan entre 4% a 7% cuando se accionan eventos de la aplicación.

#### 1.2. SAMSUNG GALAXY A32
![Captura de pantalla 2023-05-14 a la(s) 8 14 28 p m](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/ec13939f-8c55-46ff-af9a-453bc336ee31)

En este dispositivo se evidencia un aumento lineal de memoria, que durante la prueba mantuvo el aumento con un pico final de 136MB, iniciando en 83MB, adicionalmente el consumo de CPU de este dispositivo es el más variado oscilando entre 2% y 17%, además de evidenciar un aumento en el uso de energía en la apertura de la aplicación que posteriormente es regulado.

#### 1.3. XIAOMI REDMI NOTE 7
![Captura de pantalla 2023-05-14 a la(s) 8 14 46 p m](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/296086cc-90d0-4146-ab96-21a74ad45826)

En este dispositivo se evidencia un aumento de memoria en la apertura de la aplicación que después desciende y mantiene un aumento lineal conforme la misma es usado, a nivel de memoria ahora vemos un uso con picos de 35%, el cual oscila entre 20% a 35%, teniendo un comportamiento asociado a la ejecución de eventos en la misma aplicación y finalmente un consumo de energía aumentado, respecto a los otros dispositivos. 

### 2. Resultados posterior optimizaciones:
Para este segundo sprint de desarrollo se aplicaron las micro optimizaciones orientadas al uso de cache en el dispositivo, teniendo como resultado el siguiente perfilamiento.

Es importante indicar que las micro optimizaciones fueron realizadas para las funcionalidades realizadas en el sprint pasado, sin embargo, este sprint trae nuevas funcionalidades que se tienen en cuenta dentro del Profiler.

#### 2.1. SAMSUNG GALAXY S22 ULTRA
<img width="1772" alt="Captura de pantalla 2023-05-14 a la(s) 8 42 02 p m" src="https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/3cdc15e8-4127-4cbb-a14c-48cbe5efc14f">

En este dispositivo se evidencia al aplicar las micro optimizaciones un aumento en el uso de enrgía al abrir la aplicación, la CPU mantiene su consumo habitual, ya a nivel de memoria se evidencia que el aumento de memoria se da en los primeros instantes (el aumento asociado a la prueba anterior) de uso de la aplicación y se mantiene constante hasta que se intentan abrir las nuevas funcionalidades, se llaga un pico de 245MB, iniciando en 100MB.

#### 2.2. SAMSUNG GALAXY A32
<img width="1788" alt="Captura de pantalla 2023-05-14 a la(s) 8 42 23 p m" src="https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/4ebc9cf1-d82a-40a2-91ca-f218d0589a97">

En este dispositivo evidenciamos que el consumo de energía se regulo, respecto a la prueba anterior y luego de un aumento inicial de memoria mantiene constante el aumento de la misma, con una menor pendiente respecto a la prueba anterior, por parte de la CPU se tuvo un aumento en el pico máximo llegando al 39% de utilización de la misma.

#### 2.3. XIAOMI REDMI NOTE 7
<img width="1792" alt="Captura de pantalla 2023-05-14 a la(s) 8 42 36 p m" src="https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/75393d4a-df77-4016-a363-21a41d4e6d15">

En este dispositivo se evidencia una disminución en el consumo de energía, así como una gráfica que representa un aumento constate de la memoria, a nivel de CPU se paso a tener un pico de 30% lo que representa una disminución de 5 puntos porcentuales, en general, es posible concluir que en este dispositivo en especifico es donde mayor se evidencia las optimizaciones realizadas.

