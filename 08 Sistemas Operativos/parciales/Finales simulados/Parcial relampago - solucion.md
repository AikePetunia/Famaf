# Parcial relámpago — Solución

## Ejercicio 1

Página = `VA >> 12`, o sea el dígito hexa antes de los últimos 3. Se compara contra la TLB.

| #   | VA     | página |                   | TLB después (de la menos a la más reciente) |
| --- | ------ | ------ | ----------------- | ------------------------------------------- |
| 1   | 0x1000 | 1      | **M**             | 1                                           |
| 2   | 0x1FFC | 1      | **H**             | 1                                           |
| 3   | 0x2000 | 2      | **M**             | 1 2                                         |
| 4   | 0x1004 | 1      | **H**             | 2 1                                         |
| 5   | 0x5ABC | 5      | **M**             | 2 1 5                                       |
| 6   | 0x3000 | 3      | **M**             | 2 1 5 3                                     |
| 7   | 0x7000 | 7      | **M** (sale la 2) | 1 5 3 7                                     |
| 8   | 0x2FFF | 2      | **M** (sale la 1) | 5 3 7 2                                     |
| 9   | 0x1008 | 1      | **M** (sale la 5) | 3 7 2 1                                     |
| 10  | 0x5000 | 5      | **M** (sale la 3) | 7 2 1 5                                     |

**2 hits y 8 misses: 20 %.**

Trampas:
- 0x1FFC y 0x1000 están en la **misma** página.
- 0x2000 es otra página aunque esté "pegada" a 0x1FFC.
- LRU saca la **menos usada recientemente**, no la primera que entró.

**b)** 2048 · 4 B = 8 KiB = **2 páginas**. Hay un miss al entrar a cada página: **2 misses** y **2046 hits** (99.9 %). Es la localidad espacial.

## Ejercicio 2

**a)** **4 procesos**: padre, hijo y uno más por cada uno en el 2do `fork`.

- El hijo hace x = 6 e imprime `6`. Después hace fork, y los dos imprimen `6`.
- El padre espera al hijo, hace x = 4 e imprime `4`. Después hace fork, y los dos imprimen `4`.

En total son **6 líneas: tres `6` y tres `4`**. Cada proceso tiene su copia de `x`.

**b)** **Sí.** El `wait` del padre espera sólo al hijo directo, y el hijo imprime sus dos `6` antes de terminar. Pero el **nieto** (hijo del hijo) no es esperado por nadie: puede imprimir su `6` después de los `4` del padre.

## Ejercicio 3

| Situación | Resultado | Por qué |
|---|---|---|
| 2 a la vez | **(4.0, 4.0)** | Un núcleo cada uno. |
| 3 a la vez | **(6.0, 4.0)** | Cada uno recibe 2/3 de un núcleo: 4 / (2/3) = 6. El cputime no cambia. |
| 4 a la vez | **(8.0, 4.0)** | La mitad de un núcleo para cada uno. |
| 4 hilos, trabajo total 8 s | **(4.0, 8.0)** | 2 núcleos: walltime = 8/2. El cputime suma todos los hilos. |
| grep + 2 calc | **≈ (9.0, 0.5)** | grep casi no usa CPU: lo limita el disco. Como mucho, espera un poquito un núcleo al volver de cada I/O. |

## Ejercicio 4

Recordá:

- el puntero = header + 8;
- el bloque libre sobrante empieza en header + 8 + n;
- `free` deja el `size` igual y pone el bloque **primero** en la lista.

| Entre | Operación | Cómo se ve |
|---|---|---|
| 0 y 1 | **`16392 = malloc(200)`** | Usado de 200; libre 4088 − 200 − 8 = 3880 en 16592. |
| 1 y 2 | **`16600 = malloc(100)`** | El header está en 16592, así que el puntero es 16600. Libre 3880 − 108 = 3772 en 16700. |
| 2 y 3 | **`free(16392)`** | El de 200 pasa a `next 16700` y `head` lo apunta. |
| 3 y 4 | **`16392 = malloc(50)`** | First fit toma el de 200 (es el head) y lo **parte**: usado 50, libre 200 − 50 − 8 = **142** en 16384 + 8 + 50 = **16442**. |
| 4 y 5 | **`free(16600)`** | El de 100 (header en 16592) va primero: `next 16442`. |

Chequeo rápido: 50 + 8 + 142 + 8 = 208 = 200 + 8 ✓.

## Ejercicio 5

