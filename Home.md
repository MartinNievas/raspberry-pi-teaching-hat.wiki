# raspberry-pi-teaching-hat wiki!

## Descripción
La raspberry-pi-teaching-hat es una placa diseñada especialmente para fines educativos, para permitir un aprendizaje rápido y fácil de los conceptos de programación utilizados en la materia informática 1. La misma también puede servir como base a nuevos proyectos. Un HAT es una placa complementaria para la raspberry pi, que se ajusta a un conjunto específico de reglas.

## Características
El hat está diseñado para implementar programas de bajo nivel, comúnmente utilizados en los primeros años de las carreras de ingeniería electrónica. El mismo, se conecta a una Rasberry Pi, ampliando sus capacidades, entre las cuales podemos mencionar:

- 3 pulsadores con circuito anti rebote
- 8 LEDS indicadores
- 1 Puerto I2C (compatible directo en pines con MPU6050)
- 1 Puerto I2C para uso general
- 1 Puerto PWM

[[images/pinout.png]]

## Carcasa
El proyecto también cuenta con un gabinete impreso en 3D, lo que facilita la manipulación por parte de los estudiantes. La misma es para evitar el contacto directo con el circuito impreso de la raspberry, y evitar posibles descargas estáticas.

[[images/case_ensamble.png]]


En el siguiente [link](https://github.com/MartinNievas/raspberry-pi-teaching-hat/tree/master/case) podemos encontrar:
- archivos para imprimir en 3D (stl)
- Código fuente del modelo de FreeCAD (V 0.18.4) para modificar.

Los modelos *stl* para imprimir también pueden ser descargados mediante los siquientes links desde el repositorio:
- [base](stl/bottom.stl)
- [tapa](stl/top.stl)

O mediante el link al proyecto en [Thingiverse](https://www.thingiverse.com/thing:4223768)

## Programas de ejemplo
En la carpeta *lib/* podemos encontrar diferentes códigos de ejemplo para utilizar. El código *ejemplo.c* puede servir como un muy punto de partida para la verificación de la placa, ya que realiza una prueba extensiva de los componentes. El mismo se puede compilar dentro de la carpeta *lib/* mediante:

```bash
gcc ejemplo.c && sudo ./a.out
```
Nota: sudo es necesario para acceder al pinout.

Dentro de la misma carpeta podemos encontrar un MakeFile encargado de compilar diferentes códigos de ejemplo. Se invita al usuario a probarlos. Para compilar utilizando el MakeFile, necesitamos ejecutar dentro de la carpeta *lib/*:

```bash
Make
```

Esto generará diferentes archivos ejecutables, los cuales pueden ejecutarse:
```bash
./nombre_ejecutable
```

## Videos de ejemplo

IMU + LEDS midiendo inclinación
[[https://www.youtube.com/watch?v=aloDeMrVYKk]]
