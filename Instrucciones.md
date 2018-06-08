Siempre modificar la variable outPutDir en la clase principal o dara errores de escritura

***

La clase principal es **executor.SensorsCoverageTestInstanceExecutor**. 
La libreria Apache POI es necesaria para generar ficheros excel (necesario para trabajar ficheros con múltiples pestañas)
De aca se descarga https://poi.apache.org/download.html#POI-3.17

***

**Variables importantes:**
Se puede correr en mas de un hilo. **MAX_NUM_HILOS** para modificar la cantidad máxima de threads. **Tracing** para especificar si se desea que el algoritmo muestre una traza por consola de los datos de los individuos o no. **outputDir** para señalar el directorio de los ficheros de salida.