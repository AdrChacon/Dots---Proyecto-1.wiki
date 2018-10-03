- CrearMatriz() en la clase Matrix
void

>Este algoritmo genera la malla de puntos implementada como una lista de listas, utiliza un ciclo For para ir asignando la coordenada X del nodo, y otro ciclo For para asignar la coordenada Y

- buscarLista(int x, int y)
return: Nodo

>Este algoritmo busca el nodo con las coordenadas "x" y "y", primero verifica que "x" y "y" se encuentren dentro del rango de la malla de puntos generada con CrearMatriz(), si esto se cumple, crea un nodo temporal con el que va recorriendo primero los nodos por coordenada X, una vez  encuentra el nodo con la coordenada X, recorre por las coordenadas Y hasta que encuentre el nodo indicado, y lo retorna.

- ConnectDots(Nodo A, Nodo B)
void

> El método ConnectDots llama a la función RecorrerCaminos en un if, para comparar si se formará una figura, si la condición es verdadera, se añaden los puntos al ArrayList de conexiones de cada nodo (A y B), y posteriormente se realiza un recorrido por los nodos para cambiar la bandera (boolean) IsSeen a falso; en caso de que no se cumpla la condición,  simplemente se agregan las conexiones a cada nodo.

- RecorrerCaminos(Node Current, Node Final)  
return: Nodo

> Este método recorre las conexiones del nodo Current para intentar llegar al nodo final, primero marca al nodo Current como visto, luego entra en un ciclo For, en este ciclo se verifica si el nodo en posición Iter del ArrayList de conexiones del nodo ya fue visitado, si se cumple, no realiza ninguna acción, de lo contrario, comprueba que el nodo en posición Iter sea igual a nodo Final, si se cumple, añade el nodo al ArrayList Figure y retorna el nodo Final, en caso contrario, llama la función de forma recursiva y la compara con Final, en caso de que sea igual, se añade el nodo Current a Figure y se retorna final,  en caso contrario, no realiza ninguna acción y prosigue con el ciclo For; en caso de que nunca se encuentre el nodo Final, se retorna nulo.