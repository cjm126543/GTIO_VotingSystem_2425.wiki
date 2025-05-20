# Requests For Information
Here all requests for information related to our project will be available to read.

***

# RFI I
- [RFI I. Proyecto Votación - Metodologías de Gestión](#rfi-i-proyecto-votación---metodologías-de-gestión)
  - [Contexto](#contexto)
  - [Objetivo](#objetivo)
  - [Puntos clave](#puntos-clave)
    - [Miembros y organización del equipo](#miembros-y-organización-del-equipo)
    - [Herramientas de gestión del proyecto](#herramientas-de-gestión-del-proyecto)
    - [Herramientas de gestión de la configuración del proyecto](#herramientas-de-gestión-de-la-configuración-del-proyecto)
    - [Despliegue del sistema en un entorno local](#despliegue-del-sistema-en-un-entorno-local)
    - [Arquitectura del programa y sistema](#arquitectura-del-programa-y-sistema)

## Contexto

En un mundo tecnológico en constante cambio, la empresa Bermejo inc. (en adelante el cliente) necesita conocer las bases de las empresas que optan a la venta (en adelante proveedor) a nivel de gestión y sus respectivas herramientas previa la compra de un proyecto de tipo votación para la nueva edición de Operación Triunfo.

Se espera que un proyecto de esta envergadura esté al menos los siguientes diez años en producción por lo que una correcta organización del equipo encargado de su evolución y mantenimiento es vital para asegurarnos su continuidad en el tiempo.

Se quiere también, aplicar las metodologías de gestión, desarrollo y operación llevadas a cabo por la empresa proveedora al resto de áreas tecnológicas de la empresa cliente.

## Objetivo

El Objetivo de este RFI consiste en conocer el estado del arte dentro de las posibles
empresas proveedoras de un proyecto de tipo votación. La fecha límite
se encuentra en la sección *Entrega*.

## Puntos clave

### Miembros y organización del equipo
Los miembros del equipo son:
* Carlos Jimeno | **Jefe de equipo**
* Íñigo Varela | **Arquitecto**
* Miguel Sagaseta de Ilúrdoz | **Secretario**
* Mayra Nogales | **Desarrolladora**
* David Muñoz | **Desarollador**

> El equipo se organizará de forma jerárquica, estableciendo roles y responsabilidades para cada uno de sus miembros. Para más información, puede referirse a la ADR correspondiente [ADR002_20250212_OrganizacionEquipo](https://github.com/cjm126543/GTIO_VotingSystem_2425/wiki/ADRs) y [ADR003_20250216_ComposicionEquipo](https://github.com/cjm126543/GTIO_VotingSystem_2425/wiki/ADRs)

### Herramientas de gestión del proyecto
> A la hora de gestionar el proyecto, haremos uso principalmente de la infraestructura y de las herramientas que nos concede github. También, en materia de comunicación, de Whatsapp o de Discord. Para más información, puede referirse a la ADR correspondiente [ADR005_20250216_GestionDelProyectoYConfiguracion](https://github.com/cjm126543/GTIO_VotingSystem_2425/wiki/ADRs)

### Herramientas de gestión de la configuración del proyecto
> La configuración del proyecto será a través de github. Haremos uso de sus herramientas de control de versiones, creación de ramas, trabajo multidispositivo, gestión de flujo y paneles kanban, entre otros. Para más información, puede referirse a la ADR correspondiente [ADR005_20250216_GestionDelProyectoYConfiguracion](https://github.com/cjm126543/GTIO_VotingSystem_2425/wiki/ADRs)

### Despliegue del sistema en un entorno local
> Se desplegará un servidor web sencillo con la herramienta nginx. Todo el desarrollo de la aplicación web se hará con angular, apoyandose en el servidor anterior. Para más información, puede referirse a la ADR correspondiente [ADR006_20250216_DespliegueEntornoLocal](https://github.com/cjm126543/GTIO_VotingSystem_2425/wiki/ADRs#adr006_20250216_despliegueentornolocal).

### Arquitectura del programa y sistema
> Se ha decidido que la arquitectura del sistema será de tres capas. Front-Back-BBDD. Esta estructura nos resulta conveniente por sernos conocida. Además, se trata de una arquitectura versátil en extremo, que nos facilita separar los distintos procesos, la lógica, etc. Para más información, puede referirse a la ADR correspondiente [ADR004_20250216_ArquitecturaAplicación](https://github.com/cjm126543/GTIO_VotingSystem_2425/wiki/ADRs)



***



# RFI II
- [RFI II. Proyecto Votación - Metodologías de Gestión](#rfi-i-proyecto-votación---metodologías-de-gestión)
  - [Contexto](#contexto)
  - [Objetivo](#objetivo)
  - [Puntos clave](#puntos-clave)
    - [Metodología y buenas prácicas](#metodología-y-buenas-prácicas)
    - [Microservicios: funcionalidad, arquitectura y comunicación](#microservicios-funcionalidad-arquitectura-y-comunicaci%C3%B3n)
    - [Despliegue y ejecución en un entorno local](#despliegue-y-ejecuci%C3%B3n-en-un-entorno-local)
    - [Autenticación y autorización](#autenticación-y-autorización)
    - [Escalabilidad y flexibilidad](#escalabilidad-y-flexibilidad)

## Contexto

En un mundo tecnológico en constante cambio, la empresa Bermejo inc. (en adelante el cliente) necesita conocer las bases de las empresas que optan a la venta (en adelante proveedor) a nivel de gestión y sus respectivas herramientas previa la compra de un proyecto de tipo votación para la nueva edición de Operación Triunfo.

Se espera que un proyecto de esta envergadura esté al menos los siguientes diez años en producción por lo que una correcta organización del equipo encargado de su evolución y mantenimiento es vital para asegurarnos su continuidad en el tiempo.

Se quiere también, aplicar las metodologías de gestión, desarrollo y operación llevadas a cabo por la empresa proveedora al resto de áreas tecnológicas de la empresa cliente.

## Objetivo

El Objetivo de este RFI consiste en conocer el estado del arte dentro de las posibles
empresas proveedoras de un proyecto de tipo votación. La fecha límite
se encuentra en la sección *Entrega*.

## Puntos clave

### Metodología y buenas prácticas
> El equipo ha llevado a cabo buenas prácticas de manera genérica a la hora de programar, comunicar e implementar el trabajo propuesto. De manera concreta, mencionamos a continuación dos procesos empleados. Primero, el uso de mocks para simular conexiones entre servicios. Esto co el fin de facilitar y garantizar las conexiones entre los distintos microservicios de los que contamos. Para más información, puede referirse [ADR009_2020312_UsoDeMocksComoBuenaPractica](https://github.com/cjm126543/GTIO_VotingSystem_2425/wiki/ADRs)

> Segundo, el uso de Issue referencing, para mantener una trazabilidad limpia y clara del código modificado, de cuándo se modificó y a qué issue hace referencia. Esto nos permite identificar más fácilmente dónde se produjo un error concreto y podemos solucionarlo con mayor rapidez. Para más información, puede referirse [ADR010_2020312_IssueReferencing](https://github.com/cjm126543/GTIO_VotingSystem_2425/wiki/ADRs)

### Microservicios: funcionalidad, arquitectura y comunicación
Nuestra aplicación se fundamenta en una arquitectura de tres capas que se comunican entre sí: front-back-BBDD. Puede consultar detalle de esta arquitectura en [ADR004_20250216_ArquitecturaAplicación](https://github.com/cjm126543/GTIO_VotingSystem_2425/wiki/ADRs)

> En cuanto a los propios microservicios, cada una de estas tres capas ofrece y expone distintas funcionalidades. El frontal expondrá una url accesible por el ususario desde donde podrá autenticarse o votar. El back, por su parte, mantendrá la lógica de negocio, hablará con el front para obtener los comandos del usuario y ejecutará las acciones necesarias. Esta ejecución pasará por la base de datos, que recibirá consultas bien de tipo consultivo o de tipo ejecutivo y actuará en consecuencia devolviendo o modificando la información que esta contiene. Para más información, puede referirse [ADR011_2020316_Microservicios](https://github.com/cjm126543/GTIO_VotingSystem_2425/wiki/ADRs)

### Despliegue y ejecución en un entorno local
> La configuración del proyecto será a través de github. Haremos uso de sus herramientas de control de versiones, creación de ramas, trabajo multidispositivo, gestión de flujo y paneles kanban, entre otros. Para más información, puede referirse a la ADR correspondiente [ADR005_20250216_GestionDelProyectoYConfiguracion](https://github.com/cjm126543/GTIO_VotingSystem_2425/wiki/ADRs)

> A la hora de desplegar la aplicación en nuestros entornos, levantamos tres instancias separadas de docker, una para el front, otra para el back y una tercera para la base de datos. Una vez levantados los tres contenedores, se accede a la url ofrecida por el de front y se procede a probar la aplicación.

### Autenticación y autorización
> Se emplean dos métodos de autenticación y autorización, token JWT y API key con API gateway dependiendo de si se está tratando con un usuario en el frontend o con un usuario a través de API respectivamente. Para más información puede referirse
[ADR012_20250316_AutorizacionAutenticacion](https://github.com/cjm126543/GTIO_VotingSystem_2425/wiki/ADRs#adr012_20250316_autenticaci%C3%B3n_autorizaci%C3%B3n)

### Escalabilidad y flexibilidad
> Podemos considerar nuestra solución como una altamente escalable y moderadamente flexible. Escalable, en tanto a que la arquitectura de tres capas y la programación orientada a objetos permiten añadir o quitar funcionalidad con facilidad, no afectando apenas al resto del funcionamiento del aplicativo y permitiéndonos seguir expandiendo la aplicación con facilidad. Flexible, en tanto que la dockerización de nuestras capas y el carácter atómico de las mismas facilita en gran medida moverlas de un lugar a otro, desplegarlas en cualquier entorno y hacer su funcionamiento en general transparente para el sistema operativo, la máquina donde se ejecuta, etc.



***



# RFI III
- [RFI III. Proyecto Votación - Metodologías de Gestión](#rfi-iii-proyecto-votación---metodologías-de-gestión)
  - [Contexto](#contexto)
  - [Objetivo](#objetivo)
  - [Puntos clave](#puntos-clave)
    - [Herramientas y procesos de CI](#herramientas-y-procesos-de-CI)
    - [Arquitectura y servicios AWS: Frontal](#arquitectura-y-servicios-AWS-Frontal)
    - [Arquitectura y servicios AWS: Backend](#arquitectura-y-servicios-AWS-Backend)
    - [Arquitectura y servicios AWS: BBDD](##arquitectura-y-servicios-AWS-BBDD)
    - [Costes](#costes)

## Contexto

En un mundo tecnológico en constante cambio, la empresa Bermejo inc. (en adelante el cliente) necesita conocer la arquitectura de despliegue y de integración de un sistema de tipo votación para OT.

Se espera que un proyecto de estas características incluya un sistema de integración continua (CI). De forma que los desarrolladores conozcan el resultado y la calidad de sus desarrollos sin necesidad de hacer un despliegue en un entorno de producción.

Así el sistema deberá incluir un sistema de integración continua que asegure después de cada cambio el correcto funcionamiento del proyecto votación.

Además, se espera conocer la arquitecura de despliegue en la nube de AWS. Queremos asegurarnos que el sistema funciona en la nube, así que se pedirá ver una demostración bastante avanzada del sistema funcionando en AWS. Puede que haya algún fallo y se permitirán ciertos errores, pero la mayoría de la solución debería funcionar.

## Objetivo

El Objetivo de este RFI consiste en conocer el estado del arte dentro de la integración continua y arquitectura y despliegue en AWS de las posibles empresas proveedoras de un proyecto de tipo votación. La fecha límite se encuentra en la sección Entrega.

## Puntos clave

### Herramientas y procesos de CI
> Para garantizar la calidad y estabilidad del microservicio de Backend, hemos definido un proceso de Integración Continua (CI) utilizando GitHub Actions. Este proceso se activa automáticamente con cada push a la rama test. En primer lugar, se clona el repositorio y se configura el entorno de .NET. A continuación, se restauran las dependencias del proyecto y se ejecuta una comprobación del formato del código para asegurar la consistencia en el estilo. También se verifica si existen dependencias obsoletas, lo que permite anticipar problemas de seguridad o compatibilidad.

> Tras estas validaciones iniciales, el proyecto se compila en modo Release, y posteriormente se ejecutan los tests unitarios con recopilación de cobertura de código. Los resultados de estas pruebas se almacenan como artefactos para su análisis posterior. Finalmente, el microservicio se publica en una carpeta local y este artefacto generado también se sube como resultado del proceso de CI. Esta automatización garantiza que cada cambio en el código sea validado de manera continua, facilitando un desarrollo robusto, mantenible y listo para su despliegue en AWS. Para más información puede referirse a [ADR020_20250505_Herramienta_Y_Proceso_CI](https://github.com/cjm126543/GTIO_VotingSystem_2425/wiki/ADRs)

### Arquitectura y servicios AWS: Frontal
> A la hora de levantar nuestro microservicio de Frontal en AWS, hemos optado por una solución altamente modular, escalable y flexible. En primer lugar, levantamos un **cluster** que podrá levantar un cierto número de **servicios**. Estos, a su vez, contienen las **tareas**, donde se está ejecutando la imagen de nuestro Docker que previamente hemos subido a **ECR**. Por último, establecemos la existencia de un **balanceador** que decidirá a cuál de las distintas máquinas se debe dirigir el tráfico. Para más información, puede referirse a [ADR015_20250504_Despliegue_Servicios_AWS_Front](https://github.com/cjm126543/GTIO_VotingSystem_2425/wiki/ADRs)

> ¿Por qué es escalable y elástica esta solución? Es escalable y elástica porque el cluster puede **ajustar dinámicamente el número de servicios y tareas** según la demanda, permitiendo crecer o reducir la capacidad de manera automática. Además, al usar contenedores en ECS (vía ECR), se facilita una **gestión eficiente de los recursos** y el despliegue rápido de nuevas instancias.

### Arquitectura y servicios AWS: Back
> A la hora de levantar nuestro microservicio de Backend en AWS, hemos optado por una solución altamente modular, escalable y flexible. En primer lugar, desplegamos un clúster que permite lanzar múltiples servicios. Cada uno de estos servicios contiene tareas que ejecutan la imagen Docker de nuestro Backend, previamente subida a ECR. Finalmente, se configura un balanceador de carga que distribuye el tráfico entrante hacia las instancias disponibles según la demanda. Para más información, puede referirse a [ADR019_20250505_Despliegue_Servicios_AWS_Back](https://github.com/cjm126543/GTIO_VotingSystem_2425/wiki/ADRs).

> ¿Por qué es escalable y elástica esta solución?
Es escalable y elástica porque el clúster puede ajustar dinámicamente el número de servicios y tareas en función de la carga de trabajo, permitiendo aumentar o reducir la capacidad automáticamente. Además, el uso de contenedores en ECS, gestionados desde ECR, garantiza una utilización eficiente de los recursos y un despliegue ágil de nuevas versiones del servicio.

### Arquitectura y servicios AWS: BBDD
> Hemos levantado la base de datos de nuestro servicio en **RDS (Amazon Relational Database Service)**. Este es el sistema estándar de bases de datos que ofrecen los servicios de Amazon, y que destacan por su disponibilidad y escalabilidad. Además, es posible configurar **cualquier cliente de bases de datos**. En nuestro caso, y dado que empezamos a trabajar de esa forma, hemos establecido que nuestra base de datos sea una *Microsoft SQL Server**. Para más información, puede referirse a [ADR016_20250504_Configurar_RDS](https://github.com/cjm126543/GTIO_VotingSystem_2425/wiki/ADRs).

> ¿Por qué es escalable y elástica esta solución? Nuestra solución es escalable y flexible porque RDS permite **aumentar de forma sencilla y automática los recursos de la base de datos** (CPU, memoria y almacenamiento), soporta **autoscaling** de almacenamiento y facilita el escalado vertical sin tiempos de inactividad significativos. Además, ofrece **alta disponibilidad** mediante configuraciones Multi-AZ, backups automáticos, recuperación a un punto en el tiempo, compatibilidad con distintos motores como Microsoft SQL Server, y ajustes personalizados a través de grupos de parámetros, lo que permite adaptar el rendimiento y el comportamiento de la base de datos según las necesidades específicas del servicio.

### Costes de la solución
> En materia de costes, hemos de tener en cuenta los distintos elementos de nuestra arquitectura. A priori, contamos con los siguientes objetos a considerar:
> > Dos clústeres, uno para back y otro para front. 

> > Dos servicios, uno por cluster.

> > Dos tareas, una por servicio, que contendrán las dos imágenes Docker que han sido previamente subidas a ECR.

> > Dos balanceadores de carga, para balancear los distintos servicios que levantemos.

> > Una base de datos Microsoft SQL Server levantada en un RDS.

Para más información, puede referirse a [ADR018_20250504_Costes_Infraestructura_Clústeres_Servicios_RDS_AWS](https://github.com/cjm126543/GTIO_VotingSystem_2425/wiki/ADRs).


***

# RFP 
- [RFP. Proyecto Votación - Metodologías de Gestión](#rfp-proyecto-votación---metodologías-de-gestión)
  - [Contexto](#contexto)
  - [Objetivo](#objetivo)
  - [Puntos clave](#puntos-clave)
    - [Sistema funcionando en AWS](#sistema-funcionando-en-aws)
    - [Infraestructura Terraform](#infraestructura-terraform)
    - [Sistema de métricas](#sistema-de-metricas)
    - [Costes y entornos](#costes-y-entornos)

## Contexto

En un mundo tecnológico en constante cambio, la empresa Bermejo inc. (en adelante el cliente) abre la convocatoria para la compra del proyecto votación con el que dará servicio los próximos 7 años.

Los proyectos licitadores deberán incluir todas las características exigidas en los RFI publicados anteriormente, junto con la capacidad de funcionar en una nube pública, obligatoriamente AWS y un sistema de métricas que permitan evaluar el comportamiento del servicio.

Uno de las diferencias fundamentales de este RFP respecto a los RFI anteriores es la necesidad de conocer los costes de la solución completa al detalle, y desglosados según los siguientes parámetros:

    Solución Cloud:
        Entorno de desarrollo
        Entorno de preproducción
        Entorno de producción
    Entornos de desarrollo locales
    Costes de CI/CD
    Costes en RRHH. Miembros del equipo
    Otros costes en licencias/infraestructuras

El coste de la solución será uno de los parámetros (aunque no el único) a la hora de decidir el ganador de la convocatoria. Más información en la sección: Evaluación

## Objetivo

El Objetivo de este RFP consiste en establecer la bases para la convocatoria de la compra del proyecto votación. Es obligatorio haber participado en los tres RFI anteriores.

## Puntos clave

### Sistema funcionando en AWS
> Tal y como se puede comprobar en el [RFI anterior](https://github.com/GTIOVotingSystem2425/GTIO_VotingSystem_2425/wiki/RFIs#rfi-iii) nuestro sistema se encuentra correctamente diseñado, montado y funcionando en AWS. También es posible consultar una demo de este sistema [aquí.](https://www.youtube.com/watch?v=wjwT8Wa5O5c) Para más información, puede referirse al ADR correspondiente [ADR019_20250505_Despliegue_Servicios_AWS_Back](https://github.com/GTIOVotingSystem2425/GTIO_VotingSystem_2425/wiki/ADRs#adr019_20250505_despliegue_servicios_aws_back)

### Infraestructura en Terraform
> El despliegue en AWS debe ser generado mediante un IaC (Infrastructure as Code) con el objetivo de garantizar el proceso autónomo de despliegue en la nube. Se ha diseñado un plan de despliegue esquemático que se puede encontrar en el ADR correspondiente [ADR022_20250520_Terraform](https://github.com/GTIOVotingSystem2425/GTIO_VotingSystem_2425/wiki/ADRs#adr022_20250520_terraform). Este esquema define un orden cronológico de despliegue (siendo la parte superior del documento el instante 0 e ir evolucionando en el tiempo conforme el esquema se desarrolla hacia abajo).

### Sistema de métricas
> A petición del cliente, es necesario establecer algún sistema a través del cual podamos conocer, rápidamente, el estado de toda nuestra infraestructura desplegada en AWS. Hacemos uso de dos herramientas. En primer lugar CloudWatch, con el cual podemos conocer datos genéricos como si las máquinas están encendidas, su uso de CPU, etc. Esta información no ha sido posible de trasladar a Grafana por cuestiones de permisos. En cualquier caso, sí que hemos usado Grafana para otras cuestiones, como el tratamiento de los logs y la obtención de algunas métricas de interés. Para más información, puede referirse a la ADR correspondiente [ADR021_20250520_Métricas](https://github.com/GTIOVotingSystem2425/GTIO_VotingSystem_2425/wiki/ADRs#adr021_20250520_m%C3%A9tricas)

### Costes y entorno
> Durante la planificación del desarrollo del sistema de votación, se ha realizado una estimación detallada de los costes mensuales y anuales asociados tanto a la infraestructura en la nube como a los recursos humanos y materiales necesarios. Esta estimación es clave para la evaluación de la viabilidad del proyecto y su sostenibilidad económica.. Para más información, puede referirse a la ADR correspondiente [ADR023_20250520_EstimacionDeCostesDelProyecto](https://github.com/GTIOVotingSystem2425/GTIO_VotingSystem_2425/wiki/ADRs#adr023_20250520_estimaciondecostesdelproyecto)
