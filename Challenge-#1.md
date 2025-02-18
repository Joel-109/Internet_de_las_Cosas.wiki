# Resumen General

# Motivación

Los incendios forestales son un factor altamente riesgoso en Chía, Cundinamarca. Según [1] existen 5011.10 ha de coberturas vegetales que se encuentran en alto susceptibilidad con respecto a los incendios forestales. En este sentido, el diseño de una solución que permita una automatización en la detección de incendios forestales, puede ser una gran oportunidad de impacto en el municipio, logrando conservar la biodiversidad del territorio e incluso comunidades que estén cercanas a dichas zonas vegetales.

# Justificación

La generación de un sistema de detección de alarma, que tenga la capacidad de capturar fenómenos relacionados al fuego (como la temperatura, el humo y la flama), puede ser crucial para salvaguardar las comunidades cercanas a coberturas vegetales y reducir el tiempo de proceder del equipo de bomberos, para extinguir el fuego. De este modo, la solución planteada en este informe es pertinente debido a que posee un sistema de adquisición de información a través de sensores, un apartado de procesamiento donde se tomarán desiciones a partir de los datos captados, y finalmente unos dispositivos actuadores, que brindarán información tanto del estado continuo de la cobertura vegetal, como alerta de peligro frente a un incendio forestal.

# Estructura de la Documentación

