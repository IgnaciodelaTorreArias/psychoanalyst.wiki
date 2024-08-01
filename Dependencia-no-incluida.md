# Dependencia no incluida

Si estás viendo esta página lo más probable es que a la hora de iniciar la aplicación no hizo lo que esperabas.
Antes de poder usar la aplicación necesitas una dependencia.

Junto con esta página, se te debió abrir otra, donde encontraras la dependencia faltante.
En la imagen de abajo encontraras señalado un link. Haz click en él y ejecuta el archivo exe que se descargo

![Dependencia](https://github.com/user-attachments/assets/c92c1d48-7dab-45a3-a7c7-0456dee8cc92)

## Detalles tecnicos

¿Porque no es posible incluir la dependencia?

1. La dependencia si está incluida, en el paquete de DearPyGUI, y tal parece que también en python embed, pues aparecen los nombres vcruntime140.dll y vcruntime140_1.dll. Sin embargo, en algunas situaciones parece que no lo reconoce, y se tiene que instalar mediante el instalador de Microsoft. Debido a esto no tiene sentido incluirlo otra vez.

2. En la mayoría de las situaciones pare funcionar sin problema, durante la etapa de pruebas la unica vez que fallo fue al tratar de instalar dentro de Windows sandbox, probablemente algo respecto a cómo se descubren los .dll causa este problema.
