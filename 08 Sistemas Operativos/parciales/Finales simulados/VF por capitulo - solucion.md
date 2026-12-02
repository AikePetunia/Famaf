# V/F por capítulo — Solución

> Enunciado: [[VF por capitulo]]. Entre paréntesis está el capítulo a releer si dudaste.

## CPU

| #   |     | Justificación                                                                                                              |
| --- | --- | -------------------------------------------------------------------------------------------------------------------------- |
| 1   | F   | El programa es el código en disco. El proceso es ese programa **en ejecución**: memoria, registros, archivos abiertos. (4) |
| 2   | F   | Pasa a **ready**. Después el scheduler decide cuándo corre. (4)                                                            |
| 3   | V   | El contexto (registros) se guarda en la estructura del proceso para restaurarlo después. (4)                               |
| 4   | F   | Cada uno tiene su copia (COW por debajo). Si uno cambia la variable, el otro no lo ve. (5)                                 |
| 5   | V   | Reemplaza la imagen del proceso. Sólo vuelve (con −1) si falla. (5)                                                        |
| 6   | F   | Espera a **un** hijo **directo**. (5)                                                                                      |
| 7   | V   | Entre `fork` y `exec` el hijo puede hacer `close`/`open`/`dup` de los fds. (5)                                             |
| 8   | F   | Lo adopta init, que le hace `wait`. (5)                                                                                    |
| 9   | F   | Las instrucciones privilegiadas en modo usuario generan una excepción. (6)                                                 |
| 10  | V   | Sólo el kernel puede definir a dónde salta un trap. (6)                                                                    |
| 11  | V   | Es el enfoque cooperativo. Por eso hace falta el timer: es el enfoque no cooperativo. (6)                                  |
| 12  | F   | También puede dispararlo una syscall que bloquea (I/O), un `yield` o un `exit`. (6)                                        |
| 13  | V   | Cuando el proceso espera I/O o comparte la CPU con otros. (6/práctico)                                                     |
| 14  | V   | Llegando todos juntos y conociendo las duraciones. (7)                                                                     |
| 15  | V   | Los cortos quedan atrás de uno largo. (7)                                                                                  |
| 16  | V   | Nunca desaloja, así que corre en orden de llegada. (7)                                                                     |
| 17  | F   | Mejora la respuesta, pero aumenta el overhead de cambios de contexto y empeora el turnaround. (7)                          |
| 18  | V   | Mientras uno espera disco, otro usa la CPU. (7)                                                                            |
| 19  | F   | Aprende el comportamiento observando el pasado. (8)                                                                        |
| 20  | V   | Asume que es corto/interactivo hasta que se demuestre lo contrario. (8)                                                    |
| 21  | V   | Las dos cosas. (8)                                                                                                         |
| 22  | V   | Hacer `yield` o I/O justo antes del quantum. Lo evita contabilizar el tiempo total por nivel (*allotment*). (8)            |

## RAM

| #   |     |                                                                                                                    |
| --- | --- | ------------------------------------------------------------------------------------------------------------------ |
| 23  | F   | Son **virtuales**. (13)                                                                                            |
| 24  | V   | El heap crece hacia arriba y el stack hacia abajo (en el dibujo de OSTEP). (13)                                    |
| 25  | F   | Es de biblioteca. A veces llama a `brk`/`mmap`. (14)                                                               |
| 26  | V   | *Double free*: comportamiento indefinido, puede corromper el allocator. (14)                                       |
| 27  | F   | Al terminar el proceso, el SO recupera todo su espacio de direcciones. (14)                                        |
| 28  | V   | `malloc` no inicializa; `calloc` sí. (14)                                                                          |
| 29  | V   | Si no lo fuera, un proceso podría acceder a la memoria de otro. (15)                                               |
| 30  | V   | El hueco sin usar entre heap y stack igual ocupa memoria física. (15)                                              |
| 31  | V   | Hay un solo par de registros en la MMU: se guardan en la estructura del proceso. (15)                              |
| 32  | F   | La **genera**: segmentos de tamaño variable dejan huecos en la memoria física. (16)                                |
| 33  | V   | Con bits de protección (código de sólo lectura). (16)                                                              |
| 34  | F   | No hay una política que siempre gane: depende de la secuencia de pedidos. (17)                                     |
| 35  | V   | `free(p)` mira `p − header`. (17)                                                                                  |
| 36  | V   | (17)                                                                                                               |
| 37  | V   | Los tamaños son potencias de 2, así que un pedido de 9 usa 16. (17)                                                |
| 38  | V   | Todos los marcos son iguales. Sí tiene fragmentación interna en la última página. (18)                             |
| 39  | V   | Cada proceso tiene su propio espacio de direcciones. (18)                                                          |
| 40  | V   | 2²⁰ PTE · 4 B = 4 MiB. (18)                                                                                        |
| 41  | V   | Por eso existe la TLB. (18)                                                                                        |
| 42  | V   | (18)                                                                                                               |
| 43  | V   | (19)                                                                                                               |
| 44  | V   | Un miss por página; después, hits para los elementos de esa página. (19)                                           |
| 45  | V   | (19)                                                                                                               |
| 46  | F   | Un miss hace un *page walk*. Hay page fault sólo si la PTE no es válida, no está presente o no tiene permiso. (19) |
| 47  | F   | MIPS tiene la TLB manejada **por software**: el miss es un trap al SO. En x86 lo maneja el hardware. (19)          |
| 48  | V   | Las partes vacías no tienen page table. (20)                                                                       |
| 49  | F   | Al revés: un miss cuesta **más** accesos, uno por nivel. Es el *trade-off* espacio/tiempo. (20)                    |
| 50  | V   | (20)                                                                                                               |

