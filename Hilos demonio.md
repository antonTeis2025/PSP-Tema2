Se ejecutan siempre en **segundo plano** para **prestar servicios** a otros [[hilo]]s. Cuando **solamente queden hilos demonio** en ejecución colgando del hilo principal (proceso), se **detendrá su ejecución** para no quedarse en un bucle infinito. 

Para crear un hilo demonio:
```java
hilo.setDaemon(true);
Boolean b=hilo.isDaemon(); // ver si es demonio
```

Todos los **hilos creados por un hilo demonio** serán **hilos demonio también**.