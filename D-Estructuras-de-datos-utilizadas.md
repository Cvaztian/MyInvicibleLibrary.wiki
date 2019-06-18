## Lista doblemente enlazada genérica
Lista compuesta por objetos de tipo T, es decir, genérica, donde cada uno tiene una referencia al siguiente y anterior nodo, de modo que facilita los recorridos a través de ellas.

## Arbol binario tipo Huffman
Árbol binario compuesto de objetos de tipo Nodo, que contienen un caracter y una frecuencia del mismo, con el que se decodifica el código binario Huffman. Para decodificar se recorre el subarbol izquierdo si en el codigo Huffman hay un 0, derecho si es 1, repite hasta llegar a un nodo hoja donde está el caracter y vuelve a empezar a buscar desde la raíz.

## Nodo tipo Huffman
Nodo que contiene un carácter, una frecuencia del carácter, una referencia al nodo izquierdo y otra al derecho. Si es un nodo raíz, el carácter es _ y si es hoja, la frecuencia es 0.