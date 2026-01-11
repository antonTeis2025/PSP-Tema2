Existen dos clases para manejar [[Hilo]]s:
#### Thread

Crear una clase que extiende de Thread y sobreescribir su método run()
```java
public class MiHilo extends Thread {
    @Override
    public void run() {
        System.out.println("Hilo corriendo...");
    }
}
// Para lanzarlo:
new MiHilo().start();
```
#### Runnable

Implementar la interfaz Runnable en una clase, que después pasas como argumento a un objeto Thread como tal:
```java
public class MiTarea implements Runnable {
    @Override
    public void run() {
        System.out.println("Tarea en ejecución...");
    }
}
// Para lanzarlo:
Thread hilo = new Thread(new MiTarea());
hilo.start();
```
!! Es mucho más recomendable implementar runnable porque separas la función (lo que hace el codigo) del mecanismo (el funcionamiento del hilo) y no te limitas a solamente poder heredar de la clase Thread.