# Integrantes  
- Esteban Forero
- Joel Alba
- Sebastían Gómez

# Resumen General

El presente informe expone una solución aproximada a un ecosistema IoT para la detección de los indencios forestales que ocurren en los cerros orientales de Bogotá, mediante un sistema de alarma. En este sentido, el objetivo del proyecto consistió en diseñar un prototipo funcional que abarcara distintos componentes como sensores, un sistema de procesamiento de información y actuadores, con el fin de brindar un monitoreo periodico de factores producto o característicos del fuego, como el humo y flamas, de modo que al detectar la presencia o un aumento en dichos indicadores, se activara una alarma que avisará el fenómeno y contribuyera a una evacuación de la zona. En la fase experimental se utilizaron elementos como un Arduino UNO, un display LCD 16x2 I2C, una bocina, sensores (temperatura, gas y flama), LEDs, entre otros. Finalmente, se cumplió con el propósito del laboratorio, al presentar una mecanismo funcional y aplicable a un entorno real.

# Motivación

Los incendios forestales son un factor altamente riesgoso en Chía, Cundinamarca. Según [1] existen 5011.10 ha de coberturas vegetales que se encuentran en alto susceptibilidad con respecto a los incendios forestales. En este sentido, el diseño de una solución que permita una automatización en la detección de incendios forestales, puede ser una gran oportunidad de impacto en el municipio, logrando conservar la biodiversidad del territorio e incluso comunidades que estén cercanas a dichas zonas vegetales.

# Justificación

La generación de un sistema de detección de alarma, que tenga la capacidad de capturar fenómenos relacionados al fuego (como la temperatura, el humo y la flama), puede ser crucial para salvaguardar las comunidades cercanas a coberturas vegetales y reducir el tiempo de proceder del equipo de bomberos, para extinguir el fuego. De este modo, la solución planteada en este informe es pertinente debido a que posee un sistema de adquisición de información a través de sensores, un apartado de procesamiento donde se tomarán desiciones a partir de los datos captados, y finalmente unos dispositivos actuadores, que brindarán información tanto del estado continuo de la cobertura vegetal, como alerta de peligro frente a un incendio forestal.

# Estructura de la Documentación

