3# Sistemas Operativos — Final simulado 1

> Estilo parciales 2026. Todos los ejercicios valen lo mismo. Tiempo sugerido: 3 h.
> Solución: [[Final simulado 1 - solucion]]

---

## Ejercicio 1

Se compila y ejecuta el siguiente programa (`./a.out`, sin argumentos). Suponga que ninguna llamada falla.

```c
int main(void) {
    pid_t a = fork();
    pid_t b = fork();
    if (a == 0 && b == 0) { 
	    printf("c\n");
    } else if (a == 0) {
	    printf("h\n");
    } else if (b == 0) {
	    printf("p\n");
    } else { 
	    wait(NULL); // espera cualquier hijo
	    printf("P\n"); 
    }
    return 0;
}
```

a) ¿Cuántos procesos hay en total (contando el original)? Dibujar el árbol de procesos indicando cuánto valen `a` y `b` en cada uno.

Identifiquemos que en un fork:
-1 si da error
1> si estoy en el proceso padre
0 si estoy en el proceso hijo.

Este, duplica un proceso actual

Como hacemos fork en a:
Padre -> Ejecuta (llama fork de b)
Hijo -> Ejecuta (llama fork de b) 

```
          [Proceso Original (P)]
                 a = fork()
               /            \
      (a > 0) /              \ (a == 0)
       [Padre P]            [Hijo 1]
      b = fork()           b = fork()
       /      \             /      \
(b > 0)/  (b==0)\    (b > 0)/  (b==0)\
    [P]        [p]       [h]        [c]
  a > 0      a > 0     a == 0     a == 0
  b > 0      b == 0    b > 0      b == 0
  Imprime:   Imprime:  Imprime:   Imprime:
    "P"        "p"       "h"        "c"
```

Con un total de 4 procesos. (Pues, 2^forks)
		
b) Dar **todas** las salidas posibles por pantalla (cada letra en su línea; escribirlas en una fila, ej: `hpcP`). ¿Cuántas son?

Definitivamente "P", va al final por que es el padre y este espera a que los procesos hijos esperen. O tambien si da error (el else agarra -1 y > .)
El resto, pueden intercambiar mucho pues depende mucho del scheduler y que proceso tiene mas prioridad.

Si da error: "P" (Si fallase, ya se q dice q ninguna falla, y esta bueno notarlo.)

Si no lo da, sabemos que `wait(NULL)`, espera a cualquier hijo a que termine. Por lo tanto, P puede ir impreso despues de que 1 hijo imprima. **Pero nunca despues de que 2 hijos impriman.**

Tenemos 4 letras, con 4 procesos, 4! = 24 combinaciones.

Intrepretemos cada letra:
`c`: 
Es independiente, el padre no interrumpe ni espera, por que los  hijos siempre se ejecutan. Puede ir en cualquier posicion, en cualquier momento.
**Cada hijo**:
`p`, `c`:
El padre debe esperar que al menos uno de ellos imprima.
`P`:
Imprime cuando al menos un hijo haya terminado.


P _  _  _ -> No validas, P despues de un hijo siempre.
_ _ P _ (3! = 6)
`chPp, hcPp, cpPh, pcPh, phPc, hpPc ` 
_ _ _ P (3! = 6)
`hpcP, hcpP, chpP,cphP, phcP, pchP `
_ P _ _
`cPhp, cPph, hPcp, pPch`

c) Se reemplaza `wait(NULL);` por `while (wait(NULL) > 0);`. Dar todas las salidas posibles. ¿Cuántas son?

un `wait(NULL)` es esperar al menos un hijo
un `while(wait(NULL) > 0)`, es todos los hijos.

c sigue siendo una ejecucion independiente.
pero P, ahora imprime despues de 2 hijos ejecutados.

_ _ _ P
`pchP`, `hpcP`, `phcP`, `chpP`, `cphP`, `hcpP`,
_ _ P _
`phPc, hpPc`

---

## Ejercicio 2