1. [Solución Propuesta](#solución-propuesta)  
   1.1. [Restricciones de Diseño](#restricciones-de-diseño)  
   1.2. [Arquitectura Propuesta](#arquitectura-propuesta)  
   1.3. [Desarrollo Teórico Modular](#desarrollo-teórico-modular)  
2. [Configuración Experimental](#configuración-experimental)  
   2.1. [Resultados y Análisis](#resultados-y-análisis)  
5. [Referencias](#referencias)  
6. [Anexos](#anexos)  
7. [Video](#video)  


# Solución Propuesta

## Restricciones de Diseño

Para garantizar la efectividad y durabilidad del sistema en un entorno de bosque, se han considerado varios criterios de diseño. Inicialmente, se pensó en instalar los sensores en los árboles, sin embargo, debido a la flamabilidad de la madera, se ha optado por utilizar postes de concreto como soporte. Esto permitirá que los sensores permanezcan intactos sobre un material con propiedades aislantes y que no sufran de fluctuaciones bruscas de temperatura para no afectar las lecturas. 

El sistema está basado en el microcontrolador Arduino Uno R3 y emplea sensores del kit Sunfounder: un sensor de llama, un sensor de gas (MQ-2) y un sensor de temperatura DS18B20. Para la alerta en tiempo real, se incorporan un buzzer, un módulo LED RGB y una pantalla LCD que proporcionarán señales visuales y sonoras al detectar un posible incendio.

## Arquitectura Propuesta

El sistema IoT consta de los siguientes módulos principales:

* Módulo de Sensores: Compuesto por sensores de temperatura (DS180b120), gas(MQ-2) y llama, encargados de monitorear las condiciones ambientales, donde el sensor de flama transimitrá información en forma de señal digital, el sensor de gas señales análogas y el sensor de temperatura transmitirá datos usando el protocolo OneWire.

- **Módulo de Procesamiento:**
Consiste en la etapa de recepción, procesamiento y toma de desiciones a partir de los datos adquiridos. En este sentido, el Hardware del modulo corresponderá a un Arduino UNO, que recibirá señales tanto digitales como análogas en sus distintos puertos. Por otra parte, el software que correrá dentro del Arduino UNO será un programa que, a partir de los datos brindados por los sensores, actuará enviando información al display LCD por I2C o enviando señales digitales para activar los actuadores.

* Módulo de Actuadores: Incluye un buzzer, un módulo LED RGB y una pantalla LED para alertar en caso de presencia de un incendio. De esta forma, el display LCD 16x2 IC2 recibirá los datos de temperatura y gas, imprimiendolos en pantalla; el LED RGB obtendrá distintos valores que dependen de las señales de alerta, cambiando de color; y el buzzer comenzará a sonar cuando en definitiva se active la señal de alerta de incendio forestal.

![Diagrama de arquitectura del sistema IoT](https://github.com/Joel-109/Internet_de_las_Cosas/blob/main/Diagrama%20aarquitectura.jpg)

### Desarrollo Teórico Modular

Cada módulo del sistema está diseñado para garantizar la detección y notificación de incendios de manera efectiva:

* Sensado: Los sensores capturan datos en tiempo real y los envían al Arduino.

* Procesamiento: Se establecen umbrales para la activación de alarmas, considerando aumentos súbitos de temperatura y la presencia de gases y llamas.

* Alerta: Cuando los valores superan los límites establecidos, los actuadores se activan para alertar al personal encargado.

### Configuración Experimental

En lo que concierne a la configuración Experimental, se utilizaron los siguientes materiales:

| Número     | Material | Propósito |
|------------|-----------|---------------|
| 1 | Arduino UNO   | Hardware utilizado para la recepción de datos de sensores, procesamiento y envío de información o señales a actuadores. |
| 2 | DS18B20 | Capturar la temperatura del ambiente. |
| 3 | MQ-2  | Detectar gases en el entorno.|
| 4 | Sensor de Flama    | Percibir algún índice de fuego, identificando alguna llama.|
| 5 | Led-RGB   | Indicar distintos estados de alerta, dependiendo de los fenómenos. |
| 6 | Piezo Buzzer   | Generar un sonido llamativo, para informar la aparición de un incendio forestal. |
| 7 | Display LCD 16x2 I2C | Informar datos relacionados a la temperatura ambiente y gases.|
| 8 | Diodos Led (Verde y Azul) | Exponer la aparición de un aumento fuera de los límites de temperatura o gas. |
| 9 | Resistencias | Reducir la corriente que pasa a tráves de los cables |
| 10 | Jumpers y Cables | Conectar los distintos componentes entre sí |
| 11 | Protoboard | Facilita el anclaje y conexión de distintos componentes como resistores, sensores, entre otros.|

**Simulación**

Se llevó a cabo la simulación en el software WokWi, que permitió observar el comportamiento de los distintos elementos a usar, verificando que las conexiones y el programa creado, funcionarán en el entorno real. No obstante, dicho aplicativo no alcanzó a brindar cobertura a la simulación de un sensor de flama.

--- Captura de Pantalla Simulación ---

**Prototipado**

Las conexiones físicas se llevaron a cabo de la siguiente forma:

**Arduino UNO**
- 5V -> Positivo en Protoboard
- GND -> Negativo en Protoboard
- Puerto USB -> COM3 Computador
- Pin 13 -> Diodo LED Azul -> Resistencia 100 Ω -> Negativo Protoboard
- Pin 12 -> Diodo LED Verde -> Resistencia 100 Ω -> Negativo Protoboard


**Display LCD 16x2 I2C**
- GND -> Negativo Protoboard 
- VCC -> Positivo Protoboard
- SDA -> A4 Arduino UNO
- SCL -> A5 Arduino UNO

**Sensor de Temperatura DS18B20**
- Cable Negro -> Negativo Protoboard 
- Cable Rojo -> Positivo Protoboard
- Cable Amarillo:
   - -> Pin 2 Arduino UNO
   - -> Resistencia 4.7 Ω -> Positivo Protoboard

**Sensor de Gas MQ-2**
- GND -> Negativo Protoboard
- VCC -> Positivo Protoboard
- A0 -> A0 Arduino UNO

**Sensor de Flama**
- GND -> Negativo Protoboard
- VCC -> Positivo Protoboard
- D0 -> 6 Arduino UNO

**LED RGB**
- VCC -> Positivo Protoboard
- GND -> Negativo Protoboard
- Pin R -> Pin 11
- Pin G -> Pin 10
- Pin B -> Pin 9
- VCC -> Positivo Protoboard

Para validar el correcto funcionamiento del sistema, se realizarán pruebas en un ambiente controlado que simule condiciones de incendio. Se grabará un video de los ensayos para documentar la eficacia del prototipo y su capacidad de detección y alerta. EN DESARROLLO...

# Referencias 

[1] Secretaría de Planeación, "ERB Incendios Forestales," Alcaldía de Chía, Cundinamarca, Colombia, 2022. [Online]. Available: https://pot.chia-cundinamarca.gov.co/documentos2022/ERB%20Incendios%20forestales_PUB.pdf. [Accessed: 15-Feb-2025].

# Anexos

# Video