Consiste en la ejecución de múltiples [[Hilo]]s en cierto orden.

Todas las rutinas del planificador de hilos que decide ese orden es llamado **algoritmo de planificación**.

---

Existen varios tipos de planificación:
#### Determinista

Funciona por **prioridades** ([[Prioridades de los hilos]]). Cada hilo tiene una prioridad asignada, normalmente del 1 al 10, y el que tenga **más prioridad será el siguiente en ser ejecutado**. Solamente **cuando deje de ejecutarse, será posible ejecutar otro que tenga menos prioridad**. Si está en **estado preparado otro hilo de mayor prioridad, se parará el hilo ejecutado** (de menor prioridad) para ejecutar el de más prioridad. Esto no funciona con hilos de **menor prioridad**.

#### No determinista

Sucede cuando **los hilos tienen la misma prioridad**. Entonces serán tratados como una **cola FIFO**, usando tiempos compartidos. Cada hilo tiene un tiempo asignado (**cuanto de ejecución**) y después cambia a otro, **turnándose entre todos para usar la CPU**. 
