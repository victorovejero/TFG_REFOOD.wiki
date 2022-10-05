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

* Código de donante: Para facilitar la flexibilidad en la impresión de las etiquetas, este código será designado por los propios donantes que deberán ser conocedores de su ID.
* Fecha de elaboración del alimento: Donde se especifica la hora y el día en que se elaboró la comida.
* Descripción del alimento: Un espacio donde incluir la descripción del alimento que contiene el tupper. A rellenar por el donante.
* Categorías aplicables: Conjunto de categorías predefinidas que serán marcadas con una X en la etiqueta por el donante si el alimento que contiene el tupper etiquetado cumple con algunas de dichas categorías. Serían:
  * Gluten
  * Lactosa
  * Cerdo
  * Marisco
  * Pescado
  * Huevo
  * Frutos secos
* Fecha y hora de recogida: Fecha y hora a la que se está recogiendo el alimento, a rellenar por los voluntarios con la hora en que han recogido la comida

![Etiqueta donantes](https://user-images.githubusercontent.com/79017894/174248667-4795e23a-70f5-4907-af09-14a150d8565d.png)

_Borrados etiqueta entrada de alimentos requiere cambios_

Al llegar los voluntarios al establecimiento los donantes tendrán listos y etiquetados los distintos tuppers de la donación con el nombre del alimento y las categorías que este contiene y que solo los productores conocen con certeza. Los voluntarios recogerán en la etiqueta la hora a la que se están llevando el tupper y entregarán los tuppers vacíos del día siguiente, al tiempo que consultan al donante si cuenta con etiquetas suficientes. En caso de que el donante se hubiera quedado sin etiquetas los carritos de los voluntarios contarán siempre con etiquetas genéricas para poder rellenar en el momento.

Ventajas del nuevo sistema:
* Mayor consistencia de la información pues es rellenada por la misma persona que dona la comida, conoce mejor el contenido de lo que se está donando.
* Agilización del trabajo, solo se debe rellenar a mano la hora de entrega de la comida
* Formalización del contenido, se establece un criterio formal fidedigno para la identificación del contenido de los alimentos.
* Universalización del sistema, haciéndolo accesible a todos los tipos de voluntarios.

Inconvenientes del nuevo sistema:
* Desplazar la responsabilidad del etiquetado sobre los donantes, gestión del cambio con menor capacidad de interacción con los responsables.
* Aumento de la carga logística que permita tener siempre disponibilidad de etiquetas.
* Mayor generación de residuos con la utilización de etiquetas desechables.

Este sistema tiene mejor ajuste para los grandes comedores que cuentan con equipos de cocina profesionalizados, más adaptados a la procedimentación de procesos que los bares, donde una colaboración más estrecha entre el voluntario y el donante puede ser necesaria.

Una vez estos tuppers son trasladados al local tienen que ser pesados en una báscula para determinar la cantidad exacta donada, para luego trasladar esta información junto con la de las etiquetas a la BBDD.

## Trazabilidad de alimentos no cocinados

Los alimentos no cocinados como el pan y las verduras presentan unas características muy distintas a la de los productos cocinados. Estás características son:

* No se rompen las cadenas de frio. Estos productos son perecederos pero tienen un periodo de degradación mucho mayor que el los alimentos cocinados. Además su degradación no implica la aparición de cultivos bacterianos muy nocivos para la salud, siendo más habitual la fermentación y la aparición de mohos.
* Diversidad. A diferencia de los alimentos elaborados en los que se suele donar mucho de un alimento concreto en el caso de la fruta y el pan la donación suele ser diversa en su definición más específica, es decir, se dona fruta y verdura, pero si entramos al detalle es una mezcla de calabacines, tomates, fresas, melón... Del mismo modo el pan, integral, chapata, pan cristal... En definitiva estos alimentos son operativamente complejos de tratar en su diversidad.
* Compleja trazabilidad, extremo a extremo. Esta diversidad de productos hace difícil que a la hora de elaborar las bolsas de fruta y verdura a los distintos beneficiarios, se pueda afirmar con seguridad el donante al que pertenecía la fruta asignada. En la mayoría de casos es una mezcla de la fruta donada por todos ellos.

Dadas estas características la trazabilidad de estos productos debe ir orientada a satisfacer el objetivo contable más que el sanitario. Es decir, saber con exactitud las cantidades ofrecidas por nuestros donantes y recibidas por los beneficiarios, para cuantificar el impacto y tomar mejores decisiones basadas en estos datos.

Para ello se debe procurar, diferenciar correctamente la fruta o el pan recogido en cada donante durante las rutas y que en el local donde se registran las entradas pueda identificarse la fuente de cada fruta y pan donado. Para ello, se propone aportar a estos comercios cajas de excesos personalizadas donde ir depositando los alimentos que ya no van a comercializar y que sean los voluntarios los que pasen a recoger directamente estos cestos con el identificativo del local.

## Registro de entradas

Para registrar la entrada primero habremos de logarnos con un usuario y contraseña correspondiente al núcleo de Refood en el que estemos trabajando en un portal web. Nada más logarse deberá registrarse el nombre de la persona responsable del día (Nombre, Apellido, DNI)

> Para reflexionar: Sería necesario tener un registro de todos los voluntarios dentro del sistema con el nivel que les corresponde dentro de la organización (voluntario, responsable, gestor) de esta al registrar el nombre se contrastaría con respecto a la BBDD de voluntarios, o en lugar de introducir el nombre se selecciona al responsable de entre el listado de responsables.

Una vez dentro del portal habrá un menú con distintas acciones o pantallas. Una de las opciones deberá ser la acción "Cargar entradas". La carga de entradas debe hacerse de una manera secuencial, el proceso consistirá en introducir toda la información que hay en la etiqueta de la donación junto con el peso y el tipo de tupper en el que se encuentra.

1. **Introducir donante:** Pad númerico donde introducir el código de donante, una vez marcado, se pulsa botón de continuar/registrar y se comprueba que el donante registrado está en BBDD. Existirá un botón adicional para indicar donante puntual, al dar a este botón se le asigna un código genérico D000 y se solicita un nombre del donante que se adjunta a una tabla específica de la BBDD para donantes puntuales, junto con la fecha.

2. **Introducir información sobre el tipo de alimento:** Se designa la tipología del producto donado a partir de una matriz de botones. Estas son las opciones que deben figurar según el tipo de donante:
* Panadería
  * Pan
  * Bollería
* Frutería
  * Fruta y verdura 
* Comedores/Bares
  * Pan
  * Bollería
  * Comida preparada 
* Donantes puntuales
  * Pan
  * Bollería
  * Fruta y verdura
  * Comida preparada

3. **Introducir la descripción del alimento**: Esta pantalla toma distintas formas en función del tipo de alimento seleccionado en el apartado anterior. A continuación se describe la forma que adquiere esta pantalla en cada caso: 

* Pan: En caso de haber seleccionado pan se pasa a la pantalla siguiente directamente.
* Bollería: En caso de haber seleccionado bollería se describe el tipo de bollos. 
* Fruta y verdura: En caso de haber seleccionado fruta y verdura. Aparece una matriz multiselección de frutas y verduras posibles.
> El listado requiere ser elaborado, pero estará compuesto entorno a 30 o 40 variedades distintas de fruta y verdura. Me parece relevante indicar el tipo de verduras que estamos recogiendo para ayudar a los comerciantes a estimar mejor sus futuros abastecimientos.
* Comida preparada: Hay un cajetín para introducir la descripción del alimento. Idealmente este cajetín contará con un predictor de nombres a partir de otras descripciones de alimentos, introducidas con anterioridad. Además de esto habrá una matriz multiselección con los atributos y alérgenos que figuran en la etiqueta.

4. **Introducir la cantidad:** En esta pantalla introducimos mediante pad númerico el peso del tupper, verduras o pan donado en kilogramos. A partir de la medida obtenida por voluntarios en el local. 

Pasada esta pantalla, en el caso del pan, la bollería, la fruta y la verdura se pasaría a la pantalla de confirmación. Para el caso de la comida preparada existen dos pasos adicionales.

5. **Introducir fechas y horas:** Para la comida elaborada se deben introducir de manera manual dos fechas:

* Fecha y hora de elaboración: Partiendo por defecto en el día actual, la pantalla ofrece en un listado de botones escoger hasta 3 días previos a la fecha en la que se realiza el registro. Para indicar la hora esta se registra por medio de un pad númerico en formato 24:00. 

* Fecha y hora de recogida: En el caso de la recogida, solo es necesario especificar la hora con/ pad numérico pues el programa pondrá por defecto la fecha del día en el que se está registrando la entrada.

5. **Introducir el tipo de tupper:** Se marca mediante botones el tipo de tupper en el que estaba contenido el alimento. Este listado está elaborado a partir de la BBDD de modelos de tuppers standard del sistema. La selección del tupper implicará una consulta al peso del mismo en la BBDD que se restará automáticamente al peso marcado por la báscula. Así pues este dato servirá para modificar el cálculo de estocaje dentro y fuera del local.

Tras introducir todos lo datos habrá una última pantalla resumen donde figuren todos los datos registrados y se podrá volver a la parte de registro en caso de error o se confirmará definitivamente el registro. Al confirmar toda esta información quedará grabada en el registro de entradas donde además de los datos aportados habrá que incluir un ID único, la fecha y hora del registro y la persona o responsable que lo ha asignado.

# Descripción de la funcionalidad salidas de trazabilidad.

El registro de la trazabilidad de las salidas se realiza en tres fases:

* Fase 1: Registro de tuppers.
* Fase 2: Asignación de tuppers.
* Fase 3: Entrega de tuppers.

La dinámica general a la hora de introducir las salidas es la siguiente:
Dentor de la pantalla, habrá 2 secciones. En el lado izquierda ocupando u tercio de la pantalla estará la sección de bloques o tuppers recuadros que contienen la información esencial sobre un tupper, estos se pueden ir creando con un botón de registrar tupper en la parte inferior fa2se registro tupper. Una vez creados los tuppers de la lista se seleccionan y se asignan a los beneficiarios en la sección de asignación, esta es la sección que ocupa 2/3 del lado derecho de la pantalla. Aquí aparecen los beneficiarios ordenados en filas y columnas de acuerdo con la estructura de las estanterías en orden de lectura (izquierda a derecha y de arriba a abajo). Los tuppers ya asignados aparecerán justo debajo del beneficiario, estos tuppers o bloques ya asignados, podrán ser reseleccionados y reasginados según corresponda. El sistema también saltará alertas en caso de que la asignación tenga alguna incompatibilidad con la familia beneficiaria en términos de tolerancias alimenticias. Finalmente cuando la familia se presenta en el local, se pasa a la fase de entrega, donde se ofrece un resumen de lo entregado, así como del material que debe ser devuelto por la familia. Al confirmar la entrega la hora de salida y los tuppers asignados quedan finalmente registrados en la tabla correspondiente a salidas.

## Fase 1: Registro de tuppers.

Al pulsar el botón registrar nuevo tupper