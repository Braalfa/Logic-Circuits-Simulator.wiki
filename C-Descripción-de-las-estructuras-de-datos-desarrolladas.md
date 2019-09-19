### Lista simplemente enlazada

* Se implementó una lista simplemente enlazada, la cual se creo de manera genérica para poder almacenar el tipo de dato que sea necesario. Esta lista consiste en una serie de nodos enlazados mediante un puntero, la lista contiene el puntero al primer elemento.
* Los métodos más importantes de esta lista son los siguiente:

1. addEnd(T element): Agrega el elemento element al final de la lista.
2. addStart(T element): Agrega el elemento element al inicio de la lista.
3. isEmpty(): Retorna true si la lista está vacia, false en caso contrario.
4. count(): Retorna un entero que indica la cantidad de elementos en la lista.
5. get(int i): Retorna el i-ésimo elemento de la lista.
6. isContained(T element): Retorna true si element está en la lista.
7. delete(T element): Elimina el element de la lista, si se encuentra en ella.
8. addAll(List<T> list): Agrega todos los elementos de list a la lista.

### SuperTree

* Se implementó una variación de la lista enlazada, en este caso SuperTree contiene una lista de Nodos iniciales, que contienen a los componentes cuyo output no está conectado a otro componente.
* Cada Nodo de este tipo tiene dos referencias hacia atrás, que apuntan a los Nodos de los componentes conectados con los inputs del componente. También cada nodo tiene una lista de los nodos que contienen a los componentes que se conectan con el output del componente.
* Esta lista enlazada está diseñada para recorrerse hacia atrás de manera recursiva, y de esta manera se programaron sus principales algoritmos.

* Los principales métodos de esta estructura de datos son:
1. getNode(Component component): Obtiene el nodo en el cual se encuentra algún componente.
2. getInstance(): Implementa la clase como un singleton, ya que solo se necesita una instancia de esta clase en el programa.
3. calculateOutput(): Calcula el valor de output en cada uno de los componentes.
4. willFeedBack(NodoComponent match, NodoComponente current): Revisa si podría haber retroalimentación al conectar match con current, retorna true si es así.
5. getTrueTable(): Calcula en una matriz la tabla de verdad de todo el circuito, y la retorna.
6. connect(Component parent, Component child, int inputNumber): Conecta dichos componentes dentro de la lógica del superTree.
7. disconnect(Component component): Desconecta al component del superTree, y se agrega en la lista de componentes sin output.
8. remove(Component component):Desconecta al component del superTree, y lo elimina por completo de este.












