# V/F por capítulo (OSTEP)

> Caps: CPU 4–8 · RAM 13–20 · Concurrencia 26–32 (sin 29) · Persistencia 36–41 + 44.
> Método: respondé V/F y **justificá en una línea**. Si dudás o acertaste de intuición, marcalo con `?` y leé ese capítulo.
> Solución: [[VF por capitulo - solucion]]

## Virtualización de CPU

**Cap 4 — Procesos**
1. Un proceso y un programa son lo mismo. F 
Un proceso es algo ejecutando código, usando CPU. 
Un programa, es un "archivo", codigo en disco, a punto de correr como proceso (o sea, ejecutar instrucciones)

2. Un proceso bloqueado esperando I/O pasa directamente a running cuando termina la I/O. F 

Para pasar a running, pero antes tendria que haber pasado por Ready. Eso lo decide el Scheduler.

3. La lista de procesos (PCB) guarda los registros de un proceso cuando no está corriendo.  ?(V)?
El contexto (registros) se guarda en la estrucutra del proceso para restaurarlo despues.

**Cap 5 — API de procesos**
4. Después de `fork()`, padre e hijo comparten la misma copia de las variables globales. V
sí, por que fork duplica el proceso (COW), Pero si cambia uno una variable despues del fork, el otro no lo ve.

5. Si `execvp()` funciona, nunca vuelve. F
Solo vuelve en caso de errores. 

6. `wait()` espera a todos los descendientes, incluidos los nietos. V
Espera un hijo directo 

7. La shell puede redirigir la salida de un comando gracias a que `fork` y `exec` están separados. V
> Entre fork y exec, el hijo puede hacer con su fd close, open dup.

8. Un proceso huérfano queda zombie para siempre. F
Es adoptado por init del so, que le hace un wait y lo cierra.
(Checkear: Distincion entre huerfano y zombie.)

**Cap 6 — Ejecución directa limitada**
9. En modo usuario, un proceso puede ejecutar cualquier instrucción del procesador si sabe su código. F
No puede ejecutar syscalls que lo hace cambiar a modo kernel, generan una excepcion.

10. La trap table la carga el kernel al bootear, con una instrucción privilegiada. V (? No se justificarla, se q es asi)
Las instrucciones privilegiadas en modo usuario generan una excepcion.


11. Sin interrupciones de timer, el SO sólo recupera el control si el proceso hace una syscall o comete una falla (enfoque cooperativo).
(? Menciona algo de cooperativo y no, y no tengo idea de eso. Esta mal esta rta.)
F. Las fallas son internas entre cada proceso, el sistema operativo es capaz de controlar un proceso si excede cantidad forks o similares

12. Un cambio de contexto siempre lo dispara una interrupción de timer. V (esta mal. )
Creo que el timer era el que decidia cuando hacer un context switch o no, pero no recuerdo por que.

13. Es posible que user + sys < real. V
(AKA: Realtime < Cpu) Es posible si un proceso es multihilo o usa multiples nucleos, gastando mas tiempo en procesador, o no usa I/O (io no gasta tiempo en cpu)

**Cap 7 — Planificación**
14. SJF es óptimo en turnaround si todos llegan juntos.  V
SJF = Shortest Job First. 
Turnarround es el tiempo de vuelta (onda, desde que el proceso llego hasta que termino).
En SJF se asume que se conoce de antemano cuando dura de CPU un proceso y el timer. 
Sin orden, un proceso que toma 20 ciclos de cpu, usa los 20 y si llegan m,as tarde procesos de 2 ciclos, se quedan en starvation los de 2 ciclos. 

Turnarround = Tcompletition - Tarrival. 
Pensarlo que son 5 procesos. El turnarround promedio es BAJO
![[Pasted image 20261202095858.png|532]]

15. FIFO sufre el *convoy effect*. V
Si llega primero un proceso re groso, se lleva toda la cpu para el.

16. RR con quantum infinito es FIFO. V
RR se caracteriza por el quantum, siendo uno de los mejores schedulers por el quantum.

17. Un quantum más chico siempre es mejor. F
RR es perfecto para un buen Tcompletion, pero malisimo para el Turn arround. Ademas que un queantum muy chico, hace que hayan muchos contexts switchs, invalidaciones de TLB, cosas asi. 

(Deberia de ver como eran los ejercicios de TLB; creo q en el primer parcial habia algo de eso.)

