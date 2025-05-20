# Architecture Decision Records
Here all, decisions made regarding architecture of our voting system will be available to read.

***
## ADR001_20250212_EleccionDeLasHerramientasDeDesarrollo
**Elección de herramientas de desarrollo**
- Estado: Aprobado
- Responsables: Carlos Jimeno e Iñigo Varela
- Fecha: 12/02/2025
- Historia técnica: [Issue #10](https://github.com/cjm126543/GTIO_VotingSystem_2425/issues/10)

**Contexto y Planteamiento del Problema**

En el proceso de selección de las herramientas de desarrollo, se han considerado dos alternativas: utilizar XAMPP con los lenguajes HTML y PHP, o emplear Angular con .NET para el desarrollo del frontend y backend, respectivamente. La segunda opción implica configurar nginx para levantar servidores web desde cero, a través de ficheros de configuración.

**Factores en la Decisión**
- Compatibilidad de Docker con las herramientas elegidas
- Nivel de conocimiento del equipo en el uso de las herramientas propuestas

**Opciones Consideradas**
- XAMPP con HTML y PHP
- Angular y .NET con nginx

**Decisión**

Se ha optado por utilizar Angular con .NET y nginx para el despliegue del proyecto.

**Consecuencias**
- Se requerirá un periodo de formación más extenso para el manejo de nginx
- Se logrará una mayor capacidad de escalabilidad en el proyecto
- Se podrá lanzar un producto básico con mayor rapidez

**Ventajas y Desventajas de las opciones**
1. Xampp con html y php: Uso de HTML para el frontend, PHP para el backend y XAMPP para levantar la página web mediante configuración propia.
- Positivo, porque es más sencillo para proyectos pequeños
- Positivo, porque tenemos más conocimientos de cómo usarlo con Docker
- Negativo, porque no tenemos mucho dominio de las herramientas
- Negativo, porque tiene una arquitectura monolítica
2. Angular y .Net: Uso de Angular para el frontend y .NET para el backend. La configuración de Visual Studio permite levantar ambas partes en localhost sin mayores complicaciones, además de poder desplegarse utilizando nginx mediante ficheros de configuración
- Positivo, porque conocemos las herramientas
- Positivo, porque es escalable
- Positivo, porque tiene alta compatibilidad con Docker 
- Negativo, porque no hemos usado angular con Docker previamente

**Enlaces**
- https://dev.to/rodrigokamada/creating-and-running-an-angular-application-in-a-docker-container-40mk 
- https://v17.angular.io/start






***

## ADR002_20250212_OrganizacionEquipo
**Organización del equipo**
- Estado: Aprobado
- Responsables: Todo el equipo
- Fecha: 12/02/2025
- Historia técnica: [Issue #1](https://github.com/cjm126543/GTIO_VotingSystem_2425/issues/1)

**Contexto y Planteamiento del Problema**

Responde a la pregunta:
¿Cómo es la organización de un equipo de desarrollo, mantenimiento y operaciones del proyecto votación? 

Se debe decidir de qué forma organizar al equipo a la hora de desarrollar el proyecto. Resolvemos cuestiones de autoridad, organización, metodología, gestión y presentación.


**Factores en la Decisión**
- Eficiencia
- Eficacia
- Rapidez de la toma de decisión
- Asignación de responsabilidades

**Opciones Consideradas**
- Equipo asambleario
- Organización jerárquica

**Decisión**

Se ha optado por una organización jerárquica. Carlos Jimeno es el líder del equipo y quien toma las decisiones en última instancia. En general, pese a esto, se busca que el equipo alcance un acuerdo en conjunto y que participe de la toma de decisiones.

**Consecuencias**
- Positiva: Establecer una cadena de mando y autoridad claras permite tomar decisiones más rápidamente. De la misma forma, podemos ser más eficientes de forma generalizada.
- Negativa: Los miembros del equipo sin autoridad pueden sentirse forzados a trabajar en tecnologías o frameworks que les resulten incómodos o ajenos.

**Ventajas y Desventajas de las opciones**
1. Equipo asambleario.
- Positivo, todo el mundo tiene voz y voto.
- Positivo, la afiliación de cada miembro del equipo con el proyecto es mayor.
- Negativo, la igualdad de autoridad puede llevar a que no se tomen decisiones rápidamente.
- Negativo, es posible que la heterogeneidad de propuestas comprometa la calidad del proyecto.
2. Organización jerárquica.
- Positivo, siempre se toman decisiones rápidas y concretas.
- Positivo, una única visión facilita la cohesión general de todo el proyecto.
- Negativo, todo el peso y responsabilidad recaen en el mismo individuo.
- Negativo, resentimiento por parte de quien no tome las decisiones.


***
## ADR003_20250216_ComposicionEquipo
**Composición del equipo**
- Estado: Aprobado
- Responsables: Todo el equipo
- Fecha: 16/02/2025
- Historia técnica: [Issue #2](https://github.com/cjm126543/GTIO_VotingSystem_2425/issues/2)

**Contexto y Planteamiento del Problema**

Responde a la pregunta:
¿Quiénes son los miembros del equipo y cuáles son sus roles?

Se debe decidir qué rol ocupará cada uno de los miembros dentro del equipo, de acuerdo a la estructura organizativa previamente definida y a las habilidades y competencias de cada uno de los miembros del mismo.


**Factores en la Decisión**
- Capacidad individual
- Conocimiento de programación/redes/arquitectura
- Expresión oral y escrita
- Carisma y liderazgo

**Opciones Consideradas**
En el caso de las opciones consideradas, deberíamos permutar sobre cada posible rol para cada posible miembro. Para ello, en primer lugar, se establecieron los roles que queremos que existan en nuestro equipo:
- Jefe/líder
- Arquitecto/encargado de infraestructura y tecnología
- Secretario/gestor de documentación
- Desarrolladores

Estos puestos se definieron de acuerdo a las necesidades del proyecto y a las capacidades de las personas que lo componen.

**Decisión**

Se detalla la estructura del equipo:

![](https://github.com/cjm126543/GTIO_VotingSystem_2425/blob/test/Diagrama%20sin%20t%C3%ADtulo.drawio.png)

**Consecuencias**
- Positiva: Establecer este sistema de roles nos resultará de ayuda para separar claramente responsabilidades y trabajo pendiente. Podemos dividir de forma eficaz las tareas de acuerdo al campo de experiencia de cada uno.
- Negativa: Una división tan estricta puede reducir la capacidad interdisciplinar intrínseca del equipo.

**Ventajas y Desventajas de las opciones**
Agrupamos por rol.
- Jefe de equipo:
> Carlos como jefe resulta una elección convincente y conveniente dada su mayor experiencia con proyectos similares y su buen temple a la hora de escoger equipo.
> Algunos miembros como Miguel o Iñigo rechazaron inmediatamente el puesto de liderazgo.
> No consideramos que existan desventajas propias de esta asignación.

- Arquitecto:
> Íñigo se ofreció a sí mismo como arquitecto líder del equipo. Lo consideramos también una decisión pertinente por el alto conocimiento técnico de este, así como por su atracción con este tipo de cuestiones.
> No consideramos desventajas prominentes.

- Secretario:
> Miguel se ofreció voluntario para ocupar este puesto. El resto del equipo encontró correcta esta posibilidad y no se debatió más allá.

- Desarrolladores:
> Habiendo ocupado el resto de puestos, David y Mayra se quedan con el puesto de desarrollador. Ellos mismos estuvieron de acuerdo en ocupar este rol de manera conjunta, tanto por preferirlo con respecto al resto como por el hecho de que ambos ya trabajan actualmente juntos, y su tándem particular puede dar fruto.

***
## ADR004_20250216_ArquitecturaAplicación

**Arquitectura de la aplicación**  
- **Estado:** Aprobado  
- **Responsables:** Íñigo Varela  
- **Fecha:** 16/02/2025  
- **Historia técnica:** [Issue #6](https://github.com/cjm126543/GTIO_VotingSystem_2425/issues/6)  

**Contexto y Planteamiento del Problema**  

La arquitectura del programa debe estar bien definida desde el inicio para garantizar su escalabilidad, mantenibilidad y eficiencia. Se ha evaluado cómo estructurar la aplicación, qué principios de arquitectura seguir y cómo estos impactarán en el desarrollo y despliegue del sistema.  

**Factores en la Decisión**  
Los principales factores que han influido en la elección de la arquitectura son:  

- **Potencia y versatilidad:** La arquitectura debe ser capaz de soportar futuras ampliaciones sin comprometer el rendimiento.  
- **Experiencia del equipo:** Se ha considerado el conocimiento previo en arquitecturas similares.  
- **Escalabilidad y despliegue en contenedores:** La capacidad de trasladar el sistema a tecnologías como Docker es clave.  
- **Simplicidad y mantenibilidad:** Se prioriza una estructura que favorezca la claridad del código y facilite su mantenimiento.  

**Opciones Consideradas**  
Se han evaluado tres opciones principales:  

1. **Arquitectura _Single Page App (SPA)_**  
   - Modelo donde la aplicación carga una única página HTML y gestiona la navegación mediante JavaScript, actualizando dinámicamente el contenido sin recargar la página. Se basa en frameworks como **React, Angular o Vue**, y suele comunicarse con un backend a través de una **API REST o GraphQL**.  

2. **Arquitectura en tres capas (Front-End, Back-End y Base de Datos)**  
   - Modelo estándar para sistemas complejos, con separación clara entre la interfaz de usuario, la lógica de negocio y el almacenamiento de datos.  

3. **Arquitectura basada en microservicios**  
   - Enfoque donde la aplicación se compone de pequeños servicios independientes que se comunican entre sí mediante APIs. Permite escalabilidad y despliegues independientes, pero añade complejidad en la gestión de la infraestructura.  

**Decisión**  
Se opta por una **arquitectura en tres capas**, definida de la siguiente manera:  

![Diagrama de arquitectura](https://github.com/cjm126543/GTIO_VotingSystem_2425/blob/test/Imagen1.png)  

Sin embargo, si el sistema crece en complejidad o demanda, se evaluará la posibilidad de **separar la capa de Back-End en microservicios**, permitiendo mayor escalabilidad y flexibilidad en el desarrollo.  

**Consecuencias**  
**Positivas:**  
- Gran versatilidad y capacidad de adaptación a sistemas complejos.  
- Facilita la separación de responsabilidades, promoviendo código limpio y modular.  
- Mejora la mantenibilidad y la escalabilidad del sistema.  
- Aumenta la seguridad al aislar cada capa.  
- Permite una posible transición a **microservicios** si el crecimiento del sistema lo requiere.  

**Negativas:**  
- Mayor complejidad inicial en comparación con una arquitectura más sencilla.  
- Requiere experiencia para la correcta integración entre capas.  
- Necesidad de validaciones constantes en la comunicación entre el Front-End y el Back-End.  

**Comparación de Opciones**  

| **Opción** | **Ventajas** | **Desventajas** |  
|------------|-------------|----------------|  
| **_Single Page App (SPA)_** | Sencilla de implementar y desplegar. Compatible con Docker. | A medida que el sistema crece, la carga en el cliente aumenta, lo que puede afectar el rendimiento y dificultar el mantenimiento. |  
| **Arquitectura en tres capas** | Modular, escalable y segura. Permite una posible migración del Back-End a microservicios en el futuro. | Mayor complejidad inicial en su implementación. Requiere conocimientos avanzados para su correcta integración. |  
| **Microservicios** | Alta escalabilidad, despliegue independiente de servicios, facilidad para adoptar nuevas tecnologías en cada módulo. | Mayor complejidad en infraestructura, mayor necesidad de orquestación y comunicación entre servicios. |  

Dado el análisis, el equipo confía en su capacidad para gestionar la complejidad de la arquitectura en tres capas y adaptarla según sea necesario en entornos productivos.  


***
## ADR005_20250216_GestionDelProyectoYConfiguracion
**Herramientas para la gestión del proyecto y la configuración**
- Estado: Aprobado
- Responsables: Todo el equipo
- Fecha: 16/02/2025
- Historia técnica: [Issue #3](https://github.com/cjm126543/GTIO_VotingSystem_2425/issues/3)
- Historia técnica: [Issue #4](https://github.com/cjm126543/GTIO_VotingSystem_2425/issues/4)

**Contexto y Planteamiento del Problema**

Responde a las preguntas:
¿Cuáles son las herramientas de gestión del proyecto?
¿Cuáles son las herramientas de gestión de la configuración del proyecto?

Decidimos las herramientas que vamos a utilizar a la hora de gestionar el proyecto y a la hora de gestionar la configuración del mismo.

**Factores en la Decisión**
- Funciones y utilidades
- Conocimiento previo de las herramientas
- Posibilidad de mantener desarrollo multirama
- Otras cuestiones de interés: precio, accesibilidad, tener cuenta previamente, etc.

**Opciones Consideradas**
Se consideran dos opciones:
- Gitlab
- Github


**Decisión**

La decisión tomada en primera instancia fue la de utilizar gitlab. Sin embargo, y tras revisar los requerimientos monetarios de dicho servicio, nos decantamos por github. Por otro lado, en materia de gestión general del proyecto, se hace uso de la propia arquitectura de github. Por otro lado, el equipo se comunicará a través de whatsapp y de Discord.

**Consecuencias**
- Positiva: Github es una herramienta ampliamente conocida y extendida. Es indiscutiblemente universal, fácil de adaptar a cualquier necesidad y todos los miembros del equipo tenían algo de experiencia previa. Además, algunas de sus utilidades como paneles Kanban o la wiki también pueden resultar de gran ayuda.
- Negativa: El equipo prefería gitlab por el conocimiento que el jefe del equipo tenía de él. Se debe ajustar la experiencia previa a esta nueva tecnología.

**Ventajas y Desventajas de las opciones**

- Gitlab:
> Como ventaja, está el conocimiento del jefe del equipo. Confiamos en su criterio a la hora de decidir que era conveniente usar esta aplicación. Algunas de sus facilidades concretas, como las herramientas de integración y despliegue continuo podrían sernos útiles. Sin embargo, el precio que exige la herramienta para usarla incluso en nuestro caso de estudiantes, no resulta asumible.
- Github:
> Por su parte, github resulta atractiva por lo increíblemente expandida que está. Casi ningún informático en el mundo no conoce esta herramienta, y es bien conocida su efectividad a la hora de gestionar proyectos de cualquier tipo. También cuenta con herramientas concretas como los paneles kamban o la wiki, que nos facilitarán el proceso de gestión del proyecto en gran medida. Como desventaja, github no se enfoca tanto en el DevOps continuo, aunque para un proyecto como este, no lo consideramos un gran problema.




***

## ADR006_20250216_DespliegueEntornoLocal
**Herramientas para la gestión del proyecto y la configuración**
- Estado: Aprobado
- Responsables: Todo el equipo
- Fecha: 16/02/2025
- Historia técnica: [Issue #5](https://github.com/cjm126543/GTIO_VotingSystem_2425/issues/5)
- Historia técnica: [Issue #9](https://github.com/cjm126543/GTIO_VotingSystem_2425/issues/9)

**Contexto y Planteamiento del Problema**

Responde a las preguntas:¿Cómo se despliega el sistema en un entorno de test local?

Se da una explicación sobre los entornos de despliegue propuestos y los seleccionados finalmente para la prueba inicial.

**Factores en la Decisión**

- Sencillez de implementación
- Capacidad de escalado
- Conocimiento y experiencia del equipo

**Opciones Consideradas**

- Entorno sencillo con Xampp (phpmyadmin y mariaDB)
- Servidor web local con nginx y posterior desarrollo desacoplado

**Decisión**

Con el fin de primar la agilidad de adquisición de competencias y presentar un producto mínimo viable, se ha mantenido en paralelo un desarrollo de un servidor web simple con nginx, y una página web sencilla con angular. Ambas permanencen desconectadas entre sí para posteriormente desacoplar el servidor web en un docker aislado y la aplicación web mantenerla por el equipo en un entorno de desarrollo estable.

**Consecuencias**
- Positiva: Las dependencias de recursos no son interoperables, por lo que los problemas y cambios no afectan a la otra herramienta. Se mantiene un mayor control sobre como gestionar cada uno de los recursos del entorno local.
- Negativa: El coste de mantenimiento, desarrollo y actualizaciones de los cambios implementados es más costoso al tener que probar la integración de ambas herramientas en un futuro.

**Ventajas y Desventajas de las opciones**

- Entorno sencillo con Xampp (phpmyadmin y mariaDB):
> Como ventaja, se proporciona un entorno sencillo estable en el que manejar todas las capas de la arquitectura de manera aislada pero conectada. El "plug n play" de esta herramienta permite desarrollar demos sencillas sin muchos quebraderos de cabeza. Como desventaja, el escalado con esta opción es inexistente, ya que debemos desacoplar cada una de las funcionalidades en contenedores diferentes, lo que incurre en un mayor tiempo de formación y costos de mantenimiento.
- Servidor web local con nginx y posterior desarrollo desacoplado:
> Como ventaja, se pueden repartir el mantenimiento de ambos componentes en diferentes integrantes del equipo (el equipo en conjunto dispone conocimientos para manejar ambos componentes). Además, el desacople desde el inicio de las herramientas y su capacidad de escalado nos permitirá en un futuro desarrollar numerosos contenedores para microservicios específicos de la aplicación web. Como desventaja, el prototipado de una demo sencilla se dispara bastante comparado con la opción anterior.

**Guías de instalación y ejecución paso a paso**
- Nginx: https://github.com/cjm126543/GTIO_VotingSystem_2425/issues/5
- Web simple con angular: https://github.com/cjm126543/GTIO_VotingSystem_2425/issues/9



***

## ADR007_20250304_EleccionYCreacionBBDD
**Elección y creación de la base de datos**
- Estado: Aprobado
- Responsables: Miguel Sagaseta de Ilúrdoz
- Fecha: 04/03/2025
- Historia técnica: [Issue #54](https://github.com/cjm126543/GTIO_VotingSystem_2425/issues/54)

**Contexto y Planteamiento del Problema**
En este documento se detalla la elección del motor de base de datos, así como el diseño de la misma y su poblado.

**Factores en la Decisión**

- Conocimiento previo de los motores de BBDD
- Facilidad para su traslado a Docker/Nube
- Escalabilidad

**Opciones Consideradas**

- Fichero mySQL
- SQLLite
- Microsoft SQL Server

**Decisión**

Como motor de base de datos, optamos por la herramienta de Microsoft. Resulta natural teniendo en cuenta que previamente hemos escogido Visual Studio como IDE para realizar el proyecto. Además, se trata de una herramienta potente y de la que tenemos un alto conocimiento.

En cuanto a la estructura de la base de datos, puede observarse esta en la siguiente imagen:
![417137325-35ca4570-dcab-45f8-9b9a-e64b6bdd3bf3](https://github.com/user-attachments/assets/51355f73-f986-4367-91fa-6fe21944ce75)
Esta estructura se ha escogido de esta forma para poder ser escalable y fácilmente manipulable, pudiendo añadir o quitar fácilmente tablas y crear nuevas relaciones.

**Consecuencias**
- Positiva: Contamos con un alto conocimiento del motor de base de datos. Esto nos facilita toda su gestión, actualización y posterior traslado a herramientas como Docker o un futuro servidor en la nube.
- Negativa: Por su propio funcionamiento, requerimos de la existencia de un servidor de bases de datos en la máquina que contenga el motor. Esto puede complicar en cierta medida procesos futuros.


***

## ADR008_20250305_Modificacionkanban
**Modificación de los estados de kanban**
- Estado: Aprobado
- Responsables: Mayra Milenka Nogales Montaño
- Fecha: 05/03/2025

**Contexto y Planteamiento del Problema**
En este documento se detalla la decisión de añadir un nuevo estado para las tareas de kanban

**Factores en la Decisión**

- Facilidad de representar las dependencias en el ciclo de vida de las tareas

**Opciones Consideradas**

- Mantener los estados por los que pasa una tarea

**Decisión**

Añadir el estado "Blocked" para representar aquellas tareas cuyo desarrollo esta parado hasta que no se resuelvan las dependencias con otras tareas

**Consecuencias**
- Positiva: Mejor interpretación del estado de una tarea
- Negativa: Aumento del trabajo necesario para mantener el kanban actualizado



***
## ADR009_20250312_UsoDeMocksComoBuenaPractica
**Uso de mocks como buena práctica para reducir las dependencias con otras tareas**
- Estado: Aprobado
- Responsables: Mayra Milenka Nogales Montaño
- Fecha: 12/03/2025

**Contexto y Planteamiento del Problema**
Este documento explica la decisión de implementar el uso de Mocks para simular las conexiones entre servicios, específicamente en el Frontend, ya que el Backend, como buena práctica, utilizará herramientas como Swagger o Postman para simular las llamadas. El objetivo es optimizar el proceso de desarrollo del Frontend, minimizando la dependencia de servicios externos y permitiendo un avance más eficiente en el desarrollo de las funcionalidades.

**Factores en la Decisión**

- Optimización del tiempo perdido por las dependencias entre tareas
- Conocimiento y dominio las técnicas propuestas

**Opciones Consideradas**

- Uso de Swagger en el Back
- Uso de Postman en el Back
- Uso de Mocks en el Front
- Uso de JSON Server en el Front

**Decisión**

En el backend, utilizar Swagger debido a su fácil integración y al conocimiento que tienen los miembros del equipo. En el frontend, emplear Mocks por la familiaridad del equipo con esta herramienta.

**Consecuencias**
- Positiva: Reducción del tiempo de espera por dependencias entre algunas tareas
- Negativa: Aumento del trabajo para implementar las herramientas elegidas
- Negativa: Hay miembros del equipo que no conocen las herramientas



***
## ADR010_20250312_IssueReferencing
**Uso de la práctica de Issue Referencing para mejorar la trazabilidad**
- Estado: Aprobado
- Responsables: Mayra Milenka Nogales Montaño
- Fecha: 12/03/2025

**Contexto y Planteamiento del Problema**
Hacer un seguimiento preciso de un desarrollo específico puede resultar complicado si no se utilizan referencias a las tareas correspondientes. En caso de que una implementación genere errores, identificar cuándo se introdujo el problema y determinar el punto exacto para un rollback se vuelve difícil. Además, al crear una pull request, la falta de referencias puede hacer que se pierda el contexto del desarrollo, dificultando la revisión y comprensión de los cambios realizados.

**Factores en la Decisión**

- Trazabilidad del código
- Agilizar el proceso de revisión de las pull request

**Opciones Consideradas**

- Uso de issue referencing
- Uso de una estructura determinada en los commits
- Uso de ramas descriptivas por feature o fix

**Decisión**

Se ha decidido utilizar Issue Referencing debido a su fácil integración en el desarrollo y la trazabilidad que proporciona, permitiendo un seguimiento claro de las tareas, manteniendo la armonía con el tablero Kanban.

**Consecuencias**
- Positiva: Mayor trazabilidad
- Positiva: Agilidad en la revisión de las pull request
- Negativa: Proceso de referenciar cada desarrollo con su tarea es tedioso
- Negativa: La incorrecta implementación del referenciado puede dar peores resultados que la ausencia de referenciado



***
## ADR011_20250316_Microservicios
**Microservicios definidos en nuestra aplicación, funcionalidad y comunicación**
- Estado: Aprobado
- Responsables: Todos
- Fecha: 16/03/2025

**Contexto y Planteamiento del Problema**
A continuación se describen los distintos microservicios que hemos considerado para nuestro proyecto. Estos microservicios permiten definir el funcionamiento definido por el cliente de forma separada, escalable y flexible, facilitando su manipulación y movilidad a otros entornos en el futuro. En estos momentos nuestra aplicación cuenta con 3 microservicios (Frontend, Backend, BBDD) que en un futuro se podrán separar más.

**Microservicios ofrecidos**
- Frontal:
> - Servicio de registro
> - Servicio de login
> - Servicio de votos
> - Servicio de autenticación

- Backend:
> - Servicio de registro
> - Servicio de login
> - Servicio de datos de artistas (devolución de datos al frontal)
> - Servicio de votos (votar y obtener información de votos emitidos)
> - Servicio de información de votos (disponible para administradores)
> - Servicio de borrado de votos (disponible para administradores)

- Base de datos:
> - Servicio de datos

**Comunicación de microservicios y arquitectura**
En materia de comunicación, los microservicios hablan entre sí con la filosofía de las tres capas. El back ofrece endpoints con nombres específicos, que el front introducirá en la url con la información necesaria para funcionar. Por su parte, el back habla con la base de datos para obtener la información pertinente y cotejar lo necesario.

La arquitectura, tal y como se ha mencionado, mantiene la estructura fundamental de tres capas que ya se definió con anterioridad. Puede consultarse esto en la [ADR004_20250216_ArquitecturaAplicación](https://github.com/cjm126543/GTIO_VotingSystem_2425/wiki/ADRs)



***
## ADR012_20250316_Autenticación_Autorización
- Estado: Aprobado
- Responsables: David Muñoz Lahoz y Carlos Jimeno Miguel
**Sistemas de Autenticación y Autorización empleados**
- JWT - Token
- API Gateway - API Key

**JWT - Token**
> Con este sistema, al realizar un login exitoso, en el backend se genera un token cifrado que contiene email, hora de login y rol del usuario. Este token que tiene una duración de 2 horas, se pasa al frontend que lo guarda y lo empleará para identificarse, pasándolo al backend mediante las url . Algunos endpoints necesitan ciertas "cualificaciones" que se obtienen del token pasado en la url de la petición.

**API Gateway - API Key**
> Se ha implementado esta puerta de enlace para peticiones externas al frotnend, con el fin de no exponer de manera pública nuestra API y protegerla ante ataques por descubrimiento. Por ahora, existe un consumidor único "postman" cuya API-KEY se ha generado en su instanciación. Todas las peticiones por esta herramienta deben contener esta clave en la cabecera "apikey", sino las conexiones se descartarán como no autorizadas. Cualquier intento de comunicación (exitoso o fallido) se recogen en un fichero de log llamado "kong_file.log" dentro del contenedor donde se ejecuta kong.



***
## ADR013_20250317_ModificacionRamas
**Modificación de las ramas activas del proyecto**
- Estado: Aprobado
- Responsables: Carlos Jimeno Miguel
- Fecha: 17/03/2025

**Contexto y Planteamiento del Problema**
Se detalla la resolución del gitflow establecido al comienzo del proyecto y su modificación

**Factores en la Decisión**

- Desuso de una de las ramas y adaptación de un nuevo flujo de trabajo

**Opciones Consideradas**

- Reorganizar el trabajo en las ramas establecidas en el comienzo.
- Eliminar la rama no utilizada y continuar con el flujo de trabajo ya instaurado en el equipo.

**Decisión**

Eliminar la rama "certification" al no usarse en el flujo de trabajo del equipo. Todo el desarrollo pasa a "develop", una vez comprobado, se migra a "test" y con el entorno de pruebas correcto y funcionando se migra a "productive"

**Consecuencias**
- Positiva: Continuidad en el flujo de trabajo ya adoptado por el equipo.
- Negativa: Se omite una fase de comprobación las planteadas al principio.



***
## ADR014_20250317_Contenedores
**Contenedores docker del sistema**
- Estado: Aprobado
- Responsables: Carlos Jimeno Miguel
- Fecha: 17/03/2025

**Contexto y Planteamiento del Problema**
El sistema preparado en local debe poder ejecutarse en diferentes sistemas y entornos donde las dependencias y recursos pueden no existir o entrar en conflicto. Los contenedores de tipo "Docker" nos permiten resolver el problema de ejecutar nuestra solución en un entorno heterogéneo.

**Distribución de los recursos**
Se ha decidido crear 3 contenedores principales
- Base de datos
>- Contenedor donde se ejecutara el motor de base de datos Microsoft SQL Server 2019
>- Generado manualmente para ejecutar los scripts de inicialización de contenido y las conexiones pertinentes.
- Backend
>- Contenedor donde se alojará la API que esperará peticiones de los usuarios y aplicaciones necesiten servirse de nuestra solución.
>- El proyecto .NET genera automáticamente un fichero de generación de la imagen del proyecto.
>- Se ha generado manualmente un fichero .yaml para poder crear el contenedor con las conexiones necesarias a escuchar para los servicios de base de datos y front.
- Frontend
>- Contenedor donde se alojara todo el sistema web consultable por el usuario final.
>- Se ha generado manualmente los ficheros de construcción de la imagen con las dependencias usadas en el entorno local y el fichero de construcción del contenedor para abrir los puertos donde escuchar las conexiones de los diferentes navegadores.
 
**Otros aspectos**
También existe un contenedor donde se alojará el API Gateway provisto por Kong. Este servirá para filtrar y comunicar las peticiones de otras entidades que no sea nuestro frontend hacía nuestra API, con el fin de protegerse ante ataques iniciales de descubrimiento de recursos.

**Distribución de los contenedores**
![421505726-9e40ace2-2b19-4c14-98a9-5b6b5eb9cd61](https://github.com/user-attachments/assets/3dd685cf-a62e-4c8e-bfb7-a9eaa193b511)
Más información sobre el esquema de red en la tarea [#63](https://github.com/cjm126543/GTIO_VotingSystem_2425/issues/63)

**Ejecución de los servidores y puesta en marcha de los servicios**
1. Levantar la base de datos ejecutando en su carpeta `docker compose up -d`
2. Levantar el backend ejecutando en su carpeta `docker compose up -d`
3. Levantar el frontend ejecutando en su carpeta `docker compose up -d`
4. Ejecutar el script kong_steps.sh para inicializar la api gateway

***
## ADR015_20250504_Despliegue_Servicios_AWS_Front
**Despliegue de servicios en AWS (FRONT)**
- Estado: Aprobado
- Responsables: Miguel Sagaseta de Ilúrdoz
- Fecha: 04/05/2025

**Contexto y Planteamiento del Problema**  
Se requería levantar varios servicios en AWS de forma orquestada, para facilitar la gestión, escalabilidad y resiliencia del sistema. Partiendo de una guía inicial, se adaptó el procedimiento a necesidades concretas de nomenclatura, puertos de acceso y tamaños de instancia para un correcto funcionamiento en el entorno de trabajo.

**Distribución de los recursos**  
El proceso seguido ha sido el siguiente:

- **Cluster de ECS**
  - Se creó un *Cluster* en el servicio **Elastic Container Service (ECS)**.
  - Se seleccionó el tipo de lanzamiento basado en **instancias EC2**.
  - Las instancias EC2 se configuraron con:
    - **Sistema operativo**: Amazon Linux 2023
    - **Tipo de instancia**: `t3.large` (en vez de `t3.micro` para disponer de más recursos)
    - **Capacidad**: mínimo 1, máximo 1 instancia
    - **Clave SSH**: `vockey`
    - **Almacenamiento raíz**: 30GB
    - **Red y subredes**: VPC por defecto y todas las subredes disponibles
    - **Grupo de Seguridad**: por defecto
    - **Asignación IP pública**: automática

- **Definición de Tarea (Task Definition)**
  - Se creó una definición de tarea en ECS:
    - **Nombre**: `front`
    - **Tipo**: EC2
    - **Sistema operativo/arquitectura**: Linux/X86_64
    - **Network mode**: `awsvpc`
    - **Recursos asignados a la tarea**: 0.85 vCPU, 0.85GB RAM
    - **Rol de ejecución y tarea**: `LabRole`
  - **Contenedor**
    - **Nombre**: `front`
    - **Imagen**: cargada en el servicio ECR (propia del proyecto)
    - **Puerto expuesto**: `4200`
    - **Protocolo**: TCP
    - **Container Essential**: Sí
    - **Logs**: enviados a CloudWatch

- **Balanceador de Carga**
  - Se creó un **Application Load Balancer**:
    - **Nombre**: `front-load-balancer`
    - **Tipo de acceso**: Internet-facing
    - **Tipo de IP**: IPv4
    - **VPC**: por defecto
    - **Subnets**: todas las disponibles
    - **Grupo de Seguridad**: por defecto
  - **Target Group**
    - **Nombre**: `front-target-group`
    - **Tipo**: IP Addresses
    - **Protocolo**: HTTP
    - **Puerto de destino**: `4200`
    - **Health Check**:
      - **Protocolo**: HTTP
      - **Path**: `/alive`
    - **Protocolo de IP**: IPv4

- **Servicio de ECS**
  - Se creó un servicio en el cluster:
    - **Nombre del servicio**: `front`
    - **Tipo**: Replica
    - **Task Definition**: `front` (última revisión)
    - **Número de tareas deseadas**: 1
    - **Load Balancer**: Asociado al `front-load-balancer`
    - **Listener**: Puerto `4200` del balanceador
    - **Target Group**: `front-target-group`
    - **Periodo de gracia para healthcheck**: 30 segundos

**Otros aspectos**  
- Se configuraron las reglas de entrada del **Security Group** para permitir tráfico entrante por el puerto `4200`.
- Se verificó el correcto funcionamiento accediendo mediante el **DNS público del Load Balancer** y realizando peticiones HTTP a la ruta `/alive`.
- Se validó el estado **Running** de la tarea en ECS y los eventos de servicio mostraban un estado **Steady**.

**Distribución de la infraestructura**  
> Cliente → Load Balancer → Servicio ECS → Tareas ejecutando contenedores `front`

**Ejecución de los servidores y puesta en marcha de los servicios**
1. Crear y configurar el Cluster de ECS.
2. Definir y registrar la Task Definition.
3. Crear el Load Balancer y configurar el Target Group.
4. Crear el Servicio de ECS uniendo los elementos anteriores.
5. Abrir el puerto `4200` en el Security Group por defecto.
6. Verificar el correcto estado del servicio y probar con `curl http://{DNS-Load-Balancer}/alive`.

***
## ADR016_20250504_Configurar_RDS
**Configuración de base de datos RDS en AWS**  
- Estado: Aprobado  
- Responsables: Mayra Nogales  
- Fecha: 04/05/2025  

**Contexto y Planteamiento del Problema**  
Es necesario disponer de una base de datos gestionada en AWS para gestionar votos, logins y altas de usuarios concurrentes del sistema, reduciendo la complejidad de mantenimiento y garantizando alta disponibilidad.

**Detalles de la configuración**
- Contraseña de acceso: `admin123`
- Punto de enlace: `database-1.c8bswpgmr2fp.us-east-1.rds.amazonaws.com`
- Tipo de instancia: `db.t3.small` (ideal para cargas ligeras, como las de este sistema)
- Edición: **Express Edition** (necesaria para utilizar instancias pequeñas como `t3.small`)
- Puerto utilizado: `1433`
- Configuración de credenciales: **Autogeneradas** para controlar el gasto
- Proxy RDS:  
  - **No habilitado inicialmente** debido al alto consumo de recursos.
  - Se recomienda considerar su activación en producción para mejorar escalabilidad, resiliencia y seguridad.
- Entidad de certificación (CA):  
  - **No habilitada inicialmente** para ahorrar recursos.
  - Se valora su incorporación en fases futuras para cifrar comunicaciones y proteger contra ataques Man-in-the-Middle.

**Notas de configuración**
- **Conexión inicial**:  
  - Se crea la base de datos **sin asociarla a una instancia EC2** directamente.
  - Posteriormente será necesario configurar la conexión manualmente con el backend.
  - Alternativamente, se puede habilitar el acceso mediante grupos de seguridad para pruebas rápidas.

- **Configuraciones adicionales**:
  - Desactivar la opción de **"Monitorización mejorada"** para reducir costes.
  - Mantener las **opciones por defecto** salvo las indicadas.

**Configuración de Grupos de Seguridad**
- Modificar las reglas de entrada del grupo de seguridad asociado a las instancias EC2.
- Acciones:
  1. Ir a **EC2 > Grupos de Seguridad**.
  2. Seleccionar el grupo de seguridad **default** (o el usado).
  3. Editar **reglas de entrada** para permitir el tráfico hacia el puerto `1433` (protocolo TCP) desde las IPs o grupos que necesiten acceder.


## ADR017_20250504_Despliegue_Kong_API_Gateway_AWS

- Estado: Aprobado
- Responsables: Carlos Jimeno y David Muñoz
- Fecha: 04/05/2025
- Historia técnica: Issue #79

**Contexto y Planteamiento del Problema**

En la arquitectura del proyecto se requiere un API Gateway de Kong para centralizar el acceso a los servicios de backend y aplicar funciones de autenticación, autorización y registro de peticiones. 
Se considera la inclusión de un API Gateway para mejorar la seguridad y el monitoreo del sistema; las alternativas consideradas se describirán más adelante.

**Factores en la Decisión**

Los factores clave en la decisión incluyen:
- Recursos limitados: Se dispone de cuentas de estudiante en AWS con presupuesto limitado, por lo que se prioriza minimizar costos y uso de recursos.
- Cambios poco frecuentes: No se espera modificar la configuración del API Gateway de manera frecuente, por lo que no es necesario contar con un entorno altamente dinámico.
- Alta disponibilidad no crítica: En la etapa actual no se requiere tolerancia a fallos extrema. Un breve downtime del gateway se considera aceptable mientras no se despliegue una carga de producción masiva.
- Simplicidad: Se busca mantener la infraestructura lo más sencilla posible, evitando complejidad adicional (clústeres, bases de datos replicadas, etc.) que incremente la carga de mantenimiento.

**Opciones Consideradas**

- Instancia EC2 única con Kong: Se implementa Kong en una única máquina virtual EC2. 
  En la documentación oficial se indica que un solo nodo conectado a la base de datos funciona como un clúster de un único nodo, aplicando inmediatamente 
  cualquier cambio de configuración. 
  Opción es la más sencilla y económica, ya que utiliza el mínimo de recursos posibles.

- Clúster de instancias EC2 con Kong: Se despliegan múltiples instancias EC2 con Kong. 
  Un clúster de Kong permite escalar horizontalmente añadiendo más instancias para manejar mayor carga. 
  Implica mayor complejidad operativa (por ejemplo, requiere un balanceador de carga frontal para distribuir el tráfico) y un coste superior.
  
**Decisión**

Se decide desplegar Kong API Gateway en una única instancia EC2. Esta opción cumple con los requisitos del proyecto dada la cuenta limitada, simplifica la infraestructura y minimiza el costo operativo. 
El uso de un solo nodo es adecuado porque no se anticipa la necesidad de escalar o reconfigurar el gateway con frecuencia, y la alta disponibilidad estricta no es un requisito importante en esta fase del proyecto. 

**Consecuencias**

Las consecuencias principales de esta decisión son:
- Simplicidad: La arquitectura resultante es muy simple, reduciendo las tareas de administración al mínimo (solo una instancia que mantener).
- Costo reducido: Al usar un único recurso EC2 (preferiblemente de bajo costo o dentro del nivel gratuito) se minimizan los gastos. 
- Mantenimiento manual: Todas las tareas de mantenimiento (actualizaciones del sistema operativo, parches de Kong, copias de seguridad de la base de 
  datos) deben realizarse manualmente en una sola máquina.
- Escalabilidad limitada: El gateway no escalará automáticamente ante picos de demanda. Para aumentar la capacidad habría que actualizar la instancia 
  manualmente o migrar a un clúster en el futuro.
- Punto único de falla: Al no haber redundancia, la caída de la instancia EC2 dejaría el gateway indisponible hasta su restauración. En este momento se 
  asume que dicho riesgo es tolerable dado el entorno de desarrollo/pruebas actual.

**Ventajas y Desventajas de cada opción**

- Instancia EC2 única con Kong:
	- Ventajas: Configuración y despliegue sencillos; muy bajo costo operativo (una sola instancia pequeña); control total sobre el entorno de Kong.
	- Desventajas: Punto único de falla; sin alta disponibilidad ni balanceo de carga automático; escalado manual; responsabilidad total de 
          mantenimiento (actualizaciones, backups).
- Clúster de Kong en EC2:
	- Ventajas: Alta disponibilidad y tolerancia a fallos (si un nodo falla, otro puede tomar la carga); escalabilidad horizontal agregando 
          instancias.
	- Desventajas: Complejidad operativa mayor (requiere configurar y mantener múltiples instancias, base de datos compartida y un balanceador de 
          carga); coste más elevado; sobrecarga administrativa adicional.



## ADR018_20250504_Costes_Infraestructura_Clústeres_Servicios_RDS_AWS

- **Estado**: Aprobado
- **Responsables**: Carlos Jimeno y David Muñoz
- **Fecha**: 04/05/2025
- **Historia técnica**: Issue #80

**Contexto y Planteamiento del Problema**

Se requiere desplegar dos clústeres de contenedores, cada uno ejecutando un servicio basado en imágenes Docker, balanceados mediante sus respectivos Load Balancers. Además, es necesario disponer de una base de datos Microsoft SQL Server operando en RDS.  
Este ADR tiene como objetivo evaluar y documentar los costes asociados a esta infraestructura en AWS, para facilitar la planificación presupuestaria.

**Factores en la Decisión**

Los factores que afectan al coste de la infraestructura son:
- **Tamaño de instancias** utilizadas tanto en los clústeres como en RDS.
- **Tipo de licenciamiento** del SQL Server en RDS (licencia incluida vs licencia propia).
- **Horas de funcionamiento** (se asumirá 24/7).
- **Uso de recursos auxiliares** (balanceadores, almacenamiento, transferencias de datos).
- **Tipo de clúster**: Se asume Amazon ECS con EC2 como backend (no Fargate) para un control más granular y optimizar costes.

**Supuestos para la Estimación**

Para realizar esta estimación se asumen los siguientes parámetros:
- **Clústeres ECS** con 2 instancias EC2 t3.small por clúster (4 instancias en total).
- **Base de datos RDS**: Microsoft SQL Server Standard Edition en una instancia db.t3.medium (2 vCPU, 4 GB RAM).
- **2 Load Balancers** tipo Application Load Balancer (ALB).
- **Almacenamiento RDS**: 100 GB SSD (gp2).
- **Uso constante** (24/7) durante todo el mes.

**Región**: `us-east-1 (N. Virginia)`.

**Costes Estimados**

| Recurso                           | Unidad estimada            | Costo mensual aprox. | Costo trimestral | Costo anual |
|------------------------------------|-----------------------------|----------------------|------------------|-------------|
| 4 EC2 t3.small (clústeres)         | 4 × 21 USD/mes              | 84 USD               | 252 USD          | 1008 USD    |
| RDS db.t3.medium + SQL Server Std  | ~300 USD/mes                | 300 USD              | 900 USD          | 3600 USD    |
| Almacenamiento RDS (100 GB SSD)    | ~0.10 USD/GB/mes            | 10 USD               | 30 USD           | 120 USD     |
| 2 Application Load Balancers (ALB) | 2 × ~18 USD/mes base + tráfico | 36 USD            | 108 USD          | 432 USD     |
| **Total Estimado**                 |                             | **430 USD**           | **1290 USD**      | **5160 USD** |

> **Nota**: Los costes de tráfico (GB transferidos) no se han estimado aquí, pueden aumentar el coste final si hay mucho tráfico externo.

**Decisión**

Se acepta este modelo de infraestructura dado que:
- Permite balanceo de carga y alta disponibilidad básica para los servicios.
- Ofrece una base de datos gestionada, reduciendo tareas operativas críticas.
- Aunque el coste no es trivial, es sostenible para proyectos serios de entorno de pruebas avanzadas o staging.

**Consecuencias**

- **Coste Moderado**: ~430 USD al mes puede ser considerable para cuentas personales o de estudiante, por lo que se requiere justificación de uso.
- **Gestión simplificada**: AWS maneja backups automáticos en RDS, balanceadores, etc.
- **Flexibilidad**: La arquitectura es modular y escalable si en el futuro se requieren más nodos o bases de datos adicionales.
- **Dependencia de AWS**: Toda la infraestructura queda atada a servicios específicos de AWS.

**Ventajas y Desventajas de esta configuración**

> Ventajas
- Alta disponibilidad de los servicios desplegados.
- Gestión automatizada de base de datos (actualizaciones, backups, failover automático en caso de Multi-AZ).
- Escalabilidad futura si se requiere.

> Desventajas
- Costes mensuales relativamente altos para un entorno de pruebas o pequeño proyecto.
- Dependencia directa de la correcta configuración de instancias EC2 y RDS para rendimiento aceptable.
- Posible incremento de costes inesperado si el tráfico o almacenamiento aumentan.


***
## ADR019_20250505_Despliegue_Servicios_AWS_Back
**Despliegue de servicios en AWS (BACK)**
- Estado: Aprobado
- Responsables: Iñigo Varela Martínez
- Fecha: 05/05/2025

**Contexto y Planteamiento del Problema**  
Se requería levantar varios servicios en AWS de forma orquestada, para facilitar la gestión, escalabilidad y resiliencia del sistema. Partiendo de una guía inicial, se adaptó el procedimiento a necesidades concretas de nomenclatura, puertos de acceso y tamaños de instancia para un correcto funcionamiento en el entorno de trabajo.

**Distribución de los recursos**  
El proceso seguido ha sido el siguiente:

- **Cluster de ECS**
  - Se creó un *Cluster* en el servicio **Elastic Container Service (ECS)**.
  - Se seleccionó el tipo de lanzamiento basado en **instancias EC2**.
  - Las instancias EC2 se configuraron con:
    - **Sistema operativo**: Amazon Linux 2023
    - **Tipo de instancia**: `t3.large` (en vez de `t3.micro` para disponer de más recursos)
    - **Capacidad**: mínimo 1, máximo 1 instancia
    - **Clave SSH**: `vockey`
    - **Almacenamiento raíz**: 30GB
    - **Red y subredes**: VPC por defecto y todas las subredes disponibles
    - **Grupo de Seguridad**: por defecto
    - **Asignación IP pública**: automática

- **Definición de Tarea (Task Definition)**
  - Se creó una definición de tarea en ECS:
    - **Nombre**: `back`
    - **Tipo**: EC2
    - **Sistema operativo/arquitectura**: Linux/X86_64
    - **Network mode**: `awsvpc`
    - **Recursos asignados a la tarea**: 0.85 vCPU, 0.85GB RAM
    - **Rol de ejecución y tarea**: `LabRole`
  - **Contenedor**
    - **Nombre**: `back`
    - **Imagen**: cargada en el servicio ECR (propia del proyecto)
    - **Puerto expuesto**: `4200`
    - **Protocolo**: TCP
    - **Container Essential**: Sí
    - **Logs**: enviados a CloudWatch

- **Balanceador de Carga**
  - Se creó un **Application Load Balancer**:
    - **Nombre**: `back-load-balancer`
    - **Tipo de acceso**: Internet-facing
    - **Tipo de IP**: IPv4
    - **VPC**: por defecto
    - **Subnets**: todas las disponibles
    - **Grupo de Seguridad**: por defecto
  - **Target Group**
    - **Nombre**: `back-target-group`
    - **Tipo**: IP Addresses
    - **Protocolo**: HTTP
    - **Puerto de destino**: `8080`
    - **Health Check**:
      - **Protocolo**: HTTP
      - **Path**: `/alive`
    - **Protocolo de IP**: IPv4

- **Servicio de ECS**
  - Se creó un servicio en el cluster:
    - **Nombre del servicio**: `back`
    - **Tipo**: Replica
    - **Task Definition**: `back` (última revisión)
    - **Número de tareas deseadas**: 1
    - **Load Balancer**: Asociado al `back-load-balancer`
    - **Listener**: Puerto `8080` del balanceador
    - **Target Group**: `back-target-group`
    - **Periodo de gracia para healthcheck**: 30 segundos

**Otros aspectos**  
- Se configuraron las reglas de entrada del **Security Group** para permitir tráfico entrante por el puerto `8080`.
- Se verificó el correcto funcionamiento accediendo mediante el **DNS público del Load Balancer** y realizando peticiones HTTP a la ruta `/alive`.
- Se validó el estado **Running** de la tarea en ECS y los eventos de servicio mostraban un estado **Steady**.

**Distribución de la infraestructura**  
> Cliente → Load Balancer → Servicio ECS → Tareas ejecutando contenedores `back`

**Ejecución de los servidores y puesta en marcha de los servicios**
1. Crear y configurar el Cluster de ECS.
2. Definir y registrar la Task Definition.
3. Crear el Load Balancer y configurar el Target Group.
4. Crear el Servicio de ECS uniendo los elementos anteriores.
5. Abrir el puerto `8080` en el Security Group por defecto.
6. Verificar el correcto estado del servicio y probar con `curl http://{DNS-Load-Balancer}/alive`.

## ADR020_20250505_Herramienta_Y_Proceso_CI

**Herramientas y proceso de CI**
- **Estado:** Aprobado
- **Responsables:** Iñigo Varela Martínez
- **Fecha:** 05/05/2025

**Contexto y Planteamiento del Problema**  
Se requería establecer un mecanismo automatizado que garantizara la calidad y estabilidad del código fuente del microservicio Backend desarrollado en .NET y la aplicación Frontend en Angular. Este proceso debía ejecutarse en cada cambio relevante sobre la rama `test`, con el objetivo de validar la compilación, la calidad del código, las pruebas unitarias y la generación de artefactos listos para su despliegue en ambos entornos.

Para ello, se definió un flujo de **Integración Continua (CI)** basado en GitHub Actions que contempla validaciones estáticas, pruebas, compilación y publicación de artefactos tanto para el Backend como para el Frontend.

**Definición del flujo de CI con GitHub Actions**  
El proceso de CI definido ejecuta una serie de pasos secuenciales que abarcan validaciones, pruebas y publicación:

- **Activación del flujo**
  - Se dispara al hacer `push` a la rama `test`.

- **Configuración del entorno**
  - **Sistema operativo:** `ubuntu-latest`
  - **Versiones de .NET:** Última versión disponible mediante `actions/setup-dotnet@v3`
  - **Versiones de Node.js:** `20` (instalado mediante `actions/setup-node@v3`)

**Pasos del flujo para Backend**
- **Checkout del repositorio**  
  Se utiliza la acción `actions/checkout@v4` para clonar el repositorio.
- **Restauración de dependencias**  
  Se ejecuta `dotnet restore` sobre el proyecto `BackEnd/BackEnd/`.
- **Verificación de formato de código**  
  Se utiliza `dotnet format --verify-no-changes`, permitiendo detectar diferencias de estilo sin bloquear el flujo.
- **Revisión de dependencias obsoletas**  
  Se ejecuta `dotnet list package --outdated` para verificar si hay paquetes desactualizados.
- **Compilación del proyecto**  
  Se realiza con `dotnet build` en modo `Release` y sin restaurar de nuevo.
- **Ejecución de pruebas unitarias y cobertura**  
  Se ejecuta `dotnet test` con recolección de cobertura (`--collect:"XPlat Code Coverage"`).
- **Subida de artefactos de cobertura**  
  Se emplea `actions/upload-artifact@v4` para almacenar los resultados bajo el nombre `coverage-report`.
- **Publicación del proyecto**  
  Se utiliza `dotnet publish` para generar los binarios en `./publish`.
- **Subida del artefacto compilado**  
  Se sube el contenido de `./publish` como artefacto `published-app`.

**Pasos del flujo para Frontend**
- **Checkout del repositorio**  
  Se utiliza `actions/checkout@v4` para clonar el código fuente.
- **Configuración del entorno**  
  Se instala Node.js con `actions/setup-node@v3` (versión `20`).
- **Instalación de dependencias**  
  Se ejecuta `npm install` en la carpeta `front_GTIO_VotingSystem`.
- **Ejecución de pruebas unitarias con cobertura**  
  Se lanza `npm test -- --no-watch --browsers=ChromeHeadless --code-coverage` en Angular.
- **Subida de reporte de cobertura**  
  Se almacenan los resultados en `front_GTIO_VotingSystem/coverage/` usando `actions/upload-artifact@v4`.

**Resultados esperados**  
- Detección temprana de errores de compilación en Backend y Frontend.
- Validación automática del formato de código en ambas capas.
- Control de versiones de dependencias externas en .NET y Node.js.
- Ejecución automatizada de pruebas con visibilidad de cobertura en ambos entornos.
- Generación de artefactos listos para desplegar en AWS.

**Esquema del flujo de CI**  
> Push a rama `test` → Validaciones → Pruebas → Publicación → Artefactos generados (Backend y Frontend)

**Ventajas**  
- **Automatización completa** del ciclo de pruebas en Backend y Frontend.
- **Mejora continua** de la calidad del código mediante revisión automatizada.
- **Reducción de errores** en etapas de despliegue gracias a la generación anticipada de binarios validados.
- **Flexibilidad** para futuras integraciones con flujos de CD (Continuous Deployment).

**Herramientas empleadas en la Integración Continua (CI)**  
- **GitHub Actions**: Plataforma de automatización de flujos de trabajo integrada con GitHub. Esto nos permite concatenar una serie de pasos para garantizar la integración continua de nuestro proyecto.
- **.NET Core y Angular**: Tecnologías empleadas para el desarrollo del Backend y Frontend.
- **Node.js**: Para la ejecución de pruebas y gestión de dependencias en el Frontend.


***

## ADR021_20250520_Métricas

**Métricas**
- **Estado:** Aprobado
- **Responsables:** Miguel Sagaseta de Ilúrdoz
- **Fecha:** 20/05/2025

**Contexto y Planteamiento del Problema**  
Necesitamos de alguna herramienta que nos permita, de forma rápida y eficiente, conocer el estado general de nuestro sistema. Para ello, se investigan distintas herramientas de obtención de métricas.

**Herramienta escogida**  
Por petición del cliente (de Javier) se usará Grafana.

**Problemas encontrados**  
Nuestras cuentas de AWS no cuentan con los permisos suficientes para conectar con éxito Grafana a nuestros servicios desplegados en la nube de Amazon. Por este motivo, se opta por llevar a cabo el siguiente proceso:
 > Para medidas de carácter más general, como uso de CPU, comprobación de que las máquinas están encendidas y demás, se usa CloudWatch. La herramienta propia de AWS nos permite facilmente observar todas estas métricas y no requiere permisos adicionales.
 > Seguimos usando Grafana, aunque en este caso para datos más concretos. Lo que hacemos es obtener una serie de ficheros JSON y CSV de CloudWatch y pasárselos a Grafana. Desde ahí, preparamos una serie de consultas que nos devuelvan información útil, como cuáles han sido las últimas llamadas a cada servicio, el número de consultas de BBDD etc. Pueden consultar el panel de Grafana [aquí.](https://frikiseta.grafana.net/d/e6e2c321-068d-4cf0-9990-b8d0c2a831d4/logs-gtio?orgId=1&from=2025-05-19T08%3A29%3A39.327Z&to=2025-05-19T20%3A29%3A39.327Z&timezone=browser&tab=transformations&src=hg_notification_trial)

***
## ADR022_20250520_Terraform

**Terraform**
- **Estado:** Aprobado
- **Responsables:** Carlos Jimeno
- **Fecha:** 20/05/2025

**Contexto y Planteamiento del Problema**  
A la hora de llevar a cabo el despliegue automatizado, requerimos de algún tipo de herramienta que nos ahorre el trabajo de tener que levantar todas las distintas instancias de AWS cada vez que queremos desplegar el servicio.

**Herramienta escogida**  
Por petición del cliente (de Javier) se usará Terraform. Pueden encontrarse todas las estructuras y scripts concretos en nuestro repositorio.

**Esquema de despliegue**
![despliegue_schema](https://github.com/user-attachments/assets/70342099-dab4-4c19-8c77-6de5c83a01da)

**Problemas encontrados**
Principalmente el servicio de kong no consigue desplegarse en un cluster ECS generado por terraform. Parece ser que las dependencias no están bien implementadas, resta seguir probando que orden de despliegue debe seguirse en este caso y como se debe comprobar que la instancia de base de datos esta bien desplegada antes de llamar al api gateway.

***
## ADR023_20250520_EstimacionDeCostesDelProyecto
**Estimación de costes del proyecto**
- Estado: Aprobado
- Responsables: David Muñoz
- Fecha: 20/05/2025

**Contexto y Planteamiento del Problema**

Durante la planificación del desarrollo del sistema de votación, se ha realizado una estimación detallada de los costes mensuales y anuales asociados tanto a la infraestructura en la nube como a los recursos humanos y materiales necesarios. Esta estimación es clave para la evaluación de la viabilidad del proyecto y su sostenibilidad económica.

**Factores en la Decisión**
- Costes de infraestructura (AWS): uso de ECS, EC2, RDS, almacenamiento y otros servicios
- Costes de personal: salarios, cotizaciones y seguros
- Costes de equipamiento necesario para el equipo de desarrollo

**Opciones Consideradas**
- Infraestructura cloud escalable con recursos compartidos entre 3 entornos
- Equipo de desarrollo formado por 5 personas

**Decisión**

Se aprueba el presupuesto estimado, con un coste anual total de **150.721,83 €**, considerando los gastos detallados a continuación.

**Consecuencias**
- La inversión inicial permite establecer una infraestructura sólida y escalable
- El modelo cloud facilitará la gestión de distintos entornos (producción, desarrollo, pruebas)
- Los recursos asignados al equipo cubren adecuadamente sus necesidades técnicas y legales

**Desglose de Costes**

### Infraestructura AWS (mensual)
| Recurso                        | Cantidad | Coste mensual (€) |
|-------------------------------|----------|-------------------|
| ECS Clusters                  | 3        | 0,00              |
| EC2 t2.small                  | 7        | 100,80            |
| RDS db.t3.small Multi-AZ     | 1        | 31,68             |
| RDS Read Replica (t3.small)  | 1        | 31,68             |
| RDS SSD Storage (20GB)       | 1        | 1,584             |
| Load Balancer ALB (x2)       | 2        | 32,40             |
| ECR Privado (738,55 MB)      | 0,7212   | 51,93             |
| Secrets Manager              | 1        | 0,432             |
| **Subtotal mensual AWS**     | -        | **250,50**        |
| **Total 3 entornos**         | -        | **751,51**        |

### Costes del equipo (mensual)
| Concepto                      | Cantidad | Coste por Ud/mes (€) | Coste mensual (€) |
|------------------------------|----------|------------------------|-------------------|
| Salario bruto mensual        | 5        | 1500                   | 7500              |
| Cotizaciones SS              | 5        | 458,6                  | 2293              |
| Seguro obligatorio mensual   | 5        | 3,33                   | 16,65             |
| Equipo informático (único)   | 5        | 500                    | 2500              |
| **Subtotal mensual equipo**  | -        | -                      | **12.309,65**     |

### Total anual estimado

| Concepto                    | Coste anual (€) |
|----------------------------|-----------------|
| Infraestructura AWS        | 751,51 × 12 = 9.018,12 |
| Equipo de desarrollo       | 12.309,65 × 12 = 147.715,80 |
| **Total anual**            | **150.721,83**   |

**Ventajas y Desventajas**

### Infraestructura AWS
**Ventajas**
- Alta escalabilidad y disponibilidad
- Gestión centralizada de recursos
- Facilidad para gestionar entornos separados

**Desventajas**
- Dependencia de proveedor cloud
- Costes acumulativos en servicios gestionados

### Recursos Humanos y Materiales
**Ventajas**
- Equipo suficientemente dimensionado
- Coste laboral dentro del rango esperado para perfiles técnicos
- Pago único en equipamiento reduce costes mensuales

**Desventajas**
- Inversión inicial alta en equipo informático
- Costes fijos mensuales significativos que no varían según carga de trabajo