| **Sección**                       | **Subsección**                              |
|------------------------------------|--------------------------------------------|
| 1. [Solución Propuesta](#solución-propuesta)   | 1.1. [Restricciones de Diseño](#restricciones-de-diseño) |
|                                    | 1.2. [Arquitectura Propuesta](#arquitectura-propuesta)   |
|                                    | 1.3. [Desarrollo Teórico Modular](#desarrollo-teórico-modular) |
| 2. [Configuración Experimental](#configuración-experimental) | 2.1. [Resultados y Análisis](#resultados-y-análisis)     |
|                                    | 2.2. [Autoevaluación del Protocolo de Pruebas](#autoevaluación-del-protocolo-de-pruebas) |
| 3. [Conclusiones y Retos](#conclusiones-y-retos)   | 3.1. [Conclusiones](#conclusiones)           |
|                                    | 3.2. [Retos](#retos)                         |
| 4. [Referencias](#referencias)     |                                            |
| 5. [Anexos](#anexos)               |                                            |
| 6. [Video](#video)                 |                                            |


# Solución Propuesta

## Restricciones de Diseño

Para garantizar la efectividad y durabilidad del sistema en un entorno de bosque, se han considerado varios criterios de diseño. Inicialmente, se pensó en instalar los sensores en los árboles, sin embargo, debido a la flamabilidad de la madera, se ha optado por utilizar postes de concreto como soporte, conectados entre sí por cables de cobre, con el fin de transmitir los datos a un lugar central. Esto permitirá que los sensores permanezcan intactos sobre un material con propiedades aislantes y que no sufran de fluctuaciones bruscas de temperatura para no afectar las lecturas. De esta manera, se puede seccionar el área total de los cerros orientales en subsecciones, de tal modo que se puedan colocar una pequeña cantidad de postes en puntos estratégicos, que permitan detectar dichos valores y enviar la información, para su respectiva comparación en el sistema. 

Sin embargo, existen distintas restricciones que pueden implicar en la aplicación del sistema en la vida real. En primer lugar, la construcción del sistema puede llegar a presentar costos altos, dependiendo de la cantidad de sensores y postes, además de que el uso de maquinaría en las coberturas vegetales puede afectar significativamente el ecosistema. Por otra parte, se requiere hacer una mantenimiento preventivo, tanto de los sensores como de las conexiones, verificando que si den valores razonables y las conexiones no estén deterioradas. 

## Arquitectura Propuesta

El sistema IoT consta de los siguientes módulos principales:

* Módulo de Sensores: Compuesto por sensores de temperatura (DS180b120), gas(MQ-2) y llama, encargados de monitorear las condiciones ambientales, donde el sensor de flama transimitrá información en forma de señal digital, el sensor de gas señales análogas y el sensor de temperatura transmitirá datos usando el protocolo OneWire.

- **Módulo de Procesamiento:**
Consiste en la etapa de recepción, procesamiento y toma de desiciones a partir de los datos adquiridos. En este sentido, el Hardware del modulo corresponderá a un Arduino UNO, que recibirá señales tanto digitales como análogas en sus distintos puertos. Por otra parte, el software que correrá dentro del Arduino UNO será un programa que, a partir de los datos brindados por los sensores, actuará enviando información al display LCD por I2C o enviando señales digitales para activar los actuadores. Es importante aclarar que para la comunicación serial entre los dispositivos, se utilizo una velocidad de transferencia de datos de **9600 baudios**.

Nota: Un Arduino UNO suele tener 16 kB ISP de Memoria Flash, 512B de memoria EEPROM y 512B de Memoria SRAM.

* Módulo de Actuadores: Incluye un buzzer, un módulo LED RGB y una pantalla LED para alertar en caso de presencia de un incendio. De esta forma, el display LCD 16x2 IC2 recibirá los datos de temperatura y gas, imprimiendolos en pantalla; el LED RGB obtendrá distintos valores que dependen de las señales de alerta, cambiando de color; Diodos Led (Azul y verde), que indicaran un aumento de temperatura (azul) o gas en el entorno, y el buzzer que comenzará a sonar cuando en definitiva se active la señal de alerta de incendio forestal.

![Diagrama de arquitectura del sistema IoT](https://github.com/Joel-109/Internet_de_las_Cosas/blob/main/Diagrama_de_Bloques.png?raw=true)

## Desarrollo Teórico Modular

Cada módulo del sistema está diseñado para garantizar la detección y notificación de incendios de manera efectiva:

* Sensado: Los sensores capturan datos en tiempo real y los envían al Arduino.

* Procesamiento: Se establecen umbrales para la activación de alarmas, considerando aumentos súbitos de temperatura y la presencia de gases y llamas.

* Alerta: Cuando los valores superan los límites establecidos, los actuadores se activan para alertar al personal encargado.

El siguiente Diagrama UML facilita la observación del diseño propuesto y el esquemático de hardware diseñado.

![Diagrama UML](https://github.com/Joel-109/Internet_de_las_Cosas/blob/main/flow_diagram.png?raw=true)

# Configuración Experimental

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
| 9 | Resistencias | Reducir la corriente que pasa a tráves de los cables. |
| 10 | Jumpers y Cables | Conectar los distintos componentes entre sí. |
| 11 | Protoboard | Facilita el anclaje y conexión de distintos componentes como resistores, sensores, entre otros.|

**Simulación**

Se llevó a cabo la simulación en el software WokWi _(https://wokwi.com)_, que permitió observar el comportamiento de los distintos elementos a usar, verificando que las conexiones y el programa creado, funcionarán en el entorno real. No obstante, dicho aplicativo no alcanzó a brindar cobertura a la simulación de un sensor de flama. Además, se utilizo el lenguaje propio de Arduino para programar el Arduino UNO, el código se encuentra en los anexos.

![Simulación](https://github.com/Joel-109/Internet_de_las_Cosas/blob/main/Simulaci%C3%B3n_Wokwi.png?raw=true)
**Link de la Simulación:** _https://wokwi.com/projects/423089151501324289_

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
- Pin R -> Pin 11
- Pin G -> Pin 10
- Pin B -> Pin 9

### Resultados y Analísis

Durante las pruebas, se verificó que los sensores respondieran correctamente a las condiciones esperadas. Se evaluaron los tiempos de respuesta y la activación de los actuadores de acuerdo con los umbrales establecidos. Los resultados principales fueron:

- **Respuesta efectiva de los sensores:** Cada sensor reaccionó de acuerdo con su función específica.  
  - El sensor de llama detectó la presencia de fuego.  
  - El sensor de gas MQ-2 reaccionó al gas del encendedor.  
  - El sensor DS18B20 mostró cambios en la temperatura captada.  

- **Correcciones y mejoras:** Durante el desarrollo, se identificaron y solucionaron varios problemas, tales como:  
  - Errores en la implementación de los colores del LED RGB.  
  - Dificultades en la comunicación I2C con la pantalla LCD.  
  - Ajustes en la calibración de los sensores para reducir posibles falsas alarmas.  

El sistema logró un correcto funcionamiento tras la depuración del código y ajustes en la configuración de los componentes. Se comprobó que la alerta se activa en el tiempo esperado, proporcionando una herramienta eficiente para la detección temprana de incendios forestales. Adicionalmente, se observó que las condiciones ambientales pueden afectar la sensibilidad de los sensores, lo que implica que deben seleccionarse adecuadamente las ubicaciones falsas negativos. La latencia en la activación de los actuadores fue mínima, lo que confirma que el sistema tiene una respuesta rápida a los eventos detectados. Se concluye que el prototipo es funcional y confiable para la detección temprana de incendios forestales, con posibilidades de mejora en futuras iteraciones para aumentar su precisión y robustez.

# Autoevaluación Protocolo de Pruebas

El protocolo de pruebas se diseñó con el objetivo de evaluar de manera integral la respuesta y confiabilidad del sistema de detección de incendios. Para ello, se implementaron dos fases principales:

## Simulación en Wokwi:
Se realizó una simulación inicial que permitió verificar la integración de los sensores, actuadores y el procesamiento de datos. Esta etapa facilitó iteraciones rápidas en el código y en el diseño del circuito, identificando de forma temprana ajustes necesarios para la calibración de umbrales y la sincronización de las respuestas del sistema.

## Pruebas en Hardware Real:
Posteriormente, se llevaron a cabo pruebas en un entorno físico con el prototipo implementado. Estas pruebas confirmaron que el sistema respondía de manera consistente bajo diversas condiciones ambientales. Se verificó la eficacia de los mecanismos de alerta (visual y sonoro) y se evaluó el tiempo de respuesta ante la detección simultánea de condiciones anómalas en temperatura, niveles de gas y presencia de flama.

## Aspectos Evaluados:

### Confiabilidad:
Las mediciones obtenidas en las simulaciones fueron coherentes con las pruebas en hardware, lo que demuestra la robustez del sistema en la detección de incendios.

### Tiempo de Respuesta:
Se constató que el sistema activaba las alertas de manera oportuna, respondiendo de forma adecuada ante la superación de los umbrales establecidos.

### Escalabilidad y Modularidad:
La arquitectura basada en abstracciones permitió ocultar la complejidad de la implementación de los sensores y actuadores, facilitando futuras ampliaciones y mejoras sin comprometer el rendimiento general.

### Iteración y Refinamiento:
El uso de una plataforma de simulación (Wokwi) en conjunto con pruebas en hardware real permitió ajustar de manera eficiente tanto el software como el diseño del circuito. Esto fue crucial para superar retos relacionados con la calibración inicial y la sincronización de respuestas.

## Conclusión de la Autoevaluación:
El protocolo de pruebas resultó ser efectivo para validar la funcionalidad y robustez del sistema. A pesar de algunos desafíos iniciales en la calibración y en la transición de un entorno simulado a hardware real, las iteraciones realizadas permitieron alcanzar un sistema confiable y escalable para la detección temprana de incendios. Esta metodología de pruebas se consolidó como una herramienta clave para identificar áreas de mejora y garantizar que el prototipo cumpla con los requisitos de seguridad y operatividad en entornos reales.

# Conclusiones y Retos
## Conclusiones
El prototipo desarrollado para la detección de incendios forestales demostró ser funcional y efectivo. Durante la fase experimental, se realizaron múltiples pruebas bajo condiciones variadas y en diferentes momentos, obteniéndose resultados consistentes y confiables. La integración de sensores (de temperatura, gas y flama), junto con los actuadores (buzzer, LED RGB y display LCD) y el procesamiento de datos a través del Arduino UNO, permitió detectar de manera temprana las condiciones que podrían derivar en un incendio. La utilización de la plataforma Wokwi facilitó una iteración rápida en el desarrollo y, posteriormente, las pruebas en hardware real permitieron refinar tanto el diseño del circuito como la arquitectura del código.

Además, la arquitectura del código se ha diseñado de manera flexible, permitiendo que ajustes como el umbral de temperatura se puedan modificar fácilmente en un solo punto. Esto es fundamental para adaptar el sistema a distintos entornos de prueba y despliegue. Por ejemplo, en el ambiente de pruebas se registraba una temperatura base de 24 °C, por lo que se estableció un umbral de 30 °C para la activación de las alertas. Sin embargo, en el escenario real de despliegue, donde la temperatura base es de 13 °C, se ajustó el umbral a 18 °C, garantizando así una mayor precisión en la detección y minimizando falsas alarmas.

## Retos
A lo largo del proyecto, se enfrentaron varios desafíos que contribuyeron al aprendizaje y a la mejora del sistema:

* Limitaciones de tiempo:
La disponibilidad de tiempo fue uno de los principales retos, afectando tanto la fase de diseño como la de pruebas.

* Pruebas del sistema:
Determinar la metodología para probar el sistema de manera efectiva fue un reto. Se optó inicialmente por simulaciones en Wokwi para iterar rápidamente y, posteriormente, se realizaron pruebas en hardware real para validar y refinar el diseño.

* Arquitectura del código:
Diseñar una arquitectura de software escalable y modular fue crucial. Se tuvo que ocultar la complejidad de los detalles de implementación de los sensores y actuadores detrás de abstracciones, lo que permitió que el código fuera más fácil de mantener y ampliar.

* Problemas con el hardware:
En un inicio se intentó implementar el sistema utilizando un ESP32, pero surgieron inconvenientes para la lectura de los valores de los sensores. Este problema llevó a la decisión de utilizar un Arduino UNO, que demostró ser más confiable para esta aplicación.

En resumen, a pesar de los desafíos encontrados, el proyecto logró su objetivo de crear un sistema IoT robusto, escalable y flexible para la detección temprana de incendios forestales, abriendo la puerta a futuras mejoras y aplicaciones en el monitoreo ambiental.

# Referencias 

[1] Secretaría de Planeación, "ERB Incendios Forestales," Alcaldía de Chía, Cundinamarca, Colombia, 2022. [Online]. Available: https://pot.chia-cundinamarca.gov.co/documentos2022/ERB%20Incendios%20forestales_PUB.pdf. [Accessed: 15-Feb-2025].

[2] Arduino Get Started, "Arduino Flame Sensor," Arduino Get Started, n.d. [Online]. Available: https://arduinogetstarted.com/tutorials/arduino-flame-sensor. [Accessed: 15-Feb-2025].

[3] Tri Jalsrimal, "Fire, Gas and Smoke Detector," Arduino Project Hub, n.d. [Online]. Available: https://projecthub.arduino.cc/trijalsrimal/fire-gas-and-smoke-detector-ced098. [Accessed: 15-Feb-2025].

[4] Arduino Get Started, "Arduino RGB LED," Arduino Get Started, n.d. [Online]. Available: https://arduinogetstarted.com/tutorials/arduino-rgb-led. [Accessed: 15-Feb-2025].

[5] Arduino Get Started, "Arduino LCD," Arduino Get Started, n.d. [Online]. Available: https://arduinogetstarted.com/tutorials/arduino-lcd. [Accessed: 15-Feb-2025].

[6] W3Schools, "C++ Classes," W3Schools, n.d. [Online]. Available: https://www.w3schools.com/cpp/cpp_classes.asp. [Accessed: 15-Feb-2025].

[7] TutorialsPoint, "C++ Interfaces," TutorialsPoint, n.d. [Online]. Available: https://www.tutorialspoint.com/cplusplus/cpp_interfaces.htm. [Accessed: 15-Feb-2025].

[8] Arduino Get Started, "Arduino Temperature Sensor," Arduino Get Started, n.d. [Online]. Available: https://arduinogetstarted.com/tutorials/arduino-temperature-sensor. [Accessed: 15-Feb-2025].

[9] Circuit Digest, "Interfacing Flame Sensor with Arduino," Circuit Digest, n.d. [Online]. Available: https://circuitdigest.com/microcontroller-projects/interfacing-flame-sensor-with-arduino. [Accessed: 15-Feb-2025].

[10] Naylamp Mechatronics, "Tutorial: Sensor Digital de Temperatura DS18B20," Naylamp Mechatronics, n.d. [Online]. Available: https://naylampmechatronics.com/blog/46_tutorial-sensor-digital-de-temperatura-ds18b20.html. [Accessed: 15-Feb-2025].

[11] Circuit Digest, "Interfacing MQ-2 Gas Sensor with Arduino," Circuit Digest, n.d. [Online]. Available: https://circuitdigest.com/microcontroller-projects/interfacing-mq2-gas-sensor-with-arduino. [Accessed: 15-Feb-2025].

[12] Arduino, "A000066: Arduino Uno Rev3," Arduino, 2013. [Online]. Available: https://docs.arduino.cc/resources/datasheets/A000066-datasheet.pdf. [Accessed: 15-Feb-2025].

[13] YouTube, "Interfacing Flame Sensor with Arduino Tutorial," YouTube, 2019. [Online]. Available: https://www.youtube.com/watch?v=fwwI4R_97DI&t=579s. [Accessed: 15-Feb-2025].

[14] YouTube, "How to Use Flame Sensor with Arduino," YouTube, 2020. [Online]. Available: https://www.youtube.com/watch?v=SHORUnKgpKE&t=505s. [Accessed: 15-Feb-2025].

[15] YouTube, "Arduino Flame Sensor Tutorial," YouTube, 2021. [Online]. Available: https://www.youtube.com/watch?v=q9YC_GVHy5A. [Accessed: 15-Feb-2025].

# Anexos

## Código Simulación
```C++
#include <Arduino.h>
#include <LiquidCrystal_I2C.h>
#include <OneWire.h>
#include <DallasTemperature.h>

class ISensor {
public:
    virtual float readValue() = 0;
    virtual ~ISensor() = default;
};

class TemperatureSensor : public ISensor {
private:
    OneWire oneWire;
    DallasTemperature sensors;
public:
    TemperatureSensor(uint8_t pin)
      : oneWire(pin), sensors(&oneWire)
    {}

    void begin() {
        sensors.begin();
    }

    float readValue() override {
        sensors.requestTemperatures();
        float temp = sensors.getTempCByIndex(0);
        Serial.print("TemperatureSensor DS18B20 reading: ");
        Serial.println(temp);
        return temp;
    }
};

class GasSensor : public ISensor {
private:
    int analogPin;
public:
    GasSensor(int pin) : analogPin(pin) {}

    float readValue() override {
        int raw = analogRead(analogPin);
        Serial.print("GasSensor (pin ");
        Serial.print(analogPin);
        Serial.print(") raw reading: ");
        Serial.println(raw);
        return static_cast<float>(raw);
    }
};

class IActuator {
public:
    virtual void setState(bool active) = 0;
    virtual ~IActuator() = default;
};

class LEDActuator : public IActuator {
private:
    int ledPin;
public:
    LEDActuator(int pin) : ledPin(pin) {
        pinMode(ledPin, OUTPUT);
    }
    void setState(bool active) override {
        digitalWrite(ledPin, active ? HIGH : LOW);
    }
};

class PiezoActuator : public IActuator {
private:
    int piezoPin;
public:
    PiezoActuator(int pin) : piezoPin(pin) {
        pinMode(piezoPin, OUTPUT);
    }
    void setState(bool active) override {
        if (active)
            tone(piezoPin, 1000, 1000);
        else
            noTone(piezoPin);
    }
};

class IDisplay {
public:
    virtual void showTemperature(float temperature) = 0;
    virtual void showGas(float gasValue) = 0;
    virtual ~IDisplay() = default;
};

class LCDDisplay : public IDisplay {
private:
    LiquidCrystal_I2C lcd;
public:
    LCDDisplay(uint8_t addr, uint8_t cols, uint8_t rows)
      : lcd(addr, cols, rows)
    {}

    void init() {
        lcd.init();
        lcd.begin(16, 2);
        lcd.backlight();
    }

    void showTemperature(float temperature) override {
        lcd.setCursor(0, 0);
        lcd.print("Temp: " + String(temperature) + " C   ");
    }
    void showGas(float gasValue) override {
        lcd.setCursor(0, 1);
        lcd.print("Gas: " + String(gasValue) + "     ");
    }
};

class Controller {
private:
    ISensor* temperatureSensor;
    ISensor* gasSensor;
    IDisplay* display;
    IActuator* led_temp;
    IActuator* led_gas;
    IActuator* piezo;
    float temperatureThreshold;
    float gasThreshold;
public:
    Controller(ISensor* temp,
               ISensor* gas,
               IDisplay* disp,
               IActuator* ledTempAct,
               IActuator* ledGasAct,
               IActuator* piezoAct,
               float tempThresh,
               float gasThresh)
      : temperatureSensor(temp), gasSensor(gas), display(disp),
        led_temp(ledTempAct), led_gas(ledGasAct), piezo(piezoAct),
        temperatureThreshold(tempThresh), gasThreshold(gasThresh)
    {}

    void init() {
        // Initialization is handled by each component.
    }

    void update() {
        float temp = temperatureSensor->readValue();
        float gas = gasSensor->readValue();
        Serial.print("Controller: Temperature = ");
        Serial.print(temp);
        Serial.print(" °C, GasSensor = ");
        Serial.println(gas);

        display->showTemperature(temp);
        display->showGas(gas);

        led_temp->setState(temp >= temperatureThreshold);
        led_gas->setState(gas >= gasThreshold);
        piezo->setState(gas >= gasThreshold && temp >= temperatureThreshold);

        delay(1000);
    }
};

TemperatureSensor* tempSensor;
GasSensor* gasSensor;
LCDDisplay* lcd;
LEDActuator* led_temp;
LEDActuator* led_gas;
PiezoActuator* piezo;
Controller* controller;

void setup() {
    Serial.begin(9600);
    while (!Serial) {}
    Serial.println("System starting...");

    tempSensor = new TemperatureSensor(2);  
    tempSensor->begin();
    gasSensor = new GasSensor(A0);

    lcd = new LCDDisplay(0x27, 16, 2);  
    lcd->init();
    led_temp = new LEDActuator(13);
    led_gas = new LEDActuator(12);
    piezo = new PiezoActuator(7);

    controller = new Controller(tempSensor, gasSensor, lcd, led_temp, led_gas, piezo, 80.0, 100.0);

    Serial.println("Controller initialized.");
}

void loop() {
    controller->update();
}
```

## Código Prototipo Funcional

```C++
#include <Arduino.h>
#include <LiquidCrystal_I2C.h>
#include <OneWire.h>
#include <DallasTemperature.h>

class ISensor {
public:
    virtual float readValue() = 0;
    virtual ~ISensor() = default;
};

class TemperatureSensor : public ISensor {
private:
    OneWire oneWire;
    DallasTemperature sensors;
public:
    TemperatureSensor(uint8_t pin)
      : oneWire(pin), sensors(&oneWire)
    {}

    void begin() {
        sensors.begin();
    }

    float readValue() override {
        sensors.requestTemperatures();
        float temp = sensors.getTempCByIndex(0);
        // Serial.print("TemperatureSensor DS18B20 reading: ");
        // Serial.println(temp);
        return temp;
    }
};

class FlameSensor : public ISensor {
private:
    int digitalPin;
public:
    FlameSensor(int pin) : digitalPin(pin) {
        pinMode(digitalPin, INPUT);
    }

    float readValue() override {
        int raw = digitalRead(digitalPin);
        return raw;
    }
};

class GasSensor : public ISensor {
private:
    int analogPin;
public:
    GasSensor(int pin) : analogPin(pin) {}

    float readValue() override {
        int raw = analogRead(analogPin);
        return static_cast<float>(raw);
    }
};

class IActuator {
public:
    virtual void setState(bool active) = 0;
    virtual ~IActuator() = default;
};

class RgbLed {
private:
    int redPin;
    int greenPin;
    int bluePin;

public:
    RgbLed(int red, int green, int blue)
      : redPin(red), greenPin(green), bluePin(blue)
    {
        pinMode(redPin, OUTPUT);
        pinMode(greenPin, OUTPUT);
        pinMode(bluePin, OUTPUT);
    }

    void setColor(int red, int green, int blue) {
        analogWrite(redPin, 255 - red);
        analogWrite(greenPin, 255 - green);
        analogWrite(bluePin, 255 - blue);
    }
};


class LEDActuator : public IActuator {
private:
    int ledPin;
public:
    LEDActuator(int pin) : ledPin(pin) {
        pinMode(ledPin, OUTPUT);
    }
    void setState(bool active) override {
        digitalWrite(ledPin, active ? HIGH : LOW);
    }
};

class PiezoActuator : public IActuator {
private:
    int piezoPin;
public:
    PiezoActuator(int pin) : piezoPin(pin) {
        pinMode(piezoPin, OUTPUT);
    }
    void setState(bool active) override {
        if (active)
        {
            Serial.println("Gas detected! Beep!");
            tone(piezoPin, 1000, 1000);
        }
        else {
            Serial.println("Gas level normal.");
            noTone(piezoPin);
        }
    }
};

class IDisplay {
public:
    virtual void showTemperature(float temperature) = 0;
    virtual void showGas(float gasValue) = 0;
    virtual ~IDisplay() = default;
};

class LCDDisplay : public IDisplay {
private:
    LiquidCrystal_I2C lcd;
public:
    LCDDisplay(uint8_t addr, uint8_t cols, uint8_t rows)
      : lcd(addr, cols, rows)
    {}

    void init() {
        lcd.init();
        lcd.begin(16, 2);
        lcd.backlight();
    }

    void showTemperature(float temperature) override {
        lcd.setCursor(0, 0);
        lcd.print("Temp: " + String(temperature) + " C   ");
    }
    void showGas(float gasValue) override {
        lcd.setCursor(0, 1);
        lcd.print("Gas: " + String(gasValue) + "     ");
    }
};

class Controller {
private:
    ISensor* temperatureSensor;
    ISensor* gasSensor;
    ISensor* flameSensor;
    IDisplay* display;
    IActuator* led_temp;
    IActuator* led_gas;
    IActuator* piezo;
    RgbLed* rgbLed;
    
    float temperatureThreshold;
    float gasThreshold;
public:
    Controller(ISensor* temp,
               ISensor* gas,
               ISensor* flame,
               IDisplay* disp,
               IActuator* ledTempAct,
               IActuator* ledGasAct,
               IActuator* piezoAct,
               RgbLed* rgbLedAct,
               float tempThresh,
               float gasThresh)
      : temperatureSensor(temp), gasSensor(gas), flameSensor(flame), display(disp),
        led_temp(ledTempAct), led_gas(ledGasAct), piezo(piezoAct),
        rgbLed(rgbLedAct),
        temperatureThreshold(tempThresh), gasThreshold(gasThresh)
    {}

    void init() {
        // Initialization is handled by each component.
    }

    void update() {
        float temp = temperatureSensor->readValue();
        float gas = gasSensor->readValue();
        Serial.print("Controller: Temperature = ");
        Serial.print(temp);
        Serial.print(" °C, GasSensor = ");
        Serial.println(gas);

        float flame = flameSensor->readValue();
        Serial.print("Flame sensor = ");
        Serial.println(flame);

        display->showTemperature(temp);
        display->showGas(gas);

        led_temp->setState(temp >= temperatureThreshold);
        led_gas->setState(gas >= gasThreshold);
        piezo->setState((gas >= gasThreshold && temp >= temperatureThreshold) || flame == 0);

        if ((temp >= temperatureThreshold && gas >= gasThreshold) || flame == 0) {
            Serial.println("Danger! Temperature and gas level above threshold!");
            rgbLed->setColor(255, 0, 0);
        }
        else if (temp >= temperatureThreshold || gas >= gasThreshold || flame == 0) {
            Serial.println("Warning! Temperature or gas level above threshold!");
            rgbLed->setColor(255, 165, 0);
        }
        else {
            Serial.println("Normal conditions.");
            rgbLed->setColor(0, 255, 0);
        }

        delay(1000);
    }
};

TemperatureSensor* tempSensor;
GasSensor* gasSensor;
LCDDisplay* lcd;
LEDActuator* led_temp;
LEDActuator* led_gas;
PiezoActuator* piezo;
Controller* controller;
FlameSensor* flameSensor;
RgbLed* rgbLed;

void setup() {
    Serial.begin(9600);
    while (!Serial) {}
    Serial.println("System starting...");

    tempSensor = new TemperatureSensor(2);  
    tempSensor->begin();
    gasSensor = new GasSensor(A0);

    flameSensor = new FlameSensor(6);

    lcd = new LCDDisplay(0x27, 16, 2);  
    lcd->init();
    led_temp = new LEDActuator(13);
    led_gas = new LEDActuator(12);
    piezo = new PiezoActuator(7);
    piezo->setState(false);

    rgbLed = new RgbLed(11, 10, 9);

    controller = new Controller(tempSensor, gasSensor, flameSensor, lcd, led_temp, led_gas, piezo, rgbLed, 18.0, 500.0);

    Serial.println("Controller initialized.");
}

void loop() {
    controller->update();
}
```

# Video

En cuanto a la evidencia del funcionamiento de la solución propuesta, el siguiente vínculo redirige al video de la experimentación del desafío.

https://github.com/Joel-109/Internet_de_las_Cosas/blob/main/DesafioIoT.mp4

**Link Evidencia:** https://www.youtube.com/watch?v=HEBBs4YuRQA