Secuencia de fotos en un heap de 4 KiB = 4096 bytes. Sólo una operación ocurre entre fotos. Se usa la estructura de datos de OSTEP, Capítulo 17: *"Free Space Management"*; el header de un bloque (`size`+`magic` si está alocado, `size`+`next` si está libre) ocupa 8 bytes y `size` cuenta sólo los bytes útiles. `malloc` es *first fit* sobre la free-list empezando por `head` y aloca al principio del bloque elegido; `free` inserta al principio de la free-list y no hay coalescing.

**Todo en decimal y en bytes.** La base del heap es la dirección virtual 16 KiB, o sea en Foto 0, `head = 16384`. La memoria empieza arriba y crece hacia abajo. `next = 0` es NULL.


| Entre | Operación                                                                                                                                        |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| 0 y 1 | `p1 = malloc(100)` → `p1 = 16392` // Donde empieza el header                                                                                     |
| 1 y 2 | `p2 = malloc(40)` → `p2 = 16500` // 16,384 + 8 + 100 malloc + 8 header                                                                           |
| 2 y 3 | `p3 = malloc(200)` → `p3 = 16548` // 16,492 + 8 + 40 malloc + 8                                                                                  |
| 3 y 4 | `free(p1)` // free recibe de puntero p1, o sea 16392, recupero 100 bytes asignables.                                                             |
| 4 y 5 | `p4 = malloc(64)` → `p4 = 16,464` //  16392 se recupera y es usable, pues este malloc es menor que p1. Entonces entra. 16392 + 64 + 8. First fit |
| 5 y 6 | `free(p3)` // libera un bloque de 200 + 8. Queda Size + next.                                                                                    |
a) Completar los punteros de la tabla.

`Next` conecta los bloques libres en una lista (_free-list_).
Por cada accion, hay 8 bytes que se agregan de header, el header esta siempre y puede representar: 
	Malloc: size y magic. 
	Free: size y Next.
Esto, se consume del heap. (sirve para las fotos)
El free recibe un puntero, nunca bytes o numeros.
El heap nunca recupera espacio asignado, quedan espacios libres reutilizables.
Si hago un free y el malloc siguiente es mas chico, entra en el free anterior. (Ver p4)

Los 8 bytes del header Nunca se recuperan, son reutilizados.

b) Completar todos los campos `size` y `next` de las fotos y marcar a qué bloque apunta `head` en cada una.

Un header ocupa 8 bytes. Por lo tanto, a cada size, se le restan 8 del header.
SIZE:
Foto 0 = 4096 del heap - 8 header. (4088)
Foto 1= 4088 - 100 del malloc - 8 (3980)
Foto 2 = 3980 - 40 del malloc - 8 header (3932)
Foto 3 = 3932 - 200 del malloc - 8 header (3,724)
Foto 4 = free(p1), libera 16392
```
  Foto 0            Foto 1            Foto 2            Foto 3
┌─────────────┐   ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│size:4088    │   │size:100     │   │size:100     │   │size:100     │
│next:NULL    │   │magic:1234567│   │magic:1234567│   │magic:1234567│
├─────────────┤   ├─────────────┤   ├─────────────┤   ├─────────────┤
│    ...      │   │size:3980    │   │size:40      │   │size:40      │
└─────────────┘   │next:NULL    │   │magic:1234567│   │magic:1234567│
                  ├─────────────┤   ├─────────────┤   ├─────────────┤
                  │    ...      │   │size:3932    │   │size:200     │
                  └─────────────┘   │next:NULL    │   │magic:1234567│
                                    ├─────────────┤   ├─────────────┤
                                    │    ...      │   │size:3724    │
                                    └─────────────┘   │next:NULL    │
                                                      ├─────────────┤
                                                      │    ...      │
                                                      └─────────────┘

  Foto 4            Foto 5            Foto 6
┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│size:100     │   │size:64      │   │size:64      │
│next:16748   │   │magic:1234567│   │magic:1234567│
├─────────────┤   ├─────────────┤   ├─────────────┤
│size 40      │   │size:28(100−64−8)│size:28      │
│magic:1234567│   │next:16748   │   │next:16748   │
├─────────────┤   ├─────────────┤   ├─────────────┤
│size:200     │   │size:40      │   │size:40      │
│magic:1234567│   │magic:1234567│   │magic:1234567│
├─────────────┤   ├─────────────┤   ├─────────────┤
│size:3724    │   │size:200     │   │size:200     │
│next:NULL    │   │magic:1234567│   │next:16540   │
├─────────────┤   ├─────────────┤   ├─────────────┤
│    ...      │   │size:3724    │   │size:3724    │
└─────────────┘   │next:NULL    │   │next:NULL    │
                  ├─────────────┤   ├─────────────┤
                  │    ...      │   │    ...      │
                  └─────────────┘   └─────────────┘
Free-list en la Foto 6: `head → 16540 → 16456 → 16748 → NULL`.
> Errores típicos:
> - Poner `next = 16548`: `next` apunta al **header**, no al puntero del usuario.
> - Al hacer `free`, olvidar que el `size` **no cambia**.
```

