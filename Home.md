# PROGRAMACIÓN REACTIVA
## INTRODUCCIÓN
Dentro del mundo de la programación existen varias formas o maneras de como cosntruir codigo de manera mas eficiente para que el resultado sea lo mas interactivo posible, uno de estos paradigmas es la llamada "Programación Reactiva". 

La programación reactiva es una forma de programación que se centra en la gestión eficiente de eventos y cambios de estado en las aplicaciones. En lugar de que el programa tome el camino de ejecución tradicional, donde el programa realiza tareas de manera secuencial, la programación reactiva responde a eventos y cambios de estado logrando asi adaptarse a lo que el usuario esté realizando. Basicamente, se trata de construir sistemas que puedan reaccionar de manera rápida y eficiente a cualquier cambio, ya sea en datos, usuarios o su entorno. En lugar de esperar pasivamente a las solicitudes, los sistemas reactivos están constantemente atentos a eventos para lograr adaptarse a cualquier situación.

![](http://www.waysolutions.co/images/contenido/desarrollo-app.jpg)

La programación reactiva se utiliza comúnmente en el desarrollo de aplicaciones web y móviles, donde la interactividad y la respuesta en tiempo real son fundamentales. También se aplica en sistemas distribuidos y en el manejo de grandes cantidades de datos en tiempo real.

Un concepto clave en la programación reactiva es el uso de flujos de datos (streams) para representar y gestionar secuencias de eventos. Esto facilita la composición y manipulación de eventos, permitiendo construir sistemas más robustos y escalables.

Un claro ejemplo de como se usa la programación reactiva es la aplicación de Netflix. Netflix es una plataforma que ofrece contenido de entretenimiento para los usuarios como series y peliculas, en el caso de esta plataforma, usa programación reactiva al momento de cambiar la resolución de una pelicula al moemnto de mejorar el internet del dispositivo, el dato observable en este caso seria la calidad del internet del dispositivo, luego los resultados de esos datos se envian de un operador a otro y al final el observer reacciona a esos datos cambiando la calidad del video en base al internet del dispositivo.

## MANIFIESTO REACTIVO

Se denomina "Reactivo" a algo que reaccióna gracias a estimulos o cambios en su entorno. Esto ofrece flexibilidad y eficiencia en los resultados que se esten esperando. 

Para el mundo de la programación es muy importante este tema, ya que la programación reactiva ayuda a que los algoritmos y sus resultados sean mas innovadores y eficientes para los usuarios, al mismo tiempo, se puede trabajar de mejor manera en su codigo. Para esto, existe una guia de principios que ayudan al desarrollo de sistemas reactivos en su trabajo, este conjunto de principios es llamado "Manifiesto Reactivo.

Este manifiesto se centra en la creación de sistemas que puedan manejar de manera eficiente eventos y cambios de estado, creando asi algoritmos y codigos que ofrecen capacidad de adaptación y rendimiento constante.

Los principios clave del Manifiesto Reactivo incluyen:

* Responsivo: Los sistemas reactivos deben responder de manera rápida y coherente a las solicitudes, proporcionando una experiencia de usuario ágil.

* Resiliente: Los sistemas deben ser capaces de recuperarse de fallos y errores de manera eficiente, garantizando la disponibilidad y confiabilidad del sistema.

* Elastico: Los sistemas reactivos deben ser capaces de escalar horizontal y verticalmente para manejar de manera eficiente cambios en la carga de trabajo y la demanda.

* Orientado a mensajes: La comunicación entre componentes debe realizarse a través de mensajes asincrónicos, permitiendo una mayor flexibilidad en la arquitectura del sistema.

![image](https://github.com/JuanPabloS1610/Trabajo-de-consulta-2do-bimestre/assets/116182097/772db9eb-d145-4fc4-9e00-f2a286d3f010)

El Manifiesto Reactivo es una guía valiosa para los desarrolladores que buscan construir sistemas que sean adaptables, resistentes y capaces de ofrecer un rendimiento constante incluso en situaciones cambiantes. Al seguir estos principios, los desarrolladores pueden crear aplicaciones que se ajusten de manera eficiente a las necesidades del usuario y a las condiciones del entorno.

## PATRÓN OBSERVER

El patrón Observer es una forma de programación que se encarga de establecer una relación de dependencia uno a muchos entre objetos. Gracias a esto, todos los objetos que son dependientes son notificados cuando existe algun cambio en un objeto y se actualizan de manera autonoma.
Este patrón es útil cuando varios objetos necesitan conocer el estado de otro objeto y deben ser notificados de cualquier cambio sin acoplar demasiado el código. 

Algunas características clave del patrón Observer son:

* Sujeto (Subject): Es el objeto que posee el estado y mantiene una lista de observadores interesados en ese estado.

* Observador (Observer): Es la interfaz que define el método de actualización. Los observadores implementan esta interfaz para recibir notificaciones del sujeto.

* Registro y Eliminación de Observadores: El sujeto permite registrar nuevos observadores y eliminar aquellos que ya no estén interesados en recibir notificaciones.

* Notificación Automática: Cuando el sujeto experimenta un cambio, notifica automáticamente a todos los observadores registrados, desencadenando la ejecución de sus métodos de actualización.

El patrón Observer se utiliza comúnmente en la implementación de sistemas de eventos y en la construcción de interfaces de usuario, donde múltiples elementos deben reaccionar a cambios en otros elementos los cuales no necesariamente deben estar relacionados.
En resumen, el patrón Observer proporciona una forma eficaz de mantener la consistencia entre objetos, permitiendo que varios observadores respondan dinámicamente a cambios en el estado de un sujeto sin necesidad de conocerse directamente.

## VENTAJAS Y DESVENTAJAS

### VENTAJAS

Existen muchas ventajas de la programación reactiva, esta ayuda a un manejo eficiente de cualquier cambio de estado, facil adaptación a cambios en su entorno, permite un desarrollo mas efectivo y sostenible ya que se centra en la manipulación de flujos de datos, lo que puede simplificar la estructura del código, etc. Todo esto hace que la programación se vuelva mas eficiente y rapida para los desarrolladores y sobretodo mas comoda para el usuario.

### DESVENTAJAS

A pesar de que existen pocas desventajas para la programación reactiva, esas pocas desventajas pueden ser preocupantes o desafiantes para el desarrollador ya que pueden afectar a toda la manera en la que se maneja la programación.

Por ejemplo, la programación reactiva puede añadir complejidad al codigo si no se la aplica de una manera adecuada. Otro ejemplo pueden ser las  personas que no estan familiarizadas con los conceptos, esto puede significar una sobreacrgar de informacion innecesaria para proyectos pequeños.

## FRAMEWORKS REACTIVOS

Al igual que el manifiesto reactivos era una especie de guia que ayudaban a los desarrolladores, los Frameworks Reactivos son conjuntos de herramientas y bibliotecas diseñados para facilitar el desarrollo de aplicaciones utilizando el paradigma de programación reactiva. Estas herramientas proporcionan una infraestructura que permite a los desarrolladores construir aplicaciones eficientes y altamente interactivas, centrándose en la gestión de eventos y cambios de estado de manera efectiva.

¿Para qué sirven?

Estos frameworks se utilizan para simplificar el proceso de desarrollo de aplicaciones que requieren respuestas rápidas a eventos y cambios en tiempo real usando la programación reactiva. Asi se asegura que los codigos sean capaces de reaccionar y adaptarse a cualquier cambio que suceda dentro del algoritmo.

Algunos de los paradigmas mas importantes de estos Frameworks son:

* Reactividad Declarativa: Los frameworks reactivos a menudo siguen el enfoque de reactividad declarativa, donde los desarrolladores describen cómo debería verse y comportarse la interfaz de usuario en función del estado de la aplicación, y el framework se encarga automáticamente de actualizar la interfaz cuando cambia el estado.

* Componentes Reutilizables: Muchos frameworks reactivos utilizan el concepto de componentes reutilizables, que son bloques de construcción modulares que pueden ser fácilmente integrados en diferentes partes de una aplicación, fomentando así la reutilización de código y la sostenibilidad.

* Gestión Eficiente del Estado: Facilitan la gestión eficiente del estado de la aplicación, lo que es crucial para construir aplicaciones consistentes y sin errores. Algunos frameworks proporcionan herramientas específicas para manejar el estado de manera clara y organizada.

* Ecosistema y Comunidad: Muchos de estos frameworks tienen comunidades activas y ecosistemas extensos que ofrecen una amplia variedad de complementos, herramientas y recursos de aprendizaje.

En resumen, los Frameworks Reactivos son herramientas valiosas para los desarrolladores que buscan construir aplicaciones altamente interactivas y eficientes, adoptando el enfoque reactivo para gestionar eventos y cambios de estado de manera efectiva.

## OPERADORES

Dentro del paradigma de programación reactiva existen ciertas fuenciones que permiten aplicar transformaciones sobre los flujos de datos, estos son llamados Operadores. 
Los operadores en programación reactiva sirven para realizar diversas operaciones en flujos de datos, como filtrar eventos no deseados, combinar múltiples flujos, transformar datos, gestionar errores y controlar el tiempo de ejecución de eventos. Esto permite a los desarrolladores expresar de manera clara la lógica de manipulación de datos en flujos reactivos.

Algunos de los operadores reactivos mas utilizados son los siguientes:

* Map: El operador map se utiliza para transformar cada elemento de un flujo de datos aplicando una función a cada uno. Es útil para convertir datos de un formato a otro de manera eficiente.

* Filter: El operador filter permite seleccionar y emitir solo aquellos elementos que cumplen con ciertos criterios, filtrando los elementos no deseados de un flujo.

* SwitchMap: Este operador transforma cada elemento de un flujo en un nuevo flujo y cambia dinámicamente al último flujo creado. Es útil para gestionar flujos de manera más avanzada, especialmente cuando hay eventos anidados.

En conclusión, los operadores en programación reactiva son herramientas que permiten a los desarrolladores manipular flujos de datos de manera eficiente y expresiva. La variedad de operadores disponibles proporciona flexibilidad y versatilidad, permitiendo adaptarse a diferentes escenarios y necesidades en el desarrollo de software reactiva.