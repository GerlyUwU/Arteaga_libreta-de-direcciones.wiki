# Casos de uso del programa
## CU 001 Cargar entradas desde un archivo:
Descripción: El sistema permite al usuario cargar un archivo de texto con entradas de direcciones previamente guardadas en la libreta de direcciones.
Actor: Usuario.
Flujo principal:
* El usuario selecciona la opción de cargar un archivo.
* El sistema solicita el nombre del archivo.
* El sistema carga las entradas del archivo y las añade a la libreta de direcciones.

## CU 002 Agregar una nueva entrada:
Descripción: Permite al usuario agregar una nueva entrada de contacto en la libreta de direcciones.

 Actor: Usuario.
Flujo principal:

* El usuario selecciona la opción de agregar una entrada.
* El sistema solicita al usuario que ingrese los datos (nombre, apellido, dirección, etc.).
* El sistema guarda la nueva entrada en la libreta de direcciones.

##  CU 003 Eliminar una entrada:
Descripción: El usuario puede eliminar una entrada existente de la libreta de direcciones.
Actor: Usuario.
Flujo principal:
* El usuario selecciona la opción de eliminar una entrada.
* El sistema solicita el apellido del contacto a eliminar.
* El sistema muestra las coincidencias encontradas.
* El usuario selecciona el contacto a eliminar.
* El sistema elimina la entrada seleccionada.

## CU 004 Buscar una entrada:
Descripción: Permite al usuario buscar entradas en la libreta de direcciones basándose en el apellido.
Actor: Usuario.
Flujo principal:
* El usuario selecciona la opción de buscar.
* El sistema solicita el inicio del apellido o apellido completo.
* El sistema muestra las entradas que coinciden con la búsqueda.

## CU 005 Mostrar todas las entradas:
Descripción: El sistema muestra todas las entradas de la libreta de direcciones en orden alfabético.
Actor: Usuario.
Flujo principal:
* El usuario selecciona la opción de mostrar todas las entradas.
* El sistema muestra todas las entradas en orden alfabético por apellido.

## CU 006 Salir del sistema:
Descripción: El usuario puede salir del sistema.
Actor: Usuario.
Flujo principal:
* El usuario selecciona la opción de salir.
* El sistema finaliza la ejecución.
