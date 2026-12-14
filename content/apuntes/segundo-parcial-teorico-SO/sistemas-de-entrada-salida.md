+++
title = 'Sistemas De Entrada Salida (WIP)'
date = '2026-11-23T13:33:10-03:00'
draft = false
toc = true                 # índice automático al inicio (opcional)
author = 'Valentino Mendé'
tags = ['tag1', 'tag2']
categories = ['Categoría']
+++

## Parte 1: Arquitectura de Hardware y Mecanismos de Transferencia

1. **Controladoras, Puertos y E/S Mapeada en Memoria:** ¿Cómo se comunican el procesador y los dispositivos físicos a través de puertos de E/S, registros de estado/control y direccionamiento mapeado en memoria (*Memory-Mapped I/O*)?

El procesador se comunica co los dispositivos físicos mediante sus drivers. Delega ciertas operaciones a estos drivers para no tener que desperdiciar ciclos de CPU. La comunicación con estos drivers se da mediante Memory Mapped IO, que se gestiona directamente sobre la memoria principal del CPU; El cpu escribe en cierto registro especial y delega al driver lo que le pudo haber tomado recursos propios.

2. **Mecanismos de Transferencia (Sondeo vs. Interrupciones):** ¿En qué se diferencian el sondeo (*polling* o espera activa) y las interrupciones hardware, por qué las interrupciones evitan el desperdicio de ciclos de CPU en dispositivos lentos y cómo funciona la rutina de atención de interrupciones (ISR)?

Estos mecanismos se utilizan para detectar cuándo un dispositivo de E/S esta listo para transmitir datos. 

- Sondeo/Polling: Se trata de una espera activa; el procesador constantemente está en bucle leyendo un registro de estado para ver si el bit de *desocupado* ha cambiado. Si un dispositivo es lento, el CPU gasta más ciclos esperando su respuesta, pero es muy eficiente en caso de que el dispositivo en cuestión sea muy rápido.

- Interrupciones: El CPU no espera activamente, sino que cuando hay un cambio, salta una interrupción que avisa al CPU que ha cambiado el estado del bit de *desocupado*. Esta interrupción es generada por el driver del dispositivo.

3. **Acceso Directo a Memoria (DMA):** ¿Cómo opera la controladora de DMA para transferir bloques completos de datos directamente hacia la RAM sin intervención continua de la CPU, qué significa el "robo de ciclos" (*cycle stealing*) sobre el bus y cómo reduce drásticamente el costo computacional frente a la E/S programada (PIO)?

La DMA logra acceso directo a memoria sin intervenir a la CPU. El CPU delega al driver de la DMA y este se encarga de la planificación de la transferencia. Cuando termina la transferencia, el driver de la DMA tira una interrupción a la CPU para indicar que la transferencia terminó exitosamente.

Mientras que la DMA transfiere datos a disco, la CPU no puede acceder al bus de datos, por lo que queda solo con su caché. Esto no es del todo malo, ya que los beneficios globales son de mayor impacto a comparación de los contras que conlleva. 

El uso de la DMA reduce drásticamente el costo computacional ya que, a diferencia de la PIO (Entrada/Salida Progrmada), no tiene que estar constantemente dedicando ciclos de CPU a revisar el estado de la transferencia, ya que este proceso es delegado al driver, por lo que la CPU utiliza bajos recursos solo para comunicarse originalmente con el driver y la interrupción cuando termina la transferencia.

---

## Parte 2: Capas del Subsistema de E/S y Controladores (Drivers)

4. **Controladores de Dispositivo (*Drivers*):** ¿Cuál es el rol de los *drivers* en el aislamiento de las particularidades físicas del hardware y cómo ofrecen interfaces uniformes (dispositivos de bloques, de caracteres y de red) al sistema operativo?

Los drivers permiten abstraer al hardware en cuestión, por lo que fungen como interfaz y permiten una arquitectura por capas donde no hay dependencias directas entre el sistema de E/S y el hardware subyacente. Los productores de hardware pueden producir drivers para su hardware específico y hacer que combinen de forma estandarizada.

Tenemos diferentes tipos de interfaces uniformes:

- Dispositivos de bloques: Permiten el acceso aleatorio a bloques de longitud fija mediante llamadas al sistema como read(), write() y seek(). 

- Dispositivos de caracteres: Manejan flujos de caracteres byte a byte.

- Dispositivos de red: Se gestionan mediante interfaz de sockets. Permiten trabajar con paquetes en la red.

5. **Servicios del Núcleo (Búferes, Caché y *Spooling*):** ¿Cuáles son las diferencias y objetivos fundamentales entre el uso de búferes (*buffering*), el almacenamiento en caché de disco y el *spooling* (cola de impresión o almacenamiento intermedio para dispositivos no compartibles)?

El buffer es una memoria intermedia, que funge de interfaz para datos en tránsito o entre un dispositivo y una aplicación. Si un componente es más rapido que otro, se suelen usar buffers para nivelar sus velocidades sin tener que limitar la velocidad de uno.

El caché sirve para almacenar y agilizar datos de un medio de almacenamiento lento. Siempre almacena el valor de algún otro lugar en memoria existente; a diferencia de un buffer, donde tiene estado propio, el caché hace referencia a algo existente.

El spooling es simplemente una cola. Se usa en impresoras para dividir las impresiones a realizar y que se diferencie una impresión de otra en cola.

6. **Modelos de E/S (Bloqueante, No Bloqueante y Asíncrona):** ¿En qué se diferencian las llamadas de E/S bloqueantes, no bloqueantes y asíncronas a nivel de estado de ejecución del proceso y planificación de la CPU?

- Bloqueante congela el programa hasta que recibe una respuesta.
- No bloqueante constantemente pregunta si ya está listo.
- Asíncrona no espera activamente, el programa hace el pedido y se olvida de él. Después el sistema regresa los datos al programa.

---

## Parte 3: Ciclo de Vida de una Solicitud y Rendimiento

7. **Métricas de Rendimiento y Sobrecarga:** ¿Cuáles son las principales fuentes de sobrecarga en E/S (cambios de contexto, copias repetidas de datos en memoria e interrupciones frecuentes) y mediante qué mecanismos avanzados (*zero-copy*, *io_uring* o *IOMMU*) se busca optimizar su rendimiento?

---

## Parte 4: Estructuras Avanzadas y Decisiones de Diseño

8. **Arquitectura STREAMS:** ¿Cómo funciona el mecanismo modular STREAMS (cabeza de *stream*, módulos intermedios con colas de lectura/escritura y extremo del *driver*) para ensamblar pilas de protocolos de red o comunicación de forma dinámica [19, 21-23]?

9. **Ubicación de la Funcionalidad (Hardware, Kernel o Usuario):** ¿Cuáles son las ventajas y desventajas en términos de flexibilidad, seguridad y rendimiento al ubicar una función de E/S en la controladora física, dentro del núcleo del sistema operativo o en el espacio de usuario (como en FUSE) [24-27]?

10. **Protección y Gestión de Energía:** ¿De qué manera el kernel protege las interfaces de E/S impidiendo que los procesos accedan directamente a los registros de controladora, y qué mecanismos aplica para supervisar el estado de energía de los dispositivos [2, 4, 11, 15]?