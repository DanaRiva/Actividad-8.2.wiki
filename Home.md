# Actividad 8.2 
Dana Marian Rivera Oropeza - A00830027

Antes de empezar con el código tenemos que plantear las diferentes rotaciones y traslaciones necesarias para llegar a cada uno de los puntos indicados, en mi caso esto lo realizo antes de iniciar con el código para planear los movimientos requeridos, después de eso instalamos los add-ons necesarios para generar las simulaciones e implementar las animaciones.

Iniciamos el código limpiano la pantalla y las variables anteriores
``` matlab
clear all
close all
clc
```

Generamos las matrices de transformación para cada uno de los movimientos y declaramos una posición inicial de la que se deriban los demás movimientos.
En este caso son las matrices que utilicé para el tercer ejercicio, donde le di valores arbitrarios a las distancias marcadas.
``` matlab
H0=SE3;
H1=SE3(rotz(pi), [0 0 0]);
H2=SE3(rotx(0), [0 -2 0]);
H3=SE3(rotx(0), [0 -3 0]);
H4=SE3(rotx(0), [0 0 5]);
H5=SE3(rotx(0), [-4 0 0]);
```

Reducimos los movimientos a variables manejables, combinando los movimientos generados con las posiciones anteriores o en su defecto la posición inicial.
``` matlab
H20= H1*H2;
H30= H20*H3;
H40= H30*H4;
H50= H40*H5;
```

Iniciamos con las graficaciones, generamos el plano que se usará de fondo y antes de eso utilizamos 'plot3(0,0,0)' para que la gráfica se genere en 3D.
``` matlab
plot3(0, 0, 0);
axis([-1 15 -1 15 -1 15]); grid on;
hold on;
```

Realizamos la graficación del punto inicial, seguimos con el primer movimiento utilizando las variables que reducimos anteriormente con el movimiento correspondiente para que se genere la animación con la transición de las posiciones, se agrega una pausa para que se pueda apreciar el movimiento y que el código avance hasta tener una instrucción del teclado y al pasar con todos los movimientos previstos para la figura se hace un display de la posición final.
``` matlab
trplot(H0,'rgb','axis', [-1 4 -1 6 -1 2])
pause;
tranimate(H0, H1,'rgb','axis', [-1 4 -1 6 -1 2])
pause;
tranimate(H1, H20,'rgb','axis', [-1 4 -1 6 -1 2])
pause;
tranimate(H20, H30,'rgb','axis', [-1 4 -1 6 -1 2])
pause;
tranimate(H30, H40,'rgb','axis', [-1 4 -1 6 -1 2])
pause;
tranimate(H40, H50,'rgb','axis', [-1 4 -1 6 -1 2])
disp(H50)
```

## Resultados

### Transformación 1
![rot1](https://github.com/DanaRiva/Actividad-8.2/assets/100874942/b8d5cf38-14ba-4410-a0fd-bb480b334e53)

### Transformación 2
![rot2](https://github.com/DanaRiva/Actividad-8.2/assets/100874942/05d1705a-03ff-45b3-95cd-f83f01f2c28d)

### Transformación 3
![rot3](https://github.com/DanaRiva/Actividad-8.2/assets/100874942/ed320009-6f27-471e-a2fb-5c64a86a1fba)

### Transformación 4
![rot4](https://github.com/DanaRiva/Actividad-8.2/assets/100874942/f178e47e-0f64-48ac-9230-140ad0b74d90)