c) En la Foto 6, ¿cuántos bytes útiles libres hay en total? ¿Cuál es el `malloc(x)` más grande que se puede satisfacer?

Hay 200 + 28 + 3724
d) Sobre la Foto 6 se ejecuta `p5 = malloc(20)`. ¿Cuánto vale `p5`? ¿Cómo queda la free-list (en orden desde `head`)?

recordemos que usa first fit, como se recorre la free list:
`head → 16540 → 16456 → 16748 → NULL`.
y 16540 es el bloque de size 200, por lo tanto que ahi y la free list se modifica

Todo: practicar lo de free list.l

---

## Ejercicio 3

Esquema de paginación i386 de 32 bits (10, 10, 12) → (20, 12), páginas de 4 KiB, 2 niveles.
`CR3 = 0x0C0DE`. Cada entrada muestra el marco físico (5 dígitos hexa) y los bits de protección:
primera letra `S` sistema / `U` usuario, segunda `W` lectura-escritura / `R` sólo lectura, tercera `P` presente / `-` ausente. Las entradas no listadas son `0x00000, SR-`.

| 0x0C0DE (CR3)         | 0x0BEEF               | 0x0FACE               |
| --------------------- | --------------------- | --------------------- |
| `0x3FF: 0x0C0DE, SWP` | `0x3FF: 0x0C0DE, SWP` | `0x3FF: 0x0BEEF, URP` |
| ⋮                     | ⋮                     | ⋮                     |
| `0x003: 0x12345, SW-` | `0x003: 0x12345, UWP` | `0x002: 0x12345, UW-` |
| `0x002: 0x0FACE, URP` | `0x002: 0x0FACE, URP` | `0x001: 0x12345, UWP` |
| `0x001: 0x0BEEF, UWP` | `0x001: 0x0BEEF, UWP` | `0x000: 0x0C0DE, SWP` |
| `0x000: 0x0BEEF, UWP` | `0x000: 0x00000, SR-` |                       |

CR3 -> L2 -> L1 -> L0
Suponiendo **modo kernel**, traducir (si no se puede, indicar por qué):

Tenemos 2 niveles (L1, L0), la "3ra tabla no existe"
a) `0x00003ABC` → `0x________`
12 de OFFSET (0xABC) : 1010 1011 1100
10 bits L0:  00 0000 0011 (0x003), p
10 bits L1: 00 0000 0000 (0x000), p
L2 no existe? (No toca 0x0FACE)

L2: 0x000: 0x0BEEF ->
L1: 0x003: 0x12345

Queda 0x12345ABC

b) `0x00401010` → `0x________`
Offset(12): 0x010
L0: 00 0000 0001(0x001)
L1: 00 0000 0001(0x001)

CR3 -> 0xC0D3

L1: 0x001: 0x0BEEF, UWP ->
L0: 0x001: 0x0BEEF, UWP (Recursivo, autoreferencial)

0x0BEEF010

c) `0x00800FFF` → `0x________`
offset: 0xFFF
10 bits L0: 00 0000 0000 -> 0x000
10 bits L1: 00 0000 0010 -> 0x002

CR3 -> 0x0C0DE

L1: 0x002: 0x0FACE, URP (Pasamos a tabla face)

Usamos la tabla FACE, el proximo nivel de tradducion es de FACE

L0: 0x000: 0x0C0DE, SWP (Otra recursividad)

0x0C0DEFFF

d) `0xFFFFF004` → `0x________`
OFFSET (12): 0x004
L0 (10): 11 1111 1111 -> 0x3FF
L1 (10): 11 1111 1111 -> 0x3FF

