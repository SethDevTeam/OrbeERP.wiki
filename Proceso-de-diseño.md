# Diseño de pantallas para Orbe en su fase inicial

Aca explicaremos el proceso de diseño y todos los cambios que ha tenido Orbe a lo largo de su desarrollo como aplicativo para CRM, como parte de este proyecto, este documento va a estar enfocado en los aspectos visuales y de experiencia usuario  en todas sus versiones para dispositivo (desktop, tablet y móvil) y también con las pantallas de cada navegación del aplicativo, para que sirve, su contenido y con que fin en el user flow y user testing.


***


## Home page de Orbe como aplicativo web

Esta pantalla fue diseñada para ver el dashboard o información general de los aspectos importantes de la administración de las empresas, mayormente la cantidad de ingresos, gráficos que se puedan filtrar por días, quincenales, mensual o anual, manejo de empleados, inventario y ultimas actualizaciones o movimientos dentro de la empresa, para mantener consistencia de información, conforme empezaba el diseño de la pagina, se hizo un estudio de benchmarking, revisar softwares con la misma finalidad y encontrar la forma de como destacar o separarnos como producto de servicio único o en este caso diferencial. Después de revisar las necesidades y a que publico podríamos ofrecerlo, se tomo la decision de usar este CRM para empresas Pymes, empresas emergentes o coloquialmente "pequeñas" que están en Colombia, enfoque Bogota, a lo largo de la investigación de usuario encontramos que la complejidad de crear un negocio no solo cae en la burocracia o en la situación económica individual o colectiva, sino también en la habilidad de poder administrar una empresa, ya sea start up o unipersonal y mas no teniendo los conocimientos, así que como equipo queremos dar una herramienta que visualice y sea fácil de usar para cualquier persona los aspectos mas importantes de su negocio para que las personas que tengan un negocio o quieran empezar con un negocio puedan tomar las decisiones basadas en estadísticas y todo aspecto cuantificable de su empresa, no podremos dar el conocimiento de como manejar un negocio, pero podemos hacer una herramienta para facilitar la administración de la misma.

_version desktop para referencia_

<img width="1280" height="1000" alt="Desktop - 1" src="https://github.com/user-attachments/assets/73e113ad-61d2-4782-8640-075e50f4a93c" />

### Proceso de diseño de la version desktop

Empezamos a tener ideas de como diseñar la vista del cliente del Dashboard del Orbe, usando varias compañías como referencia como Alegra o Odoo, pero creando un sistema de diseño no solo eficiente, pero visualmente mas amigable y atrayente de esa forma la información queda clara, para explicarlo mejor ire por partes de la versión e desktop para detallarlos mejor.

#### Side Bar

<img width="295" height="1024" alt="Side Bar" src="https://github.com/user-attachments/assets/e59ea27c-de9f-403d-8cca-3494f6478c31" />

Este elemento es la columna vertebral de todas las versiones y es el elemento que estará presente como navegación en todas las pantallas como navegación principal entre opciones, para poder crear una consistencia de interacción como usuario y al igual de manera visual, consideramos que era mejor usar una barra de navegación lateral, no solo de romper un poco los esquemas de navegación de una pagina normal como la barra de navegación arriba fixeada todo el tiempo, sino usar otras formas de navegación un poco mas alternativa, como aparece en la imagen de referencia, el sidebar tiene todas las opciones de navegación, resaltando las opciones mas importantes y diferenciándolas de las opciones como usuario o administrador.

Aunque el elemento sidebar sea importante para la navegación se considero que podría ser muy invasivo visualmente para algunos usuarios, ya que una de nuestras metas es hacer la interacción mas fácil y clara posible, eso conlleva a que algunos usuarios puedan sentir que la información relevante se vea afectada, es por eso que es posible contraer la barra lateral y solo tener los iconos representativos de esa forma la información relevante del Dashboard sera mas visible y fácil de interactuar.

El side menu es simple en términos de contenido o opciones agregadas, así que para no agobiar con tanta información, indicamos que opciones tienen dropdown para mas das opciones mas precisas, como por ejemplo, si el usuario quiere revisar su inventario, puede hacerlo en una pantalla general con la información genérica de que items y cuantos tiene, pero si desea visualizar los elementos de un punto de venta en especifico puede hacerlo en otra opción en el dropdown indicando puntos de venta o POS (Points of Sale) poder modificar POS o bodegas, lista de precios entre otros. Así mismo podría aplica a otras opciones, la razon de esta es para crear una jerarquía de prioridad en las opciones, poder usar breadcrumbs para la navegación del contenido en la pantalla indicando donde esta y de ser necesario y agregar otra funcionalidad, poder hacerlo sin re pensar el user flow para los usuarios.