| | Cuenta | |
|---|---|---|
| i-bmap | 2<sup>18</sup> bits = 2<sup>15</sup> B | **32 KiB** |
| d-bmap | 2<sup>32</sup> bloques → 2<sup>32</sup> bits = 2<sup>29</sup> B | **512 MiB** |
| inode table | 2<sup>18</sup> · 2<sup>7</sup> B = 2<sup>25</sup> B | **32 MiB** |
| data region | 2<sup>32</sup> · 2<sup>12</sup> B = 2<sup>44</sup> B | **16 TiB** |
| tamaño máximo | (12 + 1024 + 1024²) · 4 KiB = 48 KiB + 4 MiB + 4 GiB | **≈ 4.004 GiB** |
| maxfiles | ver abajo | **4087 archivos ≈ 15.98 TiB** |

Cuenta de maxfiles:

- Cada archivo máximo ocupa 1049612 bloques de datos, más 1 (indirecto), más 1 + 1024 (el doble y sus hijos): **1050638 bloques**.
- ⌊2<sup>32</sup> / 1050638⌋ = **4087**.
- No lo limitan los i-nodos: 2<sup>18</sup> es mucho más.

Truco: pasá todo a potencias de 2. 4 KiB = 2<sup>12</sup>, índice de 32 bits → 2<sup>32</sup> bloques, 1024 índices por bloque = 2<sup>10</sup>.

## Ejercicio 6

| | | |
|---|---|---|
| a | V | La traducción sale de la TLB, sin *page walk*. |
| b | F | Cada uno tiene su copia (COW). |
| c | V | El cputime suma los hilos que corren en paralelo. |
| d | F | Lo busca en **`p − 8`**. |
| e | F | La d-bmap depende de la cantidad de **bloques** de datos. La de i-nodos es la i-bmap. |

## Ejercicio 7 — Deadlock

**(a)** El ciclo está entre **P1** (pide `cd` y después `disk`) y **P2** (pide `disk` y después `cd`).

```
P2: lock(cd); unlock(cd)                       // P2 pasa su primer par
P1: lock(printer); unlock(printer); lock(cd)   // P1 tiene cd
P2: lock(printer); lock(disk); lock(cd)        // P2 tiene printer+disk, se BLOQUEA esperando cd
P1: lock(disk)                                 // P1 tiene cd, se BLOQUEA esperando disk
P0: lock(printer)                              // P0 también queda bloqueado (printer lo tiene P2)
```

Espera circular: P1 → disk (lo tiene P2) → cd (lo tiene P1). P0 queda trabado de rebote.

P0 no participa del ciclo: pide printer → disk, en el mismo orden que P2.

**(b)** Un semáforo `s = 1` que haga mutuamente excluyentes **sólo** las dos secciones que se cruzan:

```
P1: lock(printer); unlock(printer);
    wait(s); lock(cd); lock(disk); unlock(disk); unlock(cd); post(s);

P2: lock(cd); unlock(cd); lock(printer);
    wait(s); lock(disk); lock(cd); unlock(cd); unlock(disk); post(s);
    unlock(printer);
```

P0 no se toca y todo lo demás sigue siendo concurrente. P1 y P2 nunca están a la vez en la zona donde piden `cd` y `disk` en órdenes opuestos.

Ojo: P2 hace `wait(s)` teniendo `printer`, y P1 tiene `s` sin pedir `printer`, así que no se arma un ciclo nuevo.

**(c)** En P1, invertir el orden de los pedidos: `lock(disk); lock(cd); …`. Así todos piden en el orden global **printer < disk < cd**:

- P0: printer, disk ✓
- P1: disk, cd ✓
- P2: printer, disk, cd ✓ (el primer `lock(cd)` lo suelta enseguida, sin tener nada más)

Esto rompe la **espera circular**. Las liberaciones pueden quedar en cualquier orden.

## Ejercicio 8

**a)** **4 procesos** y **6 líneas**: `12, 12, 0, 7, 7, 0`.

- El hijo hace x = 12 e imprime `12`. En el 2do fork, su hijo pone x = 0 e imprime `0`, y él imprime `12`.
- El padre espera al hijo, hace x = 7 e imprime `7`. En el 2do fork, su hijo imprime `0`, y él imprime `7`.

**b)**
- **¿Un `7` antes que algún `12`?** No. El padre hace `wait` del hijo, y el hijo imprime sus dos `12` antes de terminar.
- **¿Un `0` antes que todos los `12`?** No. Ningún `0` puede salir antes del **primer** `12`, porque el nieto nace después de que el hijo imprimió. Pero el `0` del nieto sí puede salir antes del **segundo** `12`, o incluso después de los `7`: nadie lo espera.

## Ejercicio 9

