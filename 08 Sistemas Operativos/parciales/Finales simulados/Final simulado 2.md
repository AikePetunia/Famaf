# Sistemas Operativos — Final simulado 2

> Todos los ejercicios valen lo mismo. Tiempo sugerido: 3 h.
> Solución: [[Final simulado 2 - solucion]]

---

## Ejercicio 1

Se encontró este `dup.c` en un pendrive. Se lo compiló y, antes de ejecutarlo, se quiere predecir qué hace a medida que aumenta la cantidad de argumentos, llamándolo así:

```
$ ./a.out ./a.out ... ./a.out
```

```c
int main(int argc, char **argv) { // n argumentos
    int fd = open("test.txt", O_CREAT|O_WRONLY|O_TRUNC, S_IRUSR|S_IWUSR); // fd desde  0
    for (int i = 0; i < argc; ++i) {
        close(i % 3); // cierra 0,1,2 (0,1,2,0,1,2,0,1,2)
        dup(fd);
        write(1, "b", 1);
        write(2, "c", 1);
        /* 
	        Para `"hola\n"`-> 5 caracteres (`h`, `o`, `l`, `a`, `\n`) 
	         `write(2, "hola\n", 5);`
        */
    } 
}
```

- stdin es fd 0
- stdout es fd 1 si cierras el descriptor `1` (el de _stdout_) y luego lo reabres apuntando a un archivo de texto, todo lo que tu programa escriba en el `1` (con `printf`, `puts`, o `write(1, ...)`) irá a parar al archivo y **no se imprimirá más en la terminal**.
	- stderr es fd 2
El fd asignado siempre sera el mas bajo

¿Qué pasa si te equivocas y pones `write(2, "c", 2);`?
- El kernel va a escribir `'c'` y luego va a escribir ese `\0` invisible en el archivo o consola. En la consola no se ve, pero en un archivo de texto puede dejar un byte nulo basura que rompa lectores de texto. Por eso **nunca se incluye el `\0` en el tamaño**.

El núcleo de cómo funcionan los sistemas operativos y las redirecciones de la terminal se basa exactamente en eso: **al kernel no le importa _qué_ hay detrás del número de descriptor de archivo (fd), solo le importa que el fd esté abierto y tenga los permisos correctos.**

fd 1, 2 son outputs por igual
Completar (`# de ./a.out` cuenta **todos**, incluido el primero, o sea es `argc`):

| # de ./a.out | # `b` en consola | # `c` en consola | # `b` en test.txt | # `c` en test.txt | ExplicaciónFd = 3                                                                         |
| ------------ | ---------------- | ---------------- | ----------------- | ----------------- | ----------------------------------------------------------------------------------------- |
| 1            | 1                | 1                | 0                 | 0                 | close fd 0. En fd puse test.txt, pero nadie escribe ahi.                                  |
| 2            | 1                | 2                | 1                 | 0                 | close fd 1. dup 1 ->3. fd = 1 sigue abierto. Open tiene write only. Consola cierra para b |
| 3            | 1                | 2                | 2                 | 1                 | close fd 2. dup 2 ->3.  fd = 1, 2 sigue abierto. Consola cierra para c                    |
| 4            | 1                | 2                | 3                 | 2                 | close fd 0. No pasa nada. fd = 1,2 siguen abierto                                         |
| 5            | 1                | 2                | 4                 | 3                 | close fd 1. dup 1 -> 3. Por 'redireccion' sigue abierto                                   |
| 6            | 1                | 2                | 5                 | 4                 | close fd 2. dup 2 ->3.                                                                    |
| 7            | 1                | 2                | 6                 | 5                 | close fd 0.  No pasa nada                                                                 |

---

## Ejercicio 2

En una PC con **4 núcleos físicos con hyperthreading** (8 núcleos lógicos) se corren procesos al mismo tiempo y se reportan los pares **(walltime, cputime)** de cada uno. No hay otros procesos en el sistema.

**a)** `./pi` es CPU-bound y monohilo. Se lanzan N instancias iguales a la vez. Completar con valores aproximados:

| N   | Mediciones                                                                                                                                                                                                     |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | `(2.00, 2.00)`                                                                                                                                                                                                 |
| 4   | `(2.01, 2.00)`, `(1.99, 2.00)`, `(2.03, 2.01)`, `(2.02, 2.01)`                                                                                                                                                 |
| 8   | `(3.21, 3.19)`, `(3.19, 3.14)`, …(las 8 son similares) (se les agrega un 0.5% %mas de carga al walltime y cpu por Hyperthreading, hyperthreading es solo 15% de un cpu)                                        |
| 12  | `(4.815, 3.15)`, …(El trabajo en el cpu sigue siendo el mismo, 8 nucleos logicos, pero al ser ahora 12 procesos en vez de 8, el wall time incrementa. 12/8 = 1.5 -> 1.5 *  walltime anterior = walltime nuevo) |
| 16  | `(6.40, 3.20)`, …el tiempo entre procesos sigue siendo el mismo, pues ya se llego a los 8 nucleos logicos usados. Pero ahora tenemos 16/12 = 1.33 -> 1.33 * walltime anterior = walltime nuevo                 |
- Con HT, al pasar de 4 a 8 procesos el cputime **aumenta**, porque cada núcleo lógico es más lento.
- Más allá de 8, sólo crece el walltime (por time sharing).

**b)** `./dgemm` es un único proceso CPU-bound que reparte el trabajo en T hilos. Completar:
Recordar, hypthreading, 4 nucleos, 8 logicos.

| T (hilos) | (walltime, cputime) |                                                                                                                                                                                        |
| --------- | ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1         | `(8.00, 7.98)`      |                                                                                                                                                                                        |
| 2         | `(4.00, 7.90)`      |                                                                                                                                                                                        |
| 4         | `(2.00, 8,01)`      |                                                                                                                                                                                        |
| 8         | `(1,53, 12.01)`     | HT, 12/8 =  1.5 mas q antes de cpu time. un poco menos irll                                                                                                                            |
| 16        | `(1.56, 12.01)`     | Ya no quedan cores lógicos libres: 2 hilos se turnan en cada core lógico. El tiempo real (`walltime`) **no mejora** respecto a $T=8$ (incluso sube levemente por cambios de contexto). |
Cuando tienes 1 núcleo ocupado y los demás libres, el planificador del sistema operativo reparte los hilos entre los otros núcleos libres para que trabajen en paralelo.

Si los 8 núcleos lógicos ya están al 100% de uso con tareas pesadas de cálculo (**CPU-bound**), puedes crear más hilos (por ejemplo, pasar a 16 o 32), pero **no ganarás nada de velocidad y el rendimiento empeorará ligeramente**.

Esto ocurre por dos razones clave en el hardware y el sistema operativo:

- **Se acabaron las "manos" reales:** No hay hardware físico ocioso donde poner a correr esos hilos nuevos. El planificador del sistema operativo se ve obligado a hacer **concurrencia por turnos (_time-slicing_)**: pausa un hilo, guarda sus registros en memoria, carga otro hilo y lo ejecuta unos milisegundos.
    
- **Penalización por _Context Switch_ (cambio de contexto):** Guardar y cargar el estado de los hilos consume ciclos de CPU que no hacen trabajo útil, además de ensuciar las cachés del procesador (L1/L2). Por eso, el **`walltime` se estanca o sube un poco** respecto a usar 8 hilos, y el **`cputime` sube** por ese trabajo extra de administración del kernel.
### La única excepción: hilos **I/O-bound** (entrada/salida)

Si tus hilos no están calculando números todo el tiempo, sino esperando respuestas de red, leyendo archivos del disco o haciendo consultas a una base de datos:

- Mientras un hilo espera que el disco responda, **se duerme y libera el núcleo**.
    
- En ese escenario, tener **muchos más hilos que núcleos** (por ejemplo, 50 hilos en 8 núcleos) **sí aumenta muchísimo el rendimiento**, porque mientras 42 hilos esperan al disco, los otros 8 aprovechan la CPU al máximo sin dejarla ociosa.

**c)** `./backup` copia un archivo grande del HDD a otro lugar del **mismo** HDD. Solo, mide `(10.0, 0.4)`.

y es io bound. 4 cores, 8 cores logicos.
- 1 copia, (10.0, 0.4). El io tiene sobre carga si hacemmos mas
- Se corren 2 `./backup` a la vez (cada uno con su archivo): `(20.1, 0.4)` cada uno.

- Se corre 1 `./backup` junto con 8 `./pi`: `./backup` = `(10, 0.04)`, cada `./pi` = `(3.12, 3.15)`.
PI no es io, pero su uso de CPU aumenta un poco por el poco uso de backup.
El tiempo de los procesos es individual. No acumulado.boba... ni si quiera t dicen que hay un scheduler para q vyana intercambiandolos procesos . EScpu bound.

**d)** Unir cada medición con la caracterización del proceso:

| Medición       |     | Caracterización                                                                       |
| -------------- | --- | ------------------------------------------------------------------------------------- |
| `(12.1, 0.3)`  |     | IO-bound: puede ser como el proceso de backup, pasa tiempo bloqueado en io            |
| `(12.0, 11.9)` |     | CPU-bound: un nucleo propio de computo                                                |
| `(3.1, 11.8)`  |     | CPU-bound & multihilo: por los hilos acelera el computo, haciendo q irl se mas  corto |


---

## Ejercicio 3

Esquema de paginación RISC-V de 3 niveles con páginas de 4 KiB: (9, 9, 9, 12) → (44, 12).

```
 Virtual address (64 bits)
 ┌─────────┬────┬────┬────┬────────┐
 │  EXT    │ L2 │ L1 │ L0 │ offset │     satp → tabla L2 → tabla L1 → tabla L0 → marco
 │ 25 bits │ 9  │ 9  │ 9  │   12   │
 └─────────┴────┴────┴────┴────────┘
 PTE: | PPN (44 bits) | ... | X | W | R | V |
```

Se avanza de nivel con cualquier entrada que tenga V=1. Los permisos R/W/X se consideran en la entrada del último nivel.
`satp = 0x00000000ACE`. La fila superior es el marco (11 dígitos hexa). Las entradas no listadas son `0x00000000000, ----`.

| 0x00000000ACE                | 0x00000000B0B                | 0x00000000CAB                |
| ---------------------------- | ---------------------------- | ---------------------------- |
| `0x1FF: 0x00000000CAB, XWRV` | `0x1FF: 0x00000000ACE, XWRV` | `0x1FF: 0x00000000B0B, -WRV` |
| ⋮                            | ⋮                            | ⋮                            |
| `0x002: 0x00000000CAB, XWR-` |                              | `0x003: 0x00000DECADA, X-RV` |
| `0x001: 0x00000000ACE, XWRV` | `0x001: 0x00000000B0B, -WRV` | `0x001: 0x00000000ACE, --RV` |
| `0x000: 0x00000000B0B, XWRV` | `0x000: 0x00000000CAB, XWRV` | `0x000: 0x00000C0FFEE, -WRV` |
Traducir (si da fault, decir en qué nivel):
 (9, 9, 9, 12) → (44, 12).
 satp -> L2 -> L1 -> L0
a) `0x0000000000003666` → `0x______________`
OFFSET (12): 0x666
L0(9): 0 0000 0011 (0x003)
L1(9): 0 0000 0000 (0x000)
L2(9): 0 0000 0000 (0x000)

`satp = 0x00000000ACE`.
0x000: 0x00000000B0B, XWRV ->
0x000: 0x00000000CAB, XWRV -> 
0x003: 0x00000DECADA, X-RV

Finalmente: 
0x00000DECADA666

b) `0x0000000040201ABC` → `0x______________`
OFFSET(12): 0xABC
L0(9): 0 0000 0001: 0x001
L1(9): 0 0000 0001: 0x001
L2(9) 0 0000 0001: 0x001

