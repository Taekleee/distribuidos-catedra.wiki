# Implementación de características

El objetivo de esta entrega es volver a recordar las características que debe cumplir un sistema distribuido e implementar dos de ellas sin generar modificaciones en el código original, solo cambios de arquitectura. 

## Arquitectura original 
La primera implementación realizada corresponde a la arquitectura que se presenta a continuación, la cual se encuentra basada en la plataforma Comisaria Virtual y fue montada de manera local. 
![Blank Diagram](https://user-images.githubusercontent.com/44279550/85346217-c6c9f200-b4c2-11ea-879e-1c6ef6d6c8ef.png)
### Herramientas
Las herramientas utilizadas para la primera implementación son las siguientes: 
1. Framework Spring-boot
2. Framework Vue
3. Lenguaje de programación Java
4. Base de datos postgres

## Formulario de ingreso
La página principal presenta un formulario de ingreso, el cual al ser completado retorna el permiso con los datos ingresados, juntos con el id, la fecha de inicio y la fecha de término. 
![Captura de Pantalla 2020-06-22 a la(s) 20 07 41](https://user-images.githubusercontent.com/44279550/85346658-1c52ce80-b4c4-11ea-8530-f97c86d145f0.png)
![Captura de Pantalla 2020-06-22 a la(s) 20 11 37](https://user-images.githubusercontent.com/44279550/85346811-9c793400-b4c4-11ea-8139-d3eb05bcb53a.png)

## Características y modificaciones
A continuación se presentan en la tabla las características de un sistema distribuido que no cumple la arquitectura presentada, junto con las respectivas modificaciones que deben ser realizadas para cambiar esto. 
| Características |¿Por qué no lo cumple? | Modificaciones|
| ------------- | ------------- | ------------- |
|Poner recursos a disposición|La arquitectura no cuenta con este punto, debido a que no se accede a ningún recurso remoto, ya que todo se encuentra localizado en un mismo equipo. Además, el sistema no es capaz de tolerar una gran cantidad de peticiones, por lo que no asegura en todos los casos entregar un resultado al usuario| Para solucionar esta  característica, primero la arquitectura debe ser accesible de manera pública, así los usuarios podrán acceder de manera remota, por lo que se debe migrar a un servidor o habilitar su disponibilidad desde el equipo en que se encuentra. También se puede replicar el frontend, la base de datos y/o el backend, con el fin de que si una cae la otra sigue manteniendo el acceso para los usuarios. Por último, se pueden crear más instancias del backend, para que este pueda soportar un mayor número de peticiones y seguir disponible.|
|Transparencia| La arquitectura no puede ser transparente en la distribución, debido a que los procesos no se encuentran distribuidos en distintos recursos, además no cuenta con persistencia, acceso, concurrencia, réplicas, ubicación, falla, migración y re-localización. | Para que el sistema sea transparente el usuario no debe notar que los sistemas se encuentran distribuidos, por lo que primero se deben separar los dispositivos en los que se encuentra montado el sistema, luego algunas opciones son generar réplicas y tolerancia a fallas con el fin de que el usuario no note la ocurrencia de una de estas, también agregar un nombre de dominio para que en caso de que se migren los servidores el usuario no lo note. |
|Escalabilidad|La arquitectura actual no es escalable, ya que tanto la base de datos, como el backend y frontend no cuentan con réplicas, por lo que no es posible atender varias consultas a la vez. La base de datos tampoco se encuentra particionada, por lo que no es posible distribuir las consultas en diferentes equipos para no generar un cuello de botella. Tampoco se implementa caché, el cual permite acceder menos veces a la base de datos y aumentar el tiempo de respuesta. Por lo tanto, la arquitectura no se encuentra preparada para aumentar o disminuir su capacidad de respuesta.| En este caso, se puede escalar de manera vertical utilizando algún dispositivo que cuente con más recursos. Además se podría implementar mediante kubernetes más instancias ya sea en el frontend, backend o base de datos, con el fin que pueda soportar una mayor capacidad de consultas. En este caso, no sería aconsejable el uso de caché, ya que los permisos varían en el tiempo, por lo que siempre se consultará por nuevos datos, por lo que en cada petición de generarán consultas directamente a la base de datos. Respecto a particionar la base de datos no es posible, ya que postgres solo acepta particionamiento de tablas, por lo cual se descarta esta opción. |

## Modificaciones seleccionadas
En este caso, se separará el frontend, backend y base de datos en tres servidores distintos, con el fin de disminuir la posibilidad de que exista un punto único de fallo y aumentar los recursos de los dispositivos, de esta manera se escala de manera vertical. Además, el backend será implementado en un clúster gracias al uso de kubernetes, de esta forma se logra escalar horizontalmente. Por último, se generará una replica de la base de datos en otro servidor con el fin de asegurar mantener los recursos a disposición del usuario en caso de que la base de datos maestra fallé. Es importante destacar que como el sistema ahora se encuentra en distintas ubicaciones y cuenta con réplica, cumple con algunos de los requisitos de la transparecia, sin embargo no en su totalidad, ya que el nombre del dominio continúa siendo la dirección IP, por lo que si se cambia el servidor esta también lo haría, por lo que el usuario podría notar que existió un cambio de localización. 
### Nuevas herramientas
Para esta implementación son utilizadas nuevas herramientas, las cuales son: 
1. Docker
2. Kubernetes 
3. Google clouds
## Resultados finales
La nueva arquitectura generada es la que se presenta en la imagen a continuación: 

En donde kubernetes tiene 3 instancias del backend corriendo en docker y la replicación de la base de datos es asíncrona. 

![119472052_941220283022870_6515030492020151002_n](https://user-images.githubusercontent.com/44279550/93036918-88525800-f617-11ea-8661-6928497a3e41.png)


### Capacidad de respuesta 
Para conocer la capacidad de respuesta que tiene el nuevo sistema en comparación a la implementación anterior se utiliza la herramienta Artillery.io, la cual permite crear pruebas de cargas en las aplicaciones. Es importante destacar que las conexiones que crea Artillery son mediante el protocolo TCP, por lo que en general se presenta latencia en las solicitudes, sim embargo, pueden ocurrir errores si el tiempo de respuesta por defecto es excedido.
El caso de prueba realizada corresponde a un POST al backend. Para esto se utilizó el archivo que aparece en la siguiente imagen: 
![Captura de Pantalla 2020-06-26 a la(s) 23 59 00](https://user-images.githubusercontent.com/44279550/85914177-08330800-b809-11ea-8be2-dffdbadf659d.png)

Son realizadas 10, 20, 40, 80, 160, 320, 640, 1280, 2560 y 5120 peticiones para tres casos: 
1. El original.
2. La arquitectura luego de ser montada en los servidores de google cloud y con una réplica de la base de datos. 
3. La arquitectura en google cloud con la implementación de kubernetes en el backend y la replica de la base de datos.

Los resultados se presentan en el gráfico que se muestra a continuación: 
![Captura de Pantalla 2020-09-13 a la(s) 23 08 42](https://user-images.githubusercontent.com/44279550/93036382-1a596100-f616-11ea-992d-74d902a4202c.png)

![Solicitudes completadas con éxito](https://user-images.githubusercontent.com/44279550/93036461-5096e080-f616-11ea-8d4a-f3407dcf589e.png)


## Conclusiones

En base a los resultados obtenidos se puede determinar que: 
* Respecto a las solicitudes completadas con éxito, claramente al probar de manera local estas tendrán un mayor porcentaje, ya que no se enfrentan a problemas de conexión al viajar por la red como el resto de los casos. Sin embargo, la implementación de kubernetes permite brindar una mayor respuesta, pero sigue sin lograr responder a todas las solicitudes, lo cual puede ser debido a que se genera un cuello de botella en la base de datos, por lo que la opción para solucionarlo es particionarla.
* Respecto a las solicitudes promedio completadas por segundo se puede determinar que aumentan considerablemente ante el escalamiento vertical, sin embargo kubernetes agiliza aún más el proceso al escalar de manera horizontal. 
* Finalmente se debe recalcar la importancia de la arquitectura de google cloud, ya que permite generar de manera rápida sistemas distribuidos. 
* Otro punto relevante es la conexión a internet, ya que durante el proceso de pruebas este cayó en varias ocasiones. 
* Si bien los sistemas distribuidos ayudan a mejorar el rendimiento de un sistema, su implementación se vuelve más compleja.