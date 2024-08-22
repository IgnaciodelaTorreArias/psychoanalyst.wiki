# Entradas

Las entradas son consideradas archivos *.csv. Cada entrada tiene un nombre definido.

> Es extremadamente IMPORTANTE que se usen estos nombres `Estrés_1.csv =/= Estrés 1.csv`, los nombres deberían ser lo suficientemente descriptivos para que se entienda a que exámenes se refieren.

| Archivos Soportados | Prueba a la que pertenecen |
| --- | --- |
| Estrés_1.csv | Estrés |
| Estrés_2.csv | Estrés |
| Estrés_3.csv | Estrés |
| Estrés_4.csv | Estrés |
| Estrés_5.csv | Estrés |
| Estrés_6.csv | Estrés |
| Estrés_7.csv | Estrés |
| Estrés_8.csv | Estrés |

| Soporte a futuro |  Prueba a la que pertenecen |
| --- | --- |
| Ryff.csv | Ryff |
| Intereses.csv | Intereses y aptitudes |
| Aptitudes.csv | Intereses y aptitudes |
| DISC.csv | DISC |
| Abstracción.csv | Categoría interpretativa |
| Vocabulario.csv | Categoría interpretativa |

> Estas ya están integradas pero no han sido probadas lo suficiente

## Como se ven

