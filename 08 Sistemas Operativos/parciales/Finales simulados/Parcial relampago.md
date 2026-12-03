# Parcial relámpago (≈ 1 h)

> Solución: [[Parcial relampago - solucion]]

## Ejercicio 1 — TLB

Páginas de 4 KiB. TLB de **4 entradas**, inicialmente vacía, con reemplazo **LRU**.

a) Indicar **hit** o **miss** para cada acceso y dar la tasa de aciertos.

| #                                        | 1        | 2        | 3        | 4        | 5        | 6        | 7        | 8        | 9        | 10       |
| ---------------------------------------- | -------- | -------- | -------- | -------- | -------- | -------- | -------- | -------- | -------- | -------- |
| VA                                       | `0x1000` | `0x1FFC` | `0x2000` | `0x1004` | `0x5ABC` | `0x3000` | `0x7000` | `0x2FFF` | `0x1008` | `0x5000` |
| H/M                                      | M        | H        | M        | H        | M        | M        | M        | H        | M        | M        |
| TLB (Se ordena por acceso mas reciente): | 1        | 1        | 2,1      | 1,2      | 5,2,1    | 3,5,2,1  | 7,3,5,2  | 2,7,3,5  | 1,2,7,3  | 5,1,2,7  |

Offset(12 bits) -> 3 Hexa, entonces Hit por todo el OFFSET, menos en la VPN
Tasa de aciertos: 
2 Hits y 8 misses: 0.20

b) `int a[2048];` empieza en `0x00010000` (alineado a página) y se recorre una vez en orden: `for (i=0; i<2048; i++) s += a[i];`. Contando sólo los accesos a `a`, ¿cuántos misses y cuántos hits hay?

2048(2¹¹). Paginas son de 4KB (2¹²)
2¹² - 2¹¹ = 2 HITs.
Hay 2 miss y todo el resto son hit (2046) 

---

## Ejercicio 2 — fork

```c
int x = 5;
int main(void) {
    if (fork() == 0) { 
	    x++; 
	    printf("%d\n", x); 
    } else { 
	    wait(NULL); 
	    x--; 
	    printf("%d\n", x); 
    }
    fork();
    printf("%d\n", x);
    return 0;
}
```

a) ¿Cuántos procesos hay en total? ¿Cuántas líneas se imprimen y con qué valores?

Fork() duplica un proceso actual ->
- 1> si es el padre
- -1 si es error 
- 0 si es el hijo. 

Los valores previos a un fork, son los que quedan para padre y hijo. Los valores no se cruzan. 

wait(NULL), espera al hijo directo a terminar.

Despues de cada if, o else, el resto se ejecuta igual. x sigue siendo el mismo valor que imprimieron.

Corramos el codigo (x=5): 
`fork()` (Procesos: Actual(padre) + 1 (hijo))
Hijo -> 
	Incrementa x (x=5).
	Imprime x=6
Padre Esperó al hijo, ahora: ->
	Decrementa x (x=4)
	Imprime x=4

Ambos salen del if (Padre e hijo)
Padre: 
	Llama a fork (con x = 4), + 1 proceso.
	Imprime x = 4, por padre y hijo.
Hijo:
	Llama a fork (con x = 6), + 1 proceso.
	Imprime x = 6, por padre y hijo.

Cantidad de procesos: 4. 
Imprime segun el scheduler, pero con 4 procesos.
Ahora, el wait(NULL), del padre, hace esperar a que el hijo EJECUTE todo su codigo, y termine. recien ahi puede avanzar, entonces siempre imprime:
666444

b) ¿Puede aparecer un `4` antes de que se hayan impreso todos los `6`? Justificar.

No, pues siempre por el wait espera si o si a que 1 solo 6 por lo menos se imprima antes (el unico hijo que espera), un wait espera siempre a un solo hijo, no a todos.

---

## Ejercicio 3 — walltime / cputime

PC con **2 núcleos** sin hyperthreading. `./calc` es CPU-bound monohilo y solo mide `(4.0, 4.0)`. Completar con valores aproximados:

| Situación                                                               | (walltime, cputime)                                                             |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| 2 `./calc` a la vez                                                     | `(4.0, 4.0)` cada uno                                                           |
| 3 `./calc` a la vez                                                     | `(6.0, 4.0)` cada uno                                                           |
| 4 `./calc` a la vez                                                     | `(8.0, 4.0)` cada uno<br><br>En cpu sigue costando lo mismo, pero sale lo mismo |
| `./calc -t 4` (4 hilos, mismo trabajo total que 2 `./calc`)             | `(4.0, 8.0)`                                                                    |
| `./grep` IO-bound, solo mide `(9.0, 0.5)`; corrido junto con 2 `./calc` | `./grep` = `(9.0, 0.5)`                                                         |
|                                                                         | .                                                                               |

---

## Ejercicio 4 — Heap

Heap de 4096 bytes, estructura de OSTEP cap. 17, header de 8 bytes. Base 16384 (Foto 0: `head = 16384`). Completar `malloc` o `free` (tachar el otro), con parámetro y puntero, en decimal.

```
     Foto 0                 Foto 1                 Foto 2
head→[size 4088|next 0]     [size 200|magic]       [size 200|magic]
                       head→[size 3880|next 0]     [size 100|magic]
                                              head→[size 3772|next 0]

     Foto 3                 Foto 4                 Foto 5
head→[size 200|next 16700]  [size 50 |magic]       [size 50 |magic]
     [size 100|magic]  head→[size 142|next 16700]  [size 142|next 16700]
     [size 3772|next 0]     [size 100|magic]  head→[size 100|next 16442]
                            [size 3772|next 0]     [size 3772|next 0]
```

| Entre | malloc                             | free                                      |
| ----- | ---------------------------------- | ----------------------------------------- |
| 0 y 1 | `16384 + 8 = malloc(200)` // 16592 |                                           |
| 1 y 2 | `16592 + 8 = malloc(100)` // 16708 |                                           |
| 2 y 3 |                                    | `free(16392)` -> ¿quien me creo? -> 16392 |
| 3 y 4 | `16384 + 8 = malloc(50)`           |                                           |
| 4 y 5 |                                    | `free(16600)` ¿Quien me creo? ->16600     |

---

## Ejercicio 5 — Tamaños de FS

FS UNIX con **12 directos, 1 indirecto y 1 doble indirecto** (sin triple). Bloques de 4 KiB e índices de 32 bits. **2<sup>18</sup> i-nodos** de 128 bytes cada uno. La data region es la máxima posible usando todos los índices. Completar con KiB, MiB, GiB o TiB:

| i-bmap                                              | 32KiB  |
| --------------------------------------------------- | ------ |
| d-bmap                                              | 512miB |
| inode table                                         | 4KiB   |
| data region                                         | 16TiB  |
| tamaño máximo de archivo                            | 4GiB   |
| maxfiles (cuántos archivos de tamaño máximo entran) | 16TiB  |
inode table:
2¹⁸ / 128 bytes = 2¹⁸ / 2⁷ = 2¹¹ 4KiB

i-bmap: 
2¹⁸ / 2³ = 2¹⁵

d-bmap
2³² / 2³ = 2²⁹ 

Tamaño de maximo: 
2³² * 4KB = 2³² * 2¹² = 2⁴⁴ = 16TiB
Maxfile:
12 directos * 4 KiB = 48 

Cantidad de punteros (32 / 8 = 4)
4096 / 4 = 1024 punteros
1 indirecto:
1024 * 4kb = 2¹⁰ * 2¹² = 2²² = 4MiB
Doble indirecto:
1024 * 1024 * 4kb = 2¹⁰ * 2¹⁰ * 2¹² = 2^3² = 4gib


---

## Ejercicio 6 — V/F

a) Un TLB hit nunca accede a la tabla de páginas. V

b) Después de `fork()`, si el hijo cambia una variable global, el padre ve el cambio. F
 
c) Un proceso multihilo CPU-bound puede tener cputime > walltime. V, ocupa mas cpu

d) `free(p)` busca el header en `p + 8`. F

e) Duplicar la cantidad de i-nodos duplica el tamaño de la d-bmap. F

---

## Ejercicio 7 — Deadlock (Práctico 3, Ej 14)

Considere los siguientes tres procesos que se ejecutan concurrentemente:

```
P0: lock(printer)       P1: lock(printer)       P2: lock(cd)
   ;lock(disk)             ;unlock(printer)        ;unlock(cd)
   ;unlock(disk)           ;lock(cd)               ;lock(printer)
   ;unlock(printer)        ;lock(disk)             ;lock(disk)
                           ;unlock(disk)           ;lock(cd)
                           ;unlock(cd)             ;unlock(cd)
                                                   ;unlock(disk)
                                                   ;unlock(printer)
```

(a) Dé la planificación que lleva a un estado de deadlock.

Un deadlock pasa cuando se bloquea un proceso a causa de otro. 

P2:
lock(cd)
unlock(cd); 
P1:
lock(printer);
unlock(printer);
lock(cd);
P2:
lock(printer);
lock(disk);
lock(cd); // deadlock por q cd lo tiene P1.
P1:
lock(disk); // deadlock por que disk lo tiene p2
p0: 
lock(printer) // deadlock por que disk lo tiene p2 


(b) Agregue semáforos de manera de evitar que los procesos entren en deadlock. Trate de maximizar la concurrencia.

``` Un semaforo por lock. pr = 1, cd = 1, disk = 1.
P0: lock(printer)       P1: lock(printer)       P2: lock(cd)
   ;lock(disk)             ;unlock(printer)        ;unlock(cd)
   ;unlock(disk)           ;lock(cd)               ;lock(printer)
   ;unlock(printer)        ;lock(disk)             ;lock(disk)
                           ;unlock(disk)           ;lock(cd)
                           ;unlock(cd)             ;unlock(cd)
                                                   ;unlock(disk)
                                                   ;unlock(printer)
```

(c) Como solución alternativa, modifique mínimamente el orden de los pedidos y liberaciones para que no haya riesgo de deadlock.

---

## Ejercicio 8 — fork (otra vez)

```c
int x = 10;
int main(void) {
    if (fork() == 0) { 
	    x += 2; 
	    printf("%d\n", x); 
    } else { 
	    wait(NULL); 
	    x -= 3; 
	    printf("%d\n", x); 
    }
    if (fork() == 0) {
	    x = 0;
    }
    printf("%d\n", x);
    return 0;
}
```

a) ¿Cuántos procesos hay? ¿Cuántas líneas se imprimen y con qué valores?

Fork = 0, si hijo, 1> padre, -1 en error. Duplica proceso actual, copiando su contexto. 

Iteremos en el programa.
Inicio x=10:
-> Fork() (Proceso inicial + 1. (2))
- hijo (H0)
Hace x = x + 2 = 12.
Imprime 12. 
Sigue el código.
- padre (P0)
Espera en wait, esperando a que termine el hijo directo.


-> Fork() con H0 (+ 1 proceso más (3))
- Hijo (H0). Es el padre en este caso, no entra al if.
Imprime 12.
Termina el hijo. 

- Hijo (H1)
Entra al if
x = 0.
Imprime 0.

- Padre (P0)
Sale de wait.
x = x -3 = 10 - 3 = 7.
imprime 7 

-> Fork() Con P0 (+ 1 proceso (4))
- Hijo (h2)
Entra al if
x = 0.
Imprime 0.
- Padre 
Imprime 7


Son 4 procesos.
Resultados posibles: 0(Hijo de H0(H1)), 7(P0), 12 (H0).
Reglas:
Nunca puede estar el primer 7 antes que el los dos primeros 12. (nuestras 2 primeras posiciones son fijas)



b) ¿Puede salir un `7` antes que algún `12`? ¿Y un `0` antes que todos los `12`?

No puede salir por que para salir el proceso hijo anteriromente tendria que haberse impreso 2 veces el 12 pq hay 2 prints q tiene q hacer

Puede salir un 0 antes q el proximo 12. 

---

## Ejercicio 9 — walltime / cputime (otra vez)

PC con **4 núcleos** sin hyperthreading. `./sim` es CPU-bound monohilo y solo mide `(3.0, 3.0)`. Completar:

Cada proceso, ocupa 3 segundos en el procesador. Es lo que cuesta en computo.

| Situación                                                                              | (walltime, cputime)                                           |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| 4 `./sim` a la vez                                                                     | `(3.0, 3.0)` cada uno                                         |
| 6 `./sim` a la vez                                                                     | `(5.0, 3.0)` cada uno                                         |
| 8 `./sim` a la vez                                                                     | `(6.0, 3.0)` cada uno                                         |
| `./sim -t 8` (8 hilos, mismo trabajo total que 4 `./sim`)                              | `(3.0, 1.0)` (Mas cpu pq es mas hilo, menos tiempo tarda irl) |
| `./copy` IO-bound, solo mide `(12.0, 0.6)`; dos `./copy` a la vez sobre el mismo disco | `(24,0, 0.6)` cada uno                                        |

---

## Ejercicio 10 — TLB (otra vez)

Páginas de 4 KiB. TLB de **3 entradas**, inicialmente vacía.

| #    | 1        | 2        | 3        | 4        | 5        | 6        | 7        | 8        | 9        |
| ---- | -------- | -------- | -------- | -------- | -------- | -------- | -------- | -------- | -------- |
| VA   | `0x3010` | `0x4FF0` | `0x3FFC` | `0x8000` | `0x4004` | `0x9ABC` | `0x3008` | `0x8FFF` | `0x4000` |
| LRU  | M        | M        | H        | M        | H        | M        | M        | M        | M        |
| TLB  | 3        | 4,3      | 3,4      | 8,3,4    | 4,8,3    | 9,4,8    | 3,9,4    | 8,3,9    |          |
| FIFO | M        | M        | H        | m        | H        | M        | M        | H        | M        |
| TLB  | 3        | 3,4      | 3,4      | 3,4,8    | 3,4,8    | 4,8,9    | 8,9,3    | 8,9,3    | 9,3,4    |

a) Indicar hit/miss con reemplazo **LRU** y dar la tasa de aciertos.
2/9 = 0.22
b) Lo mismo con reemplazo **FIFO**.c
c) ¿LRU es siempre mejor que FIFO?

---

## Ejercicio 11 — Heap: deducir operaciones

Heap de 4096 bytes, estructura de OSTEP cap. 17, header de 8 bytes. Base 16384 (Foto 0: `head = 16384`). Completar `malloc` o `free` (tachar el otro), con parámetro y puntero, en decimal.

```
     Foto 0                     Foto 1                     Foto 2
head→[size 4088|next 0]         [size 64  |magic]          [size 64  |magic]
                           head→[size 4016|next 0]         [size 32  |magic]
                                                      head→[size 3976|next 0]

     Foto 3                     Foto 4                     Foto 5
     [size 64  |magic]          [size 64  |magic]     head→[size 64  |next 16456]
     [size 32  |magic]     head→[size 32  |next 16604]     [size 32  |next 16604]
     [size 100 |magic]          [size 100 |magic]          [size 100 |magic]
head→[size 3868|next 0]         [size 3868|next 0]         [size 3868|next 0]

     Foto 6
     [size 20  |magic]
head→[size 36  |next 16456]
     [size 32  |next 16604]
     [size 100 |magic]
     [size 3868|next 0]
```

| Entre | malloc                           | free        |
| ----- | -------------------------------- | ----------- |
| 0 y 1 | 16384 + 8 = malloc(64)  // 16456 |             |
| 1 y 2 | 16456 + 8 = malloc(32) // 16496  |             |
| 2 y 3 | 16496 + 8 = malloc(100) // 16004 |             |
| 3 y 4 |                                  | free(16464) |
| 4 y 5 |                                  | free(16392) |
| 5 y 6 | 16392 = malloc(20)               |             |

---

## Ejercicio 12 — Heap: completar las fotos

Heap de 4096 bytes, estructura de OSTEP cap. 17, header de 8 bytes. Base 16384. Se ejecuta:

| Entre | Operación |
| ----- | --------- |
| 0 y 1 | `p1 = malloc(40)` |
| 1 y 2 | `p2 = malloc(80)` |
| 2 y 3 | `p3 = malloc(24)` |
| 3 y 4 | `free(p1)` |
| 4 y 5 | `p4 = malloc(16)` |
| 5 y 6 | `free(p3)` |

Completar cada bloque con `size` y `magic` o `next` (en decimal), y marcar `head→`. Dar el valor de `p1`, `p2`, `p3` y `p4`.

```
     Foto 0                     Foto 1                     Foto 2
head→[size 4088|next 0]         [size 4040|next=0]         [size 3952|next0]
                                [size 40|magic1234567]     [size 80|magic1234567]
                                                           [size 40|magic1234567]

     Foto 3                     Foto 4                     Foto 5
     [size 3904|next0]     [size 3904|next0]     [size ____|__________]
     [size 24|magic1234567]     [size 24|magic1234567]     [size ____|__________]
     size 80|magic1234567     size 80|magic1234567     [size ____|__________]
     [size 40|magic1234567]     [size 40|next=16552]     [size ____|__________]
                                                           [size ____|__________]

     Foto 6
     [size ____|__________]
     [size ____|__________]
     [size ____|__________]
     [size ____|__________]
     [size ____|__________]
```

`p1 = ____`   `p2 = ____`   `p3 = ____`   `p4 = ____`
