Los [[Hilo]]s se comunican a través de la memoria, ya que al pertenecer a un proceso, pueden compartir información eficientemente a través de ella. 

El problema surge cuando varios hilos manipulan a la vez objetos compartidos. Algunos de esos problemas se llaman:
- **Condiciones de carrera**: El resultado de la ejecución depende del orden en el que se realizan los accesos.
- **Inconsistencia de memoria**: Los hilos tienen una versión diferente de lo que debería ser el mismo dato.
- **Inanición**: Un proceso no toma el control de un recurso debido a que otros siempre lo toman antes que él.
- **Interbloqueo**: Hilos se quedan esperando indefinidamente por un evento que solo puede generar un proceso o hilo bloqueado.
- **Bloqueo activo**: Similar al interbloqueo pero cambiando de estado, como quedándose en bucle.

---
Cuando los hilos vayan a acceder a datos compartidos, deben hacerlo de manera **síncrona** (ordenada). Cuando las operaciones no afecten a ningún dato compartido, se podrán ejecutar **asíncronamente** (en paralelo). Para esto el código debe cumplir las [[Condiciones de Bernstein]].