## Huffman
Huffman Coding es un algoritmo de compresión de datos sin pérdida. Se basa en un método de clasificación de frecuencia de caracteres en un mensaje dado, usa un árbol binario que permite codificar y decodificar cualquier secuencia de mensajes en mensajes codificados más cortos y un método para volver a ensamblar en el mensaje original sin perder ningún dato.

## Handshake
Algoritmo con el que se puede determinar si, al enviar un mensaje, el receptor recibe el mensaje completo. El algoritmo funciona determinando el tamaño del mensaje que va a enviar y cuando lo ha enviado, determina el tamaño del dato que se recibe; si coinciden, se envió correctamente, sino, divide el mensaje en partes y lo envía así (esto continua hasta que el archivo llegue correctamente).

## Reposición de daños (RAID 5)
Algoritmo que permite a un sistema de datos, reponerse a un eventual daño o pérdida de uno de sus elementos. Se implementó un RAID 5 en el que, al guardar un dato, lo trisecciona y guarda cada parte en ubicaciones distintas; además, en otra ubicación almacena la paridad de los datos. En caso de que una de las 4 partes esté dañada o perdida, aplicando XOR (0-1=>1, 1-0=>1, 0-0=>0, 1-1=>0) restituye la parte ausente.