CR3 -> 0x0C0DE.
L1: 0x3FF: 0x0C0DE, SWP
L0: es lo mismo.

0x0CODE004

e) `0x00000123` → `0x________`
OFFSET (12): 0x123
L0: 0x000
L1: 0x000

CR3 -> 0x0C0DE:
L1: 0x000: 0x0BEEF, UWP
L0: 0x000: 0x00000, SR-

No valido

f) `0x00C00777` → `0x________`
OFFSET(12): 0x777
L0(10): 00 0000 0000 -> 0x000
L1(10): 00 0000 0011 -> 0x003

CR3 -> 0x0C0DE
L1: 0x003: 0x12345, SW- 

Direccion no valida.

g) Ahora en **modo usuario**: ¿qué pasa al **leer** `0x00800FFF`? ¿Y al **escribir** `0x00801234`?

`0x00800FFF`
Offset(12): 0xFFF
L0: 00 0000 0000 0x000
L1: 00 0000 0010 0x002

Cr3 -> 0x0C0D3
L1: 0x002: 0x0FACE, URP
L0: 0x000: 0x0C0DE, SWP

No lo puede leer por S.

 `0x00801234`
Offset(12): 0x234
L0:  00 0000 0001 0x001
L1:  00 0000 0010 0x002

CR3 -> 0x0C0DE
L1: 0x001: 0x0BEEF, UWP,
L0: 0x002: 0x0FACE, URP

Si puede leer, pero no escribir.

| 0x0C0DE (CR3)         | 0x0BEEF               | 0x0FACE               |
| --------------------- | --------------------- | --------------------- |
| `0x3FF: 0x0C0DE, SWP` | `0x3FF: 0x0C0DE, SWP` | `0x3FF: 0x0BEEF, URP` |
| ⋮                     | ⋮                     | ⋮                     |
| `0x003: 0x12345, SW-` | `0x003: 0x12345, UWP` | `0x002: 0x12345, UW-` |
| `0x002: 0x0FACE, URP` | `0x002: 0x0FACE, URP` | `0x001: 0x12345, UWP` |
| `0x001: 0x0BEEF, UWP` | `0x001: 0x0BEEF, UWP` | `0x000: 0x0C0DE, SWP` |
| `0x000: 0x0BEEF, UWP` | `0x000: 0x00000, SR-` |                       |

h) Mapeo inverso de la física `0x12345678` a **todas** sus virtuales.
El offset sigue siendo el mismo.
Offset: 0x678 <- ignorar, solo se agrega al final.
Recordemos que tenemos 2 niveles. No 3.

Quien apunta a 0x12345?
Tenemos en `0x0FACE`:
0x002: 0x12345, UW- (NO valido.)
0x001: 0x12345, UWP
En `0x0BEEF`:
0x003: 0x12345, UWP
En 0x0C0DE:
0x003: 0x12345, SW- (No presente, no valido)

Entonces tenemos:
Tenemos en `0x0FACE`:
0x001: 0x12345, UWP
En `0x0BEEF`:
0x003: 0x12345, UWP

Las maneras de apuntar a estos son:
0x12345 de BEEF
L1:
0x000, 0x003 -> 0x003: 0x12345, UWP
L0:
0x001, 0x003 -> 0x003: 0x12345, UWP

Las maneras de apuntar a estos son:
0x12345 en 0x0FACE
L1:
`0x002: 0x0FACE, URP` 
L0:
0x001: 0x12345, UWP

Tenemos: 
(0x000, 0x003) = 00 0000 0000, 00 0000 0011, OFFSET: 0x678:
0x00003678

(0x001, 0x003) = 00 0000 0001, 00 0000 0011, OFFSET: 0x678
0x00403678

(0x002, 0x003)
0x00801678

i) Mapeo inverso de la física `0x0BEEF0A0` a **todas** sus virtuales.
Offset: 0x0A0

Quien apunta a beef?
En CODE:
`0x001: 0x0BEEF, UWP`
0x000: 0x0BEEF, UWP

0x3FF, y 0x001
0x3FF, y 0x000
Puede usarse un solo nivel o 2 si o si?
En Beef:
`0x001: 0x0BEEF, UWP`

