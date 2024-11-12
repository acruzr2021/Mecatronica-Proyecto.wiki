Bienvenidos a la wiki de mi proyecto de la asignatura Mecatrónica del grado Ingeniería Robótica Software de la Universidad Rey Juan Carlos. Este espacio documenta todo el proceso de investigación, desarrollo y aprendizaje que conforma el proyecto. Los invito a seguir de cerca cada etapa, donde encontrarán detalles técnicos, avances y reflexiones clave que han guiado el trabajo. ¡Espero que disfruten el recorrido y que esta wiki sea de utilidad para comprender mejor el desarrollo del proyecto!

# Índice

1. [Introducción](#introducción)
   - [Metas](#metas)
2. [Búsqueda de componentes](#búsqueda-de-componentes)
   - [Servomotores](#servomotores)
   - [Micro Servo SG90](#micro-servo-sg90)
   - [Arduino UNO](#arduino-uno)
   - [Conexiones](#conexiones)

# Introducción

Este proyecto se centra en la construcción y modelado de un brazo robótico industrial en miniatura. Como base, se ha elegido el diseño disponible en el siguiente [repositorio](https://github.com/Picaio/KukaArm), que servirá como punto de partida para adaptar y personalizar el brazo según los objetivos específicos del proyecto.

## Metas

* **Diseño y construcción del brazo robótico**: Ensamblaje y ajuste de los componentes para crear un brazo funcional en miniatura.
* **Implementación de indicadores LED**: Incorporación de LEDs para mostrar en tiempo real los distintos estados operativos del brazo.
* **Desarrollo de múltiples “end effectors”**: Diseño y acople de distintas herramientas o pinzas intercambiables, adaptadas a diferentes tareas y escenarios.
* **Conexión a un servidor**: Integración del brazo con un servidor para el control remoto y la gestión de datos en tiempo real.
* **Modo de seguridad**: Integración de un sensor que permita la detección de una persona cercana al brazo robótico.

# Búsqueda de componentes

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
  - 180° O 360º dependiendo del modelo

- **Voltaje de operación**:  
  - 4.8V a 6V (óptimo en 5V)

- **Peso**:  
  - Aproximadamente 9 gramos

- **Material de engranajes**:  
  - Plástico

- **Dimensiones**:  
  - 22.2 x 11.8 x 22.0 mm

- **Conector**:  
  - 3 cables (positivo, negativo, señal de control)
  
- **Corriente en reposo**:  
  - 10 mA (a 5V)

- **Corriente máxima**:  
  - 650 mA (a 6V)

- **Ángulo de control**:  
  - 0° a 180° o de 0º a 360º (usualmente controlado por PWM)



### Arduino UNO
- Este microcontrolador será el núcleo del proyecto, permitiendo gestionar el control de los servos, sensores y otros componentes electrónicos.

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

