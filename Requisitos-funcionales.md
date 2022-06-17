# Descripción de la funcionalidad entradas de trazabilidad

Dentro de las operaciones de Refood se pueden distinguir 2 tipologías de donantes:
* Donantes de alimentos cocinados
  * Colegios mayores y comedores
  * Bares con menú de día
* Donantes de alimentos no cocinados
  * Panaderías
  * Fruterías

Estos tipos de donaciones tienen características especiales que obligan a tener modelos de trazabilidad adaptadas a las circunstancias de los establecimientos, la forma de recogida de los alimentos, así como su posterior reparto.

## Trazabilidad de alimentos cocinados

Los alimentos cocinados son recogidos en tuppers que son proporcionados por el propio Refood el día previo a la recogida de los alimentos. Actualmente los voluntarios recogen los tuppers de comida y registran en un formulario de Google la comida que han recogido, indicando el donante, la descripción del alimento su tipología dentro de unas categorías preestablecidas _(comida preparada, pan, fruta y verdura, bollería y dulces, otros)_ y la cantidad de raciones aportadas. A esta información se accede desde la nube con la conexión a internet del local. En el local se accede a esta información y se  trascribe manualmente al Excel que hay en el entorno local del portátil de Refood.

Este proceso cuenta con los siguientes inconvenientes:
* **La hora de registro del alimento no siempre es consistente con la hora en la que este fue entregado:** Esto ocurre por sistema pues al trascribir al entorno local la información de la nube la hora que se graba es la hora de registro en el entorno local y no la hora de registro en el formulario de Google, no obstante de trasladar la hora del formulario tampoco habría certezas pues en ocasiones los voluntarios no registran la trazabilidad in situ.
* **No todas las personas cuentan con los medios digitales para registrar la trazabilidad:** Para que la trazabilidad quede registrada en la nube, está debe aportarse usando el google form en un smartphone, el sistema por tanto no está diseñado para voluntarios que no cuentan con estos medios.
* **Fallos de transmisión de la información:** No todos los voluntarios saben especificar correctamente el tipo de alimento recogido y de lo que está compuesto. Además en las recogidas las especificaciones del contenido se realizan de manera informal y ocasionalmente sin que quede registrado en ninguna parte.
* **Cuantificación de la cantidad:** Al registrar la información en raciones, estas están sujetas al criterio arbitrario de cada voluntario, existiendo una enorme variabilidad en la cuantificación de las raciones por la rotación natural de voluntarios de Refood.

Vistos todos estos inconvenientes se hace necesario el establecimiento de un criterio de cuantificación de entradas más eficaz y homogéneo que elimine muchos de los problemas anteriormente descritos.

Se propone la introducción de una etiqueta estandarizada que proporcionaremos en cantidades abundantes a los donantes, con las que deberán identificar la comida que nos entregan. La etiqueta debe contar con la siguiente información:
* Código de donante: A ser posible las etiquetas sen entregarían a los donantes con este código ya marcado.
* Fecha y hora de recogida: Fecha y hora a la que se está recogiendo el alimento, a rellenar por los voluntarios con la hora en que han recogido la comida
* Descripción del alimento: Un espacio donde incluir la descripción del alimento que contiene el tupper. A rellenar por el donante.
* Categorías aplicables: Conjunto de categorías predefinidas que serán marcadas con una X en la etiqueta por el donante si el alimento que contiene el tupper etiquetado cumple con algunas de dichas categorías. Serían:
  * Gluten
  * Lactosa
  * Cerdo
  * Marisco
  * Pescado
  * Huevo
  * Frutos secos