## Concurrencia

| #   |     |                                                                                                                        |
| --- | --- | ---------------------------------------------------------------------------------------------------------------------- |
| 51  | F   | Cada hilo tiene su propio stack. (26)                                                                                  |
| 52  | V   | (26)                                                                                                                   |
| 53  | F   | Son load, add y store: se puede intercalar. (26)                                                                       |
| 54  | V   | Depende de cómo se intercalen los hilos. (26)                                                                          |
| 55  | V   | (27)                                                                                                                   |
| 56  | F   | El stack del hilo desaparece al terminar: queda un puntero colgante. (27)                                              |
| 57  | F   | Sólo afecta al núcleo propio. Además es privilegiado y peligroso. (28)                                                 |
| 58  | V   | (28)                                                                                                                   |
| 59  | V   | Atiende por número de turno. (28)                                                                                      |
| 60  | V   | El dueño del lock no puede correr mientras otro gira el quantum entero. (28)                                           |
| 61  | V   | Sólo usa loads y stores, pero en hardware moderno necesita barreras. (28)                                              |
| 62  | F   | Con muchos hilos igual hay muchos cambios de contexto, y puede haber starvation. Lo mejor son las colas + `park`. (28) |
| 63  | V   | (30)                                                                                                                   |
| 64  | V   | Por la semántica Mesa y los *spurious wakeups*. (30)                                                                   |
| 65  | F   | Se pierde: no tiene estado. (30)                                                                                       |
| 66  | F   | Un consumidor podría despertar a otro consumidor: hacen falta `empty` y `fill`. (30)                                   |
| 67  | V   | B hace `wait`, A hace `post`. (31)                                                                                     |
| 68  | V   | Según la definición de OSTEP, el valor negativo cuenta cuántos esperan. (31)                                           |
| 69  | V   | El consumidor se duerme con el mutex tomado y el productor no puede entrar. (31)                                       |
| 70  | V   | (31)                                                                                                                   |
| 71  | V   | En el estudio de OSTEP es casi la totalidad. (32)                                                                      |
| 72  | V   | Exclusión mutua, *hold-and-wait*, no apropiación y espera circular. (32)                                               |
| 73  | V   | Rompe la espera circular. (32)                                                                                         |
| 74  | V   | Los dos sueltan y reintentan para siempre. (32)                                                                        |

## Persistencia

| # | | |
|---|---|---|
| 75 | V | (36) |
| 76 | F | Con un dispositivo rápido, el overhead de la interrupción y el cambio de contexto no conviene: a veces es mejor polling o un híbrido. (36) |
| 77 | V | (36) |
| 78 | F | Lo dominan el seek y la rotación. (37) |
| 79 | V | (37) |
| 80 | V | Los pedidos lejanos pueden esperar para siempre. (37) |
| 81 | F | Los discos modernos reordenan internamente (SPTF). (37) |
| 82 | F | Es striping sin redundancia: si cae un disco, se pierde todo. (38) |
| 83 | V | Espejo. (38) |
| 84 | V | Toda escritura toca el disco de paridad. (38) |
| 85 | V | Elimina ese cuello de botella. (38) |
| 86 | V | Es un índice de la tabla del proceso. (39) |
| 87 | V | Comparten la entrada de la tabla global de archivos abiertos. (39) |
| 88 | F | `unlink`: decrementa el link count. El i-nodo se libera cuando llega a 0 y nadie lo tiene abierto. (39) |
| 89 | V | Para evitar ciclos. (39) |
| 90 | V | *Dangling link*. (39) |
| 91 | F | Queda en el buffer cache. Para garantizarlo hace falta `fsync`. (39) |
| 92 | V | Inicio de la tabla + número · tamaño del i-nodo. (40) |
| 93 | V | (40) |
| 94 | V | Cambia su mtime (y quizás su size). (40) |
| 95 | V | Por el atime. (40) |
| 96 | V | (40) |
| 97 | V | (41) |
| 98 | V | (41) |
| 99 | F | Un directorio nuevo va a un grupo con pocos directorios y muchos i-nodos libres, para repartir. Los **archivos** sí van con su directorio. (41) |
| 100 | F | Hay que borrar el bloque entero antes de reescribir. (44) |
| 101 | V | (44) |
| 102 | V | Y también garbage collection. (44) |
| 103 | F | No tiene partes mecánicas: el random es mucho más rápido. (44) |
