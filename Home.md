
# Proyecto de Libreta de Direcciones

## Sección A: Descripción

### A.1) Estado del sistema
- **Descripción del estado actual:**
  - Parte 1: Al momento el programa cumple con los requisitos funcionales que se solicitaron en el documento adjunto de la actividad de eminus 4.
  

### A.2) Lista de clases
- **Clase `AddressBook`:** 
  - Propósito: El proposito de esta clase es crear un manejador intermediario entre nuestro programa y el archivo de texto externo. 
  - Estructuras de datos/algoritmos: Esta clase utiliza el patron de diseño singleton, el cual se asegura de que solo se genere una instancia de esta clase, y en caso de que se solicite otra, el constructor devuelve la instancia que ya esta creada.

- **Clase `AddressEntry`:**
  - Propósito: Con esta clase pretendemos manejar internamente los datos de nuestros usuarios a partir de un objeto "AddressEntry"
  - Estructuras de datos/algoritmos: Getters y setters 

- **Clase `AddressBookAplicattion`:**
  - Propósito: La clase main de nuestro sistema, hace que todo funcione.
  - Estructuras de datos/algoritmos: hacemos uso de un bucle while dentro de esta clase para ejecutar el menu. 

- **Clase `Menu`:**
  - Propósito: Esta clase contiene el menu y los metodos correspondientes a este.
  - Estructuras de datos/algoritmos: En esta clase ejecutamos una sentencia switch para manejar las distintas opciones con las que el menu cuenta.


## Sección B: URL de JavaDoc

- [Enlace al JavaDoc publicado en GitHub](https://github.com/GerlyUwU/Arteaga_libreta-de-direcciones/blob/main/docs/index.html)

## Sección C: UML/Diseño

### C.1) Diagrama de jerarquía de clases UML
- **Descripción del diagrama UML:**
- ![Diagrama UML](https://imgur.com/YNEXdKk.jpg)

## Sección D: Capturas de pantalla del sistema

### D.1) Evidencia 1: Leer entradas del archivo de datos seguidas de Mostrar listado
- **Descripción:**
Leer entradas del archivo de datos seguidas de Mostrar
listado. El archivo de datos debe contener un mínimo de 2 direcciones. Incluir
captura de pantalla de salida y también mostrar el contenido correspondiente
del archivo de datos
  - Contenido del archivo de datos: 


First Name: Gerly
Last Name: Arteaga
Street: Nayarit
State: VERACRUZ
ZIP: 96980
Phone: 9231283191
Email: arteaga.bernal3@gmail.com

First Name: Rebeca
Last Name: Bernal
Street: Nayarit
State: Veracruz
ZIP: 48390
Phone: 92310293829
Email: arte.mqg@gmail.com

First Name: Luis
Last Name: Perez
Street: Tampico
State: Tamaulipas
ZIP: 58493
Phone: 4565192839
Email: luis.qdfs@gmail.com
- ![evidencia d1](https://imgur.com/pXPQszq.jpg)
- ![evidencia d1.1](https://imgur.com/G5mDVhV.jpg)

### D.2) Evidencia 2: Agregar nuevo objeto 
- **Descripción:**
inmediatamente después de D.1, agregue un nuevo objeto
AddressEntry seguido de un mostrar el resultado de un nuevo listado en
consola
- ![evidencia d2](https://imgur.com/wGK0QD7.jpg)

### D.3) Evidencia 3: eliminar objeto 
- **Descripción:**
inmediatamente después de D.2 hacer una eliminación de
una entrada seguida de un mostrar listado
- ![evidencia d3](https://imgur.com/N4fucS0.jpg)

### D.4) Evidencia 4: buscar objeto
- **Descripción:**
inmediatamente siguiendo D.3 hago una búsqueda usando
una entrada que debería recuperar al menos una entrada. Ahora haga una
búsqueda usando una entrada que no debería recuperar ninguna entrada.
Coloque capturas de pantalla de cada hallazgo aquí.
- ![evidencia d4](https://imgur.com/RQ64itm.jpg)


## Sección E: Historial de commits:
- ![evidencia log](https://imgur.com/8lNYvV1.jpg)


  
 
