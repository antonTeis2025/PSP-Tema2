**Creación y arranque**: Al iniciar un proceso, este tendrá un **[[Hilo]] de ejecución principal**. Este podrá **crear hilos hijo** para ejecutar tareas.

**Espera de hilos**: Se usa cuando los **hilos están inactivos** por no tener tarea, ya que al compartir procesador estarían **gastando recursos**
- **Join**: El hilo se pausa hasta que termine otro hilo determinado (al que nos hemos "unido").
- **Sleep**: El hilo se pausa por un tiempo determinado. Se hace con el método `sleep(ms)`.

**Interrupción de hilos**: Indicación de que debería parar sus tareas para hacer otras. Se envían interrupciones a un hilo con su método `interrupt()`.

Con `isAlive()` se comprueba si el hilo finalizó su ejecución.