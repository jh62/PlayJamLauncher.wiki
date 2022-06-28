
La siguiente guía tiene como finalidad proporcionar un estándar a la hora de añadir un juego a la biblioteca del launcher.

1. [Overview](#overview)
2. [Funcionamiento](#funcionamiento)
3. [Convenciones](#convenciones)

## OVERVIEW

![Godot_v3 4 4-stable_win64_FubidCPyRA](https://user-images.githubusercontent.com/22467336/176115577-6f66bb6c-df0d-413c-b87c-d6b5836ca9e9.gif)

El objetivo del launcher es agrupar todos los juegos desarrollados bajo una misma interfaz de fácil manejo y que nos permita configurar los métodos de ejecución de cada uno.

Su uso será exclusivamente para los eventos de la **Play Jam** y lo que queremos lograr con esto es que las personas puedan pasar a jugar los juegos y que estos se ejecuten _en cadena_, uno tras otro, a medida que la partida termina. Buscamos modos de juegos dinámicos, simples de entender, simples de jugar, pero difíciles de dominar. Los juegos de los 80 o los arcade son un excelente ejemplo de a que apuntamos.

## FUNCIONAMIENTO

Los **desarrolladores de juegos solo necesitan descargar el launcher** (release version) y ejecutarlo. La primera vez saldrá un error en pantalla indicando que no hay juegos:

![Play_Jam_Launcher_P5hSboAFlz](https://user-images.githubusercontent.com/22467336/176120037-19d89909-5bb9-407a-b676-9d6df8c256fd.png)

En ese momento, el subdirectorio **.games** será creado. Ahí mismo se colocan todos los juegos que se desean ejecutar desde el launcher.

![explorer_cX9dLn9Tet](https://user-images.githubusercontent.com/22467336/176120641-8c3c5b81-1f09-4fa5-95b2-08b3241be3f8.png)

Los juegos tienen requerimientos para que funcionen correctamente. Estos están detallados en el apartado [convenciones](#convenciones).

El archivo de configuración **config.cfg** sirve para darle un control fino al launcher, modificando su comportamiento según la necesidad de la situación. 

Por el momento únicamente cuenta con una variable, pero se expandirá su uso en el futuro.

## CONVENCIONES

1. Los juegos deben tener la siguiente estructura:

Una carpeta contenedora

![explorer_ujT7Mr8Luh](https://user-images.githubusercontent.com/22467336/176122179-90a6709c-b0da-47bd-a680-cd512922df3f.png)

Y dentro un ejecutable **.exe** y un archivo **thumb.png** de 512x512 (recomendado). Es opcional, pero también recomendado, agregar a ese thumbnail los nombres de los desarrolladores o cualquier información relevante que se desee comunicar al público.

![explorer_tt08vqGSPY](https://user-images.githubusercontent.com/22467336/176121750-876c76f5-7082-476b-a516-b3279de8da3e.png)

2. El nombre de la carpeta debe ser el nombre del juego y el mismo debe tener solamente caracteres alfanuméricos.

3. Los juegos **NO** deben tener menú. Deben iniciar directamente la partida. **Sí** está permitido crear un SPLASH introductorio de duración máxima 1 segundo. El mismo puede contener el nombre del juego, el nombre de los creadores o alguna directiva del gameplay. Buscamos mantener la continuidad de las partidas y la dinámica.

4. Los juegos deben tener una dificultad incremental (en lo posible). Por el momento, no es necesario puntaje. La app va a tomar el tiempo entre partida y partida y cuando el jugador se quede sin vidas, ese tiempo será su puntaje.

5. Cuando el jugador pierde, la aplicación debe enviar un exit code (1). Caso contrario (0). Esto es importante para comunicar al launcher de vuelta como finalizó esa partida y poder sumar puntos, restar vidas, etc.

6. Los juegos deben ser 2D **exclusivamente** y deben estar preparados para jugarse con 1 palanca de direcciones y 2 botones solamente.
 
7. Los juegos deben finalizar al pulsar la tecla ESC **inmediatamente** (exit code [0]).

8. Los juegos deben apuntar a partidas rápidas. Sugerimos que no duren más de 2 minutos.
