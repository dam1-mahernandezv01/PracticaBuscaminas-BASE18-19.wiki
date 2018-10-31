## Mejoras propuestas

He introducido varios cambios a lo propuesto inicialmente en el ejercicio. Los cuales podemos enumerar:
1. Al acabar la partida despejamos todo el tablero para para poder ver donde estaban las minas, y en estas ponemos un fondo rojo para diferenciarlas claramente.
1. He establecido un sonido al abrir cada casilla.
1. Establecida una dificultad variable, para ello he tenido que realizar varios cambios.
     * Pedir la dimensión del lado del tablero y del número de minas, creando varios métodos y asegurando el buen ingreso de los datos.
     * Establecer las dimensiones del juego con relación a las dimensiones del lado del tablero.
     * Cambiar la creación de las mallas de la clase Ventana Principal con relación a las dimensiones del lado del tablero,
para ello he cambiado las variables minas y dimensión a static para acceder a ellas directamente desde la clase Control de Juego.