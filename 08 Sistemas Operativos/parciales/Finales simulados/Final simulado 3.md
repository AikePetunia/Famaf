
---

## Ejercicio 1

```c
int main(void) {
    for (int i = 0; i < 3; i++) {
        if (fork() == 0) {
            write(1, "h", 1);
        } else {
            wait(NULL);
            write(1, "p", 1);
            break;
        }
    }
    return 0;
}
```

a) ¿Cuántos procesos se crean en total? Dibujar el árbol de procesos indicando en qué valor de `i` nace cada uno.

Una regla vital, es la de que siempre se crean 2^forks.
Sabemos que un fork:
- 0 Cuando estoy en el hijo 
- 1 cuando estoy en el padre (pid)
- -1 en caso de error

y los fd default de un proceso, son:

- 0 stdin 
- 1 stdout 
- 2 stderr

Tenemos un bucle que itera 3 veces. i {0,1,2}. En el padre, tenemos un break. Digamos, un padre espera 1 solo hijo, pero el resto de hijos van a iterar 3 veces en el bucle. 
![[Pasted image 20261201094507.png]]
Cada hijo, tiene esta seccion:
```c
 write(1, "h", 1); // y luego vuelve al inicio del fork. 
```

Cada padre: 
```c
wait(NULL);
write(1, "p", 1);
break;
```
Cada padre, espera a su hijo a que termine de imprimir. 

El padre, sale del bucle cuando imprime. Este imprime, cuando su hijo imprime.

- Primera ejecucion (Fork(), lo hace el P0.). i = 0:
-> Llamada Fork (Crea padre, crea hijo)
Hijo: Hace write y empieza de nuevo el bucle. (H0). Imprime "h". (h)
Padre: Espera a que el hijo termine su proceso. No imprime nada.

- Segunda ejecucion (Fork(), lo hace el H0) i = 1
-> Llamada Fork (Crea padre, Crea hijo)
Hijo: hace write y empieza de nuevo el bucle (H1). Imprime "h". (hh)
Padre: Espera a que el hijo termine su proceso. No imprime nada.

- Tercera ejecucion (Fork(), lo hace H1), i = 2.
-> Llamada fork (Crea padre, crea hijo)
Hijo: hace write y va al bucle. Imprime h (hhh). Ve que i = 2 y termina.
Padre: Espera a que el hijo termina su proceso. 

- Terminaron todos los procesos hijos, y los padres ejecutan el wait:
Padre: ppp

Ejecucion: hhhppp


Tenemos el proceso main (1), 3 Procesos más.
El fork duplica el proceso actual, no la cantidad de procesos actuales. (eso solo pasa si no hago distincion entre padre y hijo y vuelvo a llamar fork.)

Como tenemos 3 forks, de 1 solo proceso. Solo estoy, agregando un proceso mas.

1 fork -> Proceso padre + nuevo hijo. 
2 fork -> Hijo posterior + nuevo hijo.
3 fork -> Hijo posterior + nuevo hijo. 

4 procesos.

b) ¿Qué se imprime? ¿Hay más de una salida posible?

