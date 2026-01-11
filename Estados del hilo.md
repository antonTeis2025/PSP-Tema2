Un [[Hilo]] puede estar:
- **Nuevo**: Preparado para su ejecución esperando la llamada de la misma.
- **Listo**: Ha recibido la llamada de ejecución y está arrancado en la cola de procesos, esperando tener recursos. 
- **Runnable**: Puede estar ejecutándose. Engloba tanto al hilo que **está esperando** su turno (Listo) como al hilo que **ya está ocupando** el procesador en este preciso instante (En ejecución).
- **Bloqueado**: El hilo está parado, esperando poder volver a estar runnable y reanudarse.
- **Terminado**: Hilo cuya ejecución ha finalizado.

![[Pasted image 20260108174910.png]]