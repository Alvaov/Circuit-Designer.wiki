1. Se negoció de forma exitosa el permiso para utilizar Group con el fin de incorporar los diferentes elementos(compuertas, botones, imágenes) en la GUI

2. Se concedió la utilización de Property para usarla en los diferentes métodos de drag & drop que permiten mover las entradas, salidas de cada compuerta, y la compuerta como tal, manteniendo siempre las líneas que los conecten, porque al usar Property se notifica del cambio a las coordenadas de la línea por tanto siempre va a estar conectada a los puntos que se requieran.

3. Para la tabla de verdad del circuito se permitió una ObservableList, al ser una tabla en javaFX, sin embargo el permiso es aplicable únicamente para los datos de la tabla.

4. En relación a la cantidad de listas enlazadas permitidas, se especificó que es válido siempre y cuando sea una única lista para el manejo de circuito que se diseña en pantalla. A pesar de que para otras tareas se necesite de una, o la lista general contenga otras listas, como que cada compuerta posea una lista enlazada de entradas.

5. Se permitió sin problemas la implementación del Spinner y se indicó que con un límite de 20 entradas por compuerta es suficiente.

6. Se permitió getUserData con el fin de guardar los datos que correspondan a listener (ChangeListener más específicamente), y una referencia del objeto que contienen los rectángulos que representan los circuitos encapsulados en la paleta.

7. Se autorizó también el uso de lambdas en la implementación del proyecto para esconder las funciones, y evitar código innecesario.

8. Se permitió el uso del método bind respectivo de las propiedades con el fin de lograr una conexión visual de las compuertas o sus respectivos componentes.

9. Se permitió el uso de listeners, en relación con el uso de UserData, para el mismo propósito de lograr y mantener conexiones a nivel visual para el usuario.
