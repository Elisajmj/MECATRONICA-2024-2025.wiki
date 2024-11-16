Esta semana hemos aprendido:
- Diseñar e implementar generadores de frecuencia fija y variable en hardware.
- Estudiar los contadores y sus tipos.
- Terminología empleada con las señales periódicas.
- Realizar los cálculos necesarios.

<br>

## Reloj del sistema

El reloj del sistema está fuera de la FPGA y la señal de reloj se introduce en ella por uno de sus pines.

<br>

<p align="center">
<img src="https://github.com/user-attachments/assets/f7f3d519-6008-42bc-aad4-e23021db497a"
width="400">
</p>

<br>

Relojes en icestudio

<br>

<p align="center">
<img src="https://github.com/user-attachments/assets/1aa0d56e-744b-4db7-81fb-f5804ebdd22e"
width="400">
</p>

<br>

## Pulsos y tiempo

Los pulsos tienen un flanco de subida inicial y un flanco de bajada final

El pulso más pequeño posible es el que tiene una anchura de 1 ciclo, y lo denominamos tic. Es la señal que usamos para comunicar que ha ocurrido un evento: pulsación de un botón, cambio en un sensor, comienzo de un periodo...

<br>


<p align="center">
<img src="https://github.com/user-attachments/assets/0355f84f-201a-438b-8214-db0277a731ad"
width="600">
</p>

## Contadores

Utilizamos los contadores para contar eventos o los pulsos recibidos de un encoder, y también para medir el tiempo transcurrido o la duración del pulso.

<br>

<p align="center">
<img src="https://github.com/user-attachments/assets/05f10bcf-85c1-44a2-b036-9075e935d43c"
width="600">
</p>
