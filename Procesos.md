# Procesos

> Secuencia de acciones ordenadas que se realizan para lograr un objetivo específico

En la aplicación se encuentran dentro de la sección:

![Processes](/assets/Processes.png)

> Show Log no es un proceso, pero es lo que nos permite ver las acciones realizadas por estos.

![Processes-Diagram](/assets/Processes-Diagram.drawio.png)

### Notas: 

* Las flechas delgas significan copia/lectura.
* Las flechas gruesas es movimiento.

## Analizar

1. Se fusionan los exámenes seleccionados con la tabla de datos personales

2. Se realiza el análisis.

3. Los resultados se copian al [Output directory](/Guia-de-uso.md#directorioscarpetas)

> La parte de análisis en este proceso funciona como almacén temporal

## Almacenar

1. Se mueven los datos del análisis del proceso analizar a el directorio especial de [Permanent Storage/Storage directory](/Guia-de-uso.md#storage-directory)

> El hacer la acción de mover significa que no se podrá efectuar la operación de almacenar hasta que se vuelvan a hacer otro análisis.

## Comparar

1. Se copian los datos necesarios para comparar los exámenes seleccionados en el año seleccionado.

2. Los datos copiados se fusionan con la identity table.

3. Los datos pasan por el proceso de análisis, y los resultados se guardan directamente en el [Output directory](/Guia-de-uso.md#directorioscarpetas).