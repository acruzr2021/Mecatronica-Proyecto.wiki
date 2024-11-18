Bienvenidos a la wiki de mi proyecto de la asignatura Mecatrónica del grado Ingeniería Robótica Software de la Universidad Rey Juan Carlos. Este espacio documenta todo el proceso de investigación, desarrollo y aprendizaje que conforma el proyecto. Los invito a seguir de cerca cada etapa, donde encontrarán detalles técnicos, avances y reflexiones clave que han guiado el trabajo. ¡Espero que disfruten el recorrido y que esta wiki sea de utilidad para comprender mejor el desarrollo del proyecto!

# Índice

1. [Introducción](#introducción)
   - [Metas](#metas)
2. [Búsqueda y análisis de componentes](#búsqueda-y-análisis-de-componentes)
   - [Servomotores](#servomotores)
   - [Micro Servo SG90](#micro-servo-sg90)
   - [Arduino UNO](#arduino-uno)
   - [Conexiones](#conexiones)
3. [End Effector](#end-effector)
   - [Gripper](#gripper)

# Introducción

Este proyecto se centra en la construcción y modelado de un brazo robótico industrial en miniatura. Como base, se ha elegido el diseño disponible en el siguiente [repositorio](https://github.com/Picaio/KukaArm), que servirá como punto de partida para adaptar y personalizar el brazo según los objetivos específicos del proyecto.

## Metas

* **Diseño y construcción del brazo robótico**: Ensamblaje y ajuste de los componentes para crear un brazo funcional en miniatura.
* **Implementación de indicadores LED**: Incorporación de LEDs para mostrar en tiempo real los distintos estados operativos del brazo.
* **Desarrollo de múltiples “end effectors”**: Diseño y acople de distintas herramientas o pinzas intercambiables, adaptadas a diferentes tareas y escenarios.
* **Conexión a un servidor**: Integración del brazo con un servidor para el control remoto y la gestión de datos en tiempo real.
* **Modo de seguridad**: Integración de un sensor que permita la detección de una persona cercana al brazo robótico.

# Búsqueda y análisis de componentes

### Servomotores

En este proyecto se han evaluado diversas opciones de servomotores en función de su disponibilidad, torque, velocidad, rango de rotación, voltaje y material de engranajes, para seleccionar la mejor alternativa para las necesidades del sistema robótico. A continuación, se detallan las especificaciones de cada uno de ellos:

1. **MG996R (original, actualmente no disponible)**
   - **Torque**: 9.4 kg·cm (a 4.8V), hasta 11 kg·cm (a 6V)
   - **Velocidad**: 0.17 s/60° (a 4.8V), 0.15 s/60° (a 6V)
   - **Rotación**: 360°
   - **Peso**: 55 gramos
   - **Voltaje de operación**: 4.8V a 7.2V
   - **Engranajes**: Metálicos  
   > **Nota**: Este modelo ofrece buena precisión y torque adecuado para aplicaciones de mediana potencia. Lamentablemente, no está disponible actualmente.

2. **TowerPro MG995**  
   *(Precio en Amazon: 11.99€ por unidad)*
   - **Torque**: 9 kg·cm (a 4.8V), 11 kg·cm (a 6V)
   - **Velocidad**: 0.2 s/60° (a 4.8V), 0.16 s/60° (a 6V)
   - **Engranajes**: Metálicos, construcción robusta  
   > Este servo es adecuado para proyectos de robótica que requieren un torque alto. Aunque es similar al MG996R, el MG996R ofrece una precisión superior en el control debido a mejoras en su diseño.

3. **DS3218MG**  
   *(Precio en Amazon: 25.39€ por unidad)*
   - **Torque**: Hasta 20 kg·cm (a 6.8V)
   - **Voltaje de operación**: 4.8V a 6.8V
   - **Rotación**: 180°
   - **Engranajes**: Metálicos, ideales para aplicaciones que requieren durabilidad  
   > Este modelo ofrece un torque superior al MG996R, lo cual resulta útil en aplicaciones que demandan mayor fuerza. Sin embargo, es ligeramente más grande y pesado.

4. **JX PDI-6221MG**  
   *(Precio en Amazon: 18.91€ por unidad)*
   - **Torque**: 20 kg·cm (a 6.6V)
   - **Velocidad**: 0.16 s/60° (a 6.6V)
   - **Voltaje de operación**: 4.8V a 6.6V  
   > Similar en rendimiento al DS3218MG, pero con un diseño más compacto y manejable. Es una opción excelente para aplicaciones de alta potencia donde el espacio y peso sean factores importantes.

5. **MG946R**  
   *(Precio en Amazon: 5€ por unidad, pero con tiempos de entrega tardíos)*
   - **Torque**: 10 kg·cm (a 6V)
   - **Voltaje de operación**: 4.8V a 7.2V
   - **Velocidad**: 0.2 s/60°  
   > Este modelo es similar al MG996R, con un torque alto y engranajes metálicos. Es ideal para robots de mediana potencia y aplicaciones de control de giro limitado. La entrega tardía limita su disponibilidad en este proyecto.

6. **Hitec HS-645MG**  
   *(No disponible en Amazon actualmente)*
   - **Torque**: 7.7 kg·cm (a 6V)
   - **Voltaje de operación**: 4.8V a 6V  
   > De la marca Hitec, este servomotor es conocido por su precisión y durabilidad. Aunque su torque es un poco menor comparado con el MG996R, sigue siendo una opción confiable para aplicaciones que requieren un control preciso.

### Micro Servo SG90

Servomotor compacto y ligero, muy popular en proyectos de robótica y electrónica por su tamaño reducido, bajo costo y facilidad de uso.

- **Torque**:  
  - 1.8 kg·cm a 4.8V  
  - 2.5 kg·cm a 6V (máximo)
  
- **Velocidad**:  
  - 0.12 segundos por 60° a 4.8V  
  - 0.10 segundos por 60° a 6V

- **Rango de rotación**:  
  - 180° O 360º dependiendo del modelo (usualmente controlado por PWM)

- **Voltaje de operación**:  
  - 4.8V a 6V (óptimo en 5V)

- **Dimensiones y peso**:  
  - 22.2 x 11.8 x 22.0 mm
  - Aproximadamente 9 gramos.
  
- **Corriente**:  
  - En reposo: 10 mA (a 5V)
  - Máxima: 650 mA (a 6V)

### Placas

1. **Arduino UNO**  
   El **Arduino UNO** es uno de los microcontroladores más populares en la comunidad de electrónica y robótica, especialmente diseñado para principiantes. Basado en el **ATmega328P**, el UNO es conocido por su simplicidad y accesibilidad. Con un procesador de 16 MHz, ofrece un rendimiento adecuado para proyectos básicos como control de servos, lectura de sensores y proyectos interactivos simples. Dispone de 14 pines de entrada/salida digitales (6 de ellos con capacidad PWM) y 6 entradas analógicas. Su memoria es bastante modesta, con 32 KB de memoria Flash, 2 KB de SRAM y 1 KB de EEPROM. Además, funciona con un voltaje de 5V, lo que lo hace fácil de integrar con otros dispositivos. A pesar de su limitación en velocidad y conectividad, su bajo costo y facilidad de uso lo convierten en una opción ideal para quienes comienzan con la programación y la electrónica.

   - **Microcontrolador**: ATmega328P
   - **Frecuencia de operación**: 16 MHz
   - **Voltaje de operación**: 5V
   - **Entradas/Salidas digitales**: 14 pines (6 PWM)
   - **Entradas analógicas**: 6 pines
   - **Memoria Flash**: 32 KB
   - **Memoria SRAM**: 2 KB
   - **Memoria EEPROM**: 1 KB
   - **Comunicación**: UART, I2C, SPI
   - **Conectividad**: No dispone de Wi-Fi ni Bluetooth

2. **ESP32**  
   El **ESP32** es una opción más avanzada y poderosa, especialmente diseñada para proyectos que requieren mayor potencia de procesamiento y conectividad. Utiliza un **microprocesador Dual-core Tensilica LX6** que puede operar hasta 240 MHz, lo que le permite manejar tareas más complejas, como aplicaciones en tiempo real y procesamiento de señales. Además, funciona con un voltaje de 3.3V y ofrece una mayor capacidad de memoria, con 4 MB de Flash y 520 KB de SRAM. Lo que realmente distingue al ESP32 es su capacidad de conectividad integrada: tiene soporte para **Wi-Fi** y **Bluetooth**, lo que lo hace ideal para proyectos de **Internet de las Cosas (IoT)** y comunicaciones inalámbricas. A pesar de ser más complejo de programar que el Arduino UNO, su capacidad para manejar múltiples tareas y su conectividad lo convierten en una opción más robusta para proyectos avanzados. Además, tiene una gran cantidad de pines de entrada/salida (34 pines en total) y soporte para múltiples interfaces de comunicación.

   - **Microcontrolador**: Dual-core Tensilica LX6
   - **Frecuencia de operación**: Hasta 240 MHz
   - **Voltaje de operación**: 3.3V
   - **Entradas/Salidas digitales**: 34 pines (con PWM, ADC, DAC)
   - **Entradas analógicas**: 18 pines
   - **Memoria Flash**: 4 MB
   - **Memoria SRAM**: 520 KB
   - **Comunicación**: UART, I2C, SPI, CAN, Wi-Fi, Bluetooth
   - **Conectividad**: Wi-Fi 802.11 b/g/n, Bluetooth v4.2

### Conexiones
En este proyecto se han evaluado diversas opciones de conexión para facilitar la interconexión de sensores y actuadores con el Arduino, analizando factores como facilidad de uso, organización del cableado, distribución de voltaje y tierra, y compatibilidad con módulos adicionales. A continuación, se detallan las especificaciones de cada alternativa:

1. **Sensor Shield Sensor Expansion Board V5 for Arduino UNO**
   - **Ventajas**:
     - Facilidad de conexión de sensores y actuadores gracias a los pines S (señal), + (voltaje) y - (tierra) organizados por cada entrada/salida del Arduino.
     - Distribución integrada de voltaje y tierra para cada conector, reduciendo la necesidad de cableado adicional.
     - Soporte para alimentación externa para conectar dispositivos de mayor consumo sin sobrecargar el Arduino.
     - Pines dedicados para módulos de comunicación como I2C y UART, facilitando la integración de pantallas, módulos Bluetooth y otros componentes.
     - Orden y seguridad en el cableado, lo cual reduce errores de conexión y facilita la organización de proyectos complejos.
   - **Desventajas**:
     - Costo adicional en comparación con una protoboard.
     - Tamaño algo más grande, lo cual puede ser un inconveniente en proyectos que requieran compactación.
     - Menor flexibilidad si se necesita hacer modificaciones rápidas en el diseño del circuito.

2. **Protoboard**
   - **Ventajas**:
     - Económica y ampliamente disponible, ideal para prototipos de bajo costo.
     - Alta flexibilidad para agregar o modificar conexiones y diseño de circuitos.
     - Compatible con la mayoría de los componentes básicos sin adaptaciones adicionales.
   - **Desventajas**:
     - Distribución de voltaje y tierra manual, lo cual aumenta el cableado necesario para proyectos grandes.
     - Menor estabilidad en el cableado; conexiones sueltas o confusión de cables pueden ser comunes en circuitos complejos.
     - No cuenta con soporte de alimentación externa directo, lo que podría sobrecargar el Arduino al conectar dispositivos de mayor consumo.
     - No incluye pines dedicados para módulos de comunicación como I2C y UART, lo cual requiere identificar manualmente estos pines en el Arduino.

# End Effector

Para poder permitir que el end effector pudiese ser intercambiable, era necesario modificar el modelo de la pieza que sujeta al motor que mueve la herramienta, para poder acoplar y desacoplarla fácilmente

## Gripper

Con el cambio en la posición del motor, surgió la necesidad de investigar alternativas para transmitir el movimiento generado por el motor de forma horizontal hacia los engranajes que controlan las dos palas del gripper. Esta transmisión debe ser eficiente y precisa para garantizar un correcto funcionamiento del sistema.

### Eje helicoidal con engranajes

Una de las opciones consideradas fue el uso de un **eje helicoidal** acoplado al eje del motor. Este diseño permitiría transferir el movimiento rotacional del motor a los engranajes conectados a las palas del gripper, asegurando un movimiento coordinado y uniforme de ambas piezas. 

La inspiración para este diseño proviene del artículo [**Force control for robot end effectors**](https://www.controlsdrivesautomation.com/Force-control-for-end-effectors), que detalla una configuración similar aplicada en sistemas de control de fuerza para efectores finales en robótica. Basándome en este artículo, realicé un esquema para las piezas y las palas que integran el mecanismo del gripper.

![Gripper Design](https://github.com/user-attachments/assets/1e9b77bb-282d-46f3-b78e-fc992e08449c)
> **Nota**: El diseño del artículo [**Force control for robot end effectors**](https://www.controlsdrivesautomation.com/Force-control-for-end-effectors).

Este enfoque destaca por su robustez mecánica y la precisión en la transmisión del movimiento, aunque requiere una fabricación más compleja debido al mecanizado del eje helicoidal y el acoplamiento de los engranajes. Sin embargo, es una solución ideal para garantizar la sincronización y la distribución uniforme de fuerza entre las dos palas del gripper.

#### 1. Eje helicoidal

El eje helicoidal tiene un perfil triangular y se extiende a lo largo de una hélice. Los parámetros clave son los siguientes:

##### Parámetros iniciales

- **Paso:** 3 mm (distancia entre dos vueltas consecutivas).
- **Radio:** 4 mm (diámetro de 8 mm).
- **Perfil:** Triángulo isósceles.

##### Dimensiones del perfil triangular

1. **Base del triángulo:**
   - Debe ser menor o igual al paso del tornillo para evitar solapamiento.
   - Se utiliza un 60 % del paso:
     - Base = 0.6 × 3 = 1.8 mm.

2. **Altura del triángulo:**
   - Representa cuánto sobresale la rosca desde el núcleo.
   - Se calcula como el 40 % del radio:
     - Altura = 0.4 × 4 = 1.6 mm.

3. **Ángulo de los vértices:**
   - Se utiliza un ángulo estándar de 60°, típico para tornillos métricos.

##### Creación en FreeCAD

1. **Dibujo del perfil:**
   - Cambiar al **Workbench Part Design**.
   - Crear un croquis con un triángulo isósceles:
     - Base: 1.8 mm.
     - Altura: 1.6 mm.
     - Centrar el triángulo en el eje del tornillo.

2. **Generación de la hélice:**
   - Cambiar al **Workbench Part**.
   - Crear una hélice desde *Part > Create Primitives > Helix* con:
     - Paso: 3 mm.
     - Radio: 4 mm.

3. **Barrido del perfil:**
   - Seleccionar el perfil triangular.
   - Usar la herramienta **Sweep** (*Part > Sweep* o *Additive Pipe* en Part Design).
   - Seleccionar la hélice como trayectoria.
   - Confirmar para obtener el eje helicoidal.

---

#### 2. Engranajes asimétricos para las pinzas

Los engranajes asimétricos deben acoplarse al eje helicoidal y transferir movimiento a las pinzas. Su diseño depende de la relación de transmisión, el paso helicoidal y el módulo.

##### Parámetros iniciales

- **Módulo:** Define el tamaño de los dientes. Se elige un módulo de 1.5 mm para compatibilidad con el eje helicoidal.
- **Relación de transmisión:** Determina el número de dientes de los engranajes. Aquí se utiliza una relación inicial de 1:1.
- **Ángulo helicoidal:** Igual y opuesto al ángulo de la hélice del eje helicoidal.

##### Dimensiones clave

1. **Engranaje principal (helicoidal):**
   - **Módulo:** 1.5 mm.
   - **Número de dientes:** 
     - Número de dientes = Diámetro primitivo / Módulo.
     - Número de dientes = 10 / 1.5 ≈ 6.67 (se redondea a 8 dientes).
   - **Diámetro primitivo:** 10 mm.
   - **Ángulo helicoidal:** 20° (igual al del eje helicoidal).

2. **Engranaje secundario (pinzas):**
   - **Módulo:** Igual al principal (1.5 mm).
   - **Número de dientes:** Inicialmente igual al principal (8 dientes).
   - **Relación de transmisión:** Ajustable para modificar la velocidad de las pinzas.

3. **Espaciado entre el eje y el engranaje:**
   - Distancia = (Diámetro primitivo del engranaje / 2) + Radio del eje helicoidal.
   - Distancia = (10 / 2) + 4 = 9 mm.

#### Creación en FreeCAD

1. **Engranaje helicoidal:**
   - Cambiar al **Workbench Gear**.
   - Seleccionar *Helical Gear* y configurar:
     - Módulo: 1.5 mm.
     - Número de dientes: 8.
     - Ángulo helicoidal: 20°.

2. **Engranaje secundario:**
   - Crear un segundo engranaje helicoidal o recto.
   - Usar el mismo módulo (1.5 mm).
   - Ajustar el número de dientes según la relación de transmisión.




