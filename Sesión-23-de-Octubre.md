En la sesión de hoy hemos aprendido:

- El concepto de PCB
- La terminología básica sobre PCBs
- Proceso de fabricación de circuitos impresos
- Puesta en marcha de Kicad 

## Encender LED

Para entrar en materia hemos hecho un circuito sencillo: encender un led.

Los pasos a seguir son:
- [x] Calcular el circuito para encender un LED.

El circuito es el siguiente:

![image](https://github.com/user-attachments/assets/0e52d54c-4ba9-4d26-a328-739d33ce8a8b)


- [x] Tener en cuenta la alimentación del LED.
- [x] Seleccionar el LED.

Para seleccionar el led tenemos que tener en cuenta el color, tamaño, luminosidad y su Hoja de datos.


- [x] Calcular la resistecia de polarización.

Realizando todos los pasos anteriores, nos queda el siguente circuito:

![image](https://github.com/user-attachments/assets/89eb936e-d851-4fdb-9ade-e227d59dc040)

## Proceso de diseño

Nuestro objetivo es hacer placas con dos o más LEDs y para ello lo primero que hay que hacer es diseñar el esquema de circuito.

El circuito anterior lo ampliamos a 2 LEDs.

<p align="center">
<img src="https://github.com/user-attachments/assets/28bfc38f-9fba-474c-9f3b-49f1333e4b08"
width="600">
</p>


## Puesta en marcha de KiCad

Para instalar KiCad entramos en la siguiente página: [KidCad](https://www.kicad.org/)

Tenemos que seguir los siguentes pasos para instarlo (Hay que asegurarse que utilizamos la version 8.0):

``` sh
sudo add-apt-repository ppa:kicad/kicad-8.0-releases
sudo apt update
sudo apt install kicad
```

Tras la instalación ya podemos utilizar KiCad

<p align="center">
<img src="https://github.com/user-attachments/assets/16970a37-d999-4156-b617-15d6447d0ade"
width="600">
</p>