| Situación | Resultado | Por qué |
|---|---|---|
| 4 a la vez | **(3.0, 3.0)** | Un núcleo cada uno. |
| 6 a la vez | **(4.5, 3.0)** | 4/6 de núcleo cada uno: 3 · 6/4 = 4.5. El cputime no cambia. |
| 8 a la vez | **(6.0, 3.0)** | La mitad de núcleo cada uno. |
| 8 hilos, trabajo total 12 s | **(3.0, 12.0)** | 4 núcleos: walltime = 12/4. El cputime suma todos los hilos. Con 8 hilos no es más rápido que con 4. |
| 2 copy, mismo disco | **≈ (24.0, 0.6)** | El cuello de botella es el disco, no la CPU. Si encima los seeks entre los dos archivos se cruzan, tarda un poco más. |

## Ejercicio 10

Las páginas son 3, 4, 3, 8, 4, 9, 3, 8, 4.

**a) LRU** (TLB de la menos a la más reciente):

| #   | pág |               | TLB   |
| --- | --- | ------------- | ----- |
| 1   | 3   | M             | 3     |
| 2   | 4   | M             | 3 4   |
| 3   | 3   | **H**         | 4 3   |
| 4   | 8   | M             | 4 3 8 |
| 5   | 4   | **H**         | 3 8 4 |
| 6   | 9   | M (sale la 3) | 8 4 9 |
| 7   | 3   | M (sale la 8) | 4 9 3 |
| 8   | 8   | M (sale la 4) | 9 3 8 |
| 9   | 4   | M (sale la 9) | 3 8 4 |

**2/9 ≈ 22 %**

**b) FIFO** (TLB en orden de llegada; un hit **no** cambia el orden):

| #   | pág |               | TLB   |
| --- | --- | ------------- | ----- |
| 1   | 3   | M             | 3     |
| 2   | 4   | M             | 3 4   |
| 3   | 3   | **H**         | 3 4   |
| 4   | 8   | M             | 3 4 8 |
| 5   | 4   | **H**         | 3 4 8 |
| 6   | 9   | M (sale la 3) | 4 8 9 |
| 7   | 3   | M (sale la 4) | 8 9 3 |
| 8   | 8   | **H**         | 8 9 3 |
| 9   | 4   | M (sale la 8) | 9 3 4 |

**3/9 ≈ 33 %**

**c)** **No.** Acá FIFO le gana a LRU. LRU suele andar mejor porque aprovecha la localidad, pero hay secuencias (como los ciclos de más páginas que entradas) donde le va peor.

La diferencia clave: en LRU un hit **mueve** la página al final; en FIFO no.

## Ejercicio 11

| Entre | Operación | Pista |
|---|---|---|
| 0 y 1 | **`16392 = malloc(64)`** | 4088 − 64 − 8 = 4016 |
| 1 y 2 | **`16464 = malloc(32)`** | El header está en 16384 + 72 = 16456, así que el puntero es 16464. Libre 4016 − 40 = 3976. |
| 2 y 3 | **`16504 = malloc(100)`** | El header en 16496. Libre 3976 − 108 = 3868, en 16604. |
| 3 y 4 | **`free(16464)`** | El de 32 (header en 16456) pasa a `next 16604`. |
| 4 y 5 | **`free(16392)`** | El de 64 va primero, con `next 16456`. |
| 5 y 6 | **`16392 = malloc(20)`** | First fit toma el head (64) y lo parte: libre 64 − 20 − 8 = **36** en 16384 + 28 = **16412**. |

Trampa: el `next 16456` del bloque de 36 lo **hereda** del bloque de 64 que se partió.

## Ejercicio 12

**a)** `p1 = 16392`, `p2 = 16440`, `p3 = 16528`, `p4 = 16392`.

**b)** (`@` = dirección del header)

```
Foto 0: head→ @16384 [4088 | next 0]

Foto 1: @16384 [40 | magic]
  head→ @16432 [4040 | next 0]                      (4088−40−8)

Foto 2: @16384 [40 | magic]
        @16432 [80 | magic]
  head→ @16520 [3952 | next 0]                      (4040−80−8)

Foto 3: @16384 [40 | magic]
        @16432 [80 | magic]
        @16520 [24 | magic]
  head→ @16552 [3920 | next 0]                      (3952−24−8)

Foto 4 (free 16392):
  head→ @16384 [40 | next 16552]
        @16432 [80 | magic]
        @16520 [24 | magic]
        @16552 [3920 | next 0]

Foto 5 (malloc 16, parte el de 40):
        @16384 [16 | magic]
  head→ @16408 [16 | next 16552]                    (40−16−8)
        @16432 [80 | magic]
        @16520 [24 | magic]
        @16552 [3920 | next 0]

Foto 6 (free 16528, header en 16520):
        @16384 [16 | magic]
        @16408 [16 | next 16552]
        @16432 [80 | magic]
  head→ @16520 [24 | next 16408]
        @16552 [3920 | next 0]
```

**c)** `head → 16520 → 16408 → 16552 → NULL`

Chequeo: 16408 + 8 + 16 = 16432 ✓ y 16520 + 8 + 24 = 16552 ✓.
