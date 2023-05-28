### Weekly Semana 8:

https://uniandes-my.sharepoint.com/:v:/g/personal/m_guapacha_uniandes_edu_co/EWI6GygOWPZHtwSsCQjsJsEB-arsC7aUOhz3ncO09OhGyg?e=ODgiVL

### Weekly y Bitácora Semana 7: 

https://uniandes-my.sharepoint.com/:b:/g/personal/m_guapacha_uniandes_edu_co/EZERgTKOfAZDtzyZOPiiBkMBzYtXE0LCvoUZgK7kqvyuHw?e=Rb26SB

https://uniandes-my.sharepoint.com/:v:/g/personal/m_guapacha_uniandes_edu_co/EUUGHuianyNEj0_qiV_ak64BQdDgZ2OF8OLShBt36ty_jw?e=1SoSTz

# Pruebas de reconocimiento:

Se realizaron pruebas de reconocimiento por medio de Monkeys con el objetivo de evaluar su estabilidad y detectar posibles fallas o problemas en la aplicación. Se llevaron a cabo, inicialmente pruebas por medio de la consola, con 20 eventos aleatorios en donde se obtuvieron los siguientes resultados:

### Monkey:

![image](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/54257496/d51748cc-ac71-4f97-a6e0-de94db8e6d01)

Después de realizaron pruebas aleatorias por medio de Firebase, en dónde se obtuvieron los siguientes resultados: 

![image](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/54257496/4a0e6c5d-5393-4fb0-aa51-e418971b75ce)

Durante las pruebas, se ejecutaron diferentes escenarios utilizando el Monkey Testing, principalmente toques aleatorios en la pantalla, desplazamientos, presión de botones e ingreso de texto, teniendo entonces 108 acciones realizadas en la aplicación por la navegación de las diferentes pantallas.  

![image](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/54257496/c6bde6f1-1fd9-47a1-9e46-cc2155449cd4)
![image](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/54257496/63fedb3a-db6b-4693-bc7e-3169014cb251)
![image](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/54257496/e88da505-caa0-4172-b55a-313768adcdb6)
![image](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/54257496/3463ef3b-41d5-469c-af16-3bc54a9387aa)

Se obtienen los anteriores resultados de rendimiento, en donde se observa que si un usuario realiza una acción en la aplicación, como tocar un botón, y la latencia de entrada es del 12%, significa que la respuesta completa de la aplicación, que incluye la aparición de elementos en la pantalla u otras indicaciones visuales, demora alrededor del 12% del tiempo total desde que se realiza el toque inicial hasta que se completa la respuesta.

En general, se observa que la aplicación realiza todos los eventos de manera exitosa, sin embargo aún puede mejorar su rendimiento y consumos por medio de más optimizaciones como las que se muestran a continuación, para evitar ANRs. 

# Corrutinas 

Se aplicaron corrutinas a todas las historia de usuario implementadas, sin embargo se muestra un ejemplo de referencia. 

#### HU13
Modificar los callbacks por código secuencial
![image](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/60898371/89b31f2e-cba9-47da-9db7-a2bab97e3dd1)
Modificar los llamados a funciones de red
![image](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/60898371/3fd713ba-2199-4b8e-a2e4-5dd9a46f1cc6)

La aplicación de las corrutinas permitió facilitar la composición y secuenciación de tareas asincrónicas, lo que mejoró el flujo de trabajo y evitar bloqueos. Se pueden encadenar tareas de forma sencilla y lógica, asegurando que se ejecuten en el orden adecuado y sin bloquear el hilo principal. Igualmente se gestiona el hilo principal utilizando corrutinas para asegurarse de que las actualizaciones se realicen en el hilo principal de forma segura, evitando bloqueos innecesarios.

# Caching :  Las estructuras permiten optimizar el uso de recursos para representar las colecciones de datos

