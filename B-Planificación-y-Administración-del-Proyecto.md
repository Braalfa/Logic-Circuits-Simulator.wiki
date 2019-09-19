# Lista de Features e Historias de Usuario

## Historias de Usuario en Orden de Criticalidad

1-Yo como usuario quiero simular circuitos lógicos, y ver su tabla de verdad, con el fin de facilitar mi trabajo

2-Yo como usuario quiero agregar componentes con el fin de crear mi circuito lógico

3-Yo como usuario quiero poder introducir los valores iniciales con el fin de simular correctamente el circuito

4-Yo como usuario quiero una interfaz intuitiva con el fin de facilitar el uso de la aplicación

5-Yo como usuario quiero poder eliminar componentes con el fin de modificar mi circuito

6-Yo como usuario quiero poder cambiar las conexiones de los componentes con el fin de cambiar el funcionamiento de mi circuito

7-Yo como usuario quiero guardar mis circuitos lógicos con el fin de usarlos en el futuro

8-Yo como usuario quiero poder seleccionar los circuitos guardados con el fin de continuar mi trabajo

9-Yo como usuario quiero poder mover los componentes con el fin de ordenar el circuito para entenderlo mejor

## Features

### Edición y Creación de circuitos lógicos

1,2,3,5,6,9

### Almacenamiento y Recuperación de circuitos lógicos

7,8

### GUI
4

# Plan de iteraciones

- Desarrollo de una aplicación base, que contenga un panel de componentes que se puedan arrastrar a la ventana del circuito y se puedan mover y eliminar: 2,4,5,9

- Desarrollar un método para conectar gráficamente los componentes y para introducir los valores iniciales: 3,6

- Implementar una lista para guardar las conexiones existentes entre los diferentes componentes: 1

- Implementar un método para simular la salida del circuito lógico: 1

- Mejorar la interfaz para volverla intuitiva y visualmente agradable: 4

- Implementar el almacenamiento y recuperación de circuitos guardados: 7,8

# Descomposición de cada historia de usuario en tareas

1-Yo como usuario quiero simular circuitos lógicos con el fin de facilitar mi trabajo

- Implementar a lo interno del programa un método para la simulación de circuitos lógicos.
- Implementar en la interfaz una manera de visualizar los resultados.

2-Yo como usuario quiero agregar todos los componentes necesarios con el fin de crear mi circuito lógico

- Implementar en la interfaz y en lo interno del programa, la inclusión de una cantidad cualquiera de componentes

3-Yo como usuario quiero poder introducir los valores iniciales con el fin de simular correctamente el circuito

- Agregar a la interfaz un método para introducir las condiciones iniciales al circuito

4-Yo como usuario quiero una interfaz intuitiva con el fin de facilitar el uso de la aplicación:

- Crear una interfaz básica
- Agregar panel de componentes
- Implementar la selección de componentes y su movilidad
- Implementar la conexión de componentes
- Implementar la eliminación de componentes y conexiones

5-Yo como usuario quiero poder eliminar componentes con el fin de modificar mi circuito

- Implementar código para eliminar los componentes de la interfaz.
- Implementar código para eliminar componentes de la lista de componentes.

6-Yo como usuario quiero poder cambiar las conexiones de los componentes con el fin de cambiar el funcionamiento de mi circuito

- Habilitar la edición de los componentes de manera gráfica 
- Implementar código para eliminar conexiones a lo interno del programa.

7-Yo como usuario quiero guardar mis circuitos lógicos con el fin de usarlos en el futuro

- Implementar en la interfaz una manera para guardar los circuitos lógicos.
- Idear alguna manera de almacenar los circuitos en memoria.

8-Yo como usuario quiero poder seleccionar los circuitos guardados con el fin de continuar mi trabajo

- Implementar un botón de importación de circuitos en la interfaz
- Implementar una manera de cargar los circuitos guardados al programa.

9-Yo como usuario quiero poder mover los componentes con el fin de ordenar el circuito para entenderlo mejor

- Implementar en la interfaz gráfica un método para reacomodar los componentes