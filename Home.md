![](https://github.com/aigora/twQ103-pagina-de-compra-y-venta/blob/master/logo.png)

![](https://github.com/aigora/twQ103-pagina-de-compra-y-venta/blob/master/DiagramaFlujo.png)

MENÚ 1

![](https://github.com/aigora/twQ103-pagina-de-compra-y-venta/blob/master/MENU%201.png)

CREAR CUENTA
-Este primer apartado será necesario registrarse, en caso de que no lo haya hecho todavía o no quiera usar alguno de los usuarios ya registrados en el fichero llamado 'registro'. El usuario deberá introducir su nombre y contraseña, la cual se le volverá a pedir para comprobar que ambas coinciden, y la cantidad de dinero que desea ingresar para realizar sus compras. Estos datos se guardarán en el fichero antes mencionado.

![](https://github.com/aigora/twQ103-pagina-de-compra-y-venta/blob/master/REGISTRO.png)

INICIAR SESIÓN
-Ahora el usuario que ya se haya registrado podrá entrar a la página introduciendo su usuario y contraseña. Si el usuario está mal escrito o no existe, se lo volverá a pedir, al igual que la contraseña. El programa coge estos datos del fichero 'registro'.

![](https://github.com/aigora/twQ103-pagina-de-compra-y-venta/blob/master/INICIAR%20SESION.png)

MENÚ 2

![](https://github.com/aigora/twQ103-pagina-de-compra-y-venta/blob/master/MENU%202.png)

COMPRAR
-Si el usuario pulsa el número 1, accederá al menú de compras, donde tendrá diferentes productos para elegir. Deberá escribir el nombre (con las mayúsculas oportunas) para que el programa lo reconozca. En este menú encontramos 10 productos escritos dentro del fichero 'ventas', cada uno con su categoría, marca y precio.

![](https://github.com/aigora/twQ103-pagina-de-compra-y-venta/blob/master/MENU%20COMPRAS.png)

COMPRA ACEPTADA
-El programa mostrará un mensaje en pantalla donde recuerda al usuario su saldo y comunicándole que ha aceptado el producto que ha elegido al tener suficientes fondos en su cuenta.

![](https://github.com/aigora/twQ103-pagina-de-compra-y-venta/blob/master/COMPRA%20ACEPTADA.png)

COMPRA FALLIDA
-El producto que ha elegido el usuario sobrepasa el saldo de su cuenta, por lo cual su compra no podrá ser realizada. En este apartado y el anterior, el programa compara los datos introducidos por el usuario a la hora de registrarse con el precio del producto elegido, todo esto guardado en los ficheros 'registro' y 'ventas', respectivamente.

![](https://github.com/aigora/twQ103-pagina-de-compra-y-venta/blob/master/COMPRA%20FALLIDA.png)

VENDER
-En este apartado, el usuario rellenará diferentes campos para poder vender su producto. Primero, el tipo de producto que desea vender, seguido de la categoría, a elegir entre las que se muestran por pantalla, y por último la marca de dicho producto y el precio. Todos estos datos se guardarán en el fichero 'ventas'.

![](https://github.com/aigora/twQ103-pagina-de-compra-y-venta/blob/master/VENDER.png)

MENÚ 3

![](https://github.com/aigora/twQ103-pagina-de-compra-y-venta/blob/master/MENU%203.png)

-En este último menú, se le preguntará al usuario si desea seguir comprando, donde aparecerán los productos que ha introducido anteriormente en el apartado 'VENDER', si quiere seguir vendiendo para añadir más productos al menú de compras, o bien si quiere cerrar sesión.

CERRAR SESIÓN

![](https://github.com/aigora/twQ103-pagina-de-compra-y-venta/blob/master/CERRAR%20SESION.png)

-Aquí el programa mostrará un mensaje de despedida ya que el usuario ha elegido cerrar sesión y no seguir comprando/vendiendo en nuestra aplicación.