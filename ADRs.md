# Architecture Decision Records
Here all, decisions made regarding architecture of our voting system will be available to read.

***
## ADR001_20250112_EleccionDeLasHerramientasDeDesarrollo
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


