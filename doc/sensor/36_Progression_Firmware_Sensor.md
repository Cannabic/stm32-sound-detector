<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [36 - Progresión de Firmware y Plan de Portabilidad de AcousticSL](./00_sound_detector.md)

## Objetivo

Portar el ejemplo ST Acoustic_SL a la placa G473-SENSOR en el firmware Sensor30: DOA en tiempo real en el MCU con AcousticSL (GCC-PHAT, 16 kHz), reutilizando la cadena ADC de Sensor01 y el flujo de aplicación del demo (captura continua, AudioProcess, USB Audio, ángulo por USART1).

No es un copiar y pegar del F401 + CCA02M2: se sustituye la capa PDM/USB del shield por TIM3 → ADC → DMA y se integra STM32_AcousticSL_Library con audio_application.c adaptado. ST no publica Acoustic_SL para STM32G4; el port es manual.

Se descartó mantener solo Sensor01 con DOA en PC (PySensor2) y un firmware mínimo sin el flujo completo del demo; el contrato técnico está en Especificaciones.

## Carpetas de firmware en el repo

- Sensor01/: firmware de referencia en la placa G473-SENSOR (ADC multicanal, comandos USB CDC, IMU, DAC, DOA por comandos / PySensor2).
- Sensor20/: versión intermedia del port.
- Sensor30/: desarrollo activo del port del ejemplo ST Acoustic_SL (este plan y el firmware objetivo).
- Sensor10/: proyecto de la Fase 1 (USB Audio IN aislado, validado en hardware; referencia para la Fase 3). No incluye AcousticSL ni ADC de micrófonos.
- PCB_Sensor/: enlace al diseño de placa (bin_pcb/21_Netlists/netlist_review.md).
- MEMSMIC1_V5.9.0/: librería y demo Acoustic_SL (F401 + CCA02M2).

---

## Qué hace realmente el demo Acoustic_SL

El ejemplo ST no es solo “llamar a la librería”. Es un sistema completo:

<div class="compare-two-cols">
<div>
<h5>Demo Acoustic_SL (F401 + CCA02M2)</h5>
<ul>
<li>Micrófonos: 4× MEMS PDM digital.</li>
<li>Captura: BSP CCA02M2, PDM→PCM.</li>
<li>Frecuencia de muestreo: 16 kHz fijo.</li>
<li>USB: USB Audio con streaming.</li>
<li>Ángulo: UART (Nucleo).</li>
<li>DOA en MCU: AcousticSL, cadencia 1 ms.</li>
</ul>
</div>
<div>
<h5>Placa G473-SENSOR</h5>
Sensor01 (referencia actual)
<ul>
<li>Micrófonos: 4× analógicos → ADC1.</li>
<li>Captura: TIM3 → ADC + DMA.</li>
<li>Frecuencia de muestreo: configurable (p. ej. 48–96 kHz).</li>
<li>USB: USB CDC (comandos).</li>
<li>Ángulo: DOA en PC (PySensor2).</li>
<li>DOA en MCU: bajo demanda / host; comandos ADC, FFT, correlación.</li>
</ul>
Sensor30 (objetivo de la portabilidad)
<ul>
<li>Micrófonos: 4× analógicos → ADC1 (igual que Sensor01).</li>
<li>Captura: igual o muy parecida a Sensor01.</li>
<li>Frecuencia de muestreo: 16 kHz fija.</li>
<li>USB: USB Audio como el demo.</li>
<li>Ángulo: USART1 (PA9/PA10).</li>
<li>DOA en MCU: continuo, GCC-PHAT (AcousticSL).</li>
</ul>
</div>
</div>

La parte portable es MEMSMIC1_V5.9.0/Middlewares/ST/STM32_AcousticSL_Library más el esqueleto de audio_application.c. Lo no portable es el BSP CCA02M2, usbd_audio_if, cube_hal_f4, etc.

---

## Por qué es viable en G473

- Mismo núcleo: Cortex-M4 + FPU → CMSIS-DSP (GCC-PHAT).
- CMSIS-DSP ya enlazado en Sensor01.
- Cuatro canales ADC síncronos y buffers adc_ch1…adc_ch4.
- RAM: G473 con más SRAM que F401; medir con AcousticSL_getMemorySize() (GCC + 512 muestras).

---

## Especificaciones

Especificaciones acordadas para Sensor30 (fuente de verdad del port).

1. Cadena de medida (ADC / TIM / DMA). La cadena será igual o muy parecida a la de Sensor01: TIM3 como disparo, ADC1 en modo scan, DMA circular y desintercalado a adc_ch1…adc_ch4 (ver doc/docu/13_Arquitectura_Adquisicion_ADC.md).

2. USB y aplicación. Perfil USB Audio en PA11 (USB_DM) y PA12 (USB_DP). Sensor30 replica el flujo del demo ST: captura continua, AudioProcess, streaming de audio por USB y AcousticSL; no el modelo USB CDC / comandos de Sensor01.

3. Salida del ángulo. El ángulo se enviará por USART1 (PA9 = USART1_TX, PA10 = USART1_RX), con el mismo estilo que el demo (HAL_UART_Transmit en audio_application.c); adaptar com.c y CubeMX al G473.

4. Frecuencia de muestreo. Se fija en 16 kHz, como en Acoustic_SL. Sensor01 permite otras frecuencias por comando; en Sensor30 no.

5. Formato de señal. La librería espera PCM int16 centrado en cero. Antes de cada llamada a AcousticSL_Data_Input hay que restar el offset DC del ADC (~2048 cuentas en reposo).

6. Cadencia. Alimentar AcousticSL cada 1 ms (fs/1000 muestras por canal × 4 canales), con captura continua por callback de audio, no solo bajo comando.

7. Geometría del array. Los 18 cm son la separación entre micrófonos opuestos (diagonales del array en cruz), no el lado del cuadrado. En AcousticSL_Handler_t: M12_distance = M34_distance = 1800 (180,0 mm en décimas de milímetro). Posición angular en placa: MIC1 = 0°; MIC2 = 270°; MIC3 = 180°; MIC4 = 90°. Mapeo ADC (Sensor01/Core/Src/adc.c, netlist): adc_ch1 = MIC1 (PF0); adc_ch2 = MIC2 (PA0); adc_ch3 = MIC3 (PB11); adc_ch4 = MIC4 (PB12). Pares opuestos (18 cm): MIC1–MIC3 (CH1–CH3) y MIC2–MIC4 (CH2–CH4). AcousticSL: M1 = adc_ch1, M2 = adc_ch3, M3 = adc_ch2, M4 = adc_ch4; AcousticSL_Data_Input en orden CH1, CH3, CH2, CH4. Validar en banco un posible desfase o rotación fija del ángulo (doc 15 y doc 28 usan a veces ángulos distintos en MIC2/MIC4).

