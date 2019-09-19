### Algoritmo de recorrimiento de SuperTree

* En la clase SuperTree este algoritmo se usó multiples veces, en diferentes implementaciones, para recorrer la lista.
* Consiste en: 

1. Para cada componente perteneciente a la lista de componentes sin conexiones en el output, se recorre hacia atrás como se explica en la parte 2.
2. Para recorrer todos los hijos de un componente, se verifica si este componente tiene hijo izquierdo y se llama recursivamente a esta misma función para que recorra todos los hijos del hijo izquierdo. Luego se hace lo mismo con el hijo derecho. Si no tiene hijo izquierdo o hijo derecho no se puede avanzar más en esa dirección, si no tiene hijos de ningún tipo hasta aquí llega la recursión y empieza a devolver los valores calculados, si es que se buscaba calcular u obtener algo (dependiendo de cual de las multiples implementaciones sea).
3. Finalmente se habrán recorrido todos los nodos, lo cual funciona para alterar los valores de estos, obtener un nodo particular, obtener información de todos o algunos nodos, entre otras funciones.

### Algoritmo de calculo de resultados finales en el SuperTree

* Se usa el algoritmo de recorrimiento para que cada componente calcule su salida y que el componente siguiente la use para calcular la suya. Al final todos los componentes tienen su salida calculada, por lo cual es suficiente recorrer la lista de nodos sin output conectado para obtener de allí los resultados finales.

### Algoritmo de calculo de tabla de verdad

* En este caso se crea una matriz que representa la tabla de verdad, con valores booleanos. 
* Se llena la tabla de verdad con todas las posibles combinaciones de entradas (los inputs libres se obtienen mediante el algoritmo de recorrimiento). Las posibles combinaciones se calculan sabiendo que debe haber una permutación, se usan  ciclos dobles for que se encargan de poner en la tabla de verdad 1 s y 0 s en las entradas de manera que la primera entrada(columna) tiene en la tabla de verdad la mitad de sus valores(filas) en 0 s y la mitad en 1 s; la segunda tiene un cuarto en 0 s, un cuarto en 1 s, un cuarto en 0 s y otro cuarto en 1 s y así hacia adelante. La cantidad de valores (filas) por cada entrada es igual a 2 elevado a la cantidad de entradas.
* Luego para cada combinación de entradas (una linea en la matriz es una combinación), se calcula el output del circuito y se escribe el output en la matriz de tabla de verdad para cada OutputTag. Esto se repite para todas las lineas de la matriz.
* Finalmente se crea una matriz de String que sea igual a la anterior, pero incorpora el nombre de cada entrada o salida en la primera fila.

### Algoritmo de recorrimiento de lista simplemente enlazada

* En este caso, la lista se recorre accediendo al siguiente nodo repetidamente, hasta que ya no hallan más nodos o se halla llegado al nodo que se quería obtener
* Para agregar elementos al final se recorre hasta llegar al ultimo nodo, se crea un nuevo nodo y se agrega su referencia al último.

### Algoritmo de autoconexión de componentes (creación automática de líneas)
* Este algoritmo funciona de la siguiente manera:

1. Se intentan conectar los Tags con una línea horizontal o vertical, si lo logra termina el algoritmo, en otro caso continua al paso 2.
2. Si lo anterior no es posible entonces se intenta conectar mediante 2 lineas, para la primera se intenta iterativamente todos los valores posibles de longitud para averiguar si a partir de alguno de estos se puede crear otra linea recta hacia el tag final. Si logra encontrar una combinación favorable, aquí termina el algoritmo.
3. Si el algoritmo no ha terminado se intenta conectar iterativamente con 3 lineas, si falla con 4, si falla con 5 y así sucesivamente.

* Este algoritmo toma como incorrectas las lineas que atraviesan a los componentes inicial y final, se intentó implementar que evitara a todos los componentes pero dada la complejidad temporal de este algoritmo los tiempos de ejecución eran excesivamente altos. 





