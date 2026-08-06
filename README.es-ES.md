

# Flappy Bird

## Descripción
Este es un juego de Flappy Bird codificado en Lenguaje de Descripción de Hardware (HDL) `Verilog` para la placa `FPGA` `Basys 3 Artix-7`.

## Cómo jugar
El juego es sencillo. El jugador controla un pájaro y este no debe tocar las tuberías. El pájaro puede moverse hacia arriba o hacia abajo presionando las teclas `W` o `S` respectivamente. El pájaro seguirá moviéndose en la dirección en la que se movió por última vez hasta que el jugador presione la otra tecla. El pájaro morirá si toca las tuberías o el suelo. El jugador puede reiniciar el juego presionando la tecla `R`. La puntuación se muestra en el display de siete segmentos de la placa FPGA.

## Cómo ejecutarlo
1. Descarga el proyecto.
2. Abre el proyecto **finalEDA** en `Vivado`.
3. Genera el bitstream.
4. Programa la placa FPGA.
5. Conecta el monitor VGA al puerto VGA de la placa FPGA.
6. Conecta el teclado USB al puerto USB de la placa FPGA.
7. Juega.

## Capturas de pantalla
<img src="flappy.jpg" alt="game" width="300">
<img src="Report/score1.jpeg" alt="score" width="300">

## Agradecimientos
Este proyecto se realizó como parte del curso **EE/CS 172/130 Digital Logic and Design** en **Habib University, Karachi**. El curso fue impartido por [Junaid Ahmed Memon](https://eng.ox.ac.uk/people/junaid-ahmed-memon/).

## Autores
- [Ali Asghar Chakera](https://github.com/aliasgharchakera)
- [Azeem Haider](https://github.com/A-Haider13)
- [Musab Sattar](https://github.com/musabsattar70)
- [Shahid Mahmood](https://github.com/MshahidMahmood)
