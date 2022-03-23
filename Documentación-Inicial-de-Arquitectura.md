# Historial de Cambios 

| Fecha | Descripción | Realizado por | Revisión |
| ------------- | ------------- | ------------- | ------------- |
| 24/02/2022  | Creación del documento  | Julián Ramírez y Liz Rodrigues  | 1.0 |
| ------------- | ------------- | ------------- | ------------- |
| 24/03/2022  | Actualización y Reorganización  | Julián Ramírez y Liz Rodrigues  | 2.0 |

# Contenido 

## Alcance 

El sistema consistirá en el desarrollo de un simulador que permitirá al usuario realizar simulaciones de pagos ya sea de productos o servicios usando tarjetas de crédito donde se tendrán en cuenta factores como las tasas de interés, número de cuotas, impuestos y demás.

El usuario final inicialmente podrá acceder a su cuenta usando como usuario su identificación y una contraseña (además de poder registrarse en el sistema mismo usando una verificación con su cédula para comprobar que la información que se brinde sea real). Sabiendo que el usuario puede ingresar el mismo podrá hacer uso de: primero, acceso a información acerca del simulador para enterarse qué es y cómo funciona; segundo, acceso a dos simuladores pequeños de compra de tiquetes y paquetes de vuelos y un simulador de mercado (similar a Almacenes Éxito) donde podrán realizar una compra que permitirá redirigirlos al simulador de cuotas mismo: tercero, acceder al simulador sin necesidad de antes usar el simulador de mercado o compra de tiquetes/paquetes de vuelo para personalizar la información.

Ahora bien, hablando del simulador como tal podemos decir que tendrá opciones de personalización amplia para su uso y que realmente la información que se dé sea fidedigna. Inicialmente se tendrá la opción de modificar/ingresar: número de cuotas, capital base (o valor del pago), intereses y saldo con datos tanto extraídos de la tarjeta ingresada por el usuario como puestos manualmente en el formulario mismo.

Se hará que la información sea lo más clara posible de cara al usuario para que este más que ver una tabla de información que se pueda digerir fácilmente y que sea bastante visual para generar mayor entendimiento ya que mostrar una tabla de amortización sola no es una información que todo usuario entenderá.

Como definición del producto mínimo viable podemos hablar de que realizaremos la autenticación de usuarios y manejo de estos, podremos hacer uso del simulador de cuotas sin datos previos, guardar información de las tarjetas para posterior uso en el simulador y acceder mediante las otras páginas (como las de compra que simularemos) al simulador traspasando información.

El objetivo que tenemos con este sistema es poder brindarle al usuario una manera clarificada de entender cómo se manejan sus pagos con la tarjeta de crédito correspondiente para que este no se vea confundido y/o consumido por pagos que no pudo prever antes de realizar su compra.

## Descripción de Componentes 

* Autenticador: se encarga de realizar la comprobación de que los usuarios se encuentran logueados en el sistema para poder usar módulos específicos del mismo.      

* Base de datos: componente encargado de la persistencia de datos. 

* Simulador de cuotas: Componente que se encarga de brindarle al usuario la opción de realizar la tarea principal del sistema que es brindarle información acerca de los pagos que va a realizar con su tarjeta de crédito. 

* Gestor tarjetas de crédito: componente encargado de realizar la gestión, almacenamiento y demás tareas relacionadas con las tarjetas de crédito de cada usuario para su posterior acceso.

### Subsistema para el mercado/vuelos 

* Carro de compras: componente que permite tener un carrito de compras para poder realizar la correcta simulación de este sistema de mercado. 
* Inventario: componente que permitirá al subsistema acceder a sus productos para ser mostrados al usuario. 
* Motor de búsqueda: componente que permitirá realizar filtros de búsqueda en el subsistema.
* Usuarios (clientes) 
* Cuentas de los usuarios

## Dimensión del Sistema 

Se estima que los tiempos de espera del programa se gestionan por medio de la teoría de colas para que, de acuerdo con los servidores, la cantidad de clientes, la llegada y salida de datos para así diseñar un sistema equilibrado para dar respuesta a los clientes de forma rápida y eficiente sin un alto costo de sostenibilidad.

Ya que este proyecto está destinado a todo el público portador de tarjetas de créditos o créditos a cuotas, además de que se encuentre en diversas plataformas de compra, se planea que a largo plazo que una gran cantidad de usuarios lo utilicen, aunque para las etapas iniciales se estará proyectado para un pequeño grupo de personas que utilicen los simuladores tanto de las cotizaciones como de las páginas de ventas y servicios.

Desde el ámbito de riesgos inicialmente podemos decir que son bajos ya que no se necesita manejo de gran cantidad de datos ni sobresaturación del servidor en cuestión, aunque de igual manera a medida que se avance en el proyecto, estos factores también avanzan. Otro factor de gran importancia es la seguridad, los riesgos y preocupaciones son los más importantes del sistema ya que al manejar datos tan importantes como lo son las credenciales de una tarjeta de crèdito se tomò la decisión de usar una herramienta de encriptación de alto nivel para que desde ningún usuario ni servicio ya sea interno o externo y diferente del usuario mismo y sistema, pueda acceder a los datos de los usuarios.

## Diagrama de Clases 

Para poderlo observar de mejor forma y poder ampliar la imagen sin perder calidad y que la imagen sea clara pueden acceder a este link: [Diagrama de clases - TUYA](https://i.imgur.com/8h0vJ8z.png)

<img width="807" alt="image" src="https://user-images.githubusercontent.com/79216103/155392070-46cbae8e-bcd0-43bd-b9c0-e256a26ff380.png">


## Diagrama de Componentes del Sistema

Para poderlo observar de mejor forma y poder ampliar la imagen sin perder calidad y que la imagen sea clara pueden acceder a este link: [Diagrama de componentes - TUYA](https://i.imgur.com/MhkEsnp.jpg)

<img width="1391" alt="image" src="https://user-images.githubusercontent.com/79216103/155449659-8395438a-56da-4f29-9dfb-4e757fc1cc78.png">