18. Solapar I/O con CPU mejora el uso del procesador. V
Mientras uno usa CPu el otro usa IO

**Cap 8 — MLFQ**
19. MLFQ necesita conocer de antemano cuánto dura cada proceso. F
MLFQ es multiple level feedback queue, segun cuanto ocupo de cpu, baja la prioridad de CPU. Es de las pocas cosas en programacion que aprende del pasado

20. En MLFQ, un proceso nuevo entra en la cola de máxima prioridad. V
Siempre asignara Q0.

21. El priority boost resuelve la starvation y también permite que un proceso que cambió a interactivo suba. V
El priority boost permite que todos los procesos vuelvan a Q0, dando a todos la misma chance 

22. Sin contabilizar el tiempo acumulado por nivel, un proceso puede "engañar" al scheduler. V
Lo puede engañar pasando A IO antes de consumir todo su quantum y bajar de nivel. 

## Virtualización de memoria

**Cap 13 — Espacio de direcciones**
23. Las direcciones que imprime un programa con `printf("%p")` son físicas. F
Cada programa tiene sus direcciones virtuales y son unicas en ese programa. 

24. El stack y el heap crecen en sentidos opuestos. V

**Cap 14 — API de memoria**
25. `malloc()` es una syscall. F
Malloc ejecuta syscalls como mmap o sbrk en caso de necesitar mas memoria de la necesitada. 

26. Hacer `free()` dos veces del mismo puntero es un error aunque el programa no se rompa en el momento. V.
Double free: puede corromper el allocator. 

27. Si un programa no hace `free()` de nada, cuando termina esa memoria se pierde para siempre. F ?
Al terminar el proceso, el sistema operativo recupera todo su espacio de direcciones.

28. `calloc()` devuelve memoria inicializada en cero. V
calloc Reserva memoria dinamica para un arreglo de eleemntos e inicializa todos sus bytes a 0.

**Cap 15 — Traducción de direcciones (base + bounds)**
29. Con base + bounds, cambiar los registros base y bounds es una instrucción privilegiada. V 
La mmu usa Base y Bounds para traducir de Virtual a fisica. Fisica a virtual no existe por que el MMU lo traduce para que el cpu use esa direccion y esta feliz por la vida. 
La memoria virtual es unica entre programas y tocar memoria virtual entre programas es algo privilegiado, pues un programa esta invadiendo el otro. (Como lo hace? tipo, como lo haria un Cheat con un juego?)

30. Base + bounds sufre fragmentación interna dentro del espacio de direcciones (entre heap y stack). V
Podemos asignar en heap size de 100 y no usar justamente esos 100. "La fragmentacion externa esta resuelta por la paginacion, pero la interna siempre existe"

31. En el cambio de contexto hay que guardar base y bounds del proceso. V 
la MMU guarda 1 solo base y bounds por nucleo, por que es en ese momento que necesita traducir por que es el proceso que esta corriendo. Cuando entre otro proceso por el scheduler, el mmu anterior se pisa y usa el del nuevo proceso

**Cap 16 — Segmentación**
32. La segmentación elimina la fragmentación externa.F
Elimina la fragmentacion interna por que siempre ve cuanto pedir y asigna bloques exactos por que mira el base and bounds. 

33. La segmentación permite compartir segmentos de código entre procesos. V ?
La segmentacion lo permite por la Tabla de segmentos, apunten a la misma direccion fisica base en la ram, con los mismos permisos. 

**Cap 17 — Espacio libre**
34. Best fit siempre fragmenta menos que worst fit. V ????
Best fit es mas lento por que siempre busca el tamaño mas ideal para el tamaño que se pidio. Worst fit puede asignar 32kb a algo de 2kb

35. El header de un bloque alocado permite que `free(p)` sepa el tamaño sin pasárselo. V
Cada mallocn, en su header tiene magic y tiene un size para saber cuanto tamaño ocupa ese bloque. Por eso ocupa un puntero Free mira p-header

36. Coalescing une bloques libres contiguos. V

37. Con el buddy allocator el coalescing es fácil, pero hay fragmentación interna. V
Buddy allocator es un algoritmo de gestion de memoria para administrar bloques de memoria de manera eficiente. Divide al medio y fusiona.

**Cap 18 — Paginación**
38. La paginación no tiene fragmentación externa. V
Son todos bloques contiguos de 4kb

