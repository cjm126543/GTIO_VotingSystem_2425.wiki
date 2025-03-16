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