en 0x0FACE
(viniendo de 0x002 de CODE)
0x3FF: 0x0BEEF, URP

Todas validas, boo
2 niveles.

0x001, 0x001: Junto los bits (Concateno)
0000 0000 0100 0000 0001 0000 1010 0000
0x004010A0

0x000, 0x001
0000 0000 0000 0000 0001 0000 1010 0000
0x000010a0

0x002, 0x3FFF
0000 0000 1011 1111 1111 0000 1010 0000
0x00BFF0A0

0x3FFF, 0x000
1111 1111 1100 0000 0000 0000 1010 0000
0xFFC000A0

0x3FFF, 0x001
11 1111 1111, 00 0000 0001, 0000 1010 0000
0xFFC010A0

---

## Ejercicio 4

Planificar con **Round Robin Q = 3** los siguientes procesos monohilo. Hay **2 núcleos** de ejecución (CPU0, CPU1). Toda la I/O es contra **un único HDD** que atiende los pedidos de a uno, en orden FIFO.

Convenciones: si en un mismo instante un proceso llega (nuevo o vuelto de I/O) y otro agota su quantum, el que llega se encola primero. Llegadas simultáneas en orden alfabético. Un núcleo libre toma el primero de la cola; si hay dos núcleos libres, CPU0 elige primero.

| Proceso | Inicio | CPU | IO  | CPU |
| ------- | ------ | --- | --- | --- |
| A       | 0      | 2   | 4   | 3   |
| B       | 0      | 4   | 3   | 1   |
| C       | 2      | 6   |     |     |

a) Completar el diagrama:

| t    | 0A,B | 1   | 2C  | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  | 11  | 12  |
| ---- | ---- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CPU0 | A    | A   | C   | C   | C   | C   | C   | C   |     |     |     |     |     |
| CPU1 | B    | B   | B   | B   |     |     | A   | A   | A   | B   |     |     |     |
| HDD  |      |     | A   | A   | A   | A   | B   | B   | B   |     |     |     |     |

b) Calcular T<sub>turnaround</sub> y T<sub>response</sub> de cada proceso.


A llega en 0, primera vez en 0 CPU, termina en 9. (9 tiempos) 
B llega en 0, primera vez en 0 CPU, termina en 9 (10 tiempos)
C llega en 2, primera vez en 2 CPU, termina en 7. (6 tiempos)
Turn arroud: Completo - llegada.
$$T_{\text{turnaround}} = T_{\text{completion}} - T_{\text{arrival}}$$
En total por proceso son 9 + 10 + 6  / 3 = 8.33

$$T_{\text{response}} = T_{\text{first\_run}} - T_{\text{arrival}}$$
0 - 0, 0- 0, 2-0 = 0

c) ¿Qué cambia si cada proceso tuviera su propio dispositivo de I/O (las I/O pueden solaparse)?
No hay FIFO y los procesos terminan mas rapido, 

---

## Ejercicio 5

Atomicidad **línea a línea**.

**a)**

| Inicialización | `i = 1` |
|---|---|
| P0 | P1 |
| `while (i < 33) {`<br>`    i = i * 2;`<br>`}` | `while (i < 33) {`<br>`    i = i * 4;`<br>`}` |

Dar todos los valores finales de `i` de menor a mayor, y un escenario para el mayor.

Primero, veamos que valores internos, por individual, alcanzan los procesos.
Tomemos en cuenta la atomicidad. El valor se puede ejecutar inmediatamente y el otro ni tomo el while:
Puede pasar que justo calculo 64, y no ejecuto la ultima linea para salir del while y cambio de programa por el scheduler. 
P1: 4, 16, 64, 128...
P0: 2, 4, 8, 16, 32, 64, 256
El valor minimo es 64. Que puede darse por que itero todo P1, o todo p0 sin intercalar.

El valor maximo, 256, se puede dar por atomicidad, ejemplos:
P0: i=32, i = 32 * 2 -> P1: i = 64, i = 64 * 4 = 256. 


Un valor intermedio, es 128, p0 llega a 32, y ejecuta p1, haciendo 32 * 4, 128

64, 128, 256
**b)**