1. Mejora el rendimiento 
2. Ahorra recursos 
3. permite trabajar sin conexión
Va permitir si no hay conexion a internet se conecte  con los daos de cache para ofrecer una experiencia fuera de línea
5. va ser más rapido consultar los datos
![image](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/60898371/e618c43c-939a-4bf0-b28a-053c509ee93d)
![image](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/60898371/7d297aa2-2a3e-4571-adcf-da57a2f0cc24)

# Micro optimizaciones aplicadas

Se realiza una inspección y se encuentra los siguiente:
![image](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/60898371/c190a969-463b-44d4-8eb8-fcdffc21c714)

Se mejoran los ciclos usando menos variables de corta vida: antes
![image](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/60898371/99421b51-a1dc-4db1-a2fd-044eb9ce1b66)
después:
![image](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/60898371/c55daaba-795c-4597-bfc4-365543bb1255)

# Accesibilidad

## Análisis previo

Código previo:
![image](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/60898371/512e62f9-ce44-437f-a491-f58f85cb0531)

Utilizando la aplicacion de google se obtienes resultados como estos 

![screenshot_moviles_g13_2023-05-26-21_02_10](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/60898371/1e4e5d15-b432-4ac1-95ae-5c6755594d35)
![WhatsApp Image 2023-05-26 at 9 06 46 PM](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/60898371/9dfcb2a4-0740-4320-83b7-5a0f88a9a7d8)

***
## Ajustes aplicados

### Agregar content description
Esta etiqueta permite la lectura de los elementos durante el uso del Talkback a fin de brindar una mejor experiencia en el uso de la misma.


***

Album layout
<img width="677" alt="Captura de pantalla 2023-05-28 a la(s) 9 31 15 a m" src="https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/27f06db3-068b-4fc5-9133-464dc755dd09">
<img width="500" alt="Captura de pantalla 2023-05-28 a la(s) 9 03 55 a m" src="https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/c464c758-f954-4932-b127-69b2bab33972">
<img width="669" alt="Captura de pantalla 2023-05-28 a la(s) 9 31 47 a m" src="https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/fac37fdb-2079-423d-ac41-fa9501632341">

***

Artist layout
<img width="500" alt="Captura de pantalla 2023-05-28 a la(s) 9 28 16 a m" src="https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/7101adb1-d8cc-4afa-8a51-adc1069a4484">
<img width="500" alt="Captura de pantalla 2023-05-28 a la(s) 9 28 53 a m" src="https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/2bca0f9f-c411-4c76-aadf-1ab73abdfe37">
<img width="500" alt="Captura de pantalla 2023-05-28 a la(s) 9 29 18 a m" src="https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/81c8dd09-32aa-4533-a651-045e65ca8722">

***
Las descripciones son agregadas en los idiomas soportados por la aplicación.
<img width="1360" alt="Captura de pantalla 2023-05-28 a la(s) 9 32 28 a m" src="https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/00f4df25-2478-4eb8-ad32-88634cff4c62">

Se aseguró que todos los elementos visuales de la interfaz de usuario estuvieran adecuadamente etiquetados para que los lectores de pantalla pudieran leerlos correctamente. Se proporcionó entonces textos alternativos para imágenes, etiquetas descriptivas para botones y campos de entrada, y etiquetas claras para títulos y encabezados, lo cual entonces contribuye a la mejora de la accesibilidad de la aplicación. 


### Mejoras en diseño
Con la herramienta de google se detectan varios ajustes a realizar en el diseño de la aplicación, para los cuales se realizan los siguientes ajustes:

Uso de tamaños relativos para tener evitar el uso de tamaños fijos.

<img width="600" alt="Captura de pantalla 2023-05-28 a la(s) 11 06 28 a m" src="https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/71d7e037-ada0-4af7-bdb5-ba1cc3bac929">

Aumento en el tamaño de los elementos clickeables, según recomendación de google.

<img width="450" alt="Captura de pantalla 2023-05-28 a la(s) 11 06 17 a m" src="https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/333a9fef-0af4-44be-8f95-58d7fcec7aa4">

Cambio en el color principal de la aplicación, a fin de apoyar una relación de contraste más alto..
<img width="600" alt="Captura de pantalla 2023-05-28 a la(s) 11 11 01 a m" src="https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/d39ad306-aa0c-4bf6-96e7-38e1fb6e4343">