![Etiqueta donantes](https://user-images.githubusercontent.com/79017894/174248667-4795e23a-70f5-4907-af09-14a150d8565d.png)

_Etiqueta entrada de alimentos_

Por tanto, al llegar los voluntarios al establecimiento los donantes tendrán listos y etiquetados los distintos tuppers de la donación con el nombre del alimento y las categorías que este contiene y que solo los productores conocen con certeza. Los voluntarios recogerán en la etiqueta la hora a la que se están llevando el tupper y entregarán los tuppers vacíos del día siguiente, al tiempo que consultan al donante si cuenta con etiquetas suficientes. En caso de que el donante se hubiera quedado sin etiquetas los carritos de los voluntarios contarán siempre con etiquetas genéricas para poder rellenar en el momento.

Ventajas del nuevo sistema:
* Mayor consistencia de la información pues es rellenada por la misma persona que dona la comida, esta persona rota menos que nuestros voluntarios y conoce mejor el contenido de lo que se está donando.
* Agilización del trabajo, solo se debe rellenar a mano la hora de entrega de la comida
* Formalización del contenido, se establece un criterio formal fidedigno para la identificación del contenido de los alimentos
* Universalización del sistema, haciéndolo accesible a todos los tipos de voluntarios.

Inconvenientes del nuevo sistema:
* Desplazar la responsabilidad del etiquetado sobre los donantes, gestión del cambio con menor capacidad de interacción con ellos
* Aumento de la carga logística que permita tener siempre disponibilidad de etiquetas.
* Mayor generación de residuos con la utilización de etiquetas desechables.

Este sistema tiene mejor ajuste para los grandes comedores que cuentan con equipos de cocina profesionalizados, más adaptados a la procedimentación de procesos que los bares, donde una colaboración más estrecha entre el voluntario y el donante puede ser necesaria.

Una vez estos tuppers son trasladados al local tienen que ser pesados en una báscula para determinar la cantidad exacta donada, para luego trasladar esta información junto con la de las etiquetas a la BBDD.

Para registrar la entrada primero habremos de logarnos con un usuario y contraseña en un portal web. Tendrán usuario y contraseña solo los responsables de día, aunque debe estar contemplada la posibilidad de crear nuevos usuarios y contraseñas por el administrador de la cuenta. _(Esto como escenario ideal, en caso de complicarse mucho se puede tener un único usuario por núcleo o eliminar la necesidad de usuarios)_

Una vez dentro del portal una de las opciones deberá ser la de cargar entradas. El proceso de carga de entradas será por pantallas y tendrá prioridad el click sobre el uso del teclado. Una carga de un tupper sigue el siguiente flujo:

1. **Pantalla de donante:** Al seleccionar introducir entradas se abre la primera pantalla que es la de donante. En ella habrá un pequeño buscador y una matriz de botones que representará cada donante, los botones serán de un color distinto según la tipología del donante, al utilizar el buscador los botones que no contengan las números o letras buscados desaparecen del panel. Al hacer clic en uno de los botones se registra el donante y se pasa a la siguiente pantalla.

![Entradas donantes](https://user-images.githubusercontent.com/79017894/174117710-101b7add-97c4-4f2f-ba3f-a42708ef27eb.png)
_Pantalla de selección de donante_

![Entradas donantes búsqueda ](https://user-images.githubusercontent.com/79017894/174117739-c48ceda4-9b6f-4dd8-9767-4eead1e37b84.png)
_Pantalla de selección de donante con búsqueda del término 1_

2. **Pantalla de hora de recogida:** En esta pantalla se introduce la hora a la que se ha entregado a la comida y que figura en la etiqueta, a este dato se le incoporará fecha del día en que se está haciendo el registro. La interfaz para la selección de la hora será similar a la de un teléfono móvil, permitiendo la edición por teclado. La hora que figurará por defecto son las 19:30.

![Entradas hora](https://user-images.githubusercontent.com/79017894/174120987-e27762f8-9691-4383-86d4-43e12d3b5457.png)
_Pantalla registro de fecha y hora de recogida_

3. **Pantalla del alimento:** En esta pantalla se registra la descripción del alimento tal y como figura en la etiqueta, la tipología del producto (comida preparada, pan, bollería y dulces, productos envasados, fruta y verdura) y los atributos o características del alimento que son los que aparecen señalados en la etiqueta. El cajetín para la descripción de alimentos tendrá idealmente un predictor de nombres a partir de otras descripciones de alimentos, introducidas con anterioridad.

4. **Pantalla de cantidad:** En esta pantalla introducimos el peso real del tupper donado, que los voluntarios pesan en el local. También se debe indicar el tupper standard en el que viene almacenado el alimento para restar el peso del envase a la cantidad total, así cómo mantener control del stock.