| Inicialización                                | `i = 0`                                       |
| --------------------------------------------- | --------------------------------------------- |
| P0                                            | P1                                            |
| `while (i < 20) {`<br>`    i = i * 2;`<br>`}` | `while (i < 20) {`<br>`    i = i + 3;`<br>`}` |

Dar todos los valores finales de `i` de menor a mayor. Dar un escenario para el menor y otro para el mayor.

Atomicidad tambien.

Acotemos un valor minimo y uno maximo.

El mas minimo, puede darse por solo sumar 3. Que es 20

El maximo, puede calcularse facilmente, viendo cual es valor maximo por individual en cada programa, ej en P0 su val max es 16, P1 es 18.  
MAX p0 = 16
MAX p1 = 18

Por atomicidad, puede hacer una repeticion mas, no terminar el bucle y saltar al otro proceso. Con p1 puede suceder que llegue a 18, y salte a P0, haciendo 18 * 2 = 36

Ahora, veamos valores intermedios:
P1 ejecuta hasta i = 12, y salta a p0, haciendo 12 * 2 = 24.
P1 llega a 15 y p0 * 2 = 30

21, 24, 30, 36

con 

| Inicialización                                | `i = 1`                                       |
| --------------------------------------------- | --------------------------------------------- |
| P0                                            | P1                                            |
| `while (i < 20) {`<br>`    i = i * 2;`<br>`}` | `while (i < 20) {`<br>`    i = i + 3;`<br>`}` |
Acotemos los valores, mas mini:

Puede que p1, hagallegar i + 10, y multiplique por 2 en p0, llegando a 20.

El valor maximo, puede darse por llegar p1 a 22, multiplicarse por 2 en p0, llegando a 44.

Valores intermedios pueden ser
P0 = 20, Atomicidad, p1 = 23
P1 = 13, p0, 13 * 2 = 26
P1 = 16, p0 = 16 * 2 = 32
P1 = 7, P0 = 7 *2, 14 * 2 = 28
P0 = 28, atomicidad, p1 + 3 = 31.
P1 = 20, atomicidad, p0 * 2  = 40
P1 = 4, P0 = 4 * 2, p1 = 11, ahi p0 * 2 = 22
o p1 =  p1 + 3 * 2 = 28, atomicidad, 31,
o p1 = p1 + 3 + 3 = 17 * 2 = 34, atomicidad, 37
o p1 = 4, 4 * 2. 8 * 2, 16 + 3,  atomicidad, 19  * 2 = 38
20, 22, 23, 26, 28, 31, 32, 34, 37, 38, 40, 42 44

---

## Ejercicio 6

Se borró el **dbmap**. El disco tiene 32 bloques de **512 bytes**, índices de bloque de 32 bits, todos los índices empiezan en 0 y en los bitmaps 1 = ocupado, 0 = libre. El dbmap tiene un bit por **cada bloque del disco**. Layout:

| bloque | 0 | 1 | 2 | 3 | 4–5 | 6–31 |
|---|---|---|---|---|---|---|
| contenido | boot | superbloque | ibmap | dbmap | tabla de i-nodos | datos |

Cada i-nodo tiene `size` (bytes), 8 bloques directos y 1 puntero a bloque **indirecto simple** (`ind`).

**i-node table**

| #inode | size | 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   | ind |
| ------ | ---- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0      | 64   | 6   | 7   | 8   | 9   | 10  | 11  | 12  | 13  | 14  |
| 1      | 4097 | 7   | 8   | 9   | 10  | 11  | 12  | 13  | 14  | 15  |
| 2      | 1500 | 17  | 18  | 19  | 20  | 0   | 0   | 0   | 0   | 0   |
| 3      | 1024 | 21  | 20  | 22  | 23  | 24  | 25  | 26  | 27  | 28  |
| 4      | 0    | 29  | 30  | 31  | 0   | 0   | 0   | 0   | 0   | 0   |
| 5      | 0    | 24  | 25  | 0   | 0   | 0   | 0   | 0   | 0   | 26  |
| 6      | 5000 | 25  | 26  | 27  | 29  | 30  | 31  | 17  | 18  | 19  |
| 7      | 513  | 16  | 16  | 16  | 16  | 16  | 16  | 16  | 16  | 16  |
**ibmap**