8. Algoritmo DOA. GCC-PHAT (ACOUSTIC_SL_ALGORITHM_GCCP), samples_to_process = 512. Resolución y umbral del demo hasta completar la calibración (ver Pendiente).

9. Memoria y RTOS. Memoria interna de AcousticSL con malloc tras AcousticSL_getMemorySize(). Sin FreeRTOS: bucle principal e IRQ/EXTI como en el demo F401.

10. Formato UART del ángulo. Igual que el demo: entero ASCII con sprintf, espacios de relleno y retorno de carro (sin protocolo ampliado ni comandos de depuración en UART).

### Entorno de desarrollo

- Toolchain: se mantienen Keil µVision (MDK-ARM) y CMake con GCC (STM32CubeMX).

### Fuera de alcance

- PySensor2 y DOA en host: no intervienen en Sensor30 (la demo ST tampoco).

### Pendiente (tras tener la aplicación en marcha)

- Calibración: ajustar resolution, threshold y umbral VAD / CheckEvent en AcousticSL_Config_t según pruebas con señales reales y niveles del ADC (no MEMS).

Cualquier ítem nuevo se añade en Especificaciones antes de implementar.

---

## Arquitectura Sensor30

Ver especificaciones 1–10. Diagrama de flujo:

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 28, "padding": 10, "useMaxWidth": true}}}%%
flowchart TB
  subgraph placa [Placa G473-SENSOR]
    MIC[MIC1..MIC4 analogicos]
  end

  subgraph captura [Cadena medida tipo Sensor01]
    TIM3[TIM3 disparo]
    ADC1[ADC1 scan 16 kHz]
    DMA[DMA circular]
    BUF[adc_ch1..adc_ch4]
  end

  MIC --> TIM3 --> ADC1 --> DMA --> BUF

  subgraph cada_1ms [AudioProcess cada 1 ms]
    DC[Resta offset DC ~2048]
    PCM[PCM int16 centrado x4]
    DATAIN[AcousticSL_Data_Input CH1 CH3 CH2 CH4]
  end

  BUF --> DC --> PCM --> DATAIN

  PCM --> USB[USB Audio IN PA11 PA12]

  DATAIN -->|dispara EXTI| PROC[AcousticSL_Process GCC-PHAT 512]

  subgraph salida [Salidas]
    UART[USART1 angulo ASCII PA9 PA10]
  end

  PROC --> UART

  subgraph runtime [Ejecucion]
    MAIN[Bucle principal sin FreeRTOS]
    MEM[malloc AcousticSL_getMemorySize]
  end

  MAIN -.-> captura
  MAIN -.-> cada_1ms
  MEM -.-> PROC
```

---

## Plan de implementación

Estrategia en fases: validar USB Audio aislado, reducir Sensor30 a la arquitectura mínima, fusionar el ejemplo USB probado, enlazar AcousticSL y cerrar la cadena ADC + DOA. Referencia de comportamiento: demo Acoustic_SL en MEMSMIC1_V5.9.0 y cadena ADC de Sensor01 (doc 13).

### Fase 1 — Proyecto USB Audio independiente (STM32CubeMX) — COMPLETADA

Estado: terminada (mayo 2026). Proyecto en el repo: Sensor10/.

Objetivo: tener un firmware mínimo que solo demuestre USB Audio Class en el G473 de la placa, sin AcousticSL ni comandos CDC.

Tareas previstas (todas cubiertas en Sensor10):

- Crear un proyecto nuevo desde cero con STM32CubeMX para STM32G473 (MCU y relojes de la placa G473-SENSOR; ver netlist y export CubeMX de Sensor01 como referencia de pines).
- Activar USB Device en modo Audio Class (no CDC): PA11/PA12, descriptor coherente con la placa.
- Configurar audio como en el demo de referencia: 16 kHz, 4 canales, streaming IN (usbd_audio_in de MEMSMIC, no usbd_audio de salida de CubeMX).
- Generar código base (HAL, USB middleware, callbacks y audio_application.c con tono de prueba).
- Compilar con CMake (y proyecto Keil MDK-ARM presente) y flashear (cmake --build --preset Debug --target flash).
- Probar en PC de forma independiente, sin PySensor2.
- Conservar el proyecto en carpeta aparte para la Fase 3 → Sensor10/.

Criterio de salida: USB Audio funciona de extremo a extremo en hardware real antes de tocar la estructura de Sensor30. Cumplido.

#### Implementación relevante en Sensor10

- Middleware USB Audio IN (usbd_audio_in.c/.h) tomado del paquete MEMSMIC; USBD_AUDIO_Init_Microphone_Descriptor() con 16 kHz y 4 canales (sensor_audio_conf.h).
- Corrección PMA en usbd_conf.c: endpoint 0x81 (AUDIO_IN_EP), no 0x01 (Audio OUT que generaba CubeMX); sin ello Windows mostraba Dispositivo de audio USB con error de driver.
- Stream arrancado por el host al grabar (Audio_Record() → Audio_Stream_Start() + TIM6); tono cuadrado de prueba en audio_application.c (sustituirá al ADC en Fase 5).
- Carpeta depurada: sin artefactos build/, sin usbd_audio.c (OUT), .gitignore local.

#### Pruebas realizadas en PC (constancia)

1. Administrador de dispositivos (Windows): el dispositivo aparece como Dispositivo de audio USB sin icono de error (tras corregir PMA).
2. Audacity: selección del dispositivo USB como entrada; frecuencia de proyecto 16 kHz; grabación de varios segundos al pulsar Grabar (el stream ISO no es audible solo por conectar el cable).
3. Primera validación de audio (~1000 Hz): tono agudo al reproducir la grabación (onda cuadrada generada en firmware).
4. Segunda validación (~400 Hz): tras cambiar TONE_FREQUENCY_HZ en audio_application.c, flashear de nuevo y grabar otra pista; tono claramente más grave que la primera → confirma que el flujo MCU → USB → PC es coherente y que la prueba en Audacity se hizo correctamente.
5. Nota: la carpeta Sensor10 queda ligera tras limpiar artefactos temporales de CMake y Keil; reutiliza HAL/CMSIS y Middlewares desde el árbol común del firmware.

Estado actual del plan: Fase 2 y Fase 3 completadas en Sensor30. Siguiente paso: Fase 3.5 (streaming USB Audio de los cuatro micrófonos por ADC, todavía sin AcousticSL).

### Fase 2 — Depurar Sensor30 a arquitectura mínima — COMPLETADA

Objetivo: Sensor30 deja de ser un clon operativo de Sensor01 y pasa a ser el contenedor del port Acoustic_SL, sin perder lo necesario para compilar y enlazar librerías.

Quitar o excluir del build (no borrar referencias útiles en git sin revisar):

- FreeRTOS y capa de comandos USB CDC (command manager, menú, tramas de depuración).
- Periféricos y módulos no usados por las especificaciones: IMU, acelerómetro, DAC, generador de señales, comandos ADC/FFT/XCORR/DOA de Sensor01, PySensor2 en firmware.
- Código de demo ST que no aplica (BSP CCA02M2, PDM).

Mantener y revisar:

- Estructura de proyecto dual (MDK-ARM + CMake/STM32CubeMX) según Entorno de desarrollo.
- Enlaces a CMSIS-DSP ya configurados (grupos TransformFunctions, etc.) y rutas de Middlewares que harán falta para AcousticSL.
- Base HAL, startup, reloj, NVIC, y esqueleto de periféricos que usará la app final (ADC, TIM, DMA, USART1, USB).
- Usar Sensor01 como referencia de la cadena ADC/TIM/DMA si aparece alguna duda.

Dejar main sin RTOS: bucle principal + IRQ/EXTI, alineado con especificación 9.

Criterio de salida: Sensor30 compila con imagen mínima (o casi vacía) y el proyecto no arrastra el modelo Sensor01 de comandos. Cumplido.

### Fase 3 — Incorporar USB Audio del proyecto de prueba a Sensor30 — COMPLETADA

Objetivo: sustituir el stack USB CDC de Sensor30 por el USB Audio validado en la fase 1 (origen: Sensor10/).

- Copiar o adaptar desde Sensor10: usb_device, usbd_desc, usbd_conf, usbd_audio_if, usbd_audio_in, audio_application, sensor_audio_conf.h, configuración de endpoints y descriptores.
- Sustituir usbd_cdc por usbd_audio en Keil y CMake; actualizar interruptores y tamaños de buffer.
- Ajustar CubeMX de Sensor30 (o fusionar .ioc) para que el perfil USB coincida con el proyecto de prueba probado.
- Verificar de nuevo en PC que Sensor30, ya depurado, sigue haciendo streaming USB Audio.

Criterio de salida: mismo comportamiento USB que la fase 1, pero dentro del árbol Sensor30. Cumplido: USB Audio IN probado en Audacity con tono de prueba; el reloj se fijó en 75 MHz para que TIM6 mantenga la cadencia esperada de AudioProcess.

### Fase 3.5 — Streaming USB Audio de los cuatro ADCs

Objetivo: sustituir el tono sintético de prueba de Sensor30 por muestras reales de los cuatro micrófonos analógicos, manteniendo el perfil USB Audio IN ya validado y sin incorporar todavía STM32_AcousticSL_Library.

- Revisar y activar la cadena de captura ya presente en Sensor30: TIM3 como disparo, ADC1 en modo scan, DMA circular y desintercalado a adc_ch1…adc_ch4 (doc 13).
- Fijar la captura a 16 kHz por canal y mantener cuatro canales PCM int16, coherentes con sensor_audio_conf.h y con el descriptor USB Audio.
- Adaptar audio_application para que AudioProcess deje de generar el tono de prueba y entregue al USB muestras de MIC1…MIC4.
- Restar el offset DC del ADC (~2048) y escalar/centrar las muestras a PCM int16 antes de enviarlas por USB.
- Mantener TIM6 como cadencia de servicio de AudioProcess y comprobar que convive correctamente con TIM3/ADC/DMA.
- Verificar en Audacity que aparecen cuatro canales con señal real de micrófono, sin cortes ni distorsión evidente.

Cambios previstos por archivo:

- Sensor30/Core/Src/main.c: activar ADC_Init() en Init_board(), manteniendo el orden DMA → TIM6 → USB → ADC o el orden final que evite arrancar DMA antes de tener reloj/periféricos listos.
- Sensor30/Core/Src/audio_application.c: sustituir la generación de tono por lectura de muestras ADC, formar PCM_Buffer intercalado CH1..CH4 y enviarlo con Send_Audio_to_USB().
- Sensor30/Core/Inc/audio_application.h: actualizar el comentario de fase y añadir prototipos auxiliares solo si audio_application.c los necesita.
- Sensor30/Core/Src/adc.c: confirmar captura continua a 16 kHz, revisar flags half/full y exponer datos de forma cómoda para AudioProcess.
- Sensor30/Core/Inc/adc.h: dejar visibles los buffers/flags que consuma audio_application.c y eliminar dependencias no usadas si estorban.
- Sensor30/Core/Src/tim.c: verificar TIM3 como disparo ADC a 16 kHz y TIM6 como tick de AudioProcess a 1 ms con SYSCLK = 75 MHz.
- Sensor30/Core/Src/dma.c y Sensor30/Core/Src/stm32g4xx_it.c: confirmar IRQ de DMA1_Channel3 para ADC1 y su llamada a HAL_DMA_IRQHandler().
- Sensor30/Core/Inc/sensor_audio_conf.h: mantener AUDIO_IN_CHANNELS = 4 y AUDIO_IN_SAMPLING_FREQUENCY = 16000 como fuente única del formato USB.
- Sensor30/USB_Device/App/usbd_audio_if.c: mantener Audio_Stream_Start/Stop; revisar el cebado inicial para que no dependa del tono sintético.
- Sensor30/MDK-ARM/Sensor.uvprojx y Sensor30/cmake/stm32cubemx/CMakeLists.txt: asegurar que adc.c, dma.c, tim.c y dependencias de muestreo siguen incluidos en ambos builds.

Criterio de salida: Sensor30 hace streaming USB Audio de los cuatro micrófonos reales a 16 kHz, con los cuatro canales visibles en el PC y sin usar todavía AcousticSL.

### Fase 4 — Enlazar STM32_AcousticSL_Library

Objetivo: el proyecto conoce la librería y enlaza sin aún cerrar toda la cadena de micrófonos.

- Añadir al proyecto las fuentes de MEMSMIC1_V5.9.0/Middlewares/ST/STM32_AcousticSL_Library (y AcousticSL.c del demo si aplica).
- Configurar includes y símbolos en MDK-ARM y CMake (mismas rutas relativas que en MEMSMIC1 o enlace al Middleware del paquete).
- Confirmar dependencia CMSIS-DSP: grupos ya presentes (TransformFunctions, etc.); añadir solo lo que falte para GCC-PHAT.
- Reservar memoria con malloc / AcousticSL_getMemorySize() en init de prueba (sin DOA completo aún).
- Compilar y resolver errores de enlace antes de integrar audio_application.

Cambios previstos por partes:

1. Referencia MEMSMIC: comparar Sensor40 con D:\OneDrive\trabajo\09. STMicroelectronics\STM32CubeExpansion_MEMSMIC1_V5.9.0\Projects\STM32F401RE-Nucleo\Demonstration\CCA02M2\Acoustic_SL, especialmente Src/audio_application.c, Inc/audio_application.h, Src/main.c, Src/com.c, Inc/com.h y el proyecto MDK-ARM Ac_SL.uvprojx.
2. Librería AcousticSL: añadir includes y enlace a STM32CubeExpansion_MEMSMIC1_V5.9.0/Middlewares/ST/STM32_AcousticSL_Library, identificando los headers públicos de AcousticSL y los binarios/fuentes necesarios para GCC-PHAT.
3. Sensor40/MDK-ARM/Sensor.uvprojx: crear grupo AcousticSL y añadir rutas de include, librería/objeto AcousticSL y cualquier define requerido por el demo.
4. Sensor40/CMakeLists.txt y Sensor40/cmake/stm32cubemx/CMakeLists.txt: replicar las rutas y dependencias AcousticSL para que CMake y Keil enlacen lo mismo.
5. Sensor40/Core/Inc/stm32g4xx_hal_conf.h: confirmar que siguen habilitados los módulos HAL necesarios para UART, TIM, DMA, ADC y USB; no reintroducir FreeRTOS/CDC.
6. Sensor40/Core/Src/main.c: añadir una inicialización mínima de AcousticSL solo para comprobar AcousticSL_getMemorySize(), reserva de memoria y AcousticSL_Init(), sin procesar todavía audio real.
7. Sensor40/Core/Src/audio_application.c y .h: mantener por ahora el streaming ADC->USB validado; añadir solo stubs o estructura mínima para alojar el handler AcousticSL sin sustituir aún el flujo de audio.
8. Sensor40/Core/Src/stm32g4xx_it.c: revisar si el demo usa EXTI/SW_Task para señalizar AcousticSL_Process() y documentar qué IRQ o mecanismo equivalente se usará en G473.
9. Sensor40/USB_Device/App/usbd_audio_if.c: no cambiar el flujo USB salvo que AcousticSL requiera compartir el mismo PCM; mantener la depuración UART no bloqueante durante las pruebas.
10. Prueba de salida de fase: compilar Sensor40 en Keil y CMake con AcousticSL enlazado y una inicialización mínima ejecutada, sin exigir aún DOA ni sustitución completa de audio_application.

Conclusiones de la comparación inicial con el demo:

- No copiar el demo Acoustic_SL tal cual: usa micrófonos digitales PDM del shield CCA02M2, mientras que Sensor40 ya dispone de captura ADC + DMA + TIM3 y USB Audio IN.
- Reutilizar solo la parte AcousticSL: Audio_Libraries_Init(), AcousticSL_getMemorySize(), AcousticSL_Init(), AcousticSL_setConfig(), AcousticSL_Data_Input() y AcousticSL_Process().
- Añadir al build únicamente STM32_AcousticSL_Library/Src/AcousticSL.c; este archivo incluye internamente libSoundSourceLoc.c y doa_via_block_sparsity.c, por lo que no deben añadirse por separado.
- Mantener la UART1 no bloqueante existente en Sensor40; no copiar com.c/h del demo porque usa USART2 bloqueante a 9600 baud.
- Confirmar en Sensor40 el define ARM_MATH_CM4, las rutas a STM32_AcousticSL_Library/Inc y STM32_AcousticSL_Library/Src, y la dependencia CMSIS-DSP.
- Revisar HAL_CRC_MODULE_ENABLED, ya que el demo habilita el reloj CRC antes de inicializar AcousticSL.
- Evitar ejecutar AcousticSL_Process() dentro de AudioProcess()/TIM6; el demo lo difiere mediante una tarea software, y Sensor40 debe usar un mecanismo equivalente o una bandera procesada fuera de la ISR.

Estado de cierre de Fase 4 en Sensor40:

- AcousticSL queda enlazada en CMake y Keil mediante STM32_AcousticSL_Library/Src/AcousticSL.c, sin añadir por separado libSoundSourceLoc.c ni doa_via_block_sparsity.c.
- CMake queda como build funcional de referencia: compila, flashea, arranca, inicializa AcousticSL y mantiene USB Audio operativo. Keil compila, pero su comportamiento runtime queda pendiente de validación fina.
- HAL_CRC_MODULE_ENABLED está activo y se añadieron stm32g4xx_hal_crc.c y stm32g4xx_hal_crc_ex.c.
- La inicialización mínima validada incluye AcousticSL_getMemorySize(), reserva con malloc, AcousticSL_Init() y AcousticSL_setConfig() con resolution = 10 y threshold = 24. Esta llamada a AcousticSL_setConfig() es necesaria: sin ella AcousticSL_Process() se quedó bloqueado en la primera prueba.
- La prueba en hardware confirmó mem=27088, arranque correcto por UART y streaming USB Audio funcionando de forma equivalente a Sensor30.
- Además, Sensor40 contiene un avance experimental de Fase 5: AcousticSL_Data_Input() recibe PCM real en orden CH1, CH3, CH2, CH4 y AcousticSL_Process() se ejecuta fuera de TIM6 con decimación y protección de concurrencia. Esto se conserva como base para Sensor50.

Criterio de salida: AcousticSL_Init enlazado; binario listo para recibir audio_application.

### Fase 5 — Cadena de captura y audio_application

Objetivo: cerrar el flujo de especificaciones 1, 4–6 y 10 (ADC continuo, 1 ms, PCM, DOA).

Arquitectura común desde Sensor50:

- A partir de Sensor50, todas las variantes comparten la misma base de procesamiento: captura local con ADC/TIM/DMA, conversión a PCM multicanal, entrega de muestras a AcousticSL_Data_Input() y ejecución de AcousticSL_Process() fuera de la ISR desde el bucle principal.
- La tarea foreground Audio_AcousticSL_ProcessTask() actúa como equivalente práctico del SW_Task del demo ST, evitando ejecutar AcousticSL_Process() dentro de interrupciones o callbacks sensibles.
- Los contadores de estado, errores, no_audio, skip, process y ciclos DWT se mantienen alrededor de AcousticSL para poder evaluar carga, estabilidad y respuesta angular.
- Lo que cambia entre Sensor50, Sensor51, Sensor52, Sensor53 y Sensor54 no es la cadena DOA principal, sino la forma de arrancarla, controlarla y presentar la información.
- Sensor50 conserva el modo mixto USB Audio + DOA; Sensor51 separa el procesamiento local del host USB; Sensor52 añade control por UART1; Sensor53 mueve el control a USB CDC COM; Sensor54 cambia la presentación a una pantalla fija ANSI sin alterar la arquitectura de cálculo.

- Usar la cadena ADC/TIM/DMA ya validada en la Fase 3.5 como entrada real de audio multicanal.
- Crear audio_application.c / .h inspirado en Acoustic_SL (MEMSMIC1): sustituir CCA02M2_AUDIO_IN_* por callback HAL_ADC (Half/Complete) o equivalente.
- Cada 1 ms en AudioProcess: restar offset DC (~2048), formar PCM int16 × 4, llamar AcousticSL_Data_Input (orden CH1, CH3, CH2, CH4 según especificación 7).
- Configurar AcousticSL_Handler: channel_number = 4, GCCP, fs = 16000, samples_to_process = 512, M12_distance = M34_distance = 1800.
- Implementar SW_Task / EXTI como el demo: AcousticSL_Process y envío del ángulo por USART1 (especificación 3 y 10).
- En paralelo, alimentar el buffer que consume usbd_audio_if para streaming USB (mismo PCM que entra a la librería o copia coherente).

Plan de trabajo incremental en Sensor50:

1. Base de partida: compilar y flashear Sensor50 con CMake, confirmar por UART que conserva el estado de cierre de Sensor40 ([ACSL] init ok, USB Audio operativo y logs acsl_ready/acsl_proc).
2. Limpieza de modo experimental: ordenar las macros ACOUSTIC_SL_ENABLE_DATA_INPUT, ACOUSTIC_SL_ENABLE_PROCESS y ACOUSTIC_SL_PROCESS_READY_DECIMATION para que sean configuración explícita de Fase 5, no parches temporales.
3. Medición de carga: medir duración de AcousticSL_Process() con DWT o contador equivalente, dejando trazas compactas de tiempo máximo/medio y sin imprimir desde zonas sensibles.
4. Estabilización de procesamiento: probar decimaciones 1/16, 1/8, 1/4 y finalmente 1/1 si es viable, verificando que el USB Audio no se corta y que Data_Input() no toca el handler mientras Process() trabaja.
5. Salida de ángulo por UART: definir un formato estable y de baja frecuencia para angle, process, ready, skip, no_audio y errores, usando la UART1 no bloqueante.
6. Limpieza de concurrencia: consolidar la tarea foreground (Audio_AcousticSL_ProcessTask) como equivalente al SW_Task del demo, sin añadir EXTI artificial salvo que sea necesario.
7. Validación física: probar fuente sonora en posiciones conocidas, revisar si el mapeo CH1, CH3, CH2, CH4 necesita rotación/inversión y documentar la corrección.
8. Criterio de cierre de Fase 5: USB Audio y DOA activos simultáneamente durante varios minutos, sin cuelgues, con ángulo razonable por UART y código sin logs de depuración excesivos.

Parámetros de depuración de Sensor50:

- [AUDIO] init: fs=... ch=... pcm_per_ms=... adc_frames=...: resume la configuración de audio. fs es la frecuencia de muestreo, ch el número de canales, pcm_per_ms las muestras PCM que se envían por USB cada milisegundo y adc_frames la capacidad del bloque/circular ADC medida en tramas multicanal.
- [ACSL] init ok: mem=... fs=... ch=... samples=... res=... thr=...: confirma que AcousticSL se inicializó. mem es la memoria interna reservada para la librería, samples el tamaño de bloque que procesa AcousticSL, res la resolución configurada y thr el umbral de detección.
- [AUDIO] start #N flags H=... C=...: indica que el host USB ha pedido empezar la captura. #N cuenta arranques de stream; H y C son los flags de DMA ADC half/complete en ese instante, que normalmente se limpian al arrancar.
- [AUDIO] stop #N process=... usb_ok=... usb_err=... no_adc=... tim6_err=...: resumen al parar la grabación. process cuenta llamadas a AudioProcess() durante ese stream (aprox. milisegundos de grabación), usb_ok envíos USB aceptados, usb_err envíos USB rechazados, no_adc milisegundos en los que no había datos ADC disponibles justo al formar el bloque, y tim6_err errores al arrancar TIM6.
- En el mismo [AUDIO] stop, acsl_ready cuenta cuántas veces AcousticSL_Data_Input() indicó que había bloque listo para procesar; acsl_proc cuenta ejecuciones reales de AcousticSL_Process(); acsl_skip cuenta entradas no entregadas a Data_Input() porque AcousticSL_Process() estaba trabajando y se protegió el handler con acoustic_sl_processing.
- cycles min/avg/max mide con DWT los ciclos de CPU consumidos por AcousticSL_Process(). Con SYSCLK = 75 MHz, por ejemplo, 675000 ciclos son aproximadamente 9 ms. Estos valores ayudan a estimar carga y picos de ejecución.
- [ACSL] angle=... process=... req=... no_audio=... cycles last=... avg=... max=...: log periódico de AcousticSL. angle es el ángulo devuelto por la librería, process el contador acumulado de AcousticSL_Process(), req las solicitudes de procesado generadas tras Data_Input(), no_audio las veces que AcousticSL devolvió ACOUSTIC_SL_NO_AUDIO_DETECTED, y cycles last/avg/max los ciclos de la última ejecución, media acumulada y máximo acumulado.
- Los contadores de audio (process, usb_ok, usb_err, no_adc) se reinician al empezar cada stream. Los contadores AcousticSL (acsl_ready, acsl_proc, acsl_skip, req, no_audio y ciclos) son acumulados desde Audio_Application_Init() salvo que se reinicie la placa.

Estado de pruebas de carga en Sensor50:

- Se añadió medición DWT de AcousticSL_Process() en audio_application.c, registrando ciclos min/avg/max en los logs UART.
- Con SYSCLK = 100 MHz la placa enumeró y la grabación arrancó, pero el audio grabado resultó irreconocible. Queda pendiente revisar por qué el cambio de frecuencia altera la cadena ADC/TIM/USB aunque el USB siga detectándose.
- Se volvió a SYSCLK = 75 MHz, que recupera audio reconocible.
- Con 75 MHz, ACOUSTIC_SL_PROCESS_READY_DECIMATION = 8U funcionó con audio correcto y sin errores USB/TIM6.
- Con 75 MHz, ACOUSTIC_SL_PROCESS_READY_DECIMATION = 4U funcionó con audio correcto. Ejemplo UART: usb_err=0, tim6_err=0, acsl_ready=799, acsl_proc=199, acsl_skip=1332, cycles avg=509118, cycles max=678661.
- Con 75 MHz, ACOUSTIC_SL_PROCESS_READY_DECIMATION = 2U funcionó con audio correcto. Ejemplo UART: usb_err=0, tim6_err=0, acsl_ready=481, acsl_proc=240, acsl_skip=1501, cycles avg=477853, cycles max=678971.
- Con 75 MHz, ACOUSTIC_SL_PROCESS_READY_DECIMATION = 1U funcionó con audio correcto. Ejemplo UART: usb_err=0, tim6_err=0, acsl_ready=387, acsl_proc=386, acsl_skip=2362, cycles avg=468228, cycles max=678587.
- Tras comparar carga y margen, se dejó ACOUSTIC_SL_PROCESS_READY_DECIMATION = 2U como configuración prudente para prueba larga.
- Prueba larga con 75 MHz y decimación 2U: más de dos minutos de grabación en Audacity con audio correcto. Resultado UART: process=139489, usb_ok=139488, usb_err=0, no_adc=21, tim6_err=0, acsl_ready=3965, acsl_proc=1982, acsl_skip=12563, cycles min=23046, cycles avg=483545, cycles max=679232.
- Test adicional de Sensor50 con 75 MHz y decimación 2U, capturado por UART:

```text
SysClock: 75000000 Hz
FW STM32G473-SENSOR v0.5 (build May 22 2026 00:39:42)
[UART] async send-and-forget test
[AUDIO] init: fs=16000 ch=4 pcm_per_ms=64 adc_frames=1024
...
[ACSL] angle=45 process=896 req=896 no_audio=10 cycles last=675986 avg=548160 max=679277
[ACSL] angle=45 process=912 req=912 no_audio=10 cycles last=25185 avg=547547 max=679277
[AUDIO] stop #2 process=65230 usb_ok=65229 usb_err=0 no_adc=14 tim6_err=0 acsl_ready=1831 acsl_proc=915 acsl_skip=6604 cycles min=22598 avg=547212 max=679277
```

- Configuración provisional validada: 75 MHz y decimación 2U, manteniendo la protección de concurrencia acoustic_sl_processing. La decimación 1U también funcionó en prueba corta, pero 2U queda como punto de partida más prudente para las siguientes pruebas.

Criterio de salida: con señal acústica en los micrófonos, ángulo por serie y audio USB activos a la vez.

### Fase 5.1 — DOA autónomo sin depender del host USB

Objetivo: crear una nueva versión posterior a Sensor50 en modo DOA autónomo explícito. Sensor51 desactiva el streaming USB Audio y hace que la captura ADC y AcousticSL funcionen desde el arranque, sin depender de que el PC abra una grabación por USB. Esta fase busca acercar el comportamiento al demo original de ST como aplicación de localización sonora por UART.

Motivación:

- En Sensor50, stream_active se activa desde el flujo USB Audio (Audio_Stream_Start()), y AudioProcess() retorna inmediatamente si stream_active == 0.
- Esto significa que AcousticSL solo recibe audio cuando Audacity, Windows u otra aplicación abre el micrófono USB.
- La demo de ST también puede enviar audio por USB, pero la cadena de localización está planteada como una función de la aplicación y no como algo necesariamente gobernado por el host USB. Para Sensor51 se prioriza el modo autónomo del producto real frente al modo mixto USB + DOA.

Cambios previstos por partes:

1. Crear una nueva carpeta de proyecto Sensor51, copiando Sensor50 como base validada.
2. Separar el concepto de captura/procesado local del concepto de streaming USB: por ejemplo, introducir un estado audio_processing_active o doa_active, independiente de stream_active.
3. Arrancar TIM6 y la cadena ADC/PCM/AcousticSL desde la aplicación al iniciar la placa, no solo desde Audio_Stream_Start().
4. Desactivar o ignorar explícitamente el streaming USB Audio mediante una macro de configuración (AUDIO_USB_STREAMING_ENABLED = 0U).
5. No inicializar USB Audio en main.c cuando el modo autónomo está activo.
6. Mantener los callbacks USB como rutas inofensivas si se recompila con USB activo en el futuro, pero sin que controlen TIM6 ni AcousticSL en Sensor51.
7. Probar el escenario principal: placa recién flasheada/arrancada, sin Audacity abierta, con ángulo por UART y actividad continua de AcousticSL.

Plan incremental en Sensor51:

1. Validar base sin cambios: compilar y flashear Sensor51 tal como está, confirmando que se comporta igual que Sensor50 (75 MHz, decimación 2U) antes de cambiar el modo de operación.
2. Separar estados internos: conservar stream_active como indicador exclusivo de streaming USB y añadir un estado local, por ejemplo audio_processing_active o doa_active, para indicar que la cadena ADC/PCM/AcousticSL debe seguir viva aunque no haya host USB grabando.
3. Arrancar procesamiento local desde la aplicación: iniciar TIM6 y la ruta ADC/PCM/AcousticSL al arrancar la placa, no solo desde Audio_Stream_Start().
4. Reorganizar AudioProcess(): formar PCM y llamar a AcousticSL_Data_Input() siempre que el procesamiento local esté activo.
5. Desactivar el modo USB Audio en Sensor51: no llamar a MX_USB_Device_Init() y compilar los callbacks USB como no operativos mediante AUDIO_USB_STREAMING_ENABLED = 0U.
6. Actualizar depuración UART: dejar trazas claras de modo autónomo ([USB] audio streaming disabled, processing=1) y de progreso AcousticSL (angle, acsl_ready, acsl_proc, cycles).
7. Prueba principal: al arrancar la placa debe aparecer actividad de AcousticSL y ángulo por UART sin iniciar grabación USB ni abrir Audacity.

Criterio de salida: AcousticSL calcula y reporta ángulo por UART desde el arranque, sin necesidad de iniciar una grabación USB. Sensor51 queda definido como variante autónoma; el streaming USB validado se conserva en Sensor50.

### Fase 5.2 — Menú de control por UART1

Objetivo: crear Sensor52 como una evolución pequeña de Sensor51, manteniendo el modo DOA autónomo pero añadiendo un menú mínimo por UART1 para iniciar, detener y consultar el estado de las pruebas sin depender de Audacity ni de USB Audio.

Estado de Sensor52:

- Se mantiene AUDIO_USB_STREAMING_ENABLED = 0U; USB Audio sigue desactivado explícitamente.
- La placa arranca en modo autónomo, inicializa AcousticSL y comienza a procesar desde el arranque.
- Se volvió a la UART1 normal (UART1_Init, puts_uart1) y se actualizó la versión de consola a v0.52.
- Se añadió un menú no bloqueante en Core/Src/menu.c, con comandos de una tecla: mostrar ayuda, iniciar DOA, parar DOA, consultar estado y limpiar terminal.
- Para permitir el menú se añadieron funciones de control en audio_application: Audio_Processing_Start(), Audio_Processing_Stop() y salida compacta de estado.

Criterio de salida: la prueba DOA puede detenerse y reanudarse desde el terminal UART1 sin bloquear el bucle principal ni colgar AcousticSL. Esta fase queda como paso de transición antes de mover la interfaz de usuario al USB CDC.

### Fase 5.3 — USB CDC COM como consola de control

Objetivo: crear Sensor53 a partir de Sensor52, sustituyendo la interfaz USB Audio por un dispositivo USB CDC COM similar al usado en Sensor01, y mover el menú de control desde UART1 al puerto COM USB. El objetivo funcional es que el producto tenga una consola USB propia para controlar las pruebas DOA, mientras la UART1 queda como canal de depuración auxiliar o de respaldo.

Motivación:

- En Sensor51/Sensor52, el producto ya no necesita que el PC lo vea como micrófono USB Audio porque la localización sonora es autónoma.
- Para controlar pruebas desde PC resulta más natural exponer un puerto serie USB CDC COM que reutilice el estilo de menú de Sensor01.
- El USB CDC debe ser solo una consola de control: no debe gobernar la captura ADC ni condicionar el procesamiento AcousticSL salvo por comandos explícitos del menú.
- Mover el menú al USB libera UART1 para depuración de bajo nivel, logs temporales o pruebas con ST-LINK VCP si conviene.

Plan incremental en Sensor53:

1. Crear la carpeta Sensor53 copiando Sensor52 como base validada.
2. Sustituir la pila USB Audio por USB CDC: reemplazar clase AUDIO, descriptores y callbacks por la configuración CDC equivalente de Sensor01.
3. Mantener desactivado el streaming de audio: eliminar o aislar las dependencias de usbd_audio_if.c, usbd_audio_in.c y sensor_audio_conf.h que ya no sean necesarias para el modo CDC.
4. Añadir las fuentes e includes CDC al CMake y al proyecto Keil, siguiendo la estructura de Sensor01 (usb_device, usbd_cdc_if, clase CDC y configuración de endpoint).
5. Adaptar menu.c para usar salida/entrada USB CDC en lugar de UART1. El menú debe seguir siendo no bloqueante para no parar Audio_AcousticSL_ProcessTask().
6. Mantener UART1 inicialmente para mensajes críticos de arranque (SysClock, versión, errores de init) hasta confirmar que USB CDC enumera bien en Windows.
7. Definir claramente el reparto de canales: USB CDC para comandos de usuario y UART1 para depuración opcional.
8. Probar enumeración en Windows como puerto COM, apertura con terminal serie, comando de parada, comando de arranque y consulta de estado.
9. Revisar que al abrir/cerrar el COM USB no se reinicia ni se detiene la cadena ADC/AcousticSL, salvo que se envíe un comando explícito.

Criterio de salida: Sensor53 enumera como USB CDC COM, muestra el menú por el puerto COM USB, permite iniciar/parar/consultar la prueba DOA desde ese puerto, y AcousticSL sigue funcionando de forma autónoma sin depender del estado del host USB.

### Fase 5.4 — Menú permanente por USB CDC

Objetivo: crear Sensor54 a partir de Sensor53 para probar una consola de usuario de tipo pantalla fija, inspirada en Sensor00/Src/printout.c. En lugar de emitir logs lineales que desplazan la consola, el firmware usa secuencias ANSI para posicionar el cursor y actualizar campos en ubicaciones fijas.

Motivación:

- Sensor53 deja validada la base funcional: USB CDC COM, menú tradicional por USB y DOA autónomo.
- Para una aplicación de prueba interactiva puede ser más cómodo tener una pantalla estable con estado, comandos y valores actualizados en sitio.
- Esta variante se mantiene separada para poder volver a Sensor53 si el terminal no interpreta bien las secuencias ANSI o si el menú fijo interfiere con la depuración.

Estado inicial de Sensor54:

- Se copió Sensor53 como base.
- Se añadió una primera pantalla fija en Core/Src/menu.c, usando secuencias como ESC[2J, ESC[H, ESC[row;colf y ESC[K.
- El menú se muestra por USB CDC COM y mantiene campos fijos para canal de consola, estado de DOA, tick y comandos.
- Se desactivó temporalmente el arranque automático de Audio_Processing_Start() para centrarse en validar el menú.
- Se añadió un retardo tras MX_USB_Device_Init() para dar tiempo a abrir PuTTY antes de dibujar la pantalla.
- La prueba visual se validó en PuTTY. En la terminal integrada de Cursor/miniterm las secuencias ANSI no se interpretan igual y pueden aparecer como caracteres de escape.

Estado validado de Sensor54:

- Se añadió Audio_Processing_Status_t y Audio_Processing_GetStatus() para que audio_application.c exponga el estado interno sin imprimir logs lineales.
- El menú fijo ya muestra datos reales de la cadena AcousticSL: estado RUNNING/STOPPED, Ready, ángulo válido, contadores no_audio, process, skip y ciclos last/avg/max.
- Los comandos s y x del menú arrancan y paran Audio_Processing_Start() / Audio_Processing_Stop() desde la pantalla USB CDC.
- Se silenciaron los mensajes lineales de Audio_Processing_Start(), Audio_Processing_Stop() y el log periódico [ACSL] angle=... para no romper la pantalla fija.
- Se restauró Audio_AcousticSL_ProcessTask() en el bucle principal; sin esta llamada el estado pasaba a RUNNING, pero AcousticSL_Process() no se ejecutaba y los contadores quedaban a cero.
- Prueba funcional: al pulsar s, los campos de proceso, ciclos y ángulo empiezan a actualizarse en el menú. Con una orientación física se observó un ángulo estable alrededor de 135°; tras girar la caja de micrófonos 90° con una pieza impresa en 3D como referencia, el ángulo pasó aproximadamente a 225°. Esto indica una respuesta relativa coherente de la cadena DOA, aunque se observan saltos ocasionales atribuibles a ruido, ecos o condiciones acústicas.

Criterio de salida provisional: Sensor54 enumera como USB CDC COM, muestra correctamente en PuTTY una pantalla fija básica, permite iniciar/parar DOA desde el menú y presenta en tiempo real los contadores y ángulo de AcousticSL. Queda pendiente mejorar el formato, añadir campos de diagnóstico/calibración y estudiar la estabilidad de la estimación angular.

Mejoras posibles para Sensor54 o versiones posteriores:

1. Mejorar el formato visual del menú: reordenar bloques, añadir unidades, separar mejor sistema/audio/AcousticSL/timing y destacar claramente RUNNING / STOPPED.
2. Añadir campos de diagnóstico adicionales: acsl_ready, acsl_request, acsl_error, timer_running, pending, processing, último error y tiempo desde la última actualización de ángulo.
3. Añadir una estimación de carga CPU de AcousticSL: calcular el porcentaje aproximado de CPU consumido por AcousticSL_Process(), preferiblemente sobre una ventana temporal reciente de 1 a 5 segundos, para poder comparar configuraciones de decimación y otros parámetros de procesado sin que la media acumulada desde el arranque oculte cambios recientes.
4. Añadir un comando de reset de contadores (z, 0 u otro): poner a cero process, no_audio, skip, ciclos y estadísticas para empezar cada prueba desde un estado limpio.
5. Añadir estadísticas de ángulo: último valor válido, media simple, mínimo, máximo, dispersión aproximada y contador de saltos bruscos.
6. Añadir un modo de calibración manual: introducir o seleccionar el ángulo real esperado, comparar con el estimado y calcular un offset provisional.
7. Añadir una tabla de prueba manual por orientación: registrar medidas para 0/45/90/135/180/225/270/315 grados y detectar offset fijo, inversión o rotación de referencia.
8. Mejorar el refresco de pantalla: hacer configurable el periodo de actualización, evitar repintar campos que no cambian y mantener un comando r para redibujar la pantalla completa.
9. Sustituir el campo Uptime s por fecha y hora RTC: añadir un comando del menú para introducir fecha/hora, mantener el reloj interno y mostrar la hora real de la prueba en lugar del tiempo desde arranque.
10. Añadir opción de selección de algoritmo DOA desde el menú: permitir cambiar entre GCC-PHAT y otros algoritmos disponibles en STM32_AcousticSL_Library, reinicializando AcousticSL de forma controlada y mostrando en pantalla el algoritmo activo.
11. Añadir un criterio de señal mínima antes de mostrar resultados: buscar una solución para que el menú no presente ángulos como válidos cuando la intensidad de sonido sea muy baja, usando VAD, umbral RMS, umbral de AcousticSL o una métrica de confianza equivalente.
12. Añadir un modo silencioso/debug: alternar entre pantalla fija ANSI y logs lineales tradicionales para depuración.
13. Revisar estabilidad acústica: documentar comportamiento ante ruido, ecos, distancia de la fuente, tipo de señal y condiciones de la sala.

### Fase 6 — Pruebas funcionales y calibración

- Prueba con tono o sirena; monitor serie del ángulo (formato demo, especificación 10).
- Comprobar estabilidad del stream USB bajo carga continua.
- Validar convención de ángulo y mapeo M1…M4 (posible offset o rotación fija; especificación 7).
- Pendiente: calibrar resolution, threshold y VAD / CheckEvent (sección Pendiente de Especificaciones).

### Resumen de dependencias entre fases

```text
Fase 1 [HECHA: Sensor10] → Fase 2 [HECHA: limpieza Sensor30] → Fase 3 [HECHA: USB de Sensor10 en Sensor30]
                              ↓
                         Fase 3.5 (streaming ADC x4 por USB Audio)
                              ↓
                         Fase 4 (AcousticSL link)
                              ↓
                         Fase 5 (ADC + audio_application + UART)
                              ↓
                         Fase 5.1 (DOA autónomo sin host USB)
                              ↓
                         Fase 5.2 (menú de control por UART1)
                              ↓
                         Fase 5.3 (USB CDC COM + menú por USB)
                              ↓
                         Fase 5.4 (menú permanente ANSI por USB CDC)
                              ↓
                         Fase 6 (pruebas y calibración)
