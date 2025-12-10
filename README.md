# Automatización de dos lijadoras
## 1. Descripción del proyecto
El siguiente proyecto realiza la automatición de dos lijadora programado en el automata S7 1200 CPU 1214C.
Para ser controladas las lijadora se usa un panel HMI.


## 2. Vista del arbol de proyecto
Cuando se ingresa al proyecto en tia portal v15.1 lo que se ve primero es el arbol del proyecto, este proyecto tiene dos programa mas sus respectivos HMI:

**1. PLC_OFICIAL** Contiene la programción en ladder y SCL para la automatización de dos lijadoras.

**2. HMI_OFICIAL** El HMI corresponde a las dos lijadoras.

**3. PLC_LIJA_1** Contiene la programación en ladder de solo una lijadora.

**4. HMI_LIJA_1** El HMI Solo controla una sola lijadora. 

<img src="https://raw.githubusercontent.com/Rotronica/Proyecto_lijadora/refs/heads/master/Picture/Arbol_del_proyecto.png" width="500" height="500" />

## 3. Vista de los menus principales
Menu principal para dos lijas

<img src="https://raw.githubusercontent.com/Rotronica/Proyecto_lijadora/refs/heads/master/Picture/HMI_principal_dos_lijas.png" width="500" height="500" />

Menu principal para una lijadora

<img src="https://raw.githubusercontent.com/Rotronica/Proyecto_lijadora/refs/heads/master/Picture/HMI_principal_una_lija.png" width="500" height="500" />

## 4. Explicación de la interfaz que controla una lijadora
Cuando se hace click en la opción **Lijadora** se tiene la siguiente interfaz:

<img src="https://raw.githubusercontent.com/Rotronica/Proyecto_lijadora/refs/heads/master/Picture/Una_lija_monitoreo.png" width="500" height="500" />

En esta interfaz se puede ver la visualización de una lijadora esto permite monitorear la lijadora para cualquier tipo de accion que realice, para poner en marcha la lijadora se realiza los mismos pasos que se hacia cuando estaba con lógica cableada, se tiene las siguientes interfaces:
## 5. Lija superior
La interfaz de esta lija trada de imitar al tablero físico, Para poder hacerlo más monitoreable se utilizaron graficos visualizadores estos graficos nos indica la acción que se esta realizado sobre la máquina, este caso se enciedo el selector de comando **On-Off Comando** a la vez que se enciende el tesador, para luego iniciar el arranque de la lijadora superior, en monitoreo se puede ver que el motor esta realizando el encendido arranque Estrella-Triangulo :

<img src="https://raw.githubusercontent.com/Rotronica/Proyecto_lijadora/refs/heads/master/Picture/Tablero_superior.png" width="500" height="500" />

Si se activa algunos pulsadores y retornamos atras podemos ver el estado en como se encuentra la lijadora:

<img src="https://raw.githubusercontent.com/Rotronica/Proyecto_lijadora/refs/heads/master/Picture/monitoreo_lija_uno.png" width="500" height="500" />

## 6. Lija inferior
La interfaz de la lija inferior se muestra en la siguiente imagen:

<img src="https://raw.githubusercontent.com/Rotronica/Proyecto_lijadora/refs/heads/master/Picture/Tablero_inferior.png" width="500" height="500" />
Cuando se activa los pulsadores de la lijadora  inferior y regrasamos atras nuevamente, podemos ver el monitoreo de la lijadora:

<img src="https://raw.githubusercontent.com/Rotronica/Proyecto_lijadora/refs/heads/master/Picture/monitoreo_2.png" width="500" height="500" />

La opcion **Vista Aspiradora** nos permite encender y apagar la aspiradora, en la imagen se puede ver que la aspiradora ya esta encendido:

<img src="https://raw.githubusercontent.com/Rotronica/Proyecto_lijadora/refs/heads/master/Picture/Aspiradora.png" width="500" height="500" />

## 7. Ajustes de la lijadora
Para realizar los ajustes de la lija se tiene una opción **Ajustes de la lijadora**, esta opción permite el ajuste de los tiempos de arranque de los motores de la lijadora superior e inferior que tienen una configuración arranque estrella-triangulo. Ademos permite el ajuste de tiempos del cinturon de lija el cual permite que se active el freno cuando supere su tiempo programado, se tiene el tiempo entre tablas para la opcion en automático y finalmente el boton que permite ajustar la lija superior:

<img src="https://raw.githubusercontent.com/Rotronica/Proyecto_lijadora/refs/heads/master/Picture/Ajustes_maquina_uno.png" width="500" height="500" />

Por defecto ya trae los valores para los tiempos si se quiere cambiar estos datos que aparecen por defecto se tiene que cambiar los tiempos en el modulo bloque de datos **Datos_tiempo**.

<img src="https://raw.githubusercontent.com/Rotronica/Proyecto_lijadora/refs/heads/master/Picture/Bloque_DB.png" width="500" height="500" />

y se tiene varias estructura de datos, en estas estructuras se puede realizar los cambios de datos para datos por defecto:

<img src="https://raw.githubusercontent.com/Rotronica/Proyecto_lijadora/refs/heads/master/Picture/bloque_de_datos_tiempo.png" width="500" height="500" />

### 7.1 Ajuste altura de la lija superior
Este boton nos permite configurar la altura la lija superior dependiendo del grosor de las tablas y el espesor a lijar:

<img src="https://raw.githubusercontent.com/Rotronica/Proyecto_lijadora/refs/heads/master/Picture/subir_bajar_lija_superior.png" width="500" height="500" />

## 8. Monitoreo en caso de que se presione uno de las botoneras de emergencia
Existe cuatro botoneras de Parada de emergencia un PE para la lijadora superior, otro para la lijadora inferior, un PE ubicado en la lijadora otro PE ubicado por donde la mesa hidraulica que detienen todo la maquina en caso de existie una emergencia, en el proyecto se tiene implementado el monitoreo de los pulsadores PE:
1. En la imagen se puede ver que PE se presiono en la lijadora superior.

<img src="https://raw.githubusercontent.com/Rotronica/Proyecto_lijadora/refs/heads/master/Picture/PE_superior.png" width="500" height="500" />

2. En la imagen se puede ver que se presiono PE_A1 ubicado en la lijadora, el cual apaga toda la máquina.

<img src="https://raw.githubusercontent.com/Rotronica/Proyecto_lijadora/refs/heads/master/Picture/PE_Centro.png" width="500" height="500" />

## 9. Monitoreo en caso de que el motor se encuentre en falla
Muchas veces cuando existe fallas en las máquinas no podemos ver que protección de motor saltó, este proyecto implementa un monitoreo de que motor se encuentra en falla o apagado.
Cuando existe un fallo por ejemplo el motor se que hace girar los ridillo de la cinta transportadora se puede ver que el motor esta apagado y con un simbolo que nos dice que el motor esta apagado y con fallas, a la vez aparece un pulsador **Falla M3** que nos indica que se tiene que presionar una vez resuelta la falla:

<img src="https://raw.githubusercontent.com/Rotronica/Proyecto_lijadora/refs/heads/master/Picture/Falla_rodillo.png" width="500" height="500" />

De esta manera cuando exista una falla en cualquier motor se podrá monitorear a la vez que apareceran botones que se tienen que presionar una vez solucionado la falla del motor.
## 10. Simulación en PLCSIM
Para simular el proceso existen condiciones que se deben activar como el presostato los finales de carrera en la mesa hidraulica que nos indica que y se tienen las tablas e iniciar el proceso.

<img src="https://raw.githubusercontent.com/Rotronica/Proyecto_lijadora/refs/heads/master/Picture/C_I_Una_lija.png" width="500" height="500" />

## 11. Acceso a los planos electricos
[Click aquí para ver los planos electricos](https://github.com/Rotronica/Proyecto_lijadora/tree/master/Planos)

[Click aquí para ver simulación en CADESIMU](https://github.com/Rotronica/Proyecto_lijadora/tree/master/CADESIMU)

## 12. Acceso al programa en tia portal v15.1

[Click aquí para descargar el programa](https://1024terabox.com/s/1uV8RM4da2Xq6htD_Bcm90g)

## Autor

- [Rodrigo Calle Condori](https://github.com/Rotronica) 