hhhpppp`

c) Se borra la línea `wait(NULL);`. Dar **todas** las salidas posibles. ¿Cuántas son?

- Se siguen creando la misma cantidad de procesos. 
- Ahora, i puede aumentar por el padre, o por el hijo. 
- Despues de una impresion de P, el bucle termina para p. Sin por que espera el hijo. Entonces, una impresion de p termina el hijo. y puede llegar o no a imprimir
- El programa es no atomico. O sea, p puede imprimir antes que h por el scheduler. 
- Que el padre termina no significa que el hijo no imprima 
- Los hijos quedan huerfanos si el padre termina. No significa que los hijos no impriman. 
- Siguen siendo h (3) iteraciones, nada mas que se puede meter un p y por ahi. Puede haber una p despues de cada h. (Excepcion primera iteraicon)

Empieza en P _ _ _ _ _: 
phhhpp, phhpph, phphhp, phphph, phhphp
No empiezan en P.
hhhppp, hhphpp, hphphp, hhpphp, hphhpp 


- Primera ejecucion (Fork(), lo hace el P0.). i = 0:
-> Llamada Fork (Crea padre, crea hijo)
Hijo: Hace write y empieza de nuevo el bucle i=0. (H0). Imprime "h". (h)
Padre: Hace write, y no va a esperar al hijo. 

---

## Ejercicio 2

Secuencia de fotos en un heap de 4 KiB = 4096 bytes. Sólo una operación ocurre entre fotos del heap: **complete la que corresponde y tache la otra**. 
Se usa la estructura de datos de OSTEP, Capítulo 17: *"Free Space Management"* (header de 8 bytes). En el `malloc` debe dar el parámetro de entrada y el valor del puntero de salida; en el `free`, sólo el valor del puntero de entrada. **Escribir todo en decimal.** La base del heap es la dirección virtual 16 KiB, o sea en Foto 0 `head = 16384`.

(header de 8 bytes)
 `head = 16384`.
  heap de 4 KiB = 4096 bytes.

MALLOC siempre suma header. FREE no toca el valor de output de malloc. 
Pensar que el header es asignado 1 vez y es intocable de tamaño. Sumar en free es como tener 2 headers.
Malloc antes y dsps tienen que sumar header

| Entre | malloc                                                                   | free                                               |
| ----- | ------------------------------------------------------------------------ | -------------------------------------------------- |
| 0 y 1 | `16384 + 8 = malloc(120)` // 16520                                       |                                                    |
| 1 y 2 | `16512 + 8  = malloc(56)` // 16584                                       |                                                    |
| 2 y 3 | `16576 + 8 = malloc(300)` // 16892                                       |                                                    |
| 3 y 4 |                                                                          | `free(16520)` (al q asigne de 56, resto Header)    |
| 4 y 5 |                                                                          | `free(16392)` (al que le asigne 120, resto header) |
| 5 y 6 | `16384 + 8 = malloc(56)` // malloc donde size era 120.                   |                                                    |
| 6 y 7 | `16448 + 8 = malloc(40)` // malloc de 40 en donde en primer bloque libre |                                                    |

```
         Foto 0                       Foto 1
       ┌───────────────┐            ┌───────────────┐
head → │ size: 4088    │            │ size: 120     │
       │ next: 0       │            │ magic: 1234567│
       ├───────────────┤            ├───────────────┤
       │      ...      │     head → │ size: 3960    │
       └───────────────┘            │ next: 0       │
                                    ├───────────────┤
                                    │      ...      │
                                    └───────────────┘
```

```
         Foto 2                       Foto 3
       ┌───────────────┐            ┌───────────────┐
       │ size: 120     │            │ size: 120     │
       │ magic: 1234567│            │ magic: 1234567│
       ├───────────────┤            ├───────────────┤
       │ size: 56      │            │ size: 56      │
       │ magic: 1234567│            │ magic: 1234567│
       ├───────────────┤            ├───────────────┤
head → │ size: 3896    │            │ size: 300     │
       │ next: 0       │            │ magic: 1234567│
       ├───────────────┤            ├───────────────┤
       │      ...      │     head → │ size: 3588    │
       └───────────────┘            │ next: 0       │
                                    ├───────────────┤
                                    │      ...      │
                                    └───────────────┘
```

```
         Foto 4                       Foto 5
       ┌───────────────┐            ┌───────────────┐
       │ size: 120     │     head → │ size: 120     │
       │ magic: 1234567│            │ next: 16512   │
       ├───────────────┤            ├───────────────┤
head → │ size: 56      │            │ size: 56      │
       │ next: 16884   │            │ next: 16884   │
       ├───────────────┤            ├───────────────┤
       │ size: 300     │            │ size: 300     │
       │ magic: 1234567│            │ magic: 1234567│
       ├───────────────┤            ├───────────────┤
       │ size: 3588    │            │ size: 3588    │
       │ next: 0       │            │ next: 0       │
       ├───────────────┤            ├───────────────┤
       │      ...      │            │      ...      │
       └───────────────┘            └───────────────┘
```

```
         Foto 6                       Foto 7
       ┌───────────────┐            ┌───────────────┐
       │ size: 56      │            │ size: 56      │
       │ magic: 1234567│            │ magic: 1234567│
       ├───────────────┤            ├───────────────┤