Finalmente, la ultima sugerencia consistía en afectar el contenedor en donde se encontraban los botones en los diferentes home's, al realizar el ajuste sugerido se obtenía el siguiente resultado.

![WhatsApp Image 2023-05-28 at 11 18 39 AM](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/658fc618-49af-4802-87c0-a3ed66b84428)

Es por esto que al aplicar los ajustes en la aplicación se paso a disponer únicamente de una sugerencia, en cada una de las tres visuales de menú (3 sugerencias), la cual es desestimada por favorecer el diseño proyectado para la aplicación, el cual se encuentra basado en las tendencias actuales de a industria, siendo así se logró una reducción de 20 sugerencias aproximadamente.

# Internacionalización

## Aplicación de IBM WATSON
La aplicación no pudo ser establecida con el tutoríal, debido a que los insumos del mismo son incorrectos y se encuentra desactualizada la URL correcta para la ejecución del mismo, agradecemos el tutoríal sea modificado.

<img width="1237" alt="Captura de pantalla 2023-05-28 a la(s) 7 50 18 a m" src="https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/6c12c5bb-f898-451f-979e-e3678757cba3">

Por otra parte a pesar de seguir el comentario de Mario, en donde, se indica la URL que corresponde actualmente al recurso, la pagina no permite la creación de cuentas, se intento con varias TDC y con ninguna permitió la creación.

<img width="1387" alt="Captura de pantalla 2023-05-28 a la(s) 7 23 08 a m" src="https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/b57df9b7-f045-405a-b6d3-ff420f3d1f9e">

<img width="1396" alt="Captura de pantalla 2023-05-28 a la(s) 7 11 16 a m" src="https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/77dab818-3b84-42c7-b40e-6e6884b5dc1b">

Sin embargo, gracias a la investigación realizada por el equipo, el proceso se realizó manualmente según la información contenida en el link de Android: [Android documentation](https://developer.android.com/training/basics/supporting-devices/languages?hl=es-419)

Adjunto evidencias de el ajuste realizado manualmente.
<img width="267" alt="Captura de pantalla 2023-05-28 a la(s) 7 52 55 a m" src="https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/ee2321cf-c004-4c3d-afcf-e79da76c9888">

### LANGUAGUE ENGLISH

![WhatsApp Image 2023-05-28 at 7 45 05 AM](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/ab5f2fb2-37e6-4026-888b-f2eead83ef03)
![WhatsApp Image 2023-05-28 at 7 45 04 AM](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/98e8fbe8-c06c-433d-bb8d-ea5483ff9565)
![WhatsApp Image 2023-05-28 at 7 58 03 AM](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/2ef0b414-7126-4c34-aa82-bdf07f76c957)
![WhatsApp Image 2023-05-28 at 7 45 06 AM](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/2817094a-e3a0-4fb4-bcc4-09b5621592bd)
![WhatsApp Image 2023-05-28 at 7 45 05 AM (1)](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/bdd8ce9c-831f-4eaa-b3b2-7bd7fb670f51)



### IDIOMA ESPAÑOL

![WhatsApp Image 2023-05-28 at 7 46 32 AM (1)](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/069023e3-07e0-4a6b-9ff4-d66ae7f5a60f)
![WhatsApp Image 2023-05-28 at 7 46 32 AM](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/7e825bbf-7f4a-4cc7-b4f4-35f645c2d850)
![WhatsApp Image 2023-05-28 at 7 58 04 AM](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/7cd48688-1c41-4edc-abdb-3f9fb7046694)
![WhatsApp Image 2023-05-28 at 7 46 32 AM (3)](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/5be45d63-5871-4f7c-aa85-e9f1e1ac7cfd)
![WhatsApp Image 2023-05-28 at 7 46 32 AM (2)](https://github.com/JuliethQP/IngenieriaSoftwareAppsMoviles/assets/111661828/f5d74413-fa5f-43ca-8f37-cce8f6a4429d)