39. Hay una tabla de páginas por proceso. V
Es la page table interna en cada proceso. Esto impide que cada proceso pueda leer el del otro. 
40. Una tabla lineal de un nivel para 32 bits con páginas de 4 KiB y PTE de 4 B ocupa 4 MiB por proceso.  V
2³² de Tabla. 2¹² es 4kb. 2³² / 2¹² = 2²⁰ * 4 (b) = 4MiB

41. Con paginación, cada acceso a memoria del programa genera al menos un acceso extra para leer la tabla (sin TLB). V, 
paginacion no es contigua.


42. Dos páginas virtuales del mismo proceso pueden apuntar al mismo marco físico. V, pero distinto ffset. 

**Cap 19 — TLB**
43. La TLB es una caché de traducciones virtual → física. V
TLB miss guarda en cache la traduccion para luego no hace miss y usar ese cache ultra rapido. La TLB está dentro de la MMU, para hacerla aun mas rapida. 


44. Recorrer un arreglo secuencialmente aprovecha la localidad espacial en la TLB. V
El cache va por una secuencia de direcciones continuas, digamos, si hago miss en la posicion 0, el resto de direcciones que vivan en la misma pagina, van a ser hit, por que el VPN (Virtual page number) no cambia.

Voy a hacer HIT si sigo en el mismo vpn. Eso me cubre hasta los 3 hexas del offset. Si cambio el VPN (o sea, el virtual page number, lo q me dicen el nivel de pagina) es MISS, y para los otros offset es HIT.

el HIT o el VPN es de la parte de los bits de pagina, o niveles de pagina, y es HIT siempre q se mantenga igual, y eso cubre los 12 digitos de offset que hayan siempre

![[Pasted image 20261202113848.png]]


45. En un cambio de contexto hay que vaciar la TLB, salvo que tenga ASID. V
Una asid guarda si algo anteriormente fue hit para que no re-haga el cache y lo borre. Pues cada proceso tiene una VPN distinta, cambiar entre procesos hace miss, hit hit, cambio, mis, hit, cambio, miss, hit.

el HIT o el VPN es de la parte de los bits de pagina, o niveles de pagina, y es HIT siempre q se mantenga igual, y eso cubre los 12 bits de offset que hayan siempre

- **Sin ASID:** Como cada proceso tiene su propio espacio virtual, dos procesos distintos pueden usar el **mismo VPN** (por ejemplo, `0x001`), pero mapeado a **distintos marcos físicos (PPN)** en la RAM. Si no se vacía (_flush_) la TLB en cada _context switch_, el nuevo proceso tendría un **TLB Hit falso** y accedería a la memoria física del proceso anterior (rompiendo el aislamiento). Vaciar la TLB evita esto, pero penaliza el rendimiento provocando _misses_ forzosos cada vez que vuelve a entrar un proceso.
    
- **Con ASID (_Address Space Identifier_):** Cada entrada de la TLB etiqueta la traducción con el ID del proceso (`ASID + VPN -> PPN`). La MMU verifica que coincidan **tanto el VPN como el ASID** del proceso actual (cubriendo los **12 bits** / 3 dígitos hex de offset de esa página). Así, las traducciones de distintos procesos conviven en la TLB sin pisarse ni tener que vaciarla.


46. Un TLB miss implica un page fault. F
Un miss hace page walk. Hace fault si la PTE no es valida, no presente o no permisos. 

47. En MIPS, el TLB miss lo maneja el hardware. F Mips tiene TLB manejada por software, miss es un trap al so

**Cap 20 — Tablas más chicas**
48. Las tablas multinivel ahorran memoria cuando el espacio de direcciones es ralo (disperso). V por que las partes vacias no tienen page table.

49. Las tablas multinivel hacen más rápido un TLB miss. F 
Un miss cuesta mas accesos, uno pòr nivel. 

50. Agrandar las páginas achica la tabla, pero aumenta la fragmentación interna. V 

## Concurrencia

**Cap 26 — Intro**
51. Dos hilos del mismo proceso comparten el stack. F, cada hilo comparte el heap. El heap es la memoria dinamica, el stack es las varialbes y demas 
52. Dos hilos del mismo proceso comparten el heap y las variables globales. V
53. Una instruccion `counter++` es atómico en C.
F, Counter  tiene ldur, add y stur 

