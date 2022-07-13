
La siguiente guía tiene como finalidad proporcionar un estándar a la hora de añadir un juego a la biblioteca del launcher.

1. [Overview](#overview)
2. [Funcionamiento](#funcionamiento)
3. [Convenciones](#convenciones)

## OVERVIEW

![image](https://user-images.githubusercontent.com/22467336/178687091-640a91f9-7163-4a7a-ae7d-f825fdcfbfae.png)

El objetivo del launcher es agrupar todos los juegos desarrollados bajo una misma interfaz de fácil manejo y que nos permita configurar los métodos de ejecución de cada uno.

Su uso será exclusivamente para los eventos de la **Play Jam** y lo que queremos lograr con esto es que las personas puedan pasar a jugar los juegos y que estos se ejecuten _en cadena_, uno tras otro, a medida que la partida termina. Buscamos modos de juegos dinámicos, simples de entender, simples de jugar, pero difíciles de dominar. Los juegos de los 80 o los arcade son un excelente ejemplo de a que apuntamos.

## FUNCIONAMIENTO

Los **desarrolladores de juegos solo necesitan descargar el launcher** (release version) y ejecutarlo. La primera vez saldrá un error en pantalla indicando que no hay juegos:

![image](https://user-images.githubusercontent.com/22467336/178687251-e403195f-01a5-4674-a3a0-e04a7c1590c8.png)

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

5. Este detalle es el **más importante**: la aplicación debe usar un **exit code (1)** para indicar que el jugador gano la partida, **exit code (2)** para indicar que perdio y **exit code (0)** para cualquier otro caso.

![image](https://user-images.githubusercontent.com/22467336/178686036-e0f008ff-0a7c-4ce1-b53b-a9e06034d2d6.png)

Como se puede ver en el siguiente código, el launcher toma el tiempo desde que el juego se ejecuta hasta que termina y dependiendo el EXIT CODE, suma el tiempo como puntaje, resta vidas o vuelve a la pantalla principal:

![image](https://user-images.githubusercontent.com/22467336/178686481-cddb14de-4a84-431f-9a32-5aa5e187f4a9.png)

Los juegos **NO es necesario que sumen puntaje** para el jugador, a menos que sea _exclusivamente parte del gameplay_ en si. Mantener los puntos es trabajo del launcher.

6. Los juegos deben ser 2D **exclusivamente** y deben estar preparados para jugarse con 1 palanca de direcciones y 2 botones solamente.
 
7. Los juegos deben finalizar al pulsar la tecla ESC **inmediatamente** (exit code [0]).

8. Los juegos deben apuntar a partidas rápidas. Sugerimos que no duren más de 2 minutos.
