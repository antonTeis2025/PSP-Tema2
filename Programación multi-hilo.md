Permite que **varios [[hilo]]s se ejecuten al mismo tiempo**, tantos como núcleos tenga el procesador.

Es necesario:
- **Descomposición funcional**: Identificando las tareas que debe realizar la aplicación, que recursos usan y que relación existe entre ellas
- **Partición**: Asignar las funciones entre los hilos, teniendo en cuenta los **problemas de sincronización**.
- **Implementación**: Usando la clase `Thread` o la interfaz `Runnable`, junto a los mecanismos de sincronización.