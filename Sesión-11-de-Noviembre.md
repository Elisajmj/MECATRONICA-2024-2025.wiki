Esta semana hemos aprendido:
- Generar señales PWM.
- Controlar la intensidad de LEDs.
- Mover Servos.

## Señales PWM

Las señales PWM tiene dos parámetros: La frecuencia y la anchura del pulso.

Por ejemplo, si queremos controlar la intensidad de luz emitida por un LED, la frecuencia debe ser igual o superior a 50Hz para no ver el parpadeo. En el caso de controlar la potencia que se transmite a un motor tiene que ser lo suficientemente alta como para que el motor no la pueda seguir, y que responda así a su valor medio. Suele ser una buena idea utilizar frecuencias NO audibles para evitar escuchar tonos indeseados


## Generador de señales PWM

Un generador de señales PWM está compuesta por dos elementos:

- **Contador del sistema Módulo M**: El parámetro M determina la frecuencia de la señal pwm. Es decir, el periodo T

- **Un comparador**: Genera la señal binaria de salida comparando el valor de la anchura que queremos para el pulso (en ciclos) con el valor actual del contador. Es el parámetro W

## Control de Servos

Los servos se controlan mediante señales PWM. En este caso, la anchura no se usa para transmitir potencia, sino que sirva para especificar la posición del servo.

<br>
<br>


<p align="center">
<img src="https://github.com/user-attachments/assets/31337a6b-9c95-4f34-a712-d0bf6d2561c2"
width="500">
</p>