```

Las fases 4 y 5 pueden solaparse en parte una vez USB y la captura real estén estables; no integrar DOA completo antes de que USB Audio y el streaming de los cuatro ADCs estén verificados (fases 1, 3 y 3.5).

---

## Correspondencia de versiones

- Sensor01: firmware original de referencia de la placa, con ADC, comandos y DOA en PC. No es una fase nueva del port.
- Sensor10: Fase 1. USB Audio IN aislado con tono de prueba.
- Sensor20: versión intermedia de pruebas de tonos por canal; no corresponde a una fase principal cerrada.
- Sensor30: Fases 2, 3 y 3.5. USB Audio y streaming de los cuatro ADC reales, todavía sin AcousticSL.
- Sensor40: Fase 4. Enlace e inicialización de AcousticSL sobre la base de Sensor30, con primeros avances experimentales de Fase 5.
- Sensor50: Fase 5. AcousticSL con PCM real, Data_Input, Process, DWT, UART, decimación 2U y prueba larga validada.
- Sensor51: Fase 5.1. Variante autónoma: DOA por UART desde el arranque, con USB Audio desactivado explícitamente.
- Sensor52: Fase 5.2. Variante autónoma con menú no bloqueante por UART1 para iniciar, detener y consultar la prueba DOA.
- Sensor53: Fase 5.3. Sustituye USB Audio por USB CDC COM y mueve el menú de control tradicional al puerto COM USB.
- Sensor54: Fase 5.4. Variante experimental con menú permanente ANSI por USB CDC, validada visualmente en PuTTY y con DOA parado al arranque para trabajar la interfaz.

---

## Referencias

- Fase 1 (completada): Sensor10/ — USB Audio IN 16 kHz, 4 ch, tono de prueba, CMake + MDK-ARM.
- Demo: MEMSMIC1_V5.9.0/Projects/STM32F401RE-Nucleo/Demonstration/CCA02M2/Acoustic_SL/
- Hardware: PCB_Sensor/bin_pcb/21_Netlists/netlist_review.md
- ADC / DMA: doc/docu/13_Arquitectura_Adquisicion_ADC.md
- Geometría DOA / TDOA: doc/docu/15_Localizacion_Sonora_DOA_TDOA.md
- Pestañas DOA Python (pares 1–3 y 2–4): doc/docu/28_Python_DOA_Tab.md
