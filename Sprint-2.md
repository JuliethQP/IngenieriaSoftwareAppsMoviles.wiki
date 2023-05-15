### Bitácora Semana 5
https://uniandes-my.sharepoint.com/:b:/g/personal/m_guapacha_uniandes_edu_co/EWE41i7tjDVIlfo_MQos2hcBmWloFa68wfjkbmqxJW3h7A?e=USSLvN


## Perfilamiento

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

#### 2.1. SAMSUNG GALAXY S22 ULTRA
#### 2.2. SAMSUNG GALAXY A32
#### 2.3. XIAOMI REDMI NOTE 7
