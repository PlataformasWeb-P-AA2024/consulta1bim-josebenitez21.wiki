Nos dirigimos al navegador y buscamos MongoDB y damos clic en el enlace:

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-josebenitez21/assets/92813843/e0768a13-7cf0-4275-bec1-a779e4c3d4ea)

[Enlace del sitio oficial de MongoDB](https://www.mongodb.com/es)

Luego nos dirigimos a productos y seleccionamos Community Edition:

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-josebenitez21/assets/92813843/74bc8f66-2c65-4337-9022-2d7fb2d6d13e)

Seleccionamos una version estable, e puede identificar por "current".

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-josebenitez21/assets/92813843/1284d1ea-d535-4c2e-a989-51062d551df9)

Nos aparece un wizard, en el cual debemos dar siguiente y aceptar los terminos y condiciones segun corresponda.

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-josebenitez21/assets/92813843/c3bfbd52-a12d-4b66-bead-a68613a58eba)

En el wizard aparece una opción para decidir si queremos instalar MongoDB y que se inicie como un servicio. En mi caso no lo quiero así y voy a desmarcar esta opción.

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-josebenitez21/assets/92813843/2a793b64-dcc2-4b29-b678-a204b477a8c8)

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-josebenitez21/assets/92813843/4100b992-a51b-43ab-a280-8d9c8778c080)

Si la instalación fue un exito se abrirá el MongoDB compass.

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-josebenitez21/assets/92813843/d77da321-948d-4770-9797-c9f33c00638f)

Debemos de añadir al path la direccion de la carpeta bin de MongoDB. Copiamos la ruta:

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-josebenitez21/assets/92813843/33a1c907-0bc3-4361-8b2a-66fcf154e603)

Nos dirigimos a vaiables de entorno y dentro de path agregamos la nueva ruta:

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-josebenitez21/assets/92813843/74991048-9c2c-42b9-8f52-b48f62b32b32)

Comprobamos su funcionamiento con el comando **mongod.exe --version** dentro del CDM.

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-josebenitez21/assets/92813843/73b32b07-8022-463a-a8c4-f1611f179c6f)

Ahora vamos a solucionar un error. Con el comando mongod en el cmd podemos visualizar que no encuentra esa carpeta:

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-josebenitez21/assets/92813843/fea3c734-08c0-4688-afe3-49d335d74b45)

Nos dirigimos al disco C y creamos una carpeta llamada data y dentro de la misma otra carpeta llamada db.

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-josebenitez21/assets/92813843/9450ffb8-a9cf-42bb-ab66-be00a4704d0d)

![image](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-josebenitez21/assets/92813843/3f7d1bd3-c246-462f-8ec2-ea7c7c4e6cde)

Esto sirve para que MongoDB coloque los archivos propios del servidor.