54. Una condición de carrera produce resultados indeterminados. V depende como se intercalen

**Cap 27 — API de threads**
55. `pthread_join` es el equivalente de `wait` para hilos. V

56. Devolver desde un hilo un puntero a una variable local de ese hilo es seguro. f El stack del hilo desaparece al terminar, que un puntero colgante. 

**Cap 28 — Locks**
57. Deshabilitar interrupciones sirve como lock en multiprocesadores. F, las interrupciones solo se dan en un solo nucleo, no entre varios nucleos.

58. Un spinlock con test-and-set es correcto pero no es justo. V

59. El ticket lock (fetch-and-add) es justo. V, el ticket lock provee "un turno", para usarlo. 
Cada vez que un hilo quiera usar un lock, lo primero que hace es dar un ticket de manera atomica. 

Conste: Los spinlocks son injutos por que no respetan FIFO. 

57. En un solo núcleo, los spinlocks desperdician mucho CPU. V
58. Peterson funciona sin soporte de hardware especial (asumiendo consistencia secuencial). V, No funciona si es atomica y no respeta la secuencionalidad. 

59. Usar `yield()` dentro del spin elimina por completo el desperdicio con muchos hilos. F yield duerme forzamente, pero no elimina el desperdicio ni rinde bien en muchos hilo.

**Cap 30 — Variables de condición**
63. `pthread_cond_wait` suelta el mutex mientras duerme y lo vuelve a tomar al despertar. V 

64. Hay que chequear la condición con `while` y no con `if`. V
65. Un `signal` sin nadie esperando queda guardado para el próximo `wait`. F Un signal (CV) no tiene memoria, un semaforo si tiene memoria
66. En productor/consumidor, alcanza con una sola variable de condición. F Si usan la misma CV, se pueen producir interbloqueos por un llamado simultaneao. Son 2 variables de condicion, empty y fill.

**Cap 31 — Semáforos**
67. Un semáforo inicializado en 0 sirve para ordenar eventos (que A pase antes que B). V, B hace wait, y A hace post. Un 0 representa que un evento no ocurrio
Valor 0 = "No hay nada disponible, el próximo que llegue se va a dormir".

Valor -1 = "Ya llegó alguien, no había nada, así que lo acabo de mandar a dormir" (y ese -1 nos dice que hay exactamente 1 proceso durmiendo).


67. `sem_wait` decrementa y bloquea si el valor queda negativo. V

68. En productor/consumidor, tomar el mutex **antes** del `sem_wait(&empty)` puede producir deadlock. V, el consumidor se duerme con el lock tomado y el productor no puede entrar. 

69. Con semáforos se pueden implementar locks y variables de condición. El semaforo en si implementa ambos 

**Cap 32 — Bugs de concurrencia**
71. La mayoría de los bugs de concurrencia que no son deadlock son violaciones de atomicidad o de orden. V
72. Para que haya deadlock hacen falta las 4 condiciones de Coffman a la vez. V
73. Tomar siempre los locks en el mismo orden global previene el deadlock. V
74. Usar `trylock` puede producir livelock. V un live lock es bloquearse mutuamente en procesos corriendo al mismo tiempo. El trylock ayuda a bloquear a destrabar el deadlock. 

### 1. ¿Para qué usamos `trylock`?
Lo usamos **para intentar evitar un deadlock**.

- Si un hilo necesita dos locks (el A y el B), con un `lock()` tradicional podría quedar atrapado en un deadlock si otro hilo tiene el B y espera el A.
    
- Con `trylock`, el hilo dice: _"Voy a intentar agarrar el B. Si está ocupado, **en vez de quedarme durmiendo y reteniendo el A**, suelto el A y me rindo por ahora"_. Al soltar el recurso, **rompe la condición de Retención y Espera**, evitando el deadlock.
    

### 2. ¿Cuándo aparece el Livelock con `trylock`?

El problema aparece si ambos hilos son demasiado "educados" o simétricos:

1. El Hilo 1 agarra el Lock A. El Hilo 2 agarra el Lock B.
    
2. Ambos intentan agarrar el otro lock con `trylock` y fallan.
    
3. Como fallan, ambos sueltan su lock por cortesía.
    
4. **Y aquí está el peligro:** como se reintentan al mismo tiempo, vuelven a agarrar los locks invertidos en el siguiente ciclo exacto, fallan de nuevo, los sueltan, y así infinitamente.
    