| 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1   | 1   | 0   | 1   | 0   | 1   | 1   | 0   |

**Contenido de algunos bloques de datos** (primeras entradas, como índices de 32 bits)

| bloque | [0] | [1] | [2] | [3] |
|---|---|---|---|---|
| 15 | 16 | 3 | 30 | 30 |
| 19 | 22 | 24 | 0 | 21 |
**rootdir** (i-nodo 0)

| name       | #inode |
| ---------- | ------ |
| .          | 0      |
| ..         | 0      |
| kernel.img | 1      |
| notas.txt  | 3      |
| vacio      | 5      |
| juego      | 6      |
a) Reconstruir el dbmap:
. , ..->64, 64/512= 1 bloque
Kernelimg -> 1, size 4097/512 = 8.0019 (9)
notas.txt -> 3, size 1024/512 = 2 (2)
vacio-> 5, 0/512 = 0
juego -> 6, 5000/512 = 9.76.. (10) 

| 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   | 8   | 9   | 10  | 11  | 12  | 13  | 14  | 15  | 16  | 17  | 18  | 19  | 20  | 21  | 22  | 23  | 24  | 25  | 26  | 27  | 28  | 29  | 30  | 31  |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1   | 1   | 1   | 1   | 1   | 1   | 1   | 1   | 1   | 1   | 1   | 1   | 1   | 1   | 1   | 1   | 0   | 1   | 1   | 1   | 1   | 1   | 1   | 0   | 1   | 1   | 1   | 1   | 0   | 1   | 1   | 1   |

b) ¿Cuál es el tamaño máximo de un archivo en este sistema de archivos? ¿Y si se agregara un puntero a bloque doble indirecto?

512 bytes, 32 bits,8 bloques directos, 1 indirecto.
8 * 512 bytes =  4096bytes en bloques directos

en bloques indirectos, los indices:
Numero de indices:  32/8 = 4  bytes.
Cantidad de punteros: 512/4 = 128 punteros.

Por q es 1 bloque indirecto, es 512 * 128 = 65,536 bytes
2 indirectos es 512 * 512 * 128

4096bytes + 65,536bytees  es el maxfile.

El data region es:
2^32 * 512bytes. Si el data region es menor que el max file, entonces el maxfile es el valor de data region


---

## Ejercicio 7 — Verdadero o Falso. Justificar en una o dos líneas.

a) `fork()` le devuelve al hijo el PID del padre.
No lo devuelve, solo devuelve el PID del fork creado, o sea el hijo vale 0, el papa mayor de 1, en error es -1

b) Después de un `execvp()` exitoso, los descriptores de archivo que estaban abiertos siguen abiertos en el programa nuevo. V
exec reemplaza el espacio de direcciones, pero la tabla de fds se conserva. 

c) Un proceso monohilo puede reportar `cputime` significativamente mayor que `walltime`.
walltime es el tiempo de usuario. con un nucleo y un hilo el programa es bobo y lento, causando que pase mas tiempo irl que en cpu

d) Round Robin con un quantum muy chico mejora el T<sub>turnaround</sub> promedio. F
Mejora el Tresponse. El turnaround es el tiempo que toma un proceso envolver a usar el cpu.

e) `free(p)` siempre devuelve la memoria al sistema operativo. F
Devuelve un elementos de la free list.

f) En i386 (10,10,12), un page directory o una page table ocupa exactamente un marco de 4 KiB. V
Por paginaciones, es asi. 

g) Un TLB miss implica siempre un page fault. F
TLB miss implica que tiene que re cachear las cosas. El page fault es solo si es una entrada no valida, no permiso o no existente

h) Dos procesos distintos pueden usar la misma dirección virtual y acceder a marcos físicos distintos. V
Cada propgrama tiene su propia memoria virtual privada, que no interfiere con el resto

i) Con 4 núcleos y 8 procesos CPU-bound monohilo idénticos, el walltime de cada uno es aproximadamente el doble que con 4 procesos, pero el cputime se mantiene. V
El doble de procesos, si cada proceso usa un nucleo, si es cpu bound, un proceso entra y sale en los mismos tiempos que todos pero esta limitado a la cantidad de nucleos.