head → │ size: 56      │            │ size: 40      │
       │ next: 16512   │            │ magic: 1234567│
       ├───────────────┤            ├───────────────┤
       │ size: 56      │     head → │ size: 8       │
       │ next: 16884   │            │ next: 16512   │
       ├───────────────┤            ├───────────────┤
       │ size: 300     │            │ size: 56      │
       │ magic: 1234567│            │ next: 16884   │
       ├───────────────┤            ├───────────────┤
       │ size: 3588    │            │ size: 300     │
       │ next: 0       │            │ magic: 1234567│
       ├───────────────┤            ├───────────────┤
       │      ...      │            │ size: 3588    │
       └───────────────┘            │ next: 0       │
                                    ├───────────────┤
                                    │      ...      │
                                    └───────────────┘
```



---

## Ejercicio 3

Esquema de paginación i386 (10, 10, 12), `CR3 = 0x0A000`. Bits: `S`/`U` sistema/usuario, `W`/`R` lectura-escritura/sólo lectura, `P`/`-` presente/ausente. Las entradas no listadas son `0x00000, SR-`.

| 0x0A000               | 0x0B000               | 0x0C000               |
| --------------------- | --------------------- | --------------------- |
| `0x3FF: 0x00000, SR-` | `0x3FF: 0x0B000, SWP` | `0x3FF: 0x0B000, SWP` |
| ⋮                     | ⋮                     | ⋮                     |
| `0x002: 0x00000, SR-` | `0x002: 0x20000, URP` | `0x002: 0x20000, URP` |
| `0x001: 0x0C000, UWP` | `0x001: 0x10001, UWP` | `0x001: 0x10001, UWP` |
| `0x000: 0x0B000, UWP` | `0x000: 0x10000, UWP` | `0x000: 0x10000, UWP` |
(10, 10, 12)
L2->L1->L0
a) Traducir a física (modo kernel): 
`0x00001234`, 
OFFSET(12) : 0x234.
L0(10): 00 0000 0001
L1(10): 00 0000 0000

CR3 = 0x0A000
L1: `0x000: 0x0B000, UWP`
L0: 0x001: 0x10001, UWP -> 

Direccion: `0x100001234`

`0x00401234`, 
Offset(12): 0x234
L0(10): 00 0000 0001
L1(10): 00 0000 0001

CR3 = 0x0A000
L1: `0x001: 0x0C000, UWP`
L0:  `0x001: 0x10001, UWP`-> 

Direccion: `0x100001234

`0x00402ABC`
OFFSET(12): 0xABC 
L0(10): 00 0000 0010 0x002
L1(10): 00 0000 0001 0x001

CR3 = 0x0A000
L1: `0x001: 0x0C000, UWP` -> 
L0: `0x002: 0x20000, URP```

0x20000ABC

`0x007FF010`:
OFfset(12): 0x010
L0(10): 11 1111 1111 
L1(10): 00 0000 0001

CR3 = 0x0A000
L1: `0x001: 0x0C000, UWP` 
L0: `0x3FF: 0x0B000, SWP`

0x0B000010

`0x00800000`:
Offset(12): 0x000
L0(10): 00 0000 0000
L1(10): 00 0000 0010

CR3 = 0x0A000
L0: ``0x002: 0x00000, SR-

no existe. 
 
b) Modificar las tablas para que **baje el consumo de memoria** sin cambiar a dónde apunta ninguna dirección virtual. ¿Cuánta memoria se ahorra?

| 0x0A000               | 0x0B000               | 0x0C000               |
| --------------------- | --------------------- | --------------------- |
| `0x3FF: 0x00000, SR-` | `0x3FF: 0x0B000, SWP` | `0x3FF: 0x0B000, SWP` |
| ⋮                     | ⋮                     | ⋮                     |
| `0x002: 0x00000, SR-` | `0x002: 0x20000, URP` | `0x002: 0x20000, URP` |
| `0x001: 0x0B000, UWP` | `0x001: 0x10001, UWP` | `0x001: 0x10001, UWP` |
| `0x000: 0x0B000, UWP` | `0x000: 0x10000, UWP` | `0x000: 0x10000, UWP` |
El contenido entre tablas es muy identico. Por ejemplo L1 es literalmente L2 pero en otro nivel.