Eso es el **livelock**: una danza infinita de reintentos fallidos consumiendo 100% de CPU.


## Persistencia

**Cap 36 — Dispositivos de I/O**
75. Con polling, la CPU pierde tiempo cuando el dispositivo es lento. V
76. Con interrupciones, siempre se obtiene mejor rendimiento que con polling. F, no siempre. Si tenemos un procesador rapido y context switch, a veces es mejor polling o interrupciones (Hibrido.)
77. DMA permite transferir datos sin que la CPU copie cada byte. V

**Cap 37 — HDD**
78. El tiempo de un acceso aleatorio está dominado por la transferencia. F Dominan Seek y Trotation.
79. La latencia rotacional promedio es media vuelta. V
80. SSTF puede causar starvation. V (Shortests Seek Time First)
81. El scheduler de disco lo hace sólo el SO; el disco no reordena nada. V si es HDD por que es mecanico, F si es SSD por sus chips internos y demas 

**Cap 38 — RAID**

Los raids son maneras de combinar los discos.

82. RAID 0 tolera la falla de un disco.  F
0 hace _striping_ (divide los datos en bloques y los salpica entre los discos para ir más rápido). **No tiene paridad ni copias**. Si se te rompe un solo disco de la matriz, perdiste absolutamente todo el conjunto. Cero tolerancia a fallos.

83. RAID 1 con N discos tiene capacidad útil N/2.V
RAID 1 es espejo (_mirroring_). Cada bloque se duplica en otro disco. Si tenés $N$ discos en total, la mitad se usa para guardar los datos y la otra mitad para hacer el espejo exacto, por lo que te queda una capacidad útil de $N/2$.

84. En RAID 4, el disco de paridad es cuello de botella en escrituras aleatorias chicas.
RAID 4 usa bloques independientes pero guarda _toda_ la paridad en un **único disco dedicado**. Cada vez que querés hacer una escritura chica, el sistema tiene que actualizar el bloque de datos _y_ tocar obligatoriamente el disco de paridad, saturándolo y convirtiéndolo en un embotellamiento infernal.

85. RAID 5 reparte la paridad entre todos los discos.
Es la evolución directa de RAID 4. Para evitar que el disco de paridad sufra solo, RAID 5 **rota y distribuye la paridad de forma cíclica entre todos los discos** del arreglo. Así se reparte la carga de escrituras y se elimina el cuello de botella.


**Cap 39 — Archivos y directorios**
86. Un file descriptor es privado del proceso. V es un indice en la tabla de procesos 
87. Después de `fork`, padre e hijo comparten el offset del archivo abierto. V, comparten la entrada de la tabla glboal de archivos abiertos. 
88. `rm` borra el i-nodo inmediatamente. F LLAMA A  unlink decrementa el link count, lo marca como libre y se puede sobreescribir 
89. No se pueden hacer hard links a directorios (en general). V por una cuestion de referencias entre directorios, algo entre ciclos

90. Un symlink puede apuntar a un archivo que no existe. v 
91. `write()` garantiza que el dato está en el disco al volver. f, queda en el buffer cache 

**Cap 40 — Implementación de FS (vsfs)**
92. El número de i-nodo alcanza para calcular dónde está el i-nodo en disco. v
93. Abrir `/a/b/c` requiere leer i-nodos y datos de cada directorio del path.v
94. Crear un archivo escribe el i-nodo del directorio padre. v
95. Leer un archivo puede escribir en disco. v
96. Los bloques indirectos permiten archivos más grandes que los que entran sólo con directos. v 

**Cap 41 — FFS**
97. FFS agrupa los datos relacionados en *cylinder groups* para reducir los seeks. V
98. FFS pone los archivos de un mismo directorio en el mismo grupo. V
99. FFS pone cada directorio nuevo en el mismo grupo que su padre. Un directorio nuevo va a un grupo con pocos directos y muchos i nodos libres para repartir. los archivos sin van con su directorio

**Cap 44 — SSD**
100. En un SSD flash se puede sobrescribir una página directamente. F gat q borrar un bloque entero antes 
101. El borrado en flash se hace por bloque, no por página. v
102. El FTL hace wear leveling. v
103. En un SSD, el acceso aleatorio es tan lento como en un HDD. f