![Common-Example](https://github.com/user-attachments/assets/96659dfa-9f82-423e-8e13-470bfb9eb3c7)

* Las partes rojas: son partes que serán eliminadas, se consideran datos basura, al menos para lo que se busca hacer, ya que serán eliminadas su contenido no importa (incluso pueden estar vacías).
    - La columnas de Estado
    - La columna de Comenzado el
    - La columna de Finalizado
    - La columna de Tiempo empleado
    - La fila de promedios
* Las partes verdes, son la metadata que se conserva.
* El Total, es la calificación del examen.
* Las respuestas, la calificación de cada pregunta individual

## Uso

> Obviamente la cantidad de columnas de respuestas debe coincidir con las preguntas de cada prueba. Ejemplo: el examen `x` tiene 5 preguntas, por lo tanto se esperan 5 columnas de respuestas, mas las 8 que son por defecto, se esperan 13 columnas, no mas, no menos. 

> Una persona por fila, las calificaciones de la persona coinciden con la fila en la que se encuentran sus datos (Esto es algo obvio)

> La fila de promedios es SIEMPRE la de más abajo.

> En el caso de las columnas de Metadata el nombre importa `nobre` =/= `Nombre`

> En el caso de las columnas de respuesta el nombre no importa, sino el orden. La columna mas a la izquierda es el total, a la derecha del total están las respuestas ordenadas de izquierda a derecha. Ejemplo: `Total, R1, R2, R3, ...`

> Los contenidos del Total/Respuestas (como se indica) son Números (la calificación de la respuesta para esa pregunta) o `-` guion medio para marcar que la persona no contesto esa pregunta, a menos que se indique lo contrario.

### Ejemplos Validos

| Apellido(s) | Nombre | Dirección Email | Estado | Comenzado el | Finalizado | Tiempo empleado | Calificación Total | Pregunta 1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |

Nada que decir respecto a esta tabla

| Calificación Total | Pregunta 1 | Apellido(s) | Nombre | Dirección Email | Estado | Comenzado el | Finalizado | Tiempo empleado |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |

Cambiaste la metadata al final? Esta bien

| Apellido(s) | Nombre | Dirección Email | Calificación Total | Pregunta 1 |  Estado | Comenzado el | Finalizado | Tiempo empleado |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |

La metadata esta dispersa? Esta bien

| Apellido(s) | Estado | Dirección Email | Calificación Total | Pregunta 1 |  Nombre | Comenzado el | Finalizado | Tiempo empleado |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |

El orden de la metadata no importa, no tienes de que preocuparte

### Ejemplos Inválidos

| Apellido(s) | Nombre | Dirección Email | Estado | Comenzado el | Finalizado | Tiempo empleado | Pregunta 1 | Calificación Total | Pregunta 2 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |

El orden de las calificaciones importa, pusiste la calificación total entre las preguntas, por favor muévala a la izquierda

| Apellido(s) | Nombre | Dirección Email | Estado | Comenzado el | Finalizado | Tiempo empleado | Pregunta 1 | Pregunta 2 | Calificación Total |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |

El orden de las calificaciones importa, pusiste la calificación total después las preguntas, por favor muévala a la izquierda

| Apellido(s) | Nombre | Dirección Email | Estado | Comenzado en | Finalizado | Tiempo empleado | Calificación Total | Pregunta 1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |

No notas la diferencia? en lugar de `Comenzado en` debe de ser `Comenzado el`, cambia el nombre.

| Apellido(s) | Nombre | Dirección Email | Estado | Comenzado en | Finalizado | Tiempo empleado | Calificación Total | Pregunta 1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Promedio | ... | ... | ... | ... | ... | ... | 15 | ... |
| Smith | John | J@dominio.com | ... | ... | ... | ... | ... | ... |

El promedio debe estar al ultimo!!!

| Apellido(s) | Nombre | Dirección Email | Estado | Comenzado el | Finalizado | Tiempo empleado | Calificación Total | Pregunta 1 | Pregunta 2 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Smith | John | J@dominio.com | ... | ... | ... | ... | 10 | 10 |  |

El campo de `Pregunta 2` esta vació deberías marcar con `-` (guion medio) si es que no respondió esa pregunta

### Identificación de errores

El programa es capaz de identificar algunos errores y decirte de que tipo de error se trata. Mas no de corregirlos.

De igual puede que haya errores en los que no se hayan pensado, si crees que encontraste alguno de este tipo trata de contactarte.

## Especiales

Hay algunas entradas especiales que pueden seguir diferentes reglas, estas entradas no se consideran en si exámenes, sino que tienen el propósito de expandir las capacidades de análisis.

### datos_personales.csv

Esta es una tabla con datos extras sobre los encuestados. Estos datos se pueden conseguir mediante la realización de otro examen.

![Personal-Data](https://github.com/user-attachments/assets/03b07777-f750-4f96-b957-9e03ea812a14)

Resalta que:
* Nuevamente el orden de las respuestas importa.
* Aunque se espera una columna de `Total` esta columna es eliminada, aplican las mismas reglas que para las otras columnas eliminadas.


### identity

Por seguridad al almacenar los datos de forma "permanente" se eliminan todos los datos no esenciales y la forma de identificar a los estudiantes.

Esto quiere decir que ya no se sabrán cuales respuestas pertenecen a que estudiante.

Para saber esto se requiere un identity table.

> Nota: No hay un nombre especifico para esta tabla/entrada se selecciona manualmente

El único requerimiento para esta tabla es que tenga una columna con el nombre `Dirección Email`, cada fila representa a un estudiante.

#### Sugerencia:

Usa una copia de `datos_personales.csv` solo tienes que eliminar manualmente las columnas que no quieres que se incluyan al final (Estado, Comenzado el, etc...).
También elimina la fila de promedios.

Si no cuentas con la tabla `datos_personales.csv` usa cualquier otra como: `Estrés_1.csv` siguiendo los mismos pasos.

---

# Salidas

Las salidas son los resultados que entrega el programa.

## Tablas

Asi como en las entradas cada archivo tiene un nombre especifico, al procesarse tienen una salida especifica.

Ademas los exámenes también tienen sus salidas.

## Gráficos

Las gráficas se realizan para cada examen.

El [proceso de análisis](/Procesos.md#analizar) produce:

* Gráfica de incompletitud
* Gráfica de alertas

El [proceso comparación](/Procesos.md#analizar) produce:

* Gráfica de medias comparado con valores pasados

# Alertas

Se pueden configurar alertas para algunos de los exámenes. Estas alertas pueden indicar cuando un valor es mayor o menor a cierto valor (esto depende del tipo de alerta).

Las alertas son identificables por que tienen un estilo de nombre: `Alert {Prueba}-{Tipo de alerta}.csv` ejemplo `Alert Estrés-Estrés-T.csv`

---

# Directorios/Carpetas

El programa te pregunta por algunos directorios carpetas:

* Input directory. Donde se encuentran los archivos para los exámenes a analizar y la tabla `datos_personales.csv`.
* Output directory. Donde se guardaran todos los resultados.
* Graphs directory. Donde se guardaran los gráficos.
* Storage directory. Donde se encuentran los datos almacenados permanentemente.

## Storage directory

Este directorio es muy especial, aquí se guardan los datos permanentemente, lo que quiere decir que si lo borras, perderás todo el historial de análisis.

En sistemas windows se ubica en:

`C:\users\{tu usuario}\psicoanálisis`

> Nota: Si vas a analizar multiples datos de diferentes instituciones/grupos puedes hacer algo como:

```
C:\users\{tu usuario}
|-psicoanálisis
|--institución 1
|--institución 2
```

Entonces tienes la carpeta

`C:\users\{tu usuario}\psicoanálisis\institución 1`

para analizar a la institución 1, y

`C:\users\{tu usuario}\psicoanálisis\institución 1`

para la institución 2

> Asegúrate de manejar esta parte correctamente, sino los datos de las diferentes instituciones pueden quedar mezclados

## json

El [proceso de análisis](/Procesos.md#analizar) crea un directorio especial dentro del `Output directory` este directorio se llama json aquí se guardan archivos `*.json`, que resumen el análisis realizado.

Dentro de este archivo se guardan datos como:

* Cuantos estudiantes tienen cuanto porcentaje de incompletitud, por si necesitas mas detalles de la gráfica de incompletitud generada.

        Con una estructura como:
        {
            "Incompletitud {Examen1}": [
                [9.0, 4],
                [15.0, 6],
                [50.0, 3]
            ],
            "Incompletitud {Examen2}": [
                [10.0, 9],
                [12.0, 3],
                [30.0, 1]
            ]
        }
        Se entiende como que en el examen 1 4 personas tienen una incompletitud de 9% (es decir que les falto contestar el 9% de las preguntas) por ende contestaron el examen en un 91%, 6 personas tienen una incompletitud del 15% y 3 personas una incompletitud del 50%.
        En el examen 2, 9 personas tienen una incompletitud de 10% ...

* Cual es el porcentaje de estudiantes con niveles de alerta, por si necesitas mas detalles de la gráfica de alertas

        Una estructura como:
        {
            "%Alert {Examen 1}-{hora de sueño}": 50.0
        }
        Se entiende como que el 50% de las personas que realizaron el examen 1 tienen una alerta en sus horas de sueño.

