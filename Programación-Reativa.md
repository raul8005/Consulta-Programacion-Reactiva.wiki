**PROGRAMACIÓN REACTIVA**

La programación reactiva, o Reactive Programming,  es un paradigma enfocado en el trabajo con flujos de datos finitos o infinitos de manera asíncrona, permitiendo que estos datos se propaguen generando cambios en la aplicación, es decir, “reaccionan” a los datos ejecutando una serie de eventos

**¿Cómo funciona la Programación Reactiva?**

El concepto de desarrollo reactivo se basa en el manejo de datos como operadores sobre flujos de datos y eventos en lugar de variables de estado estáticas. Los Observables y los Observadores son elementos fundamentales en este enfoque, ya que permiten gestionar y reaccionar a los cambios en estos flujos de datos.

**- Observable:** Es una colección de futuros eventos o datos. Representa un flujo de datos asincrónico. El Observable es el publicador, genera los eventos.

**- Observador (Observer):** Es el consumidor de los datos del Observable. Se suscribe al Observable para recibir nuevos datos y eventos. El Observador es el suscriptor, recibe los eventos.

**Caracteristicas de la programacion reactiva:**

***Responsivos:*** aseguran la calidad del servicio cumpliendo unos tiempos de respuesta establecidos. Además define límites en dichos tiempos de respuesta, de forma que los problemas pueden ser detectados rápidamente y tratados de forma efectiva

***Resilientes:*** se mantienen responsivos incluso cuando se enfrentan a situaciones de error.

***Elásticos:*** se mantienen responsivos incluso ante aumentos en la carga de trabajo, y no perderla respuesta hacia el implemento de datos.

***Orientados a mensajes:*** minimizan el acoplamiento entre componentes al establecer interacciones basadas en el intercambio de mensajes de manera asíncrona. Afectando (de manera positiva) todo el sistema. 

![image](https://github.com/raul8005/Consulta-Programacion-Reactiva/assets/115649621/26ade3e2-2cb7-40fc-8f02-f8d538d5850d)
