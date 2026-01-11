Cuando se crea un [[hilo]], **nace con la misma prioridad que su padre**. 

Para modificar esta prioridad se usa el método `setPriority()`.

Por defecto, el `NORM_PRIORITY` de cualquier hilo será 5. Como es la prioridad por defecto del hilo padre, los hilos hijos también la tendrán por defecto.

Para obtener la prioridad, se usa `getPriority()`, que devuelve un ``int``. 