c) Supongamos que en lugar de `0x3FF: 0x0B000, SWP`, la tabla 0x0C000 tuviera `0x3FF: 0x0C000, SWP` (y 0x0B000 queda como está). ¿Sigue valiendo la modificación de b)? Justificar con una dirección virtual concreta.

| 0x0A000               | 0x0B000               | 0x0C000               |
| --------------------- | --------------------- | --------------------- |
| `0x3FF: 0x00000, SR-` | `0x3FF: 0x0B000, SWP` | `0x3FF: 0x0C000, SWP` |
| ⋮                     | ⋮                     | ⋮                     |
| `0x002: 0x00000, SR-` | `0x002: 0x20000, URP` | `0x002: 0x20000, URP` |
| `0x001: 0x0C000, UWP` | `0x001: 0x10001, UWP` | `0x001: 0x10001, UWP` |
| `0x000: 0x0B000, UWP` | `0x000: 0x10000, UWP` | `0x000: 0x10000, UWP` |
No vale mas por que se esta perdiendo informacion de un nivel de tabla, es una direccion que no se repite en L2, L1 

d) Mapeo inverso de la física `0x10001ABC` a todas sus virtuales (con las tablas originales).

| 0x0A000               | 0x0B000               | 0x0C000               |
| --------------------- | --------------------- | --------------------- |
| `0x3FF: 0x00000, SR-` | `0x3FF: 0x0B000, SWP` | `0x3FF: 0x0C000, SWP` |
| ⋮                     | ⋮                     | ⋮                     |
| `0x002: 0x00000, SR-` | `0x002: 0x20000, URP` | `0x002: 0x20000, URP` |
| `0x001: 0x0C000, UWP` | 0x001: 0x10001, UWP   | 0x001: 0x10001, UWP   |
| `0x000: 0x0B000, UWP` | `0x000: 0x10000, UWP` | `0x000: 0x10000, UWP` |

0x10001ABC 
OFFSET: ABC. 

¿Que me lleva a 0x10001?
(Pensemos que son 2 niveles, CR3 0x0A000 ->L2 -> L1/L0)
(10, 10, 12)

1. 0x000, 0x001, 0xABC.
0x000: 00 0000 0000
0x001: 00 0000 0001
0xABC: 1010 1011 1100 

0000 0000 0000 0000 0001 1010 1011 1100

0x00001ABC

2. 0x001, 0x001.
0x001: 00 0000 0001
0x001: 00 0000 0001
0xABC: 1010 1011 1100 

0000 0000 0100 0000 0001, 1010 1011 1100:

0x00401abc


---

## Ejercicio 4

Planificar con **MLFQ** de 3 colas en **1 núcleo**:

| Cola | Prioridad | Quantum |
| ---- | --------- | ------- |
| Q0   | alta      | 2       |
| Q1   | media     | 4       |
| Q2   | baja      | 8       |

Reglas:

- Un proceso nuevo entra a Q0.
- Si agota su quantum, baja una cola (en Q2 se queda).
- Si se bloquea por I/O antes de agotar su quantum, se queda en la misma cola.
- Siempre corre el primero de la cola más alta no vacía.
- Si un proceso de mayor prioridad pasa a listo, desaloja al que corre. El desalojado va al final de su cola y, la próxima vez que corra, recibe un quantum completo.
- En el mismo instante, los que llegan (o vuelven de I/O) se encolan antes que el que fue desalojado o agotó su quantum.
- No hay priority boost.

| Proceso | Llegada | CPU | IO | CPU | IO | CPU |
|---|---|---|---|---|---|---|
| A | 0 | 7 | | | | |
| B | 1 | 4 | | | | |
| C | 3 | 1 | 3 | 1 | 3 | 1 |
| D | 5 | 3 | | | | |

a) Completar el diagrama, indicando también en qué cola estaba el proceso que corre:

| t    | 0   | 1       | 2       | 3       | 4           | 5                         | 6   | 7               | 8               | 9               | 10  | 11          | 12      | 13  | 14  | 15  | 16  | 17  | 18  |
| ---- | --- | ------- | ------- | ------- | ----------- | ------------------------- | --- | --------------- | --------------- | --------------- | --- | ----------- | ------- | --- | --- | --- | --- | --- | --- |
| CPU  | A   | A       | B       | B       | C           | D                         | D   | A               | C               | B               | B   | D           | A       | A   | A   | A   | C   |     |     |
| cola | AQ0 | B llega | AQ1/BQ0 | C llega | BQ1/AQ1/CQ0 | D llega,  BQ1/AQ1/CQ0/DQ0 |     | DQ1/BQ1/AQ1/CQ0 | AQ1/DQ1/BQ1/CQ0 | CQ1/AQ1/DQ1/BQ1 |     | CQ1/AQ1/DQ1 | CQ1/AQ1 |     |     |     | CQ1 |     |     |
| I/O  |     |         |         |         |             | C                         | C   | C               |                 | C               | C   | C           |         |     |     |     |     |     |     |

b) Calcular T<sub>turnaround</sub> y T<sub>response</sub> de cada proceso.
El turn around es el tiempo en el que el proceso se comenzo en el cpu y termina. 
Tturnarround = Tcompletition - Tarrival
T[a] = 15 - 0 = 15
T[b] = 10 - 2 = 10
T[c] = 16 - 4 = 12
T[D] = 11 - 5 = 6

Time response: 
El time response es desde que llego el proceso y se ejecuto por primera vez
Tresponse = Texecute - Tarrival.
Tresponse[a] = 0 - 0 
Tresponse[b] = 2 - 1 = 1
Tresponse[c] = 4 - 3 = 1
Tresponse[d] = 5 - 5 = 0


c) Se agregan dos procesos E y F que llegan en t=1 y t=2 y hacen, indefinidamente, CPU 1, IO 1. ¿Qué le pasa a A? ¿Qué regla de MLFQ lo soluciona?

Si E y F alternan: mientras que uno usa io, el otro ua cpu. Pensar que el q=2 en q0. Rompe el que esta en Q1, sufriendo de starvation (en este caso A) por que monopilizaron el cpu por tener una cola de prioridad muy alta. 

En MFLQ esta el priority boost, Cada X unidades de tiempo, todas vuelven a 0. E y F podrian bajar a 1.

---

## Ejercicio 5

Atomicidad **línea a línea**.

| Inicialización:    | `i = 1`            |                    |
| ------------------ | ------------------ | ------------------ |
| `while (i < 20) {` | `while (i < 20) {` | `while (i < 20) {` |
| `    i = i + 2;`   | `    i = i * 3;`   | `    i = i * i;`   |
| `}`                | `}`                | `}`                |
|                    | `i = ?`            |                    |

a) Dar todos los valores finales de `i` de menor a mayor.

Acotemos todos los valores posibles de finalizacion.

Minimo:
P1: 1 * 3, luego P0 varias veces hasta 21.

Máximo: 
P1: (1 * 3) * 3 = 9, luego:
P0: 19 + 2, aprovechamos atomicidad:
P1: 21 * 3, aprovechamos atomicidad:
P2: 3969

Entonces, todos los valores entre 21 y 3929 :

Valores minimos, que permiten por al menos alguna operacion de los programas, pasar los 20.

5 obtenible de: 1 * 3 + 2 = 5 (5 es el más chico obtenible que permite pasar los 20)
{Empiezo por P2}
P2: 5 * 5 = 25.
Por atomicidad, podemos a ese mismo valor:
25 * 3 = 75.  O: 25 + 2 = 27
Estos dos, a otra atomicidad:
75 + 2 = 77. O: 27 * 3 = 81.
(no usamos de nuevo i * i por que el programa de i ""termino"")

Si el programa no fuese atomico, si tengo i = 25, ya termino pues } del while, saldria de los programas?

7 Obtenible de 1 * 3 + 2 + 2 = 7
P2: 7 * 7 = 49. 
Por atomicidad, podemos:
49 * 3 = 147 O: 49 + 2 = 51
Estos dos por atomicidad:
147 + 2 = 149 O: 51 * 3 = 153
(No usamos de nuevo i * i)

Tambien: 
7 * 3 = 21.
Por atomicidad:
21 * 21 = 441 O: 21 + 2 = 23.
Por atomicidad, de nuevo:
441 + 2 = 443 O: 23 * 23 = 529.

9 Obtenible de 1 * 3 + 2 + 2 + 2 = 9
P2: 9 * 9 = 81
Por atomicidad, podemos:
81 * 3 = 243, O: 81 + 2 = 83
Estos dos, por atomicidad:
243 + 2 = 245, O: 83 * 3 = 249

Tambien: 
9 * 3 = 27.
Por atomicidad:
27 * 27 = 729 O:  27 + 2 = 29.
Por atomicidad, de nuevo:
729 + 2 = 731 O: 29 * 29 = 841

11 Obtenible de 1 * 3 + 2 + 2 + 2 = 9
P2: 11 * 11 = 121
Por atomicidad:
121 * 3 = 363, O: 121 + 2 = 123
Por atomicidad, de nuevo:
363 + 2 = 365 O: 123 * 3 = 369

Tambine:
11 * 3 = 33
Por atomicidad:
33 * 33 = 1089 O: 33 + 2 = 35
Por atomicidad de nuevo:
1089 + 2 = 1091, O: 35 * 35 = 1225

esto hasta el 19.

Creo que encontre un metodo:
**elegir un valor umbral $< 20$, cruzar el 20 con uno de los hilos y luego aplicar las operaciones pendientes de los otros dos hilos en todos los órdenes posibles"** es **exacto y sistemático** si (y solo si) el modelo de tu materia asume que cada sentencia de asignación `i = ...` es indivisible (atómica). 

Con y sin atomicidad, los valores en este tipo de ejercicios es la misma.


Los conjuntos de valores de salida coinciden, pero sin atomicidad el sistema pierde la garantía de progreso (puede colgarse en un bucle infinito).

b) Sincronizar con semáforos para que **siempre** dé el valor máximo. No se puede cambiar la *computation proper*: sólo se pueden agregar `down`/`up` en cualquier parte de las componentes, e `if`s sólo si hacen `down`/`up`. No se aceptan riesgos de deadlock.

---

## Ejercicio 6

**a)** Un sistema de archivos UNIX-like *rarote* tiene bloques de **2 KiB**, índices de bloque de **32 bits** y en el i-nodo: **10** punteros directos, **2** indirectos, **1** doble indirecto y **1** triple indirecto. Dar la secuencia estrictamente creciente de tamaños de archivo (en KiB) que marcan el paso de directos → indirectos → dobles → triples, hasta el máximo tamaño de archivo posible.

```
0 KiB  ──▶  ______ KiB  ──▶  ______ KiB  ──▶  ______ KiB  ──▶  ______ KiB
   Directos      Indirectos       Dobles            Triples
```


10 directos * 2 Kb = 20kb directos

Cantidad de punteros:
32/8 = 4 bytes de bloques.
2048 / 4 = 512 Cantidad de indices.

Uno indirecto:
512 * 2kb = 1024 + 1024 = 2048

Doble indirectos:
512 * 512 * 2 = 524,288

Triple indirecto:
512 * 512 * 512 * 2 = 2684354456 kbytes

**b)** Otro FS UNIX con 12 directos, 1 indirecto, 1 doble y 1 triple, bloques de 4 KiB e índices de 32 bits. Cada entrada de la tabla de i-nodos ocupa 256 bytes, y la data region es la máxima posible usando todos los índices. Completar con KiB, MiB, GiB o TiB según corresponda:

| Parte del disco | 2<sup>16</sup> i-nodos | 2<sup>22</sup> i-nodos |     |
| --------------- | ---------------------- | ---------------------- | --- |
| i-bmap          | 8kib                   | 512kb                  |     |
| d-bmap          | **512 MiB**            | **512 MiB**            |     |
| inode table     | 16miB                  | 1gb                    |     |
| data region     | 16TiB                  | 16Tib                  |     |
| max-file        | 4Tib                   | 4Tib.                  |     |
El i-bmap es lo mas chico: 
Marca en 1 si esta ocupado el inodo, 0 si esta libre el inodo:

| 0   | 1   | 2   | 3   | 4   | 5   | 6   | 7   |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1   | 1   | 0   | 1   | 0   | 1   | 1   | 0   |

El i-bmap de 2¹⁶:
2¹⁶ / 2³ = 2¹³, o sea 8kb. 

el i-bmap de 2²²:
2²² / 2³ = 2¹⁹, 512kb 
Cada tabla de i-nodos ocupa 256 bytes. 

D-bmap (es lo mismo para ambos, pues mismos indices):
2³² / 2³  = 2²⁹ 

inode-table:
2¹⁶. I nodos de 256 bytes. O sea, 2⁸.
2¹⁶ * 2⁸ = 2²⁴ = 16miB

inode-table:
2²² * 2⁸ = 2³⁰ = 1gb

Data region (Capacidad maxima de almacenamiento de la tabla.): 
indices * Almacenamiento bloque 
2³² * 2¹² = 2⁴⁴ = 16tb

Max file:
Tamaño de bloques directos:
12 * 4kb = 48
Indices (32/8 = 4)
Cantidad de indices 4096/4 = 1024 indices.

# 1 KB = 2¹⁰ !!!!!!!

1 indirecto:
1024 * 4 = 4096kb
doble indirecto:
1024 * 1024 * 4 = 4194304
(2¹⁰ * 2¹⁰ * 2¹² = 2³³ / 2³⁰ = 2³gb)
triple indirecto:
1024 * 1024 * 1024 * 4
(2¹⁰ * 2¹⁰ * 2¹⁰ * 2¹² = 2⁴³/2⁴⁰ = 4tb )
### Ejercicio de práctica

**Enunciado:**

Se tiene un sistema de archivos tipo UNIX con **10 punteros directos**, **1 indirecto simple**, **1 indirecto doble** y **1 indirecto triple**. Los bloques tienen un tamaño de **2 KiB** y los índices (punteros) son de **32 bits**. 

Cada entrada de la tabla de i-nodos ocupa **128 bytes**. 

La _data region_ (región de datos) tiene el tamaño máximo posible direccionable usando todos los índices de 32 bits, y el sistema soporta la cantidad máxima posible de i-nodos (uno por cada bloque de datos disponible).

i-nodos: 2³²

| **Estructura / Métrica**        | **Tamaño Total (con unidad)** |
| ------------------------------- | ----------------------------- |
| **Tamaño máximo de un archivo** | 256GiB                        |
| **Data Region**                 | 8TiB                          |
| **Data Bitmap (`d-bmap`)**      | 512MiB                        |
| **Inode Table**                 | 512gib                        |
| **Inode Bitmap (`i-bmap`)**     | 512mib                        |

Inode table:
Cada entrada de la tabla de i-nodos ocupa 128 bytes (2^7)
2³² * 2⁷ = 2³⁹, 512gb

inode bitmap: 
2³² / 2³ = 2²⁹

Data bitmap:
2³² / 2³ = 2²⁹, 512mib
#### Data region:
Data region es "la cantidad" posible de almacenar:
Bits de indices: 32, Bloques de 2kb = 2¹¹
2³² * 2¹¹ = 2⁴³ = 8TiB

Maxfile:
10 punteros directos * 2kib = 20kib. 
Cantidad de indices: 
32 / 8 = 4b
Cantidad de indices: 2048 / 4 = 512 Punteros/indices

1 indirecto: 512 * 2kb = 2⁹ * 2¹¹ = 2²⁰ = 1mb 
doble indirecto: 512 * 512 * 2kb =  2⁹ * 2⁹ * 2¹¹ = 2²⁹ = 512mb 
triple indirecto: 512 * 512 * 512 * 2kb = 2³⁸ = 2⁸gb = 256gb

### Ejercicio de práctica

**b)** Otro FS UNIX con **10 directos, 1 indirecto, 1 doble y 1 triple**, bloques de **8 KiB** e índices de **32 bits**. Cada entrada de la tabla de i-nodos ocupa **512 bytes**, y la _data region_ es la máxima posible usando todos los índices. Completar con **KiB, MiB, GiB o TiB** según corresponda:

| **Parte del disco** | **2^18 i-nodos** | **2^25 i-nodos** |
| ------------------- | ---------------- | ---------------- |
| **`i-bmap`**        | 32Kib            | 4MiB             |
| **`d-bmap`**        | 512MiB           | 512MiB           |
| **`inode table`**   | 128MiB           | 16GiB            |
| **`data region`**   | 32TiB            | 32TiB            |
| **`max-file`**      | 32TiB            | 32TiB            |

Data bit map (similar a data region):
2³² / 2³ = 2²⁹ = 512MiB

I-bmap: 
2¹⁸ / 2³ = 2¹⁵ = 32Kib
2²⁵ / 2³ = 2²² = 4MiB

inode table: 
Cada i-nodo: 512 = 2⁹
Para 2¹⁸:
2¹⁸ * 2⁹ = 2²⁷ = 128MiB
Para 2²⁵:
2²⁵ * 2⁹ = 2³⁴ = 16GiB

Data region:
(punteros * tamaño de bloque)
2³² * 2¹³ = 2⁴⁵ 

Max file:
Directos:
10 * 8 kib = 80kib
indices (32/8 = 4b)
Cantidad de indices: 8192 / 4 = 2048 punteros (2¹¹)
simple indirecto: 2¹³ * 2¹³ = 2²⁴ = 
doble indirectos: 2¹³ *2¹³ * 2¹³ = 2³⁵ = 
triple indirectos: 2¹³ * 2¹³ * 2¹³ * 2¹³ =



---

## Ejercicio 7 — Verdadero o Falso. Justificar.

a) MLFQ sin priority boost puede producir starvation. V
Multiple Level Feedback Queue puede producir starvation en un caso de que entren 2 procesos que alteran con CPU = 1, IO = 1 por nunca bajar en la cola de prioridad (a Q1), dando starvation a los procesos que estan en Q2 o Q1. 


b) Si MLFQ no contabiliza el tiempo de CPU acumulado en cada nivel, un proceso puede quedarse siempre en la cola más alta haciendo I/O justo antes de que se le termine el quantum. V
Si por que le cuesta mas bajar de prioridad, por andar subiendo y bajando entre Colas de prioridad. 

c) STCF minimiza el T<sub>turnaround</sub> promedio, aun si los procesos llegan en distintos momentos (conociendo sus duraciones). V
Shortest Task to Completiton First, siempre va a correr la tarea mas corta. Optimo para turnaround si se sabe las duraciones

d) `malloc()` es una syscall. F
Malloc interiormente es una syscall, usa syscalls interiromente a veces como sbrk o mmap.

e) En el esquema de OSTEP, el puntero que devuelve `malloc()` apunta al header del bloque. F 
Apunta 8 bytes despues del header. Free encuentra el header en p - 8

f) Con coalescing de bloques libres contiguos desaparece la fragmentación externa. F
En el heap, si hay trozos no contiguos queda como fragmentacion externa pues siempre va a asignar lo mas cercano que sea libre. Esto sucede si hay un espacio libre entre bloques usados 

g) Una variable de condición recuerda los `signal()` que se hicieron cuando nadie estaba esperando. F
Las condition variables no tienen memoria. Un signar sin nadie esperando se pierde. los semaforos si recuerda por un contador interior.


h) Conviene que `pthread_cond_wait()` esté dentro de un `while` y no de un `if`. V
Si, por que si tenemos varios procesos corriendo al mismo tiempo, uno solo puede caer en el if y el resto pasar de largo. Con while atrapas a todos y no tocan el CS. Ademas, la condicion puede ya no valer por que otro hilo se adelanto o por un spurious wakeup.

i) Un hard link y un symbolic link al mismo archivo tienen el mismo número de i-nodo que el archivo. F
Un hard link es otra entrada de directorio con el mismo i-nodo. El symlink es un archivo aparte, con su propio i-nodo, que aguarda la ruta.