satp = 0x00000000ACE ->
`0x001: 0x00000000ACE, XWRV ->
0x001: 0x00000000ACE, XWRV ('recursivo')
0x00000000ACEABC

c) `0x0000000000201010` → `0x______________`ee
offset(12): 0x010
l0(9): 0 000 0001
l1(9): 0 000 0001
L2(9): 0 0000 0000 (0x000)

satp = 0x00000000ACE ->
0x000: 0x00000000B0B, XWRV ->
0x001: 0x00000000B0B, -WRV
recursivo, es:

0x0...B0B010

d) `0x0000000080000FFF` → `0x______________`:
offset(12): 0xFFF
L0(9): 0 0000 0000
L1(9): 0 0000 0000
L2(0): 0 0000 0010 0x002

0x002: 0x00000000CAB, XWR- No vlaido

e) `0x000000000003F234` → `0x______________`
offset(12) 0x234
l0(9):  0 0011 1111 0x03F
L1(9): 0 0000 0000 (0x000)
L2(9): 0 0000 0000 (0x000)

satp = 0x00000000ACE ->
0x000: 0x00000000B0B, XWRV ->
0x000: 0x00000000CAB, XWRV ->
 0x03F NO listado
recursivo, es: FAULT 

g) ¿Se puede **ejecutar** código en la virtual de a)? ¿Y **escribir** en ella?
Ejecutable lo es por que todos los caminos y trazos de memoria que hay llevan a un X.
No es de escritura por uqe hay un camino que lleva a L0 que no tiene permisos de escritura.


| 0x00000000ACE                | 0x00000000B0B                | 0x00000000CAB                |
| ---------------------------- | ---------------------------- | ---------------------------- |
| `0x1FF: 0x00000000CAB, XWRV` | `0x1FF: 0x00000000ACE, XWRV` | `0x1FF: 0x00000000B0B, -WRV` |
| ⋮                            | ⋮                            | ⋮                            |
| `0x002: 0x00000000CAB, XWR-` |                              | `0x003: 0x00000DECADA, X-RV` |
| `0x001: 0x00000000ACE, XWRV` | `0x001: 0x00000000B0B, -WRV` | `0x001: 0x00000000ACE, --RV` |
| `0x000: 0x00000000B0B, XWRV` | `0x000: 0x00000000CAB, XWRV` | `0x000: 0x00000C0FFEE, -WRV` |

h) Mapeo inverso de la física `0x00000000ACE123` a todas sus virtuales con EXT = 0.
El recorrido es secuencial y obligoratoriamente es de los 3 niveles. L2-> L1 -> L0
OFFSET 123.

De donde viene 0x0..ACE?
L0: 0x001: 0x00000000ACE, --RV
L1: 0x000: 0x00000000CAB, XWRV
L2: 0x000: 0x00000000B0B, XWRV

O tambien: 
`0x001` en el mismo L2 3 veces

o tambien:
0x001, 0x001: 0x00000000ACE, XWRV (redireccion misma tabla) L2
0x000:  0x00000000B0B, XWRV
0x1FF;0x00000000ACE, XWRV en L1

Tambien:
0x000: 0x00000000B0B, XWRV
0x1FF: 0x00000000ACE, XWRV
0x001: 0x00000000ACE, XWRV

Tambien:
0x001: 0x00000000ACE, XWRV
0x1FF: 0x00000000CAB, XWRV
0x001: 0x00000000ACE, --RV

Recordemos que : (44, 12).
Tenemos  ternas de:
(L2, L1, L0) de 9 bits c/u
(0x000, 0x000, 0x001), concatenamos para decifrar:
0 0000 0000, 0 0000 0000,0 0000 0001
Queda
0000 0000 0000 0000 0000 0000 0001 -> 0x...01123

(L2, L1,L0) de 9 bits cada uno
(0x001, 0x001, 0x001)
0 0000 0001. 0 0000 0001. 0 0000 0001
Conctatenamos:
000 0000 0100 0000 0010 0000 0001: 0x40201
Queda:
0x40201123

(l2, l1, l0), 9 bits c/u
0x001,0x000, 0x1FF
0 0000 0001, 0 0000 0000, 1 1111 1111
concatenamos
000 0000 0100 0000 0001 1111 1111-> 0x00401FF
Queda:
0x00401FF123

(l2, l1, lo) 9 bits c/u:
0x001, 0x1ff, 0x001:


i) Para este esquema, la cantidad **mínima** de RAM que ocupan las tablas de páginas para mapear al menos una página es ______ KiB, y la **máxima** que puede ocupar un esquema válido es ______ MiB.

Minimo para mapear una pagina: una tabla por un nivel: 3 tablas de nivel * 4 Kib de capacidad.
 = 12kb. 
 Maximo. 
512 entradas, entnces por cada nivel de la tabla tenemos 
 L2: 512 * 4kb .
 L1: 512 * 512 * 4kb
 L): 512 * 512 * 512 * 4kb

---
## Ejercicio 4

Multiprograma con atomicidad **línea a línea**. `a[]` es compartido; `i` y `j` son locales.

| Pre: `a[6] = {9, 9, 9, 9, 9, 9}` |                             |
| -------------------------------- | --------------------------- |
| **P0**                           | **P1**                      |
| `1: i = 0;`                      | `A: j = 1;`                 |
| `2: while (i < 6) {`             | `B: while (j < 6) {`        |
| `3:     a[i] = 0;`               | `C:     a[j] = a[j-1] + 1;` |
| `4:     i = i + 1;`              | `D:     j = j + 2;`         |
| `5: }`                           | `E: }`                      |
Al ser atomica, las operaciones no se entrelazan

j puede tocar las posiciones 0, 2, 4.
j el valor que se colocan es el anterior -1
i puede tocar todas las posiciones.

si o si iteran 6 veces.

a) Dar **todos** los valores finales posibles de `a`.
Acotemos los valores:

Empieza con P0.
Ejecuto 2, 3. 6 veces = {0, 0, 0, 0, 0, 0}
Ejecuto P1 3 veces. = {0, 1, 0, 1, 0, 1}
Y termina con 
A={0, 1, 0, 1, 0, 1}

Empiezo con P1
Ejecuto P1 3 veces. = {9, 10, 9, 10, 9, 10}
Ejecuto 2, 3. 6 veces = {0, 0, 0, 0, 0, 0}
Y termina con:
A = {0, 0, 0, 0, 0, 0}

Empiezo con P1
Ejecuto P1 1 veces. = {9, 10, 9, 9, 9, 9}
Ejecuto 2, 3. 2 veces = {0, 0 , 9, 9, 9, 9}
Y termina con:
A = {0, 0, 0, 0, 0, 0}

Notemos un patron:
Las posiciones de J son fijas, y las puede pisar i.
Los valores posibles de j, en sus posiciones fijas son 0, 9, 10.
Para que haya un 10, debe haber habido un 9. Pero ese 9 solo existe si i no paso por ahi. Si i no paso por ahi, entonces, nunca puede haber un 10 despues de un 0
i en todas las posiciones va a valer 0.
Tenemos varias combinaciones.
A={0, 1, 0, 1, 0, 1}
A = {0, 0, 0, 0, 0, 0}
A={0, 0, 0, 1, 0, 1}
A={0, 0, 0, 0, 0, 1}
A={0, 1, 0, 0, 0, 1}
A={0, 0, 0, 1, 0, 1
A={0, 1, 0, 1, 0, 0}

b) ¿Puede terminar `a[1] == 10`? Justificar.
terminar no pq siempre lo va a pisar 1. 9 debe estar antes, pero eso tmb se pisa y vuelve a pisar por q pisa indices.

c) Dar un escenario (secuencia de etiquetas) que termine en `a = {0, 1, 0, 0, 0, 1}`

p0,  p1, p0, p1, p0 p1.

d) Agregar semáforos (sólo `wait`/`post`, se permiten `if` sobre `i` o `j` sólo para hacer `wait`/`post`) para que el resultado sea **siempre** `{0, 1, 0, 1, 0, 1}`, maximizando la concurrencia y sin riesgo de deadlock.

```c
// Init: s = 0
P0:                               P1:
1: i = 0;                         A: j = 1;
2: while (i < 6) {                B: while (j < 6) {
3:     a[i] = 0;                         wait(s);
       if (i % 2 == 1) post(s);   C:     a[j] = a[j-1] + 1;
4:     i = i + 1;                 D:     j = j + 2;
5: }                              E: }
```

La ejecucion de j se debe permitir cuando ya hay un 0 en la posicion q sumara 1.


---

## Ejercicio 5

**a)** Escribir la inicialización y las tres componentes de un multiprograma para que **haya riesgo de deadlock en las tres componentes**. Sólo usar `down()` de semáforos y sus valores iniciales; no hace falta hacer `up()`.

| Inicialización:                                    | {s0: 1, s1: 1, s2: 1}                          |                                           |
| -------------------------------------------------- | ---------------------------------------------- | ----------------------------------------- |
| P0:                                                | P1:                                            | P2:                                       |
| down(s0)  // duenia de s0<br>down(s1) <br><br><br> | down(s1)  // duenia de s1<br>down(s2) <br><br> | down(s2) // duenia de s2 <br>down(s0)<br> |

### Cómo ocurre el deadlock de los 3 procesos:
1. **`P0`** ejecuta `down(s0)` $\rightarrow$ toma `s0` (`s0` queda en `0`).
2. **`P1`** ejecuta `down(s1)` $\rightarrow$ toma `s1` (`s1` queda en `0`).
3. **`P2`** ejecuta `down(s2)` $\rightarrow$ toma `s2` (`s2` queda en `0`).
4. Ahora los tres avanzan a su segunda instrucción:
    - **`P0`** intenta `down(s1)` $\rightarrow$ **se bloquea** esperando a `P1`.
    - **`P1`** intenta `down(s2)` $\rightarrow$ **se bloquea** esperando a `P2`.
    - **`P2`** intenta `down(s0)` $\rightarrow$ **se bloquea** esperando a `P0`.

(Si quisieras usar **un solo semáforo** `s = 0` con `down(s)` en los tres, también se bloquean los tres, pero técnicamente eso suele considerarse **inanición / bloqueo permanente** y no un **deadlock** clásico por espera circular de recursos mutuos, por lo que el esquema de 3 semáforos en `1` es el que buscan siempre en parciales.

La primera linea declara quien es duenio, y la segunda pide algo a un duenio.

**b)** Esta es una implementación del problema de la región crítica que tiene errores.

| Inicialización: `!flag[0] && !flag[1] && turn == 0` |                                    |
| --------------------------------------------------- | ---------------------------------- |
| `A: while (flag[1] && turn == 1);`                  | `1: while (flag[0] && turn == 0);` |
| `B: flag[0] = true;`                                | `2: flag[1] = true;`               |
| `C: turn = 1;`                                      | `3: turn = 0;`                     |
| `D: -CS-`                                           | `4: -CS-`                          |
| `E: flag[0] = false;`                               | `5: flag[1] = false;`              |

1. Dar una planificación lo más corta posible que muestre que **no** se resuelve el problema de la región crítica.

Los dos procesos Ejecutan 
Ejecuta -> 1 
Se queda en -> A.
Ejecuta -> 2. (Pues el while no se cumple.) =  flag[1] = true;  
Ejecuta -> A. Como turn no es 1 aun, el scheduler decidio cambiar a A,y pudo entrar 
Y ya se rompio, entro a CS en las siguientes iteraciones.

Ademas cualquiera de los dos puede pasar por q no hay un orden, ambos pueden pasar el while de entrada.

2. Modificar el programa **in situ** para arreglarlo.

| Inicialización: `!flag[0] && !flag[1] && turn == 0` |                                    |
| --------------------------------------------------- | ---------------------------------- |
| `B: flag[0] = true;`                                | `2: flag[1] = true;`               |
| `C: turn = 1;`                                      | `3: turn = 0;`                     |
| `A: while (flag[1] && turn == 1);`                  | `1: while (flag[0] && turn == 0);` |
| `D: -CS-`                                           | `4: -CS-`                          |
| `E: flag[0] = false;`                               | `5: flag[1] = false;`              |

---

## Ejercicio 6

**a)** Completar la columna vacía con la permutación de 0…3 que hace coincidir cada disco con su velocidad de transferencia. Es una permutación: todos los valores están y ninguno se repite. (1 MB = 1000 KB).

| Características del HDD (nombre, rotación, seek, transferencia pico) | #   |
| -------------------------------------------------------------------- | --- |
| Laptop 2.5", 5400 RPM, 12 ms, 120 MB/s                               | 3   |
| WD Gold, 7200 RPM, 4.5 ms, 270 MB/s                                  | 2   |
| Cheetah, 10000 RPM, 3.8 ms, 170 MB/s                                 | 0   |
| Mini 1.8", 3600 RPM, 15 ms, 30 MB/s                                  | 1   |

Sabemos que el Ri/o sirve para comparacion entre Discord
Lo podemos sacar con 
Ri/o = Tamanio de transferencia / Tiempo de IO

El tiempo de io, es el tiempo que se esta haciendo operacion IO.
El response time (Rio) es el tiempo que ocupa desde que un proceso pidio IO hasta que lo devolvio.

Para sacar el tiempo de io:
Tio = Tseek + T rotation + T transfer.

1. Laptop 2.5", 5400 RPM, 12 ms, 120 MB/s
Tseek = 12ms.
Trotation (DE 1 rotacion.) = 5400 RPM, 5400/60 = 90RPS, 1 vuelta / 90rps = 0.01111 * 1000 = 11.11. Por teorico. 11.11/2 = 5.555 (ya sabes pq, y si no lee el libro en el cap de HDD)
Ttransfer =
(transf / transf. maxima)
1MB = 1000KB. 
Para 1mb:
-> 1000KB / 120000 KB = 0.00833s, * 1000 = 8.33ms 
Para 4kb:
-> 4kb / 120000KB = 0.0000333 * 1000 = 0.033ms

Tio[1MB] = 12ms + 8.33 + 11.11  = 25.889ms  (S=25.889/1000 = 0.025889)
Rio (Response Time) = 1MB/s /  0.025889s = 38.6mb/s
Tio(4kb) = 12ms + 0.033 + 11.11 = 17.589 (S= 17.589/1000 = 0.017589)
Rio (Response Time) = 4KB/s /  0.017589s = 227.4kb

2. WD Gold, 7200 RPM, 4.5 ms, 270 MB/s

Tiempo de IO (Cuanto tiempo estuvo haciendo operacion IO), calculado:

Tio = Tseek + Trotation + Ttransfer
Tseek = 4.5

Trotation: 7200RPM, 
S = 7200/60 = 120RPS, 
A 1 vuelta = 1  / 120 RPS = 0.0083 ( No es lo mismo hacerr 60 /7200?)
MS = 0.0083 * 1000 = 8.33MS 
Teorico = 8.33MS / 2 = 4.16ms

Ttransfer (1MB = 1000KB , no 1024 pues estamos hablando de fabricados.):
4KB: 
Ttransfer = 4KB / 270000KB/s = 0.0000148Kb/s * 1000 = 0.014MS
1MB:
Ttransfer = 1000KB / 270000KB/s = 0.00370KB/s * 1000 = 3.7ms

Tio[4kb] = 4.5 + 4.16 + 0.014 = 8.674ms ( 8.674ms/1000 =  0.008674ms)
Tio[1MB] = 4.5 + 4.16 + 3.7ms = 12.36ms ( 12.36ms/1000 = 0.01236ms)

Ahora Rio (Response io, esde q cpu llamo IO hasta q volvio):

Tio[1mb] =  1MB /0.01236s =80mb
Tio[4kb] =  4kb /0.008674 s = 460

3. Cheetah, 10000 RPM, 3.8 ms, 170 MB/s

Tiempo de IO (Cuanto tiempo gasta en io.):
Tio = Tseek + Trotation + Ttransfer

Tiempo de reponse IO (Desde q el proceso llamo IO y respondio.):

Rio = Size Transf / Tio

Tseek = 3.8ms
Trotation = 10000RPM/60S = 166.6RPS.
1 Vuelta: 1 /166.66rps = 0.006s, 
A ms: 0.006 * 1000 = 6.0002ms 
Teorico: 6.0002 / 2 = 3 

Ttransfer:
Ttransfer = Transf/ max transf
1mb = 1000KB
[4Kb] = 4 / 170000kb/s = 0.000023, 0.000023 * 1000 = 0.0235ms
[1MB] = 1000 / 170000kb/s = 0.0058, 0.0058 * 1000 = 5.88ms

- $T_{i/o}[4\text{ KB}] = 3.8 + 3 + 0.0235 = \mathbf{6.8235\text{ ms}}$ 
- $T_{i/o}[1\text{ MB}] = 3.8 + 3 + 5.882 = \mathbf{12.682\text{ ms}}$

En segundos
[4KB] = 6.82 / 1000 =0.00682S
[1mb] = 12.682 / 1000 = 0.012682.
Rio[4kb] = 4kb/s / 0.00682 = 586kb/s
Rio[1MB]= 1mb / 0.012682 = 78.85mb

4. Mini 1.8", 3600 RPM, 15 ms, 30 MB/s

Rio = Size transfer / Tio

Tio = Tseek + Trotation + Ttransfer
Tseek = 15ms
Trotation:
S: 3600RPM / 60 = 60RPS
1 vuelta: 1 / 60 = 0.0166s
MS: 0.166s * 1000 = 16.6ms 
Teorico R: 16.6/2 = 8.3ms

Ttransfer:
1MB = 1000kb.
Transfer = transf / max transf
[4KB] = 4 / 30000 = 0.00013, a MS = 0.13ms
[1mb] = 1000 / 30000 = 0.033 a ms = 33.33

Tio[4kb] = 15ms + 8.3ms + 0.13 = 23.43ms (S: 23.43/1000 = 0.02343S)
Tio[1mb] = 15ms + 8.3ms + 33.33 = 56.63ms (S: 56.63/1000= 0.05663)

Rio = SIzetransf / Tio
Rio[4kb] = 4KB/s / 0.02343S = 170.45 KB/s
Rio[1MB] = 1mb / 0.05663S = 17.65 MB/s

| #   | R<sub>I/O</sub> random [4 KB], R<sub>I/O</sub> secuencial [1 MB] |
| --- | ---------------------------------------------------------------- |
| 0   | 586.21 KB/s, 78.85 MB/s                                          |
| 1   | 170.45 KB/s, 17.65 MB/s                                          |
| 2   | 460.75 KB/s, 80.84 MB/s                                          |
| 3   | 227.42 KB/s, 38.63 MB/s                                          |

**b)** Un HDD de 7200 RPM, 8.5 ms de seek promedio y 220 MiB/s de transferencia máxima cuesta **80 USD**. Hay dos versiones mejoradas:
- **UpRPM**: 14400 RPM; la transferencia máxima pasa a 440 MiB/s. Cuesta 40 USD más.
- **DownSeek**: el seek pasa a 4.25 ms. Cuesta 30 USD más.

Para lecturas **al azar de bloques de 1 MiB**, calcular R<sub>I/O</sub> y R<sub>I/O</sub>/precio de los tres discos, y ordenarlos del más conveniente al menos conveniente. Repetir el orden para bloques al azar de 4 KiB.

1. HDD, 7200RPM, 8.5 Seek, y 220MB/s.

Tiempo de io (tiempo que pasa haciendo operacion de Io)
Tio = Tseek + Ttransfer + Trotation

Response time io, tiempo desde que un proceso llamo IO y volvio al cpu 
RIo = Size Transfer / Tio 

Tio:
Tseek = 8.5
Trotation:
S: 7200RPM / 60 = 120RPS. 
1 Vuelta: 1 / 120RPS = 0.00833
MS: 0.0083 * 1000 = 8.33ms
Teorico: 8.33 / 2 = 4.165

Ttransfer:
1MB = 1000kb. transf/Transfmax
[4kb] = 4 / 220000 = 0.000018181 kb/s. = 0.018ms
[1MB] = 1000 / 220000 = 0.004545 * 1000 = 4.5ms

Tio[4kb] = 8.5ms + 4.165 + 0.018ms = 12.683ms (S: 0.012683s)
Tio[1mb] = 8.5ms + 4.165 + 4.5 = 17.165ms (S: 0.017165s)

Rio[1mb]: 1mb / 0.017165 = 58.25MB/s
Rio[4KB]: 4kb / 0.012683 = 315.38 KB/s

Ahora para el precio: 58.25MB/s / 80usd = 0.728usd 
En kb: 3,94


2. UpRPM 14400RPM,8.5 440mb/s

Tio: Tseek + Ttransf + Trotation 
Rio: Sizetransf / Tio 

Tio:
- Tseek: 8.5ms 

- Trotation:
S: 14400RPM / 60 = 240:
1 Vuelta: 1 / 240 = 0.004166S
MS: 0.004166S * 1000 = 4.16ms
Teorico (R/2): 4.16/2 = 2.08Ms

- Ttransfer:
1000kb = 1MB
[1MB] = 1000 / 440000 = 0.00227kb/s. (MS: 2.27ms)
[4KB] = 4 / 440000 = 0.00090.~. (MS: 0.90MS)

Tio[1MB] = 8.5 + 2.08 + 2.27 = 12.85 (S: (*1000) 0.01285)
Tio[4KB] = 8.5 + 2.08 + 0.90 = 11.48 (S: (*1000) 0.01148)

Rio: SizeTransf /tiO 
Rio[1MB] = 1mb / 0.01285 = 77MB
Rio[4KB] = 4kb / 0.01148 = 348.43KB/s. 

Rio usd [kb] = 348.43 / 120 = 2.9035kb / usd 
Rio usd [mb] = 77 / 120 = 0.6411Mb/usd 

El seek nunca cambia por mas RPM que hay. la varilla metalica q lee tiene el mismo delay. 

---

## Ejercicio 7 — Verdadero o Falso. Justificar.

a) Con atomicidad línea a línea, dos componentes que ejecutan una sola vez `x = x + 1;` partiendo de `x = 0` siempre terminan en `x = 2`. V
Las ejecuciones son inmediatas y no estan interrumpidas a nivel asm por el scheduler

b) Un spinlock hecho con test-and-set garantiza exclusión mutua y además es justo (ningún hilo espera para siempre).  F este tipo de spinlock si provee exclusion mutua por que es atomica, pero no es justo por que nu hilo puede sufrir de starvation

c) El algoritmo de Peterson funciona correctamente en un multiprocesador moderno sin barreras de memoria. F
El algoritmo de peterson falla por no garantizar exclusion mutua por mas monohilo q sea o no.

d) Un semáforo inicializado en 1 se puede usar como lock. V
Los semaforos son una mezcla de CV y locks.

e) Si todos los procesos toman los locks en el mismo orden global, no puede haber deadlock
 V? Tomemos un caso de 3, en caso de todo, 2 procesos se bloquean por que 1 tiene el lock de 2 y 3, pero 1 continua .No hay deadlock.
 
f) En un HDD, la lectura secuencial es mucho más rápida que la aleatoria porque evita seek y latencia rotacional. V, pero el sistema operativo no asigna las cosas secuencialmente.

g) `rm archivo` libera siempre el i-nodo del archivo. V, no lo borra de igual manera, lo marca como liberado, borra el i nodo y puede reescribirse la info q se quiera. 

h) Un `read()` de un archivo nunca provoca escrituras en el disco. F, a nivel atomico, se hace un LDUR o STUR para cargarlo en vista.

i) Aumentar el tamaño de bloque del sistema de archivos aumenta la fragmentación interna.
V. Bloques mas grandes desperdician mas .