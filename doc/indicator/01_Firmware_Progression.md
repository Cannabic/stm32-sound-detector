<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [01 - Progresion Firmware Indicator](./00_indicator.md)

Este documento resume la evolucion de los firmwares de la tarjeta STM32F103 Indicator. Su objetivo es dejar claro que aporta cada version, que interfaz usa para hablar con el PC y que version conviene tomar como referencia segun el trabajo que se quiera hacer.

El historico no es una linea estrictamente limpia: algunas versiones son pruebas de concepto, otras son ramas para GUI/Python, y `Indicator11` es una rama de bring-up USB CDC sobre la variante con QMC5883P.

## Indice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Resumen Ejecutivo](#sec-1)

### <a id="indice-2"></a> [2. Tabla de Progresion](#sec-2)

### <a id="indice-3"></a> [3. Evolucion por Version](#sec-3)
<a id="indice-3-1"></a> [3.1 Indicator01](#sec-3-1)<br>
<a id="indice-3-2"></a> [3.2 Indicator02](#sec-3-2)<br>
<a id="indice-3-3"></a> [3.3 Indicator03](#sec-3-3)<br>
<a id="indice-3-4"></a> [3.4 Indicator04](#sec-3-4)<br>
<a id="indice-3-5"></a> [3.5 Indicator05](#sec-3-5)<br>
<a id="indice-3-6"></a> [3.6 Indicator06](#sec-3-6)<br>
<a id="indice-3-7"></a> [3.7 Indicator07](#sec-3-7)<br>
<a id="indice-3-8"></a> [3.8 Indicator08](#sec-3-8)<br>
<a id="indice-3-9"></a> [3.9 Indicator09](#sec-3-9)<br>
<a id="indice-3-10"></a> [3.10 Indicator11](#sec-3-10)<br>

### <a id="indice-4"></a> [4. Ramas Funcionales](#sec-4)

### <a id="indice-5"></a> [5. Versiones de Referencia](#sec-5)

### <a id="indice-6"></a> [6. Consolidacion hacia Indicator11](#sec-6)
<a id="indice-6-1"></a> [6.1 Premisas actuales](#sec-6-1)<br>
<a id="indice-6-2"></a> [6.2 Proyectos obsoletos](#sec-6-2)<br>
<a id="indice-6-3"></a> [6.3 Funcionalidades a migrar](#sec-6-3)<br>
<a id="indice-6-4"></a> [6.4 Funcionalidades que no se migran](#sec-6-4)<br>
<a id="indice-6-5"></a> [6.5 Plan recomendado](#sec-6-5)<br>

### <a id="indice-7"></a> [7. Arquitectura de Concurrencia para RS485](#sec-7)
<a id="indice-7-1"></a> [7.1 El Desafío del Bloqueo USB](#sec-7-1)<br>
<a id="indice-7-2"></a> [7.2 Análisis de Alternativas](#sec-7-2)<br>
<a id="indice-7-3"></a> [7.3 Alternativa Elegida: Multitarea Cooperativa](#sec-7-3)<br>

</div>

---

<a id="sec-1"></a>
## **[1. Resumen Ejecutivo](#indice-1)**

La familia `IndicatorXX` evoluciona desde una consola UART simple para probar LEDs hasta firmwares orientados a control automatico desde Python, lectura de magnetometro y, finalmente, una rama USB CDC.

La progresion principal es:

1.  `Indicator01`: base de LEDs y menu UART.
2.  `Indicator02`: bring-up I2C y deteccion de magnetometros.
3.  `Indicator03`: integracion de driver de magnetometro con menu.
4.  `Indicator04`: modo comando para GUI/Python.
5.  `Indicator05`/`06`: heading y anillo de LEDs.
6.  `Indicator07`/`08`: simplificacion hacia firmware de comandos.
7.  `Indicator09`: firmware integrado con menu y modo comando.
8.  `Indicator11`: rama USB CDC y QMC5883P discreto.

---

<a id="sec-2"></a>
## **[2. Tabla de Progresion](#indice-2)**

| Version       | Interfaz PC                   | Magnetometro                                            | Foco principal                          | Estado practico                 |
| ------------- | ----------------------------- | ------------------------------------------------------- | --------------------------------------- | ------------------------------- |
| `Indicator01` | UART1 menu, 115200            | No                                                      | LEDs, secuencia, all-off                | Base funcional                  |
| `Indicator02` | UART1 menu, 115200            | Deteccion I2C                                           | Escaneo y pruebas HMC/QMC               | Bring-up I2C                    |
| `Indicator03` | UART1 menu, 115200            | Driver HMC5883L / multi-chip en evoluciones posteriores | Lectura ID y XYZ raw                    | Menu con magnetometro           |
| `Indicator04` | UART1 comandos, 921600        | HMC5883L                                                | Protocolo ASCII para Python             | Primera version orientada a GUI |
| `Indicator05` | UART1 menu + comandos, 921600 | HMC5883L                                                | Heading y LED de direccion              | Integracion heading             |
| `Indicator06` | UART1 IT buffered, 921600     | HMC5883L                                                | Prueba de RX buffered con menu/comandos | Menu marcado como problemático  |
| `Indicator07` | UART1 IT buffered, 921600     | Parcial / comandos base                                 | Testbed minimo de comandos              | Simplificacion                  |
| `Indicator08` | UART1 IT buffered, 921600     | HMC5883L                                                | Solo `command_manager()`                | Rama limpia para Python         |
| `Indicator09` | UART1 menu + comandos, 921600 | HMC5883L/QMC5883P                                       | Menu terminal y modo comando integrado  | Referencia integrada UART       |
| `Indicator11` | USB CDC menu                  | QMC5883P                                                | Consola USB, LEDs en PA2/PA3, sin UART2 | Bring-up USB actual             |

---

<a id="sec-3"></a>
## **[3. Evolucion por Version](#indice-3)**

<a id="sec-3-1"></a>
### **[3.1 Indicator01](#indice-3-1)**

`Indicator01` es la primera base estable de la tarjeta.

Capacidades principales:

*   Inicializa HAL, reloj del sistema y BSP local de la tarjeta.
*   Configura `LED1..LED12`, `LED_STATUS` y `LED_POWER`.
*   Usa `UART1` en polling a `115200` baudios.
*   Expone menu interactivo para conmutar LEDs, ejecutar una secuencia y apagar todos los LEDs.

Uso recomendado: punto de partida para validar placa, alimentacion y mapa de LEDs.

<a id="sec-3-2"></a>
### **[3.2 Indicator02](#indice-3-2)**

`Indicator02` extiende `Indicator01` con pruebas de bus I2C.

Capacidades nuevas:

*   Inicializa `I2C1`/SMBus.
*   Mantiene el menu UART1 de LEDs.
*   Anade una opcion de deteccion de magnetometro por I2C.
*   Comprueba candidatos `QMC5883P`, `QMC5883L` y `HMC5883L`.

Uso recomendado: primera prueba de hardware cuando se quiere confirmar si el magnetometro responde y en que direccion I2C.

<a id="sec-3-3"></a>
### **[3.3 Indicator03](#indice-3-3)**

`Indicator03` pasa de escaneo I2C a integracion de driver.

Capacidades nuevas:

*   Integra comandos de menu para detectar magnetometro y leer `XYZ` raw.
*   Introduce estructura de driver por capas: componente, BSP y aplicacion.
*   Se usa como base de validacion para HMC5883L y, en evoluciones documentadas, para autodeteccion HMC5883L/QMC5883P.

Uso recomendado: diagnostico interactivo de magnetometro desde terminal.

<a id="sec-3-4"></a>
### **[3.4 Indicator04](#indice-3-4)**

`Indicator04` cambia el enfoque desde menu humano a protocolo para PC.

Capacidades nuevas:

*   Arranca `UART1` a `921600` baudios.
*   Ejecuta `command_manager()` por defecto.
*   Permite volver a modo terminal con menu interactivo.
*   Incorpora comandos ASCII para LEDs, reset y magnetometro.
*   Anade lectura de heading basico desde magnetometro.

Uso recomendado: primera version util para `PyIndicator` y automatizacion desde scripts.

<a id="sec-3-5"></a>
### **[3.5 Indicator05](#indice-3-5)**

`Indicator05` integra el concepto de heading visual sobre los LEDs frontales.

Capacidades nuevas:

*   Usa `TIM1` para actualizar periodicamente el indicador de heading.
*   Mantiene menu terminal y modo comando.
*   Anade control del indicador de heading por comandos.
*   Permite offset y sentido del anillo de LEDs.

Uso recomendado: pruebas de orientacion visual con magnetometro y LEDs.

<a id="sec-3-6"></a>
### **[3.6 Indicator06](#indice-3-6)**

`Indicator06` prueba la recepcion UART por interrupciones con buffer.

Capacidades nuevas:

*   `UART1` pasa a modo `UART_MODE_IT_BUFFERED`.
*   Mantiene menu y command manager.
*   Conserva heading LED y comandos de magnetometro.

Nota: el propio resumen del firmware indica que el modo menu terminal se comporta mal y necesita revision. Esta version debe tratarse como experimento de transporte serie, no como base estable.

<a id="sec-3-7"></a>
### **[3.7 Indicator07](#indice-3-7)**

`Indicator07` simplifica la aplicacion y prioriza el command manager.

Capacidades principales:

*   Inicializa BSP, I2C y UART1 buffered.
*   Usa `LED_STATUS` como indicacion de actividad de comandos.
*   Ejecuta solo el command manager desde el bucle principal.

Uso recomendado: testbed minimo para depurar comandos serie sin el menu interactivo.

<a id="sec-3-8"></a>
### **[3.8 Indicator08](#indice-3-8)**

`Indicator08` consolida el modo comando con magnetometro.

Capacidades principales:

*   Inicializa magnetometro durante el arranque.
*   Usa `UART1` buffered a `921600`.
*   Ejecuta solo `command_manager()`.
*   Soporta comandos de LED, reset y magnetometro HMC5883L.

Uso recomendado: rama limpia para control automatico desde Python/GUI cuando no se necesita menu.

<a id="sec-3-9"></a>
### **[3.9 Indicator09](#indice-3-9)**

`Indicator09` vuelve a integrar menu terminal y modo comando en una sola imagen.

Capacidades principales:

*   Arranca en modo menu.
*   Permite pasar a modo comando para Python.
*   Mantiene el heading LED periodico.
*   Integra comandos `ReadMagID`, `ReadMag`, `ReadHead`, `HeadLed`, `led` y `reset`.
*   Usa el driver de magnetometro con soporte HMC5883L/QMC5883P en la rama actual.

Uso recomendado: referencia integrada por UART1 para pruebas humanas y automatizadas.

<a id="sec-3-10"></a>
### **[3.10 Indicator11](#indice-3-10)**

`Indicator11` es una rama de bring-up para USB CDC y la variante de tarjeta con QMC5883P discreto.

Capacidades actuales:

*   Inicializa USB CDC con `MX_USB_DEVICE_Init()`.
*   Implementa `gets_usb()` y `puts_usb()` en `USB_DEVICE/App/usbd_cdc_if.c`.
*   Usa menu interactivo por USB CDC, no por UART.
*   Elimina UART2 del firmware.
*   Reasigna `LED2` y `LED3` a `PA2` y `PA3`.
*   Incluye comandos de menu para detectar QMC5883P y leer `XYZ` raw.

Uso recomendado: referencia actual para consola USB CDC en la placa Indicator.

---

<a id="sec-4"></a>
## **[4. Ramas Funcionales](#indice-4)**

La evolucion se puede leer como varias ramas de trabajo:

| Rama                      | Versiones                                   | Objetivo                                            |
| ------------------------- | ------------------------------------------- | --------------------------------------------------- |
| Base LEDs/menu            | `Indicator01`                               | Validar BSP, mapa de LEDs y menu simple.            |
| Bring-up I2C/magnetometro | `Indicator02`, `Indicator03`                | Detectar chip y leer datos raw.                     |
| Protocolo para Python     | `Indicator04`, `Indicator07`, `Indicator08` | Pasar de menu humano a comandos parseables.         |
| Heading visual            | `Indicator05`, `Indicator06`, `Indicator09` | Usar el anillo de LEDs como indicador de direccion. |
| USB CDC                   | `Indicator11`                               | Sustituir consola UART por USB CDC.                 |

---

<a id="sec-5"></a>
## **[5. Versiones de Referencia](#indice-5)**

| Necesidad                              | Version recomendada           |
| -------------------------------------- | ----------------------------- |
| Validar LEDs y placa basica            | `Indicator01`                 |
| Comprobar magnetometro por I2C         | `Indicator02`                 |
| Probar magnetometro desde menu         | `Indicator03`                 |
| Control desde Python por comandos UART | `Indicator08` o `Indicator09` |
| Probar heading con LEDs                | `Indicator09`                 |
| Trabajar por USB CDC                   | `Indicator11`                 |

Pendientes documentales:

*   Actualizar [00 - Sistema STM32F103 Indicator](./00_indicator.md) cuando una version pase a ser la referencia principal.
*   Crear documentos especificos de protocolo si `Indicator09` o `Indicator11` se consolidan como firmware objetivo.
*   Sincronizar esta hoja cuando se creen `Indicator11` o ramas posteriores.

---

<a id="sec-6"></a>
## **[6. Consolidacion hacia Indicator11](#indice-6)**

Esta seccion fija el criterio actual para no tener que actualizar todos los proyectos historicos. A partir de la migracion a USB CDC y de la decision de usar solo QMC5883P, `Indicator11` pasa a ser la base viva de firmware para la tarjeta.

<a id="sec-6-1"></a>
### **[6.1 Premisas actuales](#indice-6-1)**

Las decisiones de arquitectura vigentes son:

*   El magnetometro **HMC5883L deja de ser objetivo**. La tarjeta activa usa `QMC5883P` discreto, direccion I2C `0x2C`, `CHIPID=0x80`.
*   La consola de usuario y control desde PC pasa a ser **USB CDC**.
*   `UART1` deja de ser consola y queda reservado para su proposito original: **bus RS485** (`PA8 = DIR`, `PA9 = TX`, `PA10 = RX`).
*   `UART2` no se usa. En `Indicator11`, `PA2` y `PA3` quedan asignados a `LED2` y `LED3`.
*   `PB6/PB7` siguen siendo `I2C1` para el magnetometro.
*   `PB5/MAG_INT` no aporta funcion para el `QMC5883P` discreto segun la revision de netlist; el estado `DRDY` debe leerse por registro.

<a id="sec-6-2"></a>
### **[6.2 Proyectos obsoletos](#indice-6-2)**

Con esas premisas, la mayor parte de proyectos previos pasan a ser historicos:

| Proyecto      | Estado frente a `Indicator11`                    | Motivo                                                                                                                       |
| ------------- | ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| `Indicator01` | Obsoleto                                         | Menu UART y LEDs basicos ya quedan cubiertos por USB CDC en `Indicator11`.                                                   |
| `Indicator02` | Casi obsoleto                                    | Su valor era el escaneo I2C. `Indicator11` ya detecta QMC5883P, aunque puede heredarse un escaneo generico como diagnostico. |
| `Indicator03` | Obsoleto para la linea actual                    | Orientado a menu UART y driver HMC/multi-chip. HMC5883L ya no se usara.                                                      |
| `Indicator04` | Obsoleto como transporte, util como arquitectura | UART1 y HMC quedan descartados, pero el `command_manager` y el protocolo ASCII son reutilizables.                            |
| `Indicator05` | Parcialmente obsoleto                            | UART/HMC quedan fuera; el heading visual con LEDs sigue siendo valioso.                                                      |
| `Indicator06` | Obsoleto                                         | Experimento de UART buffered con menu marcado como problematico.                                                             |
| `Indicator07` | Obsoleto como rama                               | Testbed minimo de comandos UART; sus ideas quedan mejor integradas en `Indicator11`.                                         |
| `Indicator08` | Obsoleto como transporte, util como referencia   | Rama limpia de `command_manager`, pero sobre UART y HMC.                                                                     |
| `Indicator09` | Referencia para migracion                        | Integra menu, modo comando, heading y heading LED. Debe usarse como fuente de funcionalidades, no como firmware final.       |

Conclusion: no merece mantener al dia todos los proyectos anteriores. Conviene tratarlos como snapshots historicos y concentrar la evolucion en `Indicator11`.

<a id="sec-6-3"></a>
### **[6.3 Funcionalidades a migrar](#indice-6-3)**

Las funcionalidades que si merece portar a `Indicator11` son:

| Funcionalidad                    | Fuente principal                            | Adaptacion necesaria                                                                             |
| -------------------------------- | ------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Modo comando para PC/Python      | `Indicator04`, `indicator08`, `indicator09` | Crear `command_manager_usb()` o adaptar `command_manager()` para usar `gets_usb()`/`puts_usb()`. |
| Comando `led:ID,ACTION`          | `indicator09/Commands/Src/led_command.c`    | Cambiar salida `puts_uart1()` por `puts_usb()` y conservar validacion de ID/accion.              |
| Comandos `ReadMagID` y `ReadMag` | `Indicator11` ya tiene base QMC5883P        | Mantener QMC-only y llevarlos a protocolo parseable ademas del menu.                             |
| Comando `ReadHead`               | `Indicator04`/`indicator09`                 | Reutilizar calculo `atan2f`, validando signos/ejes con QMC5883P.                                 |
| Heading LED ring                 | `Indicator05`/`indicator09`                 | Portar `heading_led.c/h`, sustituyendo salidas UART por USB y usando QMC5883P.                   |
| Selector menu/comando            | `indicator09`                               | Rehacerlo sobre USB CDC. UART1 no debe intervenir.                                               |
| Diagnostico I2C opcional         | `Indicator02`                               | Portar solo escaneo/deteccion util para QMC5883P; no reintroducir dependencia HMC.               |
| RS485 real                       | Nuevo modulo sobre `USART1`                 | Implementar como bus separado, no como consola.                                                  |

Prioridad recomendada:

1.  Command manager por USB.
2.  Comando LED parseable.
3.  Comandos QMC5883P parseables.
4.  `ReadHead` QMC5883P.
5.  Heading LED ring.
6.  RS485 sobre UART1.

<a id="sec-6-4"></a>
### **[6.4 Funcionalidades que no se migran](#indice-6-4)**

No conviene arrastrar a `Indicator11`:

*   Driver HMC5883L como dependencia funcional.
*   Deteccion dual HMC/QMC salvo que se quiera un modo diagnostico historico.
*   Consola por `UART1`.
*   Consola o driver por `UART2`.
*   Experimentos de UART buffered usados solo para resolver la antigua consola.
*   Menus UART antiguos, salvo como referencia de opciones.

La razon es practica: cada una de esas piezas aumenta superficie de mantenimiento y compite con decisiones ya cerradas: QMC5883P, USB CDC y UART1 reservado a RS485.

<a id="sec-6-5"></a>
### **[6.5 Plan recomendado](#indice-6-5)**

`Indicator11` deberia convertirse en la unica rama viva. El plan de consolidacion recomendado es:

1.  Mantener el menu USB actual como modo humano de bring-up.
2.  Anadir un modo comando USB compatible con scripts/PyIndicator.
3.  Migrar `led_command`, `command_manager` y respuestas estructuradas tipo `[TAG,...,END]`.
4.  Extender comandos QMC5883P: `ReadMagID`, `ReadMag`, `ReadHead` y, si hace falta, lectura de estado/registros.
5.  Portar `HeadingLed` y validar eje/sentido/offset con la placa real.
6.  Implementar `USART1`/RS485 como modulo independiente, con control de `rs485_DIR`.
7.  Actualizar `PyIndicator` para hablar con `Indicator11` por USB CDC.

Estado de referencia actual:

| Area                  | Referencia                                            |
| --------------------- | ----------------------------------------------------- |
| Firmware base vivo    | `Indicator11`                                         |
| Magnetometro objetivo | `QMC5883P`                                            |
| Interfaz PC           | USB CDC                                               |
| Bus externo futuro    | RS485 sobre `UART1`                                   |
| Proyectos previos     | Historico y fuente de codigo para migracion selectiva |

---

<a id="sec-7"></a>
## **[7. Arquitectura de Concurrencia para RS485 en Indicator11](#indice-7)**

Con la introducción del bus RS485 sobre `USART1`, surge la necesidad de que `Indicator11` procese tramas de forma asíncrona (como responder a peticiones del maestro `Sensor60` para informar de la tensión de la batería) mientras mantiene activa la interfaz de usuario en la consola USB CDC.

<a id="sec-7-1"></a>
### **[7.1 El Desafío del Bloqueo USB](#indice-7-1)**

El firmware original de `Indicator11` utiliza funciones de consola bloqueantes en el hilo principal. La función `gets_usb()` realiza una espera activa bloqueante en un bucle `while (1)` consultando si hay caracteres en el buffer del puerto COM virtual (VCP). Esto impide que el bucle `main()` procese tramas recibidas por RS485 en segundo plano, a menos que el usuario interactúe con la consola.

<a id="sec-7-2"></a>
### **[7.2 Análisis de Alternativas](#indice-7-2)**

Se han evaluado cuatro arquitecturas de concurrencia posibles para resolver este bloqueo:

#### **Propuesta A: Sistema de Tareas Preentivo mediante FreeRTOS**
*   **Funcionamiento**: Introducir FreeRTOS y dividir la aplicación en tareas con prioridades (`USBTerminalTask`, `RS485Task` y `HeadingLedTask`). Las llamadas bloqueantes se sustituyen por colas (`Queue`) y semáforos del RTOS para poner en reposo a las tareas cuando no hay eventos.
*   **Pros**: Máxima modularidad, separación total de responsabilidades y diseño estándar para sistemas de tiempo real complejos.
*   **Contras**: Elevado riesgo y esfuerzo de desarrollo. Requiere reescribir toda la estructura inicial del firmware, reconfigurar el reloj del sistema de HAL (para liberar SysTick), y agregar las fuentes de FreeRTOS al proyecto, con posibles riesgos de incompatibilidad en el BSP actual.

#### **Propuesta B: Multitarea Cooperativa No Bloqueante (Elegida)**
*   **Funcionamiento**: Rediseñar la lectura de entrada de usuario para hacerla no bloqueante. `gets_usb()` retorna inmediatamente si no hay un carácter listo. El menú y el gestor de comandos se reescriben como máquinas de estado cooperativas. El bucle `main()` se ejecuta continuamente sin bloquearse, despachando la tarea del anillo de LEDs, el lector USB y el procesamiento del bus RS485:
    ```c
    while (1) {
      mode = (mode == 1) ? menu() : command_manager();
      HeadingLed_Task();
      RS485_App_ProcessLoop(); // Procesamiento continuo de tramas RS485
    }
    ```
*   **Pros**: Diseño limpio, desacoplado y robusto sin la sobrecarga ni los riesgos de compilación y compatibilidad de un RTOS en un firmware de este tamaño.
*   **Contras**: Requiere adaptar la lógica humana de entrada del menú para no inundar el terminal de salida.

#### **Propuesta C: Procesamiento en Contexto de Interrupción (ISR)**
*   **Funcionamiento**: Procesar y responder a la trama RS485 directamente dentro del callback de interrupción de recepción de la UART (`HAL_UART_RxCpltCallback`).
*   **Pros**: Muy sencillo; no requiere alterar para nada la consola USB ni el bucle de `main()`.
*   **Contras**: Mala práctica de desarrollo. Ejecutar lecturas del ADC de batería y transmisiones UART en el contexto de una ISR puede generar retardos inaceptables para otras interrupciones del microcontrolador (como la pila USB, que podría perder la enumeración).

#### **Propuesta D: Gancho de Polling ("Hook") en la Espera Activa**
*   **Funcionamiento**: Conservar el `gets_usb()` bloqueante y llamar a la función `RS485_App_ProcessLoop()` directamente dentro de su bucle interno de espera de caracteres de la consola.
*   **Pros**: Esfuerzo de implementación mínimo.
*   **Contras**: Solución poco elegante arquitectónicamente ("cutre") debido al fuerte acoplamiento que introduce entre el driver USB y el driver RS485.

<a id="sec-7-3"></a>
### **[7.3 Alternativa Elegida: Multitarea Cooperativa](#indice-7-3)**

Se decide implementar la **Propuesta B (Multitarea Cooperativa)** para asegurar la modularidad y separación de responsabilidades entre el bus RS485 y el terminal USB, manteniendo el diseño ligero, determinista y seguro de un entorno monohilo monoprocesador.

---

**METADATOS DEL DOCUMENTO**
*   **Ultima actualizacion:** 26/06/2026
*   **Estado:** Documentado el histórico de progresión de firmware y el diseño de la arquitectura de concurrencia
*   **Ambito:** STM32F103 Indicator, firmware `Indicator01` a `Indicator11`

