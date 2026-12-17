# Historias de Usuario

## 0. Cómo se gestiona este Product Backlog

- **Product Owner:** Álvaro Mota (designado al inicio del proyecto; anotado en este Backlog el 10/12/2026). El profesor actúa como cliente. El Product Owner es quien ordena y valida el Product Backlog.
- **Fuente única de verdad:** la ficha de cada historia es la que manda para el **tamaño** y la **prioridad**. La tabla final de esta página se genera a partir de las fichas y no se modifica por separado.
- **Un único valor por historia:** cada historia tiene un solo tamaño y una sola prioridad (Baja, Media o Alta). No se usan valores intermedios como "media-alta".
- **Orden:** solo se ordenan las historias **pendientes**, con una posición única (1 = la primera que se hace). Las historias ya hechas conservan su prioridad como histórico. Cada Sprint Planning indica qué versión del orden usa.
- **Identificadores:** el identificador de una historia no cambia ni se reutiliza. Si una historia se divide, se fusiona o se elimina, se anota en el registro de cambios del final de la página.

## 1. Gestión de las obras

### Historia 1.1

**Como usuario, quiero marcar una obra con un estado básico (quiero ver o leer / visto o leído) para organizar el contenido.**

#### Criterios de aceptación

- Puedo cambiar el estado del contenido en cualquier momento.
- El estado del contenido se refleja en mi perfil y en mis listas.

#### Criterio INVEST
- **I**: Esta historia de usuario no depende de ninguna otra, con lo cual es **independiente**.
- **N**: Los estados se pueden **negociar** con el cliente: su nombre, cómo se visualizan en la página web, etc. 
- **V**: Aporta **valor** directo al usuario porque le permite organizar y gestionar el seguimiento de las obras que consume, diferenciando entre contenido pendiente y contenido ya completado, facilitando así el uso de la plataforma.
- **E**: El alcance está claramente definido mediante los criterios de aceptación. El equipo puede **estimar** el esfuerzo necesario para implementar el almacenamiento del estado, su modificación y su visualización en el perfil y las listas.
- **S**: La historia se centra en una única funcionalidad concreta: asignar y modificar el estado de una obra. Su alcance es reducido y puede desarrollarse dentro de una iteración o sprint sin necesidad de dividirla en historias más pequeñas. Es decir, es lo suficientemente **pequeña**. 
- **T**: Los criterios de aceptación permiten verificar objetivamente que la historia funciona correctamente, por lo que se puede **probar**. 

#### Tamaño
La historia se considera de **tamaño pequeño** porque implementa una única funcionalidad, que es permitir al usuario asignar y modificar el estado de una obra. Su desarrollo implica operaciones sencillas de almacenamiento y visualización de datos, sin lógica de negocio compleja ni dependencias significativas con otros módulos.

#### Prioridad 
La historia tiene **prioridad alta** porque constituye una funcionalidad básica y fundamental para la gestión de obras dentro de la aplicación. La capacidad de marcar contenido como pendiente o completado es la base sobre la que se apoyan otras funcionalidades, como las listas personales, el seguimiento del progreso o las estadísticas de consumo. Sin esta característica, el usuario no puede organizar eficazmente su contenido, reduciendo significativamente el valor de la plataforma. Esta historia constituye un requisito esencial para que el sistema cumpla su propósito principal de organización de contenido. 

---

### Historia 1.2

**Como usuario, quiero ver la ficha técnica detallada de una obra para consultar sus datos formales.**

#### Criterios de aceptación

- La ficha incluye los metadatos relevantes según el tipo de obra.
- La ficha muestra autores, reparto o creadores.
- La ficha muestra mi estado personal sobre la obra.
- La ficha muestra mi valoración si existe.

#### Criterio INVEST
- **I**: Esta historia de usuario es **independiente**, ya que la consulta de la ficha técnica puede desarrollarse de forma autónoma respecto a otras funcionalidades del sistema. Aunque pueda mostrar información relacionada con el estado o la valoración del usuario, su objetivo principal es visualizar los datos de una obra.
- **N**: La estructura y presentación de la ficha son **negociables**. Se pueden acordar con el cliente aspectos como qué metadatos mostrar, su disposición visual o la forma de destacar la información relevante según el tipo de obra.
- **V**: Aporta **valor** al usuario porque le permite consultar de forma rápida y centralizada toda la información relevante de una obra antes de consumirla o valorarla, mejorando su experiencia dentro de la plataforma.
- **E**: El esfuerzo puede **estimarse** con facilidad, ya que los criterios de aceptación definen claramente qué información debe mostrarse: metadatos, autores o creadores, estado personal y valoración del usuario.
- **S**: Aunque engloba varios elementos de información, todos forman parte de una única funcionalidad: la visualización de la ficha técnica de una obra. Por tanto, es lo suficientemente **pequeña** como para implementarse como una historia de usuario única.
- **T**: La historia puede **probarse** fácilmente verificando que la ficha muestra correctamente los metadatos correspondientes, los autores o creadores, el estado personal del usuario y su valoración cuando exista.

#### Tamaño
La historia se considera de **tamaño grande** porque requiere integrar y mostrar información procedente de múltiples fuentes de datos. Además de los metadatos específicos de cada tipo de obra, debe gestionar autores, reparto o creadores, así como información personalizada del usuario, como su estado y valoración. Esta variedad de datos implica una mayor complejidad tanto en el diseño de la interfaz como en la obtención y presentación de la información.

#### Prioridad
La historia tiene **prioridad media** porque mejora significativamente la experiencia de usuario al proporcionar información detallada sobre cada obra, pero no resulta imprescindible para el funcionamiento básico de la plataforma. Los usuarios pueden seguir organizando y gestionando sus obras sin disponer de una ficha técnica completa. Sin embargo, esta funcionalidad aporta contexto y facilita la toma de decisiones sobre qué contenido consumir, por lo que tiene una importancia relevante aunque no crítica dentro del sistema.

---

### Historia 1.3

**Como autor, quiero poder subir mi obra a la plataforma para que los usuarios puedan descubrirla.**

#### Criterios de aceptación

- Puedo crear una ficha nueva.
- La ficha queda pendiente de validación.
- Puedo editar la información enviada.
- Puedo consultar el estado de validación.

#### Criterio INVEST
- **I**: Esta historia de usuario es **independiente**, ya que la funcionalidad de subir una obra puede desarrollarse de forma autónoma respecto a otras características del sistema. Aunque posteriormente intervenga un proceso de validación, la creación y gestión de fichas por parte de los autores constituye una funcionalidad con valor propio.
- **N**: La historia es **negociable**, ya que aspectos como los datos requeridos para la ficha, el flujo de validación, el diseño de los formularios o la presentación del estado de validación pueden acordarse y ajustarse con el cliente.
- **V**: Aporta **valor** directo tanto a los autores como a la plataforma, ya que permite incorporar nuevas obras al catálogo y ampliar el contenido disponible para los usuarios. Sin esta funcionalidad, el catálogo dependería exclusivamente de la administración de la plataforma.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que delimitan las funcionalidades necesarias: creación de fichas, edición de la información, consulta del estado y gestión inicial del proceso de validación.
- **S**: La historia se centra en una única funcionalidad de negocio: la publicación de una obra por parte de un autor. Aunque implica varias acciones relacionadas, todas forman parte del mismo flujo de trabajo, por lo que es lo suficientemente **pequeña** para gestionarse como una única historia de usuario.
- **T**: La historia puede **probarse** objetivamente verificando que un autor puede crear una ficha, modificarla, consultar su estado y comprobar que queda pendiente de validación tras su envío.

#### Tamaño
La historia se considera de **tamaño grande** porque requiere implementar un flujo completo de gestión de contenido generado por usuarios. Además de la creación de nuevas fichas, es necesario almacenar la información enviada, permitir su modificación, gestionar estados de validación y ofrecer mecanismos de consulta para los autores. Todo ello implica una lógica de negocio más compleja y una interacción con distintos componentes del sistema.

#### Prioridad
La historia tiene **prioridad media** porque aporta un gran valor al crecimiento y mantenimiento del catálogo de obras, pero no es imprescindible para el funcionamiento inicial de la plataforma. Los usuarios pueden seguir consultando y gestionando obras ya existentes sin esta funcionalidad. Sin embargo, permitir que los autores incorporen contenido propio favorece la expansión continua del catálogo y aumenta el atractivo del sistema a medio y largo plazo.

---

### Historia 1.4

**Como usuario, quiero valorar una obra mediante estrellas para reflejar mi opinión de forma rápida.**

#### Criterios de aceptación

- Puedo asignar entre 0 y 5 estrellas.
- Puedo modificar mi valoración.
- La valoración se guarda en mi perfil.
- La valoración aparece en la ficha de la obra.

#### Criterio INVEST
- **I**: Esta historia de usuario es **independiente**, ya que la funcionalidad de valorar una obra puede desarrollarse de forma aislada respecto a otras características del sistema. Aunque la valoración pueda mostrarse junto a otros datos de la obra, tiene valor por sí misma.
- **N**: La historia es **negociable**, ya que aspectos como la escala de valoración, el diseño visual de las estrellas o la forma de mostrar la puntuación pueden acordarse y ajustarse con el cliente.
- **V**: Aporta **valor** directo al usuario, ya que le permite expresar su opinión de forma rápida y sencilla sobre una obra. Además, facilita el seguimiento de sus preferencias personales y mejora la interacción con la plataforma.
- **E**: El esfuerzo puede **estimarse** con facilidad porque los criterios de aceptación definen claramente las funcionalidades necesarias: asignar una valoración, modificarla y mostrarla tanto en el perfil del usuario como en la ficha de la obra.
- **S**: La historia se centra en una única funcionalidad concreta: permitir valorar una obra mediante estrellas. Su implementación requiere poca lógica de negocio y un número reducido de operaciones, por lo que es lo suficientemente **pequeña**.
- **T**: La historia puede **probarse** verificando que el usuario puede asignar una valoración entre 0 y 5 estrellas, modificarla posteriormente y comprobar que se muestra correctamente en su perfil y en la ficha de la obra.

#### Tamaño
La historia se considera de **tamaño pequeño** porque implementa una única funcionalidad sencilla: registrar y visualizar la valoración de una obra. Su desarrollo requiere almacenar una puntuación numérica asociada al usuario y mostrarla en distintas vistas de la aplicación, sin necesidad de procesos complejos ni de una lógica de negocio elaborada.

#### Prioridad
La historia tiene **prioridad alta** porque permite a los usuarios interactuar activamente con el contenido y expresar su opinión sobre las obras consumidas. Además, las valoraciones son una información relevante dentro de una plataforma de gestión y descubrimiento de contenido, ya que enriquecen la experiencia de usuario y pueden servir de base para futuras funcionalidades, como recomendaciones o clasificaciones de obras.

---

### Historia 1.5

**Como usuario, quiero escribir una reseña de una obra para compartir una opinión más detallada.**

#### Criterios de aceptación

- Puedo escribir una reseña de hasta 200 palabras.
- Puedo editar mi reseña.
- Puedo eliminar mi reseña.
- La reseña aparece en mi perfil.

#### Criterio INVEST
- **I**: Esta historia de usuario es **independiente**, ya que la creación y gestión de reseñas puede desarrollarse de forma autónoma respecto a otras funcionalidades del sistema. Aunque puede complementarse con valoraciones o estados de las obras, aporta valor por sí sola.
- **N**: La historia es **negociable**, puesto que aspectos como el límite de palabras, el formato de las reseñas, su ubicación en la interfaz o las opciones de edición y eliminación pueden acordarse con el cliente.
- **V**: Aporta **valor** directo al usuario porque le permite expresar y compartir opiniones más completas sobre las obras consumidas, enriqueciendo su experiencia dentro de la plataforma y ayudando a otros usuarios a conocer diferentes puntos de vista.
- **E**: El esfuerzo puede **estimarse** con facilidad, ya que los criterios de aceptación definen claramente las funcionalidades necesarias: crear, editar y eliminar reseñas, además de mostrarlas en el perfil del usuario.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la gestión de reseñas personales sobre las obras. Su alcance está suficientemente delimitado y puede desarrollarse dentro de una iteración sin necesidad de dividirla en historias más pequeñas.
- **T**: La historia puede **probarse** verificando que el usuario puede escribir una reseña de hasta 200 palabras, modificarla, eliminarla y comprobar que aparece correctamente en su perfil.

#### Tamaño
La historia se considera de **tamaño mediano** porque, aunque se centra en una única funcionalidad, requiere implementar varias operaciones sobre las reseñas (creación, edición, eliminación y visualización). Además, es necesario gestionar restricciones como el límite de palabras y garantizar el almacenamiento y actualización correctos de la información dentro del sistema.

#### Prioridad
La historia tiene **prioridad alta** porque permite a los usuarios expresar opiniones detalladas sobre las obras, incrementando la participación y la interacción dentro de la plataforma. Las reseñas enriquecen el contenido disponible, aportan información valiosa para otros usuarios y complementan funcionalidades básicas como las valoraciones, por lo que constituyen una característica importante para generar una comunidad activa y comprometida.

---

### Historia 1.6

**Como usuario, quiero crear listas personalizadas para organizar mis obras.**

#### Criterios de aceptación

- Puedo asignar un nombre a la lista.
- Puedo seleccionar si la lista es pública o privada.
- Puedo acceder a la lista desde mi perfil.
- Puedo modificar los datos de la lista posteriormente.

#### Criterio INVEST
- **I**: Esta historia de usuario es **independiente**, ya que la creación y gestión de listas personalizadas puede desarrollarse de forma autónoma respecto a otras funcionalidades de la plataforma. Aunque las listas contengan obras, su gestión constituye una funcionalidad con valor propio.
- **N**: La historia es **negociable**, puesto que aspectos como las opciones de visibilidad, el diseño de las listas, la información mostrada o las capacidades de edición pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** directo al usuario porque le permite organizar las obras según sus propios criterios e intereses, facilitando la gestión y consulta de su contenido dentro de la plataforma.
- **E**: El esfuerzo puede **estimarse** con facilidad, ya que los criterios de aceptación delimitan claramente las funcionalidades requeridas: creación de listas, asignación de nombre, configuración de privacidad, acceso desde el perfil y modificación posterior.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la gestión de listas personalizadas. Aunque incluye varias operaciones relacionadas, todas forman parte del mismo proceso y su alcance está claramente definido, por lo que es lo suficientemente **pequeña** para abordarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que el usuario puede crear una lista, asignarle un nombre, establecer si es pública o privada, acceder a ella desde su perfil y modificar posteriormente su información.

#### Tamaño
La historia se considera de **tamaño mediano** porque requiere implementar la creación y gestión de listas, así como la configuración de distintos niveles de visibilidad. Además, es necesario almacenar la información asociada a cada lista y permitir su posterior modificación y consulta desde el perfil del usuario. Aunque no implica una lógica especialmente compleja, sí requiere varias operaciones relacionadas y una gestión adecuada de los datos.

#### Prioridad
La historia tiene **prioridad media** porque mejora significativamente la capacidad de organización de los usuarios, permitiéndoles agrupar obras según sus gustos o necesidades. Sin embargo, no resulta imprescindible para las funcionalidades básicas de la plataforma, como consultar obras, valorarlas o registrar su estado. Por ello, aunque aporta una mejora importante a la experiencia de usuario, no es tan crítica como otras funcionalidades esenciales del sistema.

---

### Historia 1.7

**Como usuario, quiero añadir obras a mis listas para organizarlas según mis propios criterios.**

#### Criterios de aceptación

- Puedo añadir una obra a varias listas.
- Puedo eliminar una obra de una lista.
- Puedo consultar cuántas obras contiene una lista.
- Los cambios se guardan automáticamente.

#### Criterio INVEST
- **I**: Esta historia de usuario es **independiente**, ya que la adición y eliminación de obras en listas puede implementarse de forma autónoma una vez que existen las listas y las obras en el sistema. La funcionalidad aporta valor propio al usuario al permitirle organizar su contenido.
- **N**: La historia es **negociable**, puesto que aspectos como la forma de añadir obras, la visualización del número de elementos o el mecanismo de guardado automático pueden acordarse y ajustarse con el cliente.
- **V**: Aporta **valor** directo al usuario porque le permite clasificar y organizar las obras según sus propios criterios, facilitando el acceso y la gestión de su contenido personal dentro de la plataforma.
- **E**: El esfuerzo puede **estimarse** con facilidad gracias a que los criterios de aceptación describen claramente las operaciones necesarias: añadir obras, eliminarlas, consultar el número de elementos y guardar los cambios realizados.
- **S**: La historia se centra en una única funcionalidad concreta: la gestión de obras dentro de listas personalizadas. Su implementación requiere una lógica sencilla de asociación entre listas y obras, por lo que es lo suficientemente **pequeña**.
- **T**: La historia puede **probarse** verificando que una obra puede añadirse a varias listas, eliminarse de ellas, que el contador de obras se actualiza correctamente y que los cambios permanecen guardados.

#### Tamaño
La historia se considera de **tamaño pequeño** porque implementa una funcionalidad específica y acotada: gestionar la pertenencia de una obra a una o varias listas. Su desarrollo consiste principalmente en crear y eliminar asociaciones entre entidades ya existentes y mostrar el número de obras contenidas en cada lista, sin requerir una lógica de negocio compleja.

#### Prioridad
La historia tiene **prioridad media** porque complementa la funcionalidad de listas personalizadas y mejora la capacidad de organización del usuario. Sin embargo, no resulta tan crítica como otras funcionalidades básicas de la plataforma, ya que los usuarios pueden consultar, valorar o reseñar obras sin necesidad de organizarlas en listas. Aun así, constituye una característica importante para ofrecer una experiencia de uso más completa y personalizada.

---

### Historia 1.8

**Como usuario, quiero registrar mi progreso en una obra para saber cuánto me falta para completarla.**

#### Criterios de aceptación

- En libros puedo registrar páginas leídas.
- En series puedo registrar episodios vistos.
- El progreso se muestra en mi perfil.

#### Criterio INVEST
- **I**: Esta historia de usuario es **independiente**, ya que la funcionalidad de registrar el progreso de una obra puede desarrollarse de forma autónoma respecto a otras características del sistema. Aunque puede complementarse con estados, valoraciones o listas, aporta valor por sí misma.
- **N**: La historia es **negociable**, puesto que la forma de registrar el progreso, su presentación visual o los tipos de seguimiento admitidos para cada obra pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** directo al usuario porque le permite conocer cuánto ha avanzado en el consumo de una obra y cuánto le queda para completarla, facilitando el seguimiento de su actividad dentro de la plataforma.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican cómo debe registrarse el progreso en cada tipo de obra y dónde debe visualizarse la información.
- **S**: La historia se centra en una única funcionalidad de negocio, que es el seguimiento del progreso de consumo de las obras. Aunque incluye diferentes formas de registro según el tipo de contenido, todas pertenecen al mismo objetivo funcional, por lo que es lo suficientemente **pequeña** para gestionarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que el usuario puede registrar páginas leídas en libros, episodios vistos en series y porcentaje completado en videojuegos, así como comprobar que dicha información aparece correctamente en su perfil.

#### Tamaño
La historia se considera de **tamaño grande** porque requiere implementar distintos mecanismos de seguimiento en función del tipo de obra. Cada categoría (libros, series y videojuegos) necesita almacenar y validar datos diferentes, además de mostrar el progreso de forma coherente en el perfil del usuario. Esta adaptación a múltiples tipos de contenido incrementa la complejidad de la lógica de negocio y de la gestión de los datos.

#### Prioridad
La historia tiene **prioridad media** porque mejora significativamente la experiencia de seguimiento y organización de las obras consumidas por el usuario. Sin embargo, no resulta esencial para las funcionalidades básicas de la plataforma, como consultar obras, valorarlas o crear listas. Aunque aporta una mejora importante en la gestión personal del contenido, su ausencia no impide el uso principal del sistema.

---

### Historia 1.9

**Como usuario, quiero marcar una obra como abandonada para reflejar que no deseo continuarla.**

#### Criterios de aceptación

- Puedo establecer el estado "Abandonado".
- El estado se muestra en mi perfil.
- Puedo cambiar posteriormente a otro estado.
- La obra permanece registrada en mi historial.

#### Criterio INVEST
- **I**: Esta historia de usuario es **independiente**, ya que añadir el estado "Abandonado" puede implementarse como una extensión de la gestión de estados de las obras sin afectar a otras funcionalidades del sistema.
- **N**: La historia es **negociable**, puesto que aspectos como el nombre del estado, su representación visual o la forma en que aparece en el perfil e historial pueden acordarse con el cliente.
- **V**: Aporta **valor** directo al usuario porque le permite reflejar con mayor precisión su relación con una obra, distinguiendo aquellas que ha decidido no continuar de aquellas que todavía tiene pendientes o completadas.
- **E**: El esfuerzo puede **estimarse** fácilmente, ya que los criterios de aceptación determinan claramente las funcionalidades necesarias: añadir un nuevo estado, mostrarlo en el perfil, permitir su modificación y conservar la obra en el historial.
- **S**: La historia se centra en una única funcionalidad muy concreta: incorporar y gestionar el estado "Abandonado" para una obra. Su alcance es reducido y requiere pocos cambios en la lógica existente, por lo que es lo suficientemente **pequeña**.
- **T**: La historia puede **probarse** verificando que el usuario puede marcar una obra como abandonada, que el estado aparece correctamente en su perfil, que puede cambiarse posteriormente y que la obra sigue figurando en su historial.

#### Tamaño
La historia se considera de **tamaño muy pequeño** porque únicamente añade un nuevo estado dentro de una funcionalidad ya existente de gestión de estados. No requiere nuevas estructuras complejas ni procesos adicionales, sino pequeñas modificaciones en el almacenamiento y visualización de la información.

#### Prioridad
La historia tiene **prioridad media** porque mejora la capacidad de seguimiento personal del usuario y le permite representar situaciones habituales de consumo de contenido. Sin embargo, no es una funcionalidad esencial para el funcionamiento básico de la plataforma, ya que los usuarios pueden seguir organizando, valorando y consultando obras sin disponer específicamente de este estado.

---

### Historia 1.10

**Como usuario, quiero consultar estadísticas de mi actividad para conocer mis hábitos de consumo cultural.**

#### Criterios de aceptación

- Puedo ver el número de películas vistas.
- Puedo ver el número de libros leídos.
- Puedo consultar mis géneros favoritos, que son los tres géneros con más obras marcadas como vistas, leídas o completadas.
- Puedo filtrar estadísticas por periodo temporal: última semana, último mes, último año o todo el tiempo.

#### Criterio INVEST
- **I**: Esta historia de usuario es **independiente**, ya que la consulta de estadísticas puede desarrollarse de forma autónoma utilizando información ya registrada por el usuario en la plataforma, sin depender directamente de otras funcionalidades concretas para aportar valor.
- **N**: La historia es **negociable**, puesto que los indicadores mostrados, el formato de presentación, los gráficos utilizados o los filtros temporales disponibles pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al usuario porque le permite conocer y analizar sus hábitos de consumo cultural, obteniendo información resumida sobre su actividad y sus preferencias dentro de la plataforma.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican las estadísticas mínimas que deben mostrarse y la posibilidad de filtrarlas por diferentes periodos temporales.
- **S**: La historia es **grande, pero abordable en un sprint**. Se centra en una única funcionalidad de negocio, la visualización de estadísticas personales, y todos los datos que procesa persiguen el mismo objetivo. Si en la planificación se viera que no cabe, se dividiría en "contadores por tipo de obra" y "géneros favoritos y filtro por periodo".
- **T**: La historia puede **probarse** verificando que el usuario puede consultar el número de películas vistas, el número de libros leídos, sus géneros favoritos y que las estadísticas pueden filtrarse correctamente por periodos temporales.

#### Tamaño
La historia se considera de **tamaño grande** porque requiere recopilar, procesar y agregar información procedente de diferentes áreas de la plataforma. Además, es necesario calcular métricas, identificar preferencias del usuario y aplicar filtros temporales sobre grandes conjuntos de datos. Esta lógica de análisis y presentación implica una complejidad superior a la de las operaciones básicas de consulta o modificación de información.

#### Prioridad
La historia tiene **prioridad baja** porque proporciona información complementaria sobre la actividad del usuario, pero no resulta necesaria para el funcionamiento principal de la plataforma. Los usuarios pueden gestionar obras, valorarlas, realizar reseñas y organizar contenido sin necesidad de consultar estadísticas. Aunque esta funcionalidad mejora la experiencia de uso y aporta información interesante sobre los hábitos culturales del usuario, su ausencia no afecta a las operaciones esenciales del sistema.

---

### Historia 1.11

**Como usuario, quiero exportar mis datos personales para conservar una copia de mi actividad.**

#### Criterios de aceptación

- Puedo exportar listas.
- Puedo exportar valoraciones.
- Puedo exportar reseñas.
- El archivo se descarga correctamente.

#### Criterio INVEST

- **I**: Esta historia de usuario es **independiente**, ya que la exportación de datos puede desarrollarse como una funcionalidad autónoma utilizando la información previamente almacenada en la plataforma. Aunque necesita acceder a los datos del usuario, no depende directamente de otras funcionalidades para aportar valor.
- **N**: La historia es **negociable**, puesto que el formato del archivo exportado, la organización de la información, la posibilidad de seleccionar qué datos descargar o el procedimiento de exportación pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al usuario porque le permite conservar una copia de su actividad en la plataforma, incluyendo sus listas, valoraciones y reseñas. Además, facilita la consulta de esta información fuera del sistema y proporciona un mayor control sobre sus datos personales.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican los tipos de información que deben exportarse y la necesidad de generar un archivo descargable. Esto permite identificar las tareas necesarias para recuperar, organizar y preparar los datos para su descarga.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la exportación de los datos personales del usuario. Aunque incluye diferentes tipos de información, todos forman parte de un mismo proceso de generación y descarga de archivos, por lo que es lo suficientemente **pequeña** como para abordarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que el usuario puede exportar correctamente sus listas, valoraciones y reseñas, que el archivo generado contiene la información correspondiente y que la descarga se completa sin errores.

#### Tamaño

La historia se considera de **tamaño mediano** porque requiere recuperar y organizar diferentes tipos de información almacenada en la plataforma, generar un archivo con una estructura adecuada y permitir su descarga. Además, es necesario garantizar que los datos exportados pertenecen al usuario correspondiente y que el archivo contiene la información completa. Aunque implica trabajar con varias entidades y desarrollar un mecanismo de exportación, su complejidad es moderada porque no requiere implementar nuevas operaciones de gestión de contenido ni realizar cálculos avanzados.

#### Prioridad

La historia tiene **prioridad baja** porque ofrece una funcionalidad complementaria que permite al usuario conservar una copia de su información, pero no resulta imprescindible para el funcionamiento principal de la plataforma. Los usuarios pueden consultar y gestionar sus listas, valoraciones y reseñas directamente desde el sistema sin necesidad de exportarlas. Aunque esta funcionalidad mejora el control sobre los datos personales y facilita su conservación fuera de la plataforma, su ausencia no impide realizar las operaciones esenciales del sistema. Esta prioridad se refiere a su planificación dentro del producto y no elimina las posibles obligaciones legales relacionadas con el acceso y la portabilidad de los datos personales.

---

### Historia 1.12

**Como usuario, quiero que mis valoraciones estén asociadas a mi cuenta para identificarlas como propias.**

#### Criterios de aceptación

- Cada valoración pertenece a un usuario concreto.
- Solo puedo modificar mis propias valoraciones.
- La valoración aparece en mi perfil.
- La valoración aparece en la ficha de la obra correspondiente.

#### Criterio INVEST

- **I**: Esta historia de usuario es **independiente**, ya que la asociación de valoraciones a las cuentas de usuario puede desarrollarse como una funcionalidad específica dentro del sistema de valoraciones. Aunque requiere que existan usuarios y obras registrados en la plataforma, no depende directamente de otras funcionalidades para aportar valor.
- **N**: La historia es **negociable**, puesto que la forma de mostrar las valoraciones en el perfil y en las fichas de las obras, así como los mecanismos utilizados para identificar al usuario propietario, pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al usuario porque permite identificar sus valoraciones como propias, consultar su actividad desde el perfil y garantizar que otros usuarios no puedan modificar sus opiniones. Además, facilita la identificación de las valoraciones dentro de las fichas de las obras y mejora la organización de la información en la plataforma.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican la necesidad de asociar cada valoración a un usuario, restringir su modificación al propietario y mostrarla tanto en el perfil como en la ficha de la obra correspondiente. Esto permite identificar las tareas necesarias para implementar y verificar la funcionalidad.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la asociación de las valoraciones a las cuentas de usuario. Aunque incluye aspectos relacionados con la identificación, los permisos de modificación y la visualización de las valoraciones, todos ellos forman parte del mismo objetivo funcional, por lo que es lo suficientemente **pequeña** como para tratarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que cada valoración queda asociada correctamente al usuario que la realiza, que únicamente su propietario puede modificarla y que aparece tanto en su perfil como en la ficha de la obra correspondiente.

#### Tamaño

La historia se considera de **tamaño mediano** porque requiere establecer y gestionar la relación entre las valoraciones y las cuentas de usuario, implementar comprobaciones de permisos para impedir modificaciones no autorizadas y garantizar que las valoraciones se muestran correctamente en diferentes secciones de la plataforma. Aunque implica trabajar con varias entidades y adaptar los mecanismos de consulta y modificación de valoraciones, su complejidad es moderada porque aprovecha funcionalidades de autenticación y gestión de valoraciones ya existentes.

#### Prioridad

La historia tiene **prioridad alta** porque garantiza la correcta identificación y protección de las valoraciones realizadas por los usuarios. Asociar cada valoración a una cuenta concreta resulta fundamental para mantener la integridad de la información, impedir que otros usuarios modifiquen opiniones ajenas y permitir que cada persona consulte sus propias valoraciones. Además, esta asociación facilita el funcionamiento de otras funcionalidades relacionadas con los perfiles y la actividad personal. Su ausencia afectaría directamente a la seguridad, la organización y la fiabilidad del sistema de valoraciones.

---

### Historia 1.13

**Como usuario, quiero que mis reseñas estén asociadas a mi cuenta para identificarlas como propias.**

#### Criterios de aceptación

- Cada reseña pertenece a un usuario concreto.
- Solo puedo modificar mis propias reseñas.
- La reseña aparece en mi perfil.
- La reseña aparece en la ficha de la obra correspondiente.

#### Criterio INVEST

- **I**: Esta historia de usuario es **independiente**, ya que la asociación de reseñas a las cuentas de usuario puede desarrollarse como una funcionalidad específica dentro del sistema de reseñas. Aunque requiere que existan usuarios y obras registrados en la plataforma, no depende directamente de otras funcionalidades para aportar valor.
- **N**: La historia es **negociable**, puesto que la forma de mostrar las reseñas en el perfil y en las fichas de las obras, así como los mecanismos utilizados para identificar al usuario propietario, pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al usuario porque permite identificar sus reseñas como propias, consultar sus opiniones desde el perfil y garantizar que otros usuarios no puedan modificar su contenido. Además, facilita la identificación de los autores de las reseñas dentro de las fichas de las obras y contribuye a mejorar la confianza y la transparencia de la información compartida en la plataforma.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican la necesidad de asociar cada reseña a un usuario, restringir su modificación al propietario y mostrarla tanto en el perfil como en la ficha de la obra correspondiente. Esto permite identificar las tareas necesarias para implementar y verificar la funcionalidad.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la asociación de las reseñas a las cuentas de usuario. Aunque incluye aspectos relacionados con la identificación, los permisos de modificación y la visualización de las reseñas, todos ellos forman parte del mismo objetivo funcional, por lo que es lo suficientemente **pequeña** como para tratarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que cada reseña queda asociada correctamente al usuario que la publica, que únicamente su propietario puede modificarla y que aparece tanto en su perfil como en la ficha de la obra correspondiente.

#### Tamaño

La historia se considera de **tamaño mediano** porque requiere establecer y gestionar la relación entre las reseñas y las cuentas de usuario, implementar comprobaciones de permisos para impedir modificaciones no autorizadas y garantizar que las reseñas se muestran correctamente en diferentes secciones de la plataforma. Aunque implica trabajar con varias entidades y adaptar los mecanismos de consulta y modificación de reseñas, su complejidad es moderada porque aprovecha funcionalidades de autenticación y gestión de reseñas ya existentes.

#### Prioridad

La historia tiene **prioridad alta** porque garantiza la correcta identificación y protección de las reseñas publicadas por los usuarios. Asociar cada reseña a una cuenta concreta resulta fundamental para mantener la integridad de la información, impedir que otros usuarios modifiquen opiniones ajenas y permitir que cada persona consulte sus propias reseñas. Además, esta asociación facilita el funcionamiento de otras funcionalidades relacionadas con los perfiles y la actividad personal. Su ausencia afectaría directamente a la seguridad, la organización y la fiabilidad del sistema de reseñas.


## 2. Descubrir contenido

### Historia 2.1

**Como usuario, quiero conocer en qué plataformas está disponible una obra para acceder a ella fácilmente.**

#### Criterios de aceptación

- La información de disponibilidad aparece en la ficha técnica de las películas y series.
- El usuario puede seleccionar su país desde la página de configuración.
- España se establece como país predeterminado.
- El país seleccionado se guarda y se mantiene entre sesiones.
- La información de disponibilidad se adapta al país configurado por el usuario.
- Se muestran las plataformas de streaming y las tiendas digitales cuando existe información disponible.
- Se diferencia entre las opciones de suscripción, alquiler y compra.
- Se informa al usuario cuando no existen datos de disponibilidad para el país seleccionado.
- La información de disponibilidad se consulta directamente a la API de TMDB al acceder a la ficha técnica, evitando almacenar datos desactualizados en la base de datos.


#### Criterio INVEST

- **I**: Esta historia de usuario es **independiente**, ya que la consulta de disponibilidad de las obras puede desarrollarse como una funcionalidad autónoma utilizando la información de las plataformas de distribución. Aunque requiere acceder a las obras registradas y obtener datos de disponibilidad de fuentes externas, no depende directamente de otras funcionalidades de la plataforma para aportar valor.
- **N**: La historia es **negociable**, puesto que las plataformas mostradas, el formato de presentación de la disponibilidad, las fuentes de información utilizadas o la frecuencia de actualización pueden ajustarse según las necesidades del cliente, siempre que se respeten los requisitos establecidos en los criterios de aceptación.
- **V**: Aporta **valor** al usuario porque le permite conocer dónde puede acceder a una obra sin necesidad de buscar esta información en diferentes servicios. Además, al adaptar la disponibilidad al país configurado, facilita la identificación de plataformas y tiendas digitales accesibles desde su ubicación, mejorando la experiencia de consulta y el acceso al contenido cultural.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican la necesidad de mostrar la disponibilidad en la ficha técnica, adaptar los resultados al país del usuario, incluir plataformas de streaming y tiendas digitales y actualizar la información diariamente. Esto permite identificar las tareas necesarias para obtener, procesar, almacenar y presentar los datos.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la consulta de disponibilidad de las obras en diferentes plataformas. Aunque requiere integrar fuentes externas, gestionar información geográfica y establecer mecanismos de actualización periódica, todos estos procesos persiguen el mismo objetivo funcional. Sin embargo, debido a su complejidad, podría dividirse en historias más **pequeñas** relacionadas con la obtención de datos, la adaptación por país y la actualización automática.
- **T**: La historia puede **probarse** verificando que la disponibilidad aparece correctamente en la ficha técnica de cada obra, que las plataformas mostradas corresponden al país configurado por el usuario, que se incluyen servicios de streaming y tiendas digitales cuando existen datos disponibles y que la información se actualiza al menos una vez al día.

#### Tamaño

La historia se considera de **tamaño grande** porque requiere integrar información procedente de servicios externos, gestionar la disponibilidad de las obras según diferentes países y desarrollar mecanismos de actualización automática de los datos. Además, es necesario relacionar correctamente las obras registradas en la plataforma con los catálogos de los proveedores externos y garantizar que la información mostrada sea coherente y esté actualizada. La dependencia de fuentes externas, el tratamiento de datos geográficos y la automatización de las actualizaciones aumentan considerablemente la complejidad de su implementación.

#### Prioridad

La historia tiene **prioridad media** porque mejora significativamente la utilidad de la plataforma al permitir que los usuarios conozcan dónde pueden acceder a las obras que consultan. Esta funcionalidad facilita el acceso al contenido cultural y proporciona información práctica que complementa las fichas técnicas. Sin embargo, no resulta imprescindible para las operaciones principales del sistema, como buscar obras, valorarlas, publicar reseñas o gestionar listas personales. Aunque su incorporación aporta un valor importante a la experiencia del usuario, la plataforma puede funcionar correctamente sin disponer inicialmente de esta información.

---

### Historia 2.2

**Como usuario, quiero disponer de un buscador unificado para encontrar obras rápidamente.**

#### Criterios de aceptación

- El buscador admite búsquedas por título.
- Los resultados se ordenan primero por parecido del título con lo escrito y después por popularidad. Por ejemplo, al buscar "dune" aparecen antes los títulos que contienen "dune" que otros solo parecidos, y un texto sin ninguna coincidencia devuelve un mensaje de "sin resultados" en lugar de obras al azar.
- El buscador permite acceder a creadores, usuarios y listas públicas.
- El buscador permite acceder a las fichas técnicas.
- Los resultados aparecen agrupados por tipo.

#### Criterio INVEST

- **I**: Esta historia de usuario es **independiente**, ya que el buscador unificado puede desarrollarse como una funcionalidad autónoma utilizando la información de las obras registradas en la plataforma. Aunque requiere acceder al catálogo de obras y a sus fichas técnicas, no depende directamente de otras funcionalidades para aportar valor al usuario.
- **N**: La historia es **negociable**, puesto que el diseño del buscador, los criterios utilizados para ordenar los resultados, la forma de agrupar las obras o los mecanismos empleados para determinar su relevancia pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al usuario porque le permite localizar rápidamente obras de diferentes tipos desde un único punto de búsqueda, evitando tener que consultar secciones independientes. Además, la agrupación de resultados por tipo facilita la navegación por el catálogo y el acceso directo a las fichas técnicas, mejorando la experiencia de búsqueda y consulta de contenido cultural.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican la necesidad de permitir búsquedas por título, mostrar resultados relevantes, agrupar las obras por tipo y facilitar el acceso a sus fichas técnicas. Esto permite identificar las tareas necesarias para implementar la lógica de búsqueda, organizar los resultados y desarrollar su presentación en la interfaz.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la búsqueda unificada de obras dentro de la plataforma. Aunque incluye diferentes aspectos relacionados con la consulta, clasificación y presentación de resultados, todos ellos persiguen el mismo objetivo funcional, por lo que es lo suficientemente **pequeña** como para tratarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que el usuario puede buscar obras introduciendo su título, que los resultados mostrados corresponden con los términos de búsqueda, que aparecen agrupados correctamente según su tipo y que es posible acceder a la ficha técnica de cada obra desde los resultados obtenidos.

#### Tamaño

La historia se considera de **tamaño mediano** porque requiere implementar un mecanismo de búsqueda capaz de consultar diferentes tipos de obras, identificar resultados relevantes y organizarlos según su categoría. Además, es necesario desarrollar una interfaz que presente los resultados de forma clara y permita acceder directamente a las fichas técnicas correspondientes. Aunque implica trabajar con distintas categorías de contenido y establecer criterios de búsqueda y clasificación, su complejidad es moderada porque utiliza la información de las obras ya almacenadas en la plataforma y no requiere integrar servicios externos.

#### Prioridad

La historia tiene **prioridad alta** porque constituye una funcionalidad fundamental para facilitar el acceso al catálogo de obras de la plataforma. Un buscador unificado permite que los usuarios encuentren rápidamente el contenido que desean consultar, valorar, reseñar o añadir a sus listas personales. Además, mejora la navegación y favorece el uso de otras funcionalidades principales del sistema. Su ausencia dificultaría considerablemente la localización de obras y reduciría la utilidad general de la plataforma, por lo que resulta importante incorporarla desde las primeras etapas de desarrollo.

---

### Historia 2.3

**Como usuario, quiero filtrar los resultados de búsqueda por tipo de obra para encontrar contenido más fácilmente.**

#### Criterios de aceptación

- Existen filtros para libros.
- Existen filtros para películas.
- Existen filtros para series.
- Existen filtros para videojuegos.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta una dependencia funcional del buscador unificado, ya que los filtros se aplican sobre los resultados de búsqueda. Sin embargo, la lógica de filtrado puede desarrollarse y probarse de forma **independiente** una vez disponible el mecanismo de búsqueda, sin depender de otras funcionalidades adicionales de la plataforma.
- **N**: La historia es **negociable**, puesto que el diseño de los filtros, su ubicación en la interfaz, la posibilidad de seleccionar varios tipos de obra simultáneamente o la forma de actualizar los resultados pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al usuario porque le permite limitar los resultados de búsqueda a los tipos de obras que realmente le interesan, evitando consultar contenido de otras categorías. Además, facilita la localización de libros, películas, series, videojuegos, mejorando la precisión de las búsquedas y reduciendo el tiempo necesario para encontrar una obra concreta.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican los tipos de obras para los que deben existir filtros. Esto permite identificar las tareas necesarias para incorporar las opciones de filtrado en la interfaz, aplicar las condiciones correspondientes a las búsquedas y mostrar únicamente los resultados que cumplen los criterios seleccionados.
- **S**: La historia se centra en una única funcionalidad de negocio, que es el filtrado de resultados de búsqueda según el tipo de obra. Aunque contempla diferentes categorías de contenido, todas utilizan el mismo mecanismo de filtrado, por lo que es lo suficientemente **pequeña** como para desarrollarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que existen filtros para libros, películas, series, videojuegos, que al seleccionar cada uno de ellos se muestran únicamente obras del tipo correspondiente y que los resultados se actualizan correctamente según el filtro aplicado.

#### Tamaño

La historia se considera de **tamaño pequeño** porque requiere incorporar opciones de filtrado sobre un buscador previamente desarrollado, utilizando los tipos de obras ya definidos en la plataforma. Su implementación consiste principalmente en añadir los controles correspondientes en la interfaz y aplicar condiciones sobre los resultados de búsqueda. Aunque es necesario comprobar que cada filtro funciona correctamente y que los resultados pertenecen a la categoría seleccionada, no requiere desarrollar nuevos mecanismos de búsqueda ni realizar operaciones complejas sobre la información almacenada.

#### Prioridad

La historia tiene **prioridad media** porque mejora la experiencia de búsqueda al permitir que los usuarios encuentren contenido de una categoría concreta de manera más rápida y precisa. Esta funcionalidad resulta especialmente útil en una plataforma que reúne diferentes tipos de obras culturales, ya que evita mostrar resultados que no se ajustan a los intereses del usuario. Sin embargo, el buscador unificado puede seguir funcionando sin filtros, permitiendo localizar obras mediante su título. Por ello, aunque aporta una mejora importante a la navegación y la usabilidad, no resulta tan esencial como la funcionalidad básica de búsqueda.

---

### Historia 2.4

**Como usuario, quiero descubrir obras similares a una que me gusta para ampliar mis opciones de consumo.**

#### Criterios de aceptación

- La ficha muestra obras relacionadas.
- Las recomendaciones siguen criterios de similitud: dos obras son similares si comparten géneros y creadores (autor, director o estudio), y se ordenan por el número de coincidencias.
- Puedo acceder a las fichas de las obras sugeridas.
- Se muestran al menos cinco recomendaciones.

#### Criterio INVEST

- **I**: Esta historia de usuario es **independiente**, ya que la recomendación de obras similares puede desarrollarse como una funcionalidad autónoma utilizando las características de las obras registradas en la plataforma. Aunque requiere acceder a la información del catálogo y a las fichas técnicas, no depende directamente del sistema de recomendaciones personalizadas ni de otras funcionalidades relacionadas con la actividad del usuario para aportar valor.
- **N**: La historia es **negociable**, puesto que los criterios utilizados para determinar la similitud entre obras, el peso asignado a características como el género, el autor o el tipo de contenido, así como el formato de presentación de las recomendaciones, pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al usuario porque le permite descubrir nuevas obras relacionadas con aquellas que ya conoce o que le interesan, facilitando la exploración del catálogo. Además, ofrece alternativas de consumo cultural basadas en características compartidas entre las obras, ampliando las opciones disponibles y mejorando la experiencia de navegación dentro de la plataforma.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican la necesidad de mostrar obras relacionadas en las fichas técnicas, aplicar criterios de similitud, permitir el acceso a las obras sugeridas y presentar al menos cinco recomendaciones. Esto permite identificar las tareas necesarias para desarrollar la lógica de comparación, seleccionar las obras relacionadas y mostrar los resultados en la interfaz.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la recomendación de obras similares a partir de las características de una obra concreta. Aunque requiere implementar mecanismos de comparación y selección de resultados, todos ellos persiguen el mismo objetivo funcional, por lo que es lo suficientemente **pequeña** como para abordarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que las fichas técnicas muestran obras relacionadas, que las recomendaciones cumplen los criterios de similitud establecidos, que el usuario puede acceder correctamente a las fichas de las obras sugeridas y que se presentan al menos cinco recomendaciones.

#### Tamaño

La historia se considera de **tamaño mediano** porque requiere desarrollar un mecanismo que permita comparar las características de las obras registradas en la plataforma e identificar aquellas que presentan mayores similitudes. Además, es necesario establecer criterios para ordenar las recomendaciones, seleccionar al menos cinco resultados y mostrarlos en las fichas técnicas con enlaces a las obras correspondientes. Aunque implica implementar una lógica de comparación y clasificación, su complejidad es moderada porque puede utilizar información ya almacenada en el catálogo, como los géneros, los autores y los tipos de obra, sin necesidad de analizar la actividad personal de los usuarios ni integrar servicios externos.

#### Prioridad

La historia tiene **prioridad media** porque mejora la experiencia de navegación y descubrimiento de contenido al permitir que los usuarios encuentren obras relacionadas con aquellas que les interesan. Esta funcionalidad favorece la exploración del catálogo y facilita el acceso a nuevas opciones de consumo cultural sin necesidad de realizar búsquedas adicionales. Sin embargo, no resulta imprescindible para las operaciones principales de la plataforma, como buscar obras, consultar sus fichas técnicas, publicar reseñas o gestionar listas personales. Aunque aporta un valor significativo a la experiencia del usuario, su ausencia no impide utilizar las funcionalidades esenciales del sistema.

---

### Historia 2.5

**Como usuario, quiero recibir recomendaciones basadas en mis valoraciones para descubrir contenido afín a mis gustos.**

#### Criterios de aceptación

#### Criterios de aceptación

- Se consideran las valoraciones realizadas por el usuario, dando mayor relevancia a las obras mejor valoradas.
- Se consideran las obras marcadas como favoritas.
- Se identifican los géneros preferidos del usuario a partir de sus valoraciones y obras favoritas.
- Se tienen en cuenta las valoraciones negativas para reducir la afinidad con determinados géneros.
- Se recomiendan obras tanto del catálogo interno como de las APIs externas.
- Las recomendaciones se ordenan según su afinidad con las preferencias del usuario.
- No se recomiendan obras que el usuario ya ha valorado, marcado como favoritas, comenzado, completado o abandonado.
- Se evita mostrar obras duplicadas entre las recomendaciones.
- Únicamente se muestran recomendaciones de obras que disponen de portada.
- Se muestran un máximo de 12 recomendaciones.
- Las recomendaciones se recalculan al volver a consultar la página principal, teniendo en cuenta la nueva actividad relevante del usuario.
- Las recomendaciones son accesibles desde la sección General de la página principal.
- Si alguna API externa falla, se mantienen las recomendaciones obtenidas del catálogo interno y de las demás APIs.


#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que necesita utilizar las valoraciones y preferencias registradas por los usuarios para generar recomendaciones personalizadas. Sin embargo, el sistema de recomendaciones puede desarrollarse como un módulo **independiente** que procese esta información sin depender directamente de otras funcionalidades de la plataforma para aportar valor.
- **N**: La historia es **negociable**, puesto que los algoritmos utilizados para generar las recomendaciones, el peso asignado a las valoraciones y los géneros favoritos, la cantidad de obras recomendadas o el formato de presentación pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al usuario porque le permite descubrir obras que se ajustan a sus intereses y preferencias personales, utilizando su actividad previa como referencia. Además, facilita la exploración del catálogo, reduce el tiempo dedicado a buscar contenido y mejora la experiencia de uso mediante sugerencias adaptadas a sus gustos culturales.
- **E**: El esfuerzo puede **estimarse** a partir de los criterios de aceptación, que especifican la necesidad de considerar las valoraciones y los géneros favoritos, recalcular las recomendaciones cuando se registra nueva actividad relevante y mostrarlas en la página principal. Aunque el esfuerzo concreto dependerá del algoritmo seleccionado, estos requisitos permiten identificar las principales tareas de procesamiento de información, generación de recomendaciones y actualización de resultados.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la generación de recomendaciones personalizadas para el usuario. Sin embargo, incluye diferentes procesos relacionados con el análisis de preferencias, el cálculo de recomendaciones, su actualización y su presentación en la página principal. Debido a esta complejidad, podría dividirse en historias más **pequeñas** para facilitar su desarrollo y seguimiento dentro de un sprint.
- **T**: La historia puede **probarse** verificando que las recomendaciones tienen en cuenta las valoraciones realizadas por el usuario y sus géneros favoritos, que se recalculan correctamente cuando se registra nueva actividad relevante y que pueden consultarse desde la página principal. También pueden utilizarse perfiles con preferencias conocidas para comprobar que las recomendaciones generadas son coherentes con los gustos registrados.

#### Tamaño

La historia se considera de **tamaño grande** porque requiere desarrollar un mecanismo de recomendación capaz de analizar las valoraciones y preferencias de los usuarios para identificar obras afines a sus gustos. Además, es necesario establecer criterios para calcular la relevancia de las recomendaciones, actualizar los resultados cuando se produzca nueva actividad y presentarlos de forma adecuada en la página principal. La combinación de procesamiento de datos, personalización de resultados y actualización dinámica introduce una complejidad considerable, especialmente si se busca garantizar que las recomendaciones sean relevantes para diferentes perfiles de usuario.

#### Prioridad

La historia tiene **prioridad media** porque aporta un valor importante a la experiencia del usuario al facilitar el descubrimiento de nuevas obras adaptadas a sus preferencias. Esta funcionalidad favorece la exploración del catálogo, fomenta la interacción con la plataforma y permite aprovechar la información generada mediante las valoraciones. Sin embargo, no resulta imprescindible para las operaciones principales del sistema, como buscar obras, consultar sus fichas técnicas, publicar reseñas o gestionar listas personales. Aunque las recomendaciones personalizadas constituyen una mejora significativa de la experiencia de uso, la plataforma puede funcionar correctamente sin disponer inicialmente de ellas.

---

### Historia 2.6

**Como usuario, quiero consultar las listas públicas de otros usuarios para encontrar nuevas recomendaciones.**

#### Criterios de aceptación

- Puedo acceder a listas públicas.
- Puedo abrir las fichas de las obras que contienen.
- Puedo ver quién creó la lista.
- Las listas muestran una descripción.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere que existan listas creadas por otros usuarios y que estas tengan configurada su visibilidad como pública. Sin embargo, la consulta de listas públicas puede desarrollarse de forma **independiente** utilizando la información ya almacenada en la plataforma, sin depender directamente de otras funcionalidades adicionales para aportar valor.
- **N**: La historia es **negociable**, puesto que la forma de presentar las listas públicas, los mecanismos para acceder a ellas, la información mostrada sobre sus creadores o el diseño de las descripciones pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al usuario porque le permite descubrir nuevas obras a través de las selecciones realizadas por otros miembros de la plataforma. Además, facilita la exploración de contenido cultural organizado según diferentes intereses y preferencias, fomenta la interacción entre usuarios y proporciona una nueva forma de encontrar recomendaciones sin depender exclusivamente del buscador o de los sistemas de recomendación automática.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican la necesidad de permitir el acceso a listas públicas, mostrar su creador y descripción y facilitar la navegación hacia las fichas de las obras incluidas. Esto permite identificar las tareas necesarias para recuperar las listas, comprobar su visibilidad, presentar su contenido y establecer los enlaces correspondientes.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la consulta de listas públicas creadas por otros usuarios. Aunque incluye diferentes aspectos relacionados con la visualización de información y la navegación entre listas y obras, todos ellos persiguen el mismo objetivo funcional, por lo que es lo suficientemente **pequeña** como para tratarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que el usuario puede acceder a las listas configuradas como públicas, que las listas privadas no aparecen entre los resultados accesibles, que se muestra correctamente la identidad de su creador y su descripción y que es posible abrir las fichas técnicas de las obras incluidas en cada lista.

#### Tamaño

La historia se considera de **tamaño mediano** porque requiere implementar mecanismos de consulta de listas creadas por otros usuarios, comprobar su configuración de privacidad y presentar la información correspondiente a su contenido, creador y descripción. Además, es necesario establecer la navegación entre las listas y las fichas técnicas de las obras que contienen. Aunque implica trabajar con diferentes entidades y garantizar que únicamente se muestran las listas públicas, su complejidad es moderada porque aprovecha las funcionalidades de gestión de listas, usuarios y obras ya existentes en la plataforma.

#### Prioridad

La historia tiene **prioridad media** porque mejora la experiencia de descubrimiento de contenido al permitir que los usuarios consulten las listas públicas creadas por otros miembros de la plataforma. Esta funcionalidad fomenta la participación de la comunidad, facilita el intercambio indirecto de recomendaciones y amplía las posibilidades de exploración del catálogo. Sin embargo, no resulta imprescindible para las operaciones principales del sistema, como buscar obras, valorarlas, publicar reseñas o gestionar listas personales. Aunque aporta un valor importante al componente social de la plataforma, su ausencia no impide utilizar las funcionalidades esenciales del sistema.

---

### Historia 2.7

**Como usuario, quiero consultar las tendencias del momento para descubrir contenido popular.**

#### Criterios de aceptación

- Existe una sección de tendencias.
- Las tendencias están separadas por tipo de obra.
- Puedo acceder a la ficha técnica desde la tendencia.
- Las tendencias se actualizan al menos una vez cada 24 horas.
- Se considera como "tendencia" a la obra de cada tipo que tenga más valoraciones en la aplicación. En caso de que haya dos obras con el mismo número de valoraciones, se considerará el número de reseñas. Como último desempate, se considerará el número de comentarios. 

#### Criterio INVEST

- **I**: Esta historia de usuario es **independiente**, ya que la consulta de tendencias puede desarrollarse como una funcionalidad autónoma utilizando la información de las obras y su actividad registrada en la plataforma. Aunque requiere acceder al catálogo y disponer de datos que permitan determinar la popularidad de las obras, no depende directamente de otras funcionalidades de descubrimiento de contenido para aportar valor.
- **N**: La historia es **negociable**, puesto que los criterios utilizados para determinar las tendencias, el número de obras mostradas, el formato de presentación o la forma de organizar los resultados por tipo de obra pueden ajustarse según las necesidades del cliente, siempre que se mantenga la actualización periódica establecida.
- **V**: Aporta **valor** al usuario porque le permite descubrir obras que están adquiriendo popularidad y conocer las tendencias actuales dentro de las diferentes categorías culturales. Además, facilita la exploración del catálogo sin necesidad de realizar búsquedas específicas, proporcionando una forma rápida de identificar contenido relevante y ampliando las posibilidades de descubrimiento de nuevas obras.
- **E**: El esfuerzo puede **estimarse** a partir de los criterios de aceptación, que especifican la necesidad de crear una sección de tendencias, separar los resultados por tipo de obra, permitir el acceso a las fichas técnicas y actualizar la información al menos una vez cada 24 horas. Aunque el esfuerzo concreto dependerá de los criterios de popularidad seleccionados, estos requisitos permiten identificar las tareas necesarias para calcular, organizar, actualizar y presentar las tendencias.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la consulta de tendencias de obras culturales. Aunque requiere calcular la popularidad de las obras, clasificar los resultados por categoría y establecer mecanismos de actualización periódica, todos estos procesos persiguen el mismo objetivo funcional. Por ello, puede abordarse como una única historia de usuario, aunque su implementación podría dividirse en tareas técnicas más **pequeñas**.
- **T**: La historia puede **probarse** verificando que existe una sección de tendencias accesible para el usuario, que las obras aparecen correctamente separadas según su tipo, que es posible acceder a sus fichas técnicas desde los resultados mostrados y que la información se actualiza al menos una vez cada 24 horas. También puede comprobarse que las tendencias reflejan correctamente los criterios de popularidad establecidos.

#### Tamaño

La historia se considera de **tamaño grande** porque requiere desarrollar un mecanismo capaz de analizar la actividad registrada en la plataforma para identificar las obras más populares y generar clasificaciones actualizadas. Además, es necesario establecer criterios de popularidad, organizar los resultados según el tipo de obra e implementar un proceso automático que actualice las tendencias al menos una vez cada 24 horas. La combinación de procesamiento de datos, cálculo de clasificaciones, actualización periódica y presentación de resultados introduce una complejidad superior a la de las funcionalidades básicas de consulta de información.

#### Prioridad

La historia tiene **prioridad media** porque mejora la experiencia de descubrimiento de contenido al permitir que los usuarios conozcan las obras más populares del momento. Esta funcionalidad facilita la exploración del catálogo, fomenta la interacción con diferentes tipos de contenido cultural y proporciona información relevante sobre las preferencias generales de la comunidad. Sin embargo, no resulta imprescindible para las operaciones principales de la plataforma, como buscar obras, consultar sus fichas técnicas, publicar reseñas o gestionar listas personales. Aunque aporta un valor significativo a la experiencia de navegación y descubrimiento, su ausencia no impide utilizar las funcionalidades esenciales del sistema.

---

### Historia 2.8

**Como usuario, quiero recibir sugerencias de obras durante una búsqueda para encontrarlas más rápidamente.**

#### Criterios de aceptación

- El buscador muestra sugerencias durante la escritura.
- Las sugerencias coinciden con títulos existentes.
- Puedo acceder directamente a una obra desde una sugerencia.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta una dependencia funcional del buscador unificado, ya que las sugerencias se generan a partir de los términos introducidos durante una búsqueda. Sin embargo, el mecanismo de autocompletado puede desarrollarse y probarse de forma **independiente** una vez disponible el buscador, sin depender directamente de otras funcionalidades adicionales de la plataforma.
- **N**: La historia es **negociable**, puesto que el número de sugerencias mostradas, los criterios utilizados para ordenarlas, el diseño de la lista desplegable o el momento en el que comienzan a aparecer las sugerencias pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al usuario porque le permite encontrar obras de forma más rápida y sencilla, reduciendo la necesidad de escribir títulos completos o realizar búsquedas adicionales. Además, facilita la identificación de obras existentes en el catálogo y permite acceder directamente a sus fichas técnicas, mejorando la experiencia de navegación y la eficiencia del proceso de búsqueda.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican la necesidad de mostrar sugerencias durante la escritura, garantizar que coincidan con títulos existentes y permitir el acceso directo a las obras correspondientes. Esto permite identificar las tareas necesarias para implementar la consulta dinámica de títulos, presentar las sugerencias y establecer la navegación hacia las fichas técnicas.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la generación de sugerencias automáticas durante la búsqueda de obras. Aunque incluye aspectos relacionados con la consulta de información, la actualización dinámica de resultados y la navegación, todos ellos persiguen el mismo objetivo funcional, por lo que es lo suficientemente **pequeña** como para tratarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que el buscador muestra sugerencias mientras el usuario introduce texto, que los títulos sugeridos corresponden a obras existentes en el catálogo y que al seleccionar una sugerencia se accede correctamente a la ficha técnica de la obra correspondiente. También puede comprobarse que las sugerencias se actualizan cuando cambia el texto introducido.

#### Tamaño

La historia se considera de **tamaño mediano** porque requiere implementar un mecanismo de consulta dinámica que permita recuperar títulos coincidentes mientras el usuario escribe, actualizar las sugerencias en tiempo real y presentarlas de forma adecuada en la interfaz. Además, es necesario gestionar la selección de sugerencias y permitir el acceso directo a las fichas técnicas correspondientes. Aunque aprovecha el buscador y el catálogo de obras ya existentes, la interacción dinámica entre la interfaz y el sistema de búsqueda introduce una complejidad moderada.

#### Prioridad

La historia tiene **prioridad media** porque mejora significativamente la experiencia de búsqueda al permitir que los usuarios encuentren obras de manera más rápida y cómoda. Esta funcionalidad reduce el tiempo necesario para localizar contenido, facilita la identificación de títulos y simplifica la navegación hacia las fichas técnicas. Sin embargo, no resulta imprescindible para el funcionamiento principal de la plataforma, ya que los usuarios pueden seguir utilizando el buscador unificado para encontrar obras mediante búsquedas completas. Aunque representa una mejora importante de la usabilidad, su ausencia no impide realizar las operaciones esenciales del sistema.


---

### Historia 2.9

**Como usuario, quiero que los resultados de búsqueda se ordenen según su relevancia y popularidad para encontrar las obras que busco más fácilmente.**

#### Criterios de aceptación

- Los resultados se ordenan automáticamente según su relevancia.
- Se tiene en cuenta la similitud entre el título de la obra y el texto introducido por el usuario.
- Se considera la popularidad de las obras obtenida de las APIs externas.
- Se considera la popularidad de las obras dentro de la plataforma a partir de las valoraciones, reseñas, favoritos, listas y estados de consumo.
- Se combinan los criterios de similitud y popularidad para establecer el orden de los resultados.
- Se favorecen las obras en español cuando no se ha seleccionado un idioma concreto.
- La popularidad interna se actualiza teniendo en cuenta las interacciones registradas en la plataforma.
- La ordenación se aplica tanto a las obras del catálogo interno como a las obtenidas de las APIs externas.

#### Criterio INVEST

- **I:** Esta historia de usuario presenta una dependencia funcional del buscador unificado, ya que la ordenación se aplica sobre los resultados obtenidos durante la búsqueda. Sin embargo, la lógica de clasificación puede desarrollarse y probarse de forma independiente una vez disponible el mecanismo de búsqueda.
- **N:** La historia es negociable, puesto que los criterios utilizados para calcular la relevancia, los pesos asignados a la similitud y a la popularidad, así como la preferencia lingüística, pueden ajustarse según las necesidades del cliente.
- **V:** Aporta valor al usuario porque permite encontrar las obras más relevantes con mayor facilidad, evitando tener que recorrer numerosos resultados que presentan menor relación con la búsqueda realizada. Además, mejora la experiencia de navegación y facilita el descubrimiento de contenido popular.
- **E:** El esfuerzo puede estimarse a partir de los criterios de aceptación, que permiten identificar las tareas necesarias para calcular la similitud de los títulos, obtener la popularidad interna y externa de las obras, combinar los diferentes criterios y ordenar los resultados.
- **S:** La historia se centra en una única funcionalidad de negocio, que es la ordenación de los resultados de búsqueda. Aunque utiliza diferentes fuentes de información y criterios de clasificación, todos ellos persiguen el mismo objetivo funcional.
- **T:** La historia puede probarse verificando que los resultados se ordenan según los criterios establecidos, que la similitud de los títulos y la popularidad influyen en su posición y que las nuevas interacciones registradas en la plataforma se tienen en cuenta en búsquedas posteriores.

#### Tamaño

La historia se considera de tamaño mediano porque requiere desarrollar un mecanismo de clasificación que combine la similitud de los títulos, la popularidad obtenida de diferentes APIs externas, la actividad registrada dentro de la plataforma y la preferencia lingüística. Además, es necesario normalizar los indicadores de popularidad procedentes de distintas fuentes y comprobar que la ordenación funciona correctamente para los diferentes tipos de obras. Aunque aprovecha el buscador previamente desarrollado, la combinación de estos criterios introduce una complejidad moderada.

#### Prioridad

La historia tiene prioridad alta porque mejora directamente la eficacia del buscador, una de las funcionalidades principales de la plataforma. Una ordenación adecuada permite localizar las obras deseadas con mayor rapidez, especialmente cuando existen numerosos resultados procedentes de diferentes fuentes. Además, facilita el acceso al contenido más relevante y mejora la experiencia general de búsqueda.

---

### Historia 2.10

**Como usuario, quiero filtrar las obras por idioma para encontrar contenido adaptado a mis preferencias lingüísticas.**

#### Criterios de aceptación

- El buscador dispone de un selector de idioma.
- El usuario puede seleccionar entre todos los idiomas, español e inglés.
- El filtro de idioma puede combinarse con el filtro por tipo de obra.
- Los libros se filtran según el idioma de la edición correspondiente.
- Los títulos y las descripciones de películas y series se muestran en el idioma seleccionado cuando la información está disponible.
- Las obras cuyo idioma se desconoce no se incluyen en los resultados filtrados por idioma, salvo las películas y series cuya información se consulta de forma localizada.
- Las sugerencias del buscador tienen en cuenta el idioma seleccionado.
- Los resultados se actualizan cuando el usuario modifica el filtro de idioma.

#### Criterio INVEST

- **I:** Esta historia de usuario presenta una dependencia funcional del buscador unificado, ya que el filtro se aplica sobre los resultados de búsqueda. Sin embargo, la lógica de filtrado y localización de contenido puede desarrollarse y probarse de forma independiente respecto a otras funcionalidades de la plataforma.
- **N:** La historia es negociable, puesto que los idiomas disponibles, el diseño del selector, el tratamiento de las obras cuyo idioma se desconoce y los criterios de localización pueden ajustarse según las necesidades del cliente.
- **V:** Aporta valor al usuario porque le permite encontrar contenido adaptado a sus preferencias lingüísticas, reduciendo la aparición de resultados que no se ajustan a sus necesidades y facilitando la consulta de información sobre las obras.
- **E:** El esfuerzo puede estimarse a partir de los criterios de aceptación, que permiten identificar las tareas necesarias para incorporar el selector de idioma, obtener y almacenar la información lingüística de las obras, adaptar las consultas a las APIs externas y actualizar los resultados y las sugerencias.
- **S:** La historia se centra en una única funcionalidad de negocio, que es la adaptación de los resultados de búsqueda al idioma seleccionado por el usuario. Aunque contempla diferentes tipos de obras y fuentes de información, todos ellos persiguen el mismo objetivo funcional.
- **T:** La historia puede probarse verificando que el selector permite elegir los idiomas disponibles, que los libros se filtran correctamente, que la información de películas y series se localiza cuando está disponible y que el filtro puede combinarse con el tipo de obra y aplicarse a las sugerencias del buscador.

#### Tamaño

La historia se considera de tamaño mediano porque requiere incorporar información sobre el idioma de las obras, adaptar las consultas realizadas a las APIs externas y establecer diferentes mecanismos de filtrado y localización según el tipo de contenido. Además, es necesario modificar la interfaz del buscador, integrar el filtro con las sugerencias automáticas y comprobar su compatibilidad con los filtros existentes.

#### Prioridad

La historia tiene prioridad media porque mejora la experiencia de búsqueda y facilita el acceso a contenido adaptado a las preferencias lingüísticas del usuario. Sin embargo, el buscador puede seguir funcionando sin este filtro, permitiendo localizar obras mediante su título y tipo. Por ello, aunque aporta una mejora importante a la usabilidad de la plataforma, no resulta imprescindible para su funcionamiento básico.

---

## 3. Fichas técnicas de creadores

### Historia 3.1

**Como usuario, quiero acceder a la ficha de un creador desde una obra para conocer más información sobre él.**

#### Criterios de aceptación

- El nombre del creador es un enlace.
- La ficha incluye una fotografía.
- La ficha incluye una biografía.
- La ficha muestra sus obras relacionadas.

#### Criterio INVEST

- **I**: Esta historia de usuario es **independiente**, ya que la consulta de fichas de creadores puede desarrollarse como una funcionalidad autónoma utilizando la información de los autores y creadores asociados a las obras registradas en la plataforma. Aunque requiere establecer una relación entre las obras y sus respectivos creadores, no depende directamente de otras funcionalidades adicionales para aportar valor al usuario.
- **N**: La historia es **negociable**, puesto que el diseño de la ficha del creador, la extensión de la biografía, el formato de presentación de la fotografía o la organización de las obras relacionadas pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al usuario porque le permite conocer más información sobre los creadores de las obras que consulta, incluyendo su trayectoria y otras producciones culturales. Además, facilita el descubrimiento de nuevas obras pertenecientes a un mismo creador y mejora la navegación entre contenidos relacionados, enriqueciendo la experiencia de exploración del catálogo.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican la necesidad de convertir el nombre del creador en un enlace, mostrar una fotografía y una biografía y presentar sus obras relacionadas. Esto permite identificar las tareas necesarias para gestionar la información de los creadores, establecer sus relaciones con las obras y desarrollar la interfaz de consulta correspondiente.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la consulta de información sobre los creadores de las obras. Aunque incluye diferentes elementos informativos y mecanismos de navegación, todos ellos persiguen el mismo objetivo funcional, por lo que es lo suficientemente **pequeña** como para tratarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que el nombre del creador aparece como un enlace en la ficha técnica de una obra, que al seleccionarlo se accede correctamente a su ficha, que esta contiene una fotografía y una biografía y que se muestran las obras relacionadas con dicho creador.

#### Tamaño

La historia se considera de **tamaño mediano** porque requiere desarrollar una nueva ficha de información para los creadores, gestionar sus datos personales y biográficos y establecer relaciones entre los creadores y las obras registradas en la plataforma. Además, es necesario incorporar enlaces desde las fichas técnicas de las obras y mostrar correctamente el conjunto de producciones asociadas a cada creador. Aunque implica trabajar con nuevas estructuras de información y desarrollar una interfaz específica, su complejidad es moderada porque utiliza principalmente operaciones de consulta y relaciones entre entidades, sin necesidad de implementar cálculos avanzados ni procesos de actualización automática.

#### Prioridad

La historia tiene **prioridad media** porque mejora la experiencia de navegación y descubrimiento de contenido al permitir que los usuarios consulten información adicional sobre los creadores de las obras. Esta funcionalidad facilita la exploración de otras producciones de un mismo autor y enriquece el contenido informativo de las fichas técnicas. Sin embargo, no resulta imprescindible para las operaciones principales de la plataforma, como buscar obras, valorarlas, publicar reseñas o gestionar listas personales. Aunque aporta un valor importante a la consulta y organización del catálogo cultural, su ausencia no impide utilizar las funcionalidades esenciales del sistema.

---

### Historia 3.2

**Como usuario, quiero consultar la filmografía o bibliografía completa de un creador para explorar toda su trayectoria.**

#### Criterios de aceptación

- Las obras están ordenadas por año.
- Se muestran las tres obras más relevantes.
- Existen enlaces a las fichas de cada obra.
- La información está agrupada por tipo de contenido.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta una dependencia funcional de la ficha del creador, ya que la filmografía o bibliografía se consulta a partir de la información asociada a cada creador. Sin embargo, la organización y presentación de sus obras puede desarrollarse de forma **independiente** utilizando las relaciones existentes entre creadores y obras, sin depender directamente de otras funcionalidades adicionales de la plataforma.
- **N**: La historia es **negociable**, puesto que los criterios utilizados para determinar las tres obras más relevantes, el orden de presentación de los resultados, la forma de agrupar los diferentes tipos de contenido o el diseño de la filmografía y bibliografía pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al usuario porque le permite explorar de forma organizada la trayectoria de un creador, conocer sus diferentes producciones culturales e identificar sus obras más destacadas. Además, facilita el descubrimiento de contenido relacionado con sus intereses y permite acceder directamente a las fichas técnicas de las obras, mejorando la experiencia de navegación y consulta del catálogo.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican la necesidad de ordenar las obras por año, destacar las tres más relevantes, proporcionar enlaces a sus fichas técnicas y agrupar la información según el tipo de contenido. Esto permite identificar las tareas necesarias para recuperar las obras asociadas a cada creador, aplicar criterios de ordenación y relevancia y presentar los resultados de forma estructurada.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la consulta de la trayectoria completa de un creador a través de sus obras. Aunque incluye diferentes mecanismos de clasificación, ordenación y selección de contenido destacado, todos ellos persiguen el mismo objetivo funcional, por lo que es lo suficientemente **pequeña** como para tratarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que se muestran todas las obras registradas asociadas a un creador, que aparecen correctamente ordenadas por año y agrupadas según su tipo de contenido, que se destacan las tres obras más relevantes conforme a los criterios establecidos y que los enlaces permiten acceder a las fichas técnicas correspondientes.

#### Tamaño

La historia se considera de **tamaño mediano** porque requiere recuperar y organizar todas las obras asociadas a un creador, clasificarlas según su tipo de contenido y ordenarlas cronológicamente. Además, es necesario establecer criterios para identificar las tres obras más relevantes y desarrollar una presentación que permita distinguirlas del resto de su producción. Aunque implica implementar mecanismos de ordenación, clasificación y selección de resultados, su complejidad es moderada porque aprovecha las relaciones entre creadores y obras y las funcionalidades de consulta de información ya existentes en la plataforma.

#### Prioridad

La historia tiene **prioridad media** porque amplía la información disponible sobre los creadores y facilita que los usuarios exploren su trayectoria de forma completa y organizada. Esta funcionalidad mejora el descubrimiento de contenido cultural, permite identificar las obras más destacadas de un creador y favorece la navegación entre producciones relacionadas. Sin embargo, no resulta imprescindible para las operaciones principales de la plataforma, como buscar obras, consultar sus fichas técnicas, publicar reseñas o gestionar listas personales. Aunque complementa la ficha del creador y aporta valor a la experiencia de exploración del catálogo, su ausencia no impide utilizar las funcionalidades esenciales del sistema.

---

### Historia 3.3

**Como usuario, quiero navegar entre creadores relacionados para descubrir colaboraciones y conexiones.**

#### Criterios de aceptación

- Las fichas muestran colaboradores frecuentes.
- Puedo acceder a sus perfiles mediante enlaces.
- Se indican los proyectos compartidos.
- Los enlaces funcionan correctamente.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de fichas de creadores y de información sobre las relaciones de colaboración entre ellos. Sin embargo, la identificación y visualización de colaboradores frecuentes puede desarrollarse de forma **independiente** utilizando los datos de los creadores y sus obras compartidas, sin depender directamente de otras funcionalidades adicionales de la plataforma.
- **N**: La historia es **negociable**, puesto que los criterios utilizados para determinar qué colaboradores se consideran frecuentes, el número de creadores relacionados que se muestran, la forma de presentar los proyectos compartidos o el diseño de los enlaces entre perfiles pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al usuario porque le permite descubrir las relaciones profesionales y artísticas entre diferentes creadores, conocer sus colaboraciones y explorar proyectos en los que han trabajado conjuntamente. Además, facilita la navegación entre perfiles relacionados y amplía las posibilidades de descubrimiento de contenido cultural a partir de las conexiones existentes entre los creadores.
- **E**: El esfuerzo puede **estimarse** a partir de los criterios de aceptación, que especifican la necesidad de mostrar colaboradores frecuentes, permitir el acceso a sus perfiles, identificar los proyectos compartidos y garantizar el funcionamiento de los enlaces. Esto permite identificar las tareas necesarias para establecer relaciones entre creadores, consultar las obras en las que han colaborado y presentar esta información en las fichas correspondientes.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la navegación entre creadores relacionados mediante sus colaboraciones. Aunque incluye diferentes aspectos relacionados con la identificación de colaboradores, la consulta de proyectos compartidos y la navegación entre perfiles, todos ellos persiguen el mismo objetivo funcional, por lo que es lo suficientemente **pequeña** como para abordarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que las fichas de los creadores muestran correctamente sus colaboradores frecuentes, que se indican los proyectos en los que han trabajado conjuntamente y que los enlaces permiten acceder a los perfiles correspondientes sin errores. También puede comprobarse que las relaciones mostradas coinciden con la información registrada en la plataforma.

#### Tamaño

La historia se considera de **tamaño grande** porque requiere establecer y gestionar relaciones entre diferentes creadores a partir de los proyectos en los que han participado conjuntamente. Además, es necesario desarrollar mecanismos para identificar colaboradores frecuentes, recuperar las obras compartidas y presentar esta información de forma organizada en las fichas de los creadores. La posibilidad de que una misma obra tenga varios participantes y de que existan múltiples relaciones entre ellos aumenta la complejidad de las consultas y del tratamiento de la información. Aunque aprovecha las fichas de creadores y obras ya existentes, la identificación y gestión de estas conexiones implica un esfuerzo superior al de las funcionalidades básicas de consulta.

#### Prioridad

La historia tiene **prioridad baja** porque proporciona una funcionalidad complementaria orientada al descubrimiento de relaciones y colaboraciones entre creadores, pero no resulta imprescindible para el funcionamiento principal de la plataforma. Los usuarios pueden consultar las fichas de los creadores, explorar sus obras y acceder a la información del catálogo sin necesidad de disponer de enlaces entre colaboradores. Aunque esta funcionalidad enriquece la experiencia de navegación, favorece el descubrimiento de nuevas obras y aporta información interesante sobre las conexiones entre creadores, su ausencia no afecta a las operaciones esenciales del sistema.

---


## 4. Perfil y personalización

### Historia 4.1

**Como usuario, quiero fijar mis obras favoritas en mi perfil para mostrar mis preferencias principales.**

#### Criterios de aceptación

- Puedo fijar hasta cinco obras por categoría.
- Las obras aparecen destacadas.
- Puedo cambiar el orden.
- Puedo sustituirlas por otras.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de perfiles de usuario y de un catálogo de obras registradas en la plataforma. Sin embargo, la gestión de obras favoritas destacadas puede desarrollarse de forma **independiente** dentro del perfil, sin depender directamente de otras funcionalidades adicionales para aportar valor.
- **N**: La historia es **negociable**, puesto que el diseño de la sección de obras destacadas, los mecanismos utilizados para modificar su orden, la forma de seleccionar o sustituir las obras y su presentación dentro del perfil pueden ajustarse según las necesidades del cliente, siempre que se respete el límite de cinco obras por categoría.
- **V**: Aporta **valor** al usuario porque le permite personalizar su perfil y mostrar de forma destacada sus preferencias culturales. Además, facilita que otros usuarios conozcan sus gustos principales, favorece la expresión de su identidad dentro de la plataforma y mejora la experiencia de personalización mediante la selección y organización de sus obras favoritas.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican la necesidad de permitir fijar hasta cinco obras por categoría, mostrarlas de forma destacada, modificar su orden y sustituirlas por otras. Esto permite identificar las tareas necesarias para gestionar la selección de obras, controlar los límites establecidos, almacenar su posición y presentar los resultados en el perfil.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la gestión de obras favoritas destacadas en el perfil del usuario. Aunque incluye diferentes operaciones relacionadas con la selección, ordenación y sustitución de obras, todas ellas persiguen el mismo objetivo funcional, por lo que es lo suficientemente **pequeña** como para tratarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que el usuario puede fijar hasta cinco obras por categoría, que el sistema impide superar este límite, que las obras seleccionadas aparecen destacadas en su perfil y que es posible modificar su orden y sustituirlas por otras. También puede comprobarse que los cambios realizados se guardan correctamente y se mantienen al volver a acceder al perfil.

#### Tamaño

La historia se considera de **tamaño mediano** porque requiere implementar mecanismos para seleccionar y almacenar obras favoritas destacadas, controlar el límite de cinco elementos por categoría y permitir modificar su orden y sustituirlas por otras. Además, es necesario desarrollar una sección específica dentro del perfil que presente las obras seleccionadas de forma diferenciada y refleje correctamente los cambios realizados. Aunque implica gestionar relaciones entre usuarios y obras e incorporar operaciones de ordenación, su complejidad es moderada porque aprovecha el catálogo de obras y las funcionalidades de gestión de perfiles ya existentes en la plataforma.

#### Prioridad

La historia tiene **prioridad baja** porque proporciona una funcionalidad complementaria de personalización del perfil, pero no resulta imprescindible para el funcionamiento principal de la plataforma. Los usuarios pueden consultar obras, valorarlas, publicar reseñas y gestionar sus listas personales sin necesidad de destacar sus favoritas. Aunque esta funcionalidad mejora la expresión de preferencias individuales, enriquece los perfiles y favorece la interacción social al permitir que otros usuarios conozcan los gustos principales de cada persona, su ausencia no afecta a las operaciones esenciales del sistema.

---

### Historia 4.2

**Como usuario, quiero añadir una foto de perfil para personalizar mi cuenta y facilitar que otros usuarios me identifiquen.**

#### Criterios de aceptación

- Puedo subir una imagen como foto de perfil.
- La foto de perfil se muestra correctamente en mi perfil.
- Puedo cambiar mi foto de perfil por otra imagen.
- La foto de perfil permanece guardada y se muestra al volver a acceder a mi cuenta.

#### Criterio INVEST

- **I**: Esta historia de usuario es **independiente**, ya que la incorporación de una foto de perfil puede desarrollarse sin depender de otras funcionalidades de personalización, como el banner o el historial de actividad.
- **N**: La historia es **negociable**, puesto que aspectos como el tamaño de la imagen, los formatos permitidos y su presentación visual pueden acordarse con el cliente.
- **V**: Aporta **valor** directo al usuario porque le permite personalizar su cuenta, expresar su identidad y facilitar su reconocimiento dentro de la plataforma.
- **E**: El esfuerzo puede **estimarse**, ya que los criterios de aceptación delimitan las tareas necesarias: permitir la subida de imágenes, almacenarlas, asociarlas al usuario y mostrarlas en su perfil.
- **S**: La historia se centra en una única funcionalidad concreta: añadir y gestionar una foto de perfil. Su alcance es limitado y no requiere modificar el funcionamiento principal de la plataforma, por lo que es lo suficientemente **pequeña**.
- **T**: La historia puede **probarse** verificando que el usuario puede subir una foto, visualizarla en su perfil, sustituirla por otra y comprobar que permanece guardada después de volver a acceder.

#### Tamaño

La historia se considera de **tamaño pequeño** porque incorpora una funcionalidad específica de personalización del perfil. Aunque requiere gestionar la subida y el almacenamiento de imágenes, no implica desarrollar procesos complejos ni modificar las principales funcionalidades de la plataforma.

#### Prioridad

La historia tiene **prioridad media** porque mejora la personalización de las cuentas y la identificación de los usuarios. Sin embargo, no es imprescindible para el funcionamiento básico de la plataforma, ya que los usuarios pueden seguir consultando, organizando y valorando obras sin disponer de una foto de perfil.

---

### Historia 4.3

**Como usuario, quiero escribir una biografía para presentarme ante otros usuarios.**

#### Criterios de aceptación

- Puedo escribir una descripción personal.
- Puedo editarla.
- Se muestra en el perfil.
- Existe un límite de caracteres.

#### Criterio INVEST

- **I**: Esta historia de usuario es **independiente**, ya que la gestión de una biografía personal puede desarrollarse como una funcionalidad autónoma dentro del perfil del usuario. Aunque requiere disponer de cuentas de usuario y perfiles registrados en la plataforma, no depende directamente de otras funcionalidades adicionales para aportar valor.
- **N**: La historia es **negociable**, puesto que el límite de caracteres permitido, el diseño del campo de edición, la ubicación de la biografía dentro del perfil o las opciones de formato del texto pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al usuario porque le permite presentarse ante otros miembros de la plataforma mediante una descripción personal, expresar sus intereses y compartir información sobre sus preferencias culturales. Además, contribuye a personalizar los perfiles, facilita que otros usuarios conozcan mejor a sus miembros y favorece la interacción social dentro de la comunidad.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican la necesidad de permitir escribir y editar una descripción personal, mostrarla en el perfil y establecer un límite de caracteres. Esto permite identificar las tareas necesarias para desarrollar el formulario de edición, almacenar la información, validar su longitud y presentarla correctamente.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la gestión de la biografía personal del usuario. Aunque incluye operaciones de creación, modificación, validación y visualización de información, todas ellas forman parte del mismo objetivo funcional, por lo que es lo suficientemente **pequeña** como para tratarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que el usuario puede escribir una descripción personal, guardarla y visualizarla correctamente en su perfil. También puede comprobarse que es posible editar una biografía existente, que los cambios se conservan y que el sistema impide introducir o guardar textos que superen el límite de caracteres establecido.

#### Tamaño

La historia se considera de **tamaño pequeño** porque requiere incorporar un campo de texto al perfil del usuario, permitir su creación y modificación y establecer una validación para controlar el número máximo de caracteres. Además, es necesario mostrar la biografía almacenada en la sección correspondiente del perfil. Su implementación utiliza operaciones básicas de almacenamiento, consulta y actualización de información, sin necesidad de desarrollar mecanismos complejos ni establecer nuevas relaciones entre diferentes entidades de la plataforma.

#### Prioridad

La historia tiene **prioridad baja** porque proporciona una funcionalidad complementaria de personalización del perfil, pero no resulta imprescindible para el funcionamiento principal de la plataforma. Los usuarios pueden buscar obras, valorarlas, publicar reseñas y gestionar sus listas personales sin necesidad de disponer de una biografía. Aunque esta funcionalidad mejora la presentación de los usuarios, favorece la expresión de sus intereses y contribuye al componente social de la plataforma, su ausencia no afecta a las operaciones esenciales del sistema.

---

### Historia 4.4

**Como usuario, quiero añadir un banner a mi perfil para personalizar su apariencia y expresar mis preferencias.**

#### Criterios de aceptación

- Puedo subir una imagen para utilizarla como banner de mi perfil.
- El banner se muestra correctamente en la parte superior de mi perfil.
- Puedo cambiar el banner por otra imagen.
- El banner permanece guardado y se muestra al volver a acceder a mi perfil.

#### Criterio INVEST

- **I**: Esta historia de usuario es **independiente**, ya que la incorporación de un banner puede implementarse como una funcionalidad de personalización del perfil sin depender de la foto de perfil ni del historial de actividad.
- **N**: La historia es **negociable**, puesto que aspectos como las dimensiones del banner, los formatos de imagen admitidos, su posición o su adaptación al diseño del perfil pueden acordarse con el cliente.
- **V**: Aporta **valor** directo al usuario porque le permite personalizar visualmente su perfil, expresar sus gustos y conseguir que su espacio dentro de la plataforma sea más representativo.
- **E**: El esfuerzo puede **estimarse** fácilmente, ya que los criterios de aceptación establecen las funcionalidades necesarias: subir una imagen, almacenarla, asociarla al perfil y permitir su visualización y modificación.
- **S**: La historia se centra en una funcionalidad concreta: añadir y gestionar un banner de perfil. Su alcance es reducido y puede aprovechar la infraestructura de almacenamiento de imágenes existente, por lo que es lo suficientemente **pequeña**.
- **T**: La historia puede **probarse** verificando que el usuario puede subir un banner, visualizarlo correctamente, sustituirlo por otra imagen y comprobar que permanece guardado al volver a acceder.

#### Tamaño

La historia se considera de **tamaño pequeño** porque añade una opción de personalización visual al perfil. Aunque requiere gestionar imágenes y adaptar su presentación, puede reutilizar mecanismos de almacenamiento existentes y no necesita nuevas estructuras complejas.

#### Prioridad

La historia tiene **prioridad baja** porque mejora la apariencia y personalización de los perfiles, pero no afecta directamente a las funcionalidades principales de la plataforma. Los usuarios pueden utilizar el sistema, gestionar sus obras e interactuar con otros usuarios sin disponer de un banner personalizado.

---

### Historia 4.5

**Como usuario, quiero consultar mi historial de actividad reciente para recordar las acciones que he realizado dentro de la plataforma.**

#### Criterios de aceptación

- Puedo consultar mi actividad reciente desde mi perfil.
- Se muestran las acciones realizadas sobre las obras, como cambios de estado, valoraciones o reseñas, cuando corresponda.
- Las actividades aparecen ordenadas cronológicamente, mostrando primero las más recientes.
- Cada actividad muestra información suficiente para identificar la acción realizada y la obra relacionada.
- El historial permanece registrado y puedo consultarlo posteriormente.

#### Criterio INVEST

- **I**: Esta historia de usuario es **independiente**, ya que la visualización del historial puede desarrollarse como una funcionalidad específica del perfil, aunque utilice información generada por otras acciones del sistema.
- **N**: La historia es **negociable**, puesto que aspectos como el número de actividades mostradas, los tipos de acciones registradas, el formato de las fechas o la presentación visual del historial pueden acordarse con el cliente.
- **V**: Aporta **valor** directo al usuario porque le permite consultar sus acciones recientes, recordar las obras con las que ha interactuado y realizar un seguimiento de su actividad dentro de la plataforma.
- **E**: El esfuerzo puede **estimarse**, ya que los criterios de aceptación permiten identificar las tareas necesarias: registrar actividades, relacionarlas con los usuarios y las obras, recuperarlas y mostrarlas ordenadas cronológicamente.
- **S**: La historia se centra en una funcionalidad concreta: consultar el historial de actividad reciente. Aunque requiere integrar información de distintas acciones, su objetivo está claramente delimitado, por lo que es lo suficientemente **pequeña** para desarrollarse dentro de un sprint.
- **T**: La historia puede **probarse** realizando distintas acciones sobre obras y verificando que se registran, aparecen en el perfil del usuario, se muestran en el orden correcto y permanecen disponibles para futuras consultas.

#### Tamaño

La historia se considera de **tamaño mediano** porque requiere registrar y recuperar información de distintas acciones realizadas por los usuarios. A diferencia de las funcionalidades de personalización visual, necesita gestionar registros de actividad, relacionarlos con usuarios y obras y presentarlos cronológicamente.

#### Prioridad

La historia tiene **prioridad media** porque mejora el seguimiento personal de las obras y permite al usuario recordar sus interacciones recientes. Sin embargo, no es esencial para las funcionalidades básicas de búsqueda, valoración y organización de obras, que pueden utilizarse sin consultar un historial de actividad.

### Historia 4.6

**Como usuario, quiero elegir un nombre de usuario al crear mi perfil y poder modificarlo posteriormente para personalizar mi identidad dentro de la plataforma.**

#### Criterios de aceptación

- Puedo establecer un nombre de usuario durante el registro o la creación de mi perfil.
- El sistema no permite nombres de usuario vacíos.
- Cada nombre de usuario debe ser único dentro de la plataforma.
- Puedo cambiar mi nombre de usuario desde la sección de perfil en cualquier momento.
- El nuevo nombre de usuario se actualiza automáticamente en toda la aplicación.
- Si el nombre de usuario elegido ya existe, el sistema muestra un mensaje de error indicando que no está disponible.

#### Criterio INVEST

- **I**: Esta historia es **independiente**, ya que la funcionalidad de asignar y modificar un nombre de usuario puede desarrollarse sin depender de otras historias de usuario.
- **N**: El formato, longitud máxima, restricciones y visualización del nombre de usuario son aspectos **negociables** con el cliente y pueden ajustarse según sus necesidades.
- **V**: Aporta **valor** al usuario porque le permite personalizar su perfil y ser identificado de forma única dentro de la comunidad, favoreciendo la interacción con otros usuarios.
- **E**: La funcionalidad está claramente delimitada y puede **estimarse** con facilidad, ya que implica operaciones de almacenamiento, validación de unicidad y edición de datos de perfil.
- **S**: Es una historia lo suficientemente **pequeña**, ya que se centra exclusivamente en la gestión del nombre de usuario sin incorporar funcionalidades adicionales complejas.
- **T**: Puede **probarse** de forma objetiva verificando la creación, modificación, persistencia y validación de los nombres de usuario.

#### Tamaño

La historia se considera de **tamaño pequeño** porque implementa una funcionalidad concreta y acotada relacionada con los datos del perfil del usuario. Requiere almacenar un nuevo atributo, validar su unicidad y permitir su modificación posterior, sin necesidad de desarrollar lógica de negocio compleja.

#### Prioridad

La historia tiene **prioridad media** porque mejora la experiencia de usuario y la personalización de la plataforma. Disponer de un identificador único facilita la participación en la comunidad, la creación de listas y la interacción entre usuarios, además de aportar una identidad propia dentro del sistema. Aunque la aplicación puede funcionar sin esta característica, su incorporación incrementa significativamente la usabilidad y la sensación de pertenencia de los usuarios.

### Historia 4.7
**Como usuario, quiero poder eliminar mi perfil para que mis datos y mi cuenta desaparezcan de la plataforma cuando ya no quiera seguir utilizándola.**

#### Criterios de aceptación
- Puedo eliminar mi perfil desde la configuración de mi cuenta.
- Antes de eliminar el perfil, el sistema me solicita una confirmación para evitar eliminaciones accidentales.
- Al confirmar la eliminación, todos los datos asociados a mi perfil dejan de estar disponibles en la plataforma.
- Una vez eliminado el perfil, no puedo iniciar sesión con esa cuenta.
- El sistema informa correctamente de que la eliminación se ha realizado con éxito.

#### Criterio INVEST
- **I**: Esta historia es **independiente**, ya que puede desarrollarse sin depender de otras funcionalidades específicas del sistema.
- **N**: Los detalles de la eliminación son **negociables**, por ejemplo, si la eliminación es inmediata o si existe un periodo de recuperación antes de borrar definitivamente la cuenta.
- **V**: Aporta **valor** al usuario porque le permite mantener el control sobre sus datos personales y decidir cuándo dejar de utilizar la plataforma.
- **E**: El alcance está claramente definido mediante los criterios de aceptación, por lo que el equipo puede **estimar** el esfuerzo requerido para su implementación.
- **S**: Se centra en una única funcionalidad concreta: eliminar un perfil de usuario, por lo que es lo suficientemente **pequeña** para desarrollarse dentro de un sprint.
- **T**: Los criterios de aceptación permiten comprobar de forma objetiva que la funcionalidad funciona correctamente, por lo que puede **probarse** fácilmente.

#### Tamaño
La historia se considera de **tamaño pequeño** porque implementa una única funcionalidad relacionada con la gestión de cuentas de usuario. Su desarrollo implica añadir una acción de eliminación, una confirmación de seguridad y la eliminación de los datos asociados al perfil.

#### Prioridad
La historia tiene **prioridad media** porque permite al usuario ejercer control sobre su cuenta y sus datos personales, mejorando la confianza en la plataforma y facilitando el cumplimiento de buenas prácticas de gestión de datos. Aunque no es una funcionalidad esencial para el uso diario de la aplicación, resulta importante desde el punto de vista de la privacidad y la autonomía del usuario.
---


## 5. Privacidad y notificaciones

### Historia 5.1

**Como usuario, quiero configurar qué notificaciones recibo para evitar información irrelevante.**

#### Criterios de aceptación

- Puedo activar o desactivar notificaciones.
- Existen categorías configurables.
- Los cambios se guardan automáticamente.
- La configuración persiste entre sesiones.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de cuentas de usuario y de un sistema de notificaciones sobre el que aplicar las preferencias configuradas. Sin embargo, la gestión de estas preferencias puede desarrollarse de forma **independiente** dentro de la configuración de la cuenta, sin depender directamente de otras funcionalidades adicionales para aportar valor.
- **N**: La historia es **negociable**, puesto que las categorías de notificaciones disponibles, el diseño de los controles de activación y desactivación, la organización de las opciones o la forma de informar al usuario sobre el guardado automático pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al usuario porque le permite controlar las notificaciones que recibe y adaptar la información a sus intereses y necesidades. Además, evita interrupciones innecesarias, reduce la recepción de avisos irrelevantes y mejora la experiencia de uso al ofrecer un mayor control sobre la comunicación de la plataforma.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican la necesidad de permitir activar o desactivar notificaciones, organizar las preferencias por categorías, guardar los cambios automáticamente y mantener la configuración entre sesiones. Esto permite identificar las tareas necesarias para desarrollar la interfaz de configuración, almacenar las preferencias y aplicarlas al sistema de notificaciones.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la gestión de las preferencias de notificaciones del usuario. Aunque incluye diferentes aspectos relacionados con la configuración, el almacenamiento automático y la persistencia de los datos, todos ellos persiguen el mismo objetivo funcional, por lo que es lo suficientemente **pequeña** como para tratarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que el usuario puede activar y desactivar las notificaciones de las diferentes categorías disponibles, que los cambios se guardan automáticamente sin necesidad de realizar una acción adicional y que las preferencias se mantienen correctamente después de cerrar sesión y volver a acceder a la plataforma. También puede comprobarse que el sistema respeta la configuración establecida al generar notificaciones.

#### Tamaño

La historia se considera de **tamaño mediano** porque requiere desarrollar una interfaz de configuración que permita gestionar diferentes categorías de notificaciones, implementar el almacenamiento automático de las preferencias y garantizar su persistencia entre sesiones. Además, es necesario relacionar estas preferencias con cada cuenta de usuario y asegurar que el sistema de notificaciones las tenga en cuenta antes de enviar los avisos correspondientes. Aunque utiliza operaciones habituales de consulta y actualización de información, la integración con el funcionamiento de las notificaciones introduce una complejidad moderada.

#### Prioridad

La historia tiene **prioridad media** porque mejora la experiencia del usuario al permitirle controlar la cantidad y el tipo de notificaciones que recibe. Esta funcionalidad contribuye a reducir avisos innecesarios, adaptar la comunicación a las preferencias individuales y evitar que las notificaciones resulten molestas. Sin embargo, no resulta imprescindible para las operaciones principales de la plataforma, como buscar obras, valorarlas, publicar reseñas o gestionar listas personales. Aunque su incorporación es importante para ofrecer una experiencia más personalizada y cómoda, el sistema puede funcionar inicialmente con una configuración de notificaciones predeterminada.

---

### Historia 5.2

**Como usuario, quiero recibir una notificación cuando alguien interactúe con mi contenido para mantenerme informado.**

#### Criterios de aceptación

- Recibo notificaciones por comentarios.
- Recibo notificaciones por nuevos seguidores.
- Recibo notificaciones por valoraciones recibidas.
- Puedo acceder al contenido relacionado.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de mecanismos de interacción entre usuarios, como comentarios, seguidores y valoraciones, para generar las notificaciones correspondientes. Sin embargo, la gestión y presentación de estos avisos puede desarrollarse de forma **independiente** dentro del sistema de notificaciones, utilizando la información de las interacciones registradas en la plataforma.
- **N**: La historia es **negociable**, puesto que el formato de las notificaciones, el momento en el que se generan, la información mostrada en cada aviso o la forma de acceder al contenido relacionado pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al usuario porque le permite mantenerse informado sobre las interacciones que otros miembros de la plataforma realizan con su contenido y su perfil. Además, facilita el seguimiento de comentarios, nuevos seguidores y valoraciones recibidas, fomenta la participación en la comunidad y mejora la experiencia social al permitir acceder directamente a las interacciones relevantes.
- **E**: El esfuerzo puede **estimarse** a partir de los criterios de aceptación, que especifican la necesidad de generar notificaciones por comentarios, nuevos seguidores y valoraciones recibidas, así como permitir el acceso al contenido relacionado. Esto permite identificar las tareas necesarias para detectar las interacciones, generar los avisos, asociarlos al usuario correspondiente y establecer los enlaces de navegación.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la recepción de notificaciones relacionadas con las interacciones de otros usuarios. Aunque contempla diferentes tipos de eventos y requiere integrar varios mecanismos de interacción, todos ellos persiguen el mismo objetivo funcional. Sin embargo, debido a la variedad de eventos que deben gestionarse, podría dividirse en historias más **pequeñas** para facilitar su desarrollo y seguimiento dentro de un sprint.
- **T**: La historia puede **probarse** verificando que el usuario recibe una notificación cuando otro usuario comenta su contenido, comienza a seguirlo o realiza una valoración sobre su contenido. También puede comprobarse que cada notificación se asocia al destinatario correcto, que contiene información sobre la interacción realizada y que permite acceder directamente al contenido o perfil relacionado.

#### Tamaño

La historia se considera de **tamaño grande** porque requiere desarrollar mecanismos capaces de detectar diferentes tipos de interacciones entre usuarios y generar notificaciones asociadas a cada evento. Además, es necesario identificar correctamente al destinatario, almacenar y presentar los avisos y establecer enlaces hacia los contenidos o perfiles relacionados. La integración con los sistemas de comentarios, seguidores y valoraciones aumenta la complejidad de la implementación, ya que cada tipo de interacción puede requerir un tratamiento específico. También es necesario garantizar que las notificaciones se generan correctamente y respetan las preferencias configuradas por cada usuario.

#### Prioridad

La historia tiene **prioridad media** porque mejora la experiencia social de la plataforma al permitir que los usuarios conozcan las interacciones que reciben y puedan responder o consultar el contenido relacionado. Esta funcionalidad fomenta la participación, facilita el seguimiento de la actividad de la comunidad y contribuye a mantener a los usuarios informados sobre las novedades de sus perfiles y publicaciones. Sin embargo, no resulta imprescindible para las operaciones principales del sistema, como buscar obras, valorarlas, publicar reseñas o gestionar listas personales. Aunque aporta un valor importante a la interacción entre usuarios, su ausencia no impide utilizar las funcionalidades esenciales de la plataforma.

---

### Historia 5.3

**Como usuario, quiero configurar la privacidad de mi perfil para controlar quién ve mi actividad.**

#### Criterios de aceptación

- Puedo elegir entre perfil público, privado o solo para amigos. Un "amigo" es un usuario cuya solicitud de amistad (H7.2) he aceptado, y el contenido restringido es mi perfil, mis listas y mi actividad.
- La configuración se aplica inmediatamente.
- Los usuarios no autorizados no acceden al contenido restringido.
- La configuración se conserva entre sesiones.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de perfiles de usuario y de mecanismos de autenticación y autorización para controlar el acceso a la información. Sin embargo, la gestión de la privacidad puede desarrollarse de forma **independiente** dentro de la configuración de la cuenta, sin depender directamente de otras funcionalidades adicionales para aportar valor.
- **N**: La historia es **negociable**, puesto que el diseño de las opciones de privacidad, la forma de presentar los niveles de visibilidad, los mecanismos utilizados para modificar la configuración o la información mostrada al usuario sobre cada opción pueden ajustarse según las necesidades del cliente, siempre que se mantengan los tres niveles de privacidad establecidos.
- **V**: Aporta **valor** al usuario porque le permite controlar quién puede consultar su perfil y su actividad dentro de la plataforma, adaptando la visibilidad de su información a sus preferencias personales. Además, mejora la protección de los datos, proporciona una mayor sensación de seguridad y confianza y facilita que cada usuario decida qué información desea compartir con el resto de la comunidad.
- **E**: El esfuerzo puede **estimarse** a partir de los criterios de aceptación, que especifican la necesidad de ofrecer tres niveles de privacidad, aplicar los cambios inmediatamente, restringir el acceso a usuarios no autorizados y conservar la configuración entre sesiones. Esto permite identificar las tareas necesarias para desarrollar las opciones de configuración, almacenar las preferencias e implementar las comprobaciones de acceso correspondientes.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la gestión de la privacidad del perfil del usuario. Aunque incluye diferentes aspectos relacionados con la configuración, la autorización de acceso y la persistencia de las preferencias, todos ellos persiguen el mismo objetivo funcional. Sin embargo, debido a la necesidad de aplicar restricciones sobre diferentes contenidos y secciones de la plataforma, podría dividirse en historias más **pequeñas** para facilitar su implementación y verificación.
- **T**: La historia puede **probarse** verificando que el usuario puede seleccionar entre perfil público, privado o solo para amigos, que los cambios se aplican inmediatamente y que la configuración se mantiene después de cerrar sesión y volver a acceder. También puede comprobarse que los usuarios no autorizados no pueden consultar el contenido restringido, mientras que aquellos que cumplen las condiciones de acceso pueden visualizarlo correctamente.

#### Tamaño

La historia se considera de **tamaño grande** porque requiere implementar diferentes niveles de privacidad y establecer mecanismos de autorización que controlen el acceso a la información del perfil y a la actividad del usuario. Además, es necesario garantizar que los cambios de configuración se apliquen inmediatamente, se almacenen correctamente y se mantengan entre sesiones. La integración de estas restricciones con diferentes funcionalidades de la plataforma, como la consulta de perfiles, listas, reseñas y valoraciones, aumenta considerablemente la complejidad de la implementación. También resulta necesario realizar comprobaciones de seguridad para evitar que usuarios no autorizados accedan a información restringida.

#### Prioridad

La historia tiene **prioridad alta** porque permite a los usuarios controlar la visibilidad de su información personal y proteger su actividad dentro de la plataforma. Esta funcionalidad resulta fundamental para garantizar la privacidad, evitar accesos no autorizados y ofrecer un entorno seguro y confiable. Además, proporciona diferentes niveles de exposición de la información, permitiendo adaptar el uso de la plataforma a las preferencias individuales. Su ausencia limitaría el control de los usuarios sobre sus datos y podría provocar problemas de privacidad, por lo que resulta importante incorporarla como una funcionalidad esencial del sistema.

---

### Historia 5.4

**Como usuario, quiero controlar quién puede ver mis listas para gestionar mejor mi privacidad.**

#### Criterios de aceptación

- Puedo configurar cada lista como pública o privada.
- Puedo modificar la visibilidad posteriormente.
- Los cambios se reflejan inmediatamente.
- Los usuarios sin permisos no pueden acceder.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de un sistema de gestión de listas y de mecanismos de autenticación y autorización para controlar el acceso a su contenido. Sin embargo, la configuración de visibilidad de las listas puede desarrollarse de forma **independiente** dentro de su gestión, sin depender directamente de otras funcionalidades adicionales de la plataforma para aportar valor.
- **N**: La historia es **negociable**, puesto que el diseño de las opciones de privacidad, la forma de seleccionar la visibilidad de cada lista, los mecanismos utilizados para modificarla o la presentación de su estado público o privado pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al usuario porque le permite decidir qué listas desea compartir con otros miembros de la plataforma y cuáles prefiere mantener privadas. Además, proporciona un mayor control sobre la información relacionada con sus intereses y preferencias culturales, mejora la protección de su actividad personal y facilita la organización de contenido tanto para uso individual como para compartirlo con la comunidad.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican la necesidad de permitir configurar cada lista como pública o privada, modificar posteriormente su visibilidad, aplicar los cambios inmediatamente y restringir el acceso a usuarios sin permisos. Esto permite identificar las tareas necesarias para almacenar la configuración de privacidad, desarrollar los controles correspondientes e implementar las comprobaciones de autorización.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la gestión de la privacidad de las listas personales. Aunque incluye diferentes aspectos relacionados con la configuración de visibilidad, su modificación y el control de acceso, todos ellos persiguen el mismo objetivo funcional, por lo que es lo suficientemente **pequeña** como para tratarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que el usuario puede configurar cada lista como pública o privada, modificar su visibilidad posteriormente y comprobar que los cambios se aplican inmediatamente. También puede comprobarse que otros usuarios pueden acceder a las listas públicas, que las listas privadas únicamente son accesibles para su propietario y que los intentos de acceso no autorizado son rechazados correctamente.

#### Tamaño

La historia se considera de **tamaño mediano** porque requiere incorporar una configuración de privacidad individual para cada lista, permitir su modificación y establecer mecanismos de autorización que controlen el acceso a su contenido. Además, es necesario garantizar que los cambios de visibilidad se reflejen inmediatamente y que las restricciones se apliquen tanto en la interfaz como en las operaciones de consulta de información. Aunque implica trabajar con permisos de acceso y realizar comprobaciones de seguridad, su complejidad es moderada porque aprovecha las funcionalidades de gestión de listas y autenticación de usuarios ya existentes en la plataforma.

#### Prioridad

La historia tiene **prioridad alta** porque permite a los usuarios controlar quién puede consultar sus listas personales y proteger la información que no desean compartir con otros miembros de la plataforma. Esta funcionalidad resulta importante para garantizar la privacidad de la actividad individual, evitar accesos no autorizados y ofrecer una experiencia segura y adaptable a las preferencias de cada usuario. Además, permite diferenciar entre listas destinadas al uso personal y listas que pueden compartirse con la comunidad. Su ausencia limitaría el control sobre la información publicada y podría generar problemas de privacidad, por lo que resulta necesario incorporarla como parte de las funcionalidades fundamentales de gestión de listas.

---


## 6. Registro y autenticación


### Historia 6.1

**Como usuario, quiero registrarme mediante correo electrónico para disponer de una cuenta personal.**

#### Criterios de aceptación

- Debo proporcionar un correo válido.
- Recibo un correo de verificación.
- No puedo registrar correos duplicados.
- La cuenta queda activa tras la validación.

#### Criterio INVEST

- **I**: Esta historia de usuario es **independiente**, ya que el registro mediante correo electrónico puede desarrollarse como una funcionalidad autónoma dentro del sistema de autenticación. Aunque requiere disponer de un mecanismo de almacenamiento de cuentas y de un servicio de envío de correos electrónicos, no depende directamente de otras funcionalidades de la plataforma para aportar valor.
- **N**: La historia es **negociable**, puesto que el diseño del formulario de registro, los mecanismos utilizados para verificar el correo electrónico, el contenido del mensaje de confirmación o el procedimiento de activación de la cuenta pueden ajustarse según las necesidades del cliente, siempre que se mantengan los requisitos de validación establecidos.
- **V**: Aporta **valor** al usuario porque le permite crear una cuenta personal y acceder a las funcionalidades de la plataforma que requieren identificación. Además, la verificación del correo electrónico contribuye a garantizar la autenticidad de las cuentas, evita registros con direcciones incorrectas y proporciona una base segura para gestionar la información y la actividad personal del usuario.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican la necesidad de validar el formato del correo electrónico, enviar un mensaje de verificación, impedir registros duplicados y activar la cuenta tras completar la validación. Esto permite identificar las tareas necesarias para desarrollar el formulario de registro, gestionar las cuentas pendientes de activación e implementar el proceso de verificación.
- **S**: La historia se centra en una única funcionalidad de negocio, que es el registro de usuarios mediante correo electrónico. Aunque incluye diferentes procesos relacionados con la validación de datos, la comprobación de duplicados, el envío de correos y la activación de cuentas, todos ellos forman parte del mismo objetivo funcional, por lo que es lo suficientemente **pequeña** como para abordarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que el sistema acepta direcciones de correo electrónico válidas, rechaza formatos incorrectos e impide registrar direcciones que ya están asociadas a una cuenta. También puede comprobarse que el usuario recibe un correo de verificación, que la cuenta permanece pendiente de activación hasta completar el proceso y que se activa correctamente después de validar la dirección proporcionada.

#### Tamaño

La historia se considera de **tamaño grande** porque requiere desarrollar un proceso completo de registro de usuarios que incluya la validación de direcciones de correo electrónico, la comprobación de cuentas duplicadas y la integración con un servicio de envío de mensajes de verificación. Además, es necesario gestionar los estados de activación de las cuentas y establecer un mecanismo seguro que permita confirmar la propiedad de la dirección de correo proporcionada. La combinación de operaciones de almacenamiento, comunicación externa y validación de identidad introduce una complejidad superior a la de las funcionalidades básicas de creación y modificación de información.

#### Prioridad

La historia tiene **prioridad alta** porque constituye una funcionalidad esencial para permitir que los usuarios dispongan de una cuenta personal dentro de la plataforma. El registro es necesario para acceder a características como la publicación de reseñas, la realización de valoraciones, la gestión de listas y la personalización del perfil. Además, la verificación del correo electrónico contribuye a mejorar la seguridad y la fiabilidad de las cuentas registradas. Su ausencia impediría que nuevos usuarios pudieran incorporarse a la plataforma y utilizar sus funcionalidades personalizadas, por lo que resulta fundamental implementarla desde las primeras etapas de desarrollo.

---

### Historia 6.2

**Como usuario, quiero iniciar sesión para acceder a mis datos personales.**

#### Criterios de aceptación

- Puedo acceder utilizando correo y contraseña.
- El sistema valida las credenciales.
- Se muestra un mensaje en caso de error.
- Mi sesión permanece iniciada según la configuración elegida.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta una dependencia funcional del sistema de registro de cuentas, ya que requiere que existan usuarios registrados para poder validar sus credenciales. Sin embargo, el mecanismo de inicio de sesión puede desarrollarse de forma **independiente** dentro del sistema de autenticación, sin depender directamente de otras funcionalidades adicionales de la plataforma para aportar valor.
- **N**: La historia es **negociable**, puesto que el diseño del formulario de inicio de sesión, los mensajes mostrados cuando se introducen credenciales incorrectas, los mecanismos utilizados para mantener la sesión activa o las opciones de persistencia de la autenticación pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al usuario porque le permite acceder de forma segura a su cuenta personal y consultar la información asociada a su actividad dentro de la plataforma. Además, facilita el uso de funcionalidades personalizadas, como la gestión de listas, la publicación de reseñas y la realización de valoraciones, garantizando que cada usuario pueda acceder a sus propios datos mediante sus credenciales.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican la necesidad de permitir el acceso mediante correo electrónico y contraseña, validar las credenciales, mostrar mensajes de error y mantener la sesión iniciada según la configuración seleccionada. Esto permite identificar las tareas necesarias para desarrollar el formulario de acceso, implementar la autenticación y gestionar la persistencia de las sesiones.
- **S**: La historia se centra en una única funcionalidad de negocio, que es el inicio de sesión de los usuarios registrados. Aunque incluye diferentes aspectos relacionados con la validación de credenciales, la gestión de errores y la persistencia de la sesión, todos ellos forman parte del mismo objetivo funcional, por lo que es lo suficientemente **pequeña** como para tratarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que el usuario puede iniciar sesión utilizando un correo electrónico y una contraseña válidos, que el sistema rechaza las credenciales incorrectas y muestra un mensaje de error adecuado. También puede comprobarse que, tras autenticarse correctamente, el usuario accede a sus datos personales y que la sesión permanece activa durante el periodo correspondiente a la configuración seleccionada.

#### Tamaño

La historia se considera de **tamaño mediano** porque requiere implementar un mecanismo de autenticación que valide las credenciales de los usuarios, gestione los intentos de acceso incorrectos y permita mantener las sesiones activas según las preferencias establecidas. Además, es necesario garantizar que las contraseñas se comprueben de forma segura y que cada sesión quede asociada al usuario correspondiente. Aunque implica desarrollar mecanismos de seguridad y gestión de sesiones, su complejidad es moderada porque puede aprovechar las cuentas registradas y las herramientas de autenticación disponibles en el entorno de desarrollo.

#### Prioridad

La historia tiene **prioridad alta** porque constituye una funcionalidad fundamental para garantizar el acceso seguro a las cuentas personales y a la información privada de los usuarios. El inicio de sesión permite identificar a cada persona y habilitar funcionalidades esenciales como la gestión de listas, la publicación de reseñas, la realización de valoraciones y la personalización del perfil. Además, resulta necesario para proteger los datos personales y evitar accesos no autorizados. Su ausencia impediría que los usuarios registrados pudieran acceder a sus cuentas y utilizar las funcionalidades personalizadas de la plataforma, por lo que debe implementarse desde las primeras etapas de desarrollo.

---

### Historia 6.3

**Como usuario, quiero recuperar mi contraseña para recuperar el acceso a mi cuenta cuando la olvide.**

#### Criterios de aceptación

- Puedo solicitar la recuperación desde la pantalla de acceso.
- Recibo instrucciones por correo electrónico.
- Puedo establecer una nueva contraseña.
- El enlace de recuperación tiene una fecha de caducidad.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de un sistema de cuentas registradas y de un servicio de envío de correos electrónicos. Sin embargo, el proceso de recuperación de contraseñas puede desarrollarse de forma **independiente** dentro del sistema de autenticación, sin depender directamente de otras funcionalidades adicionales de la plataforma para aportar valor.
- **N**: La historia es **negociable**, puesto que el diseño del formulario de recuperación, el contenido del correo electrónico, el tiempo de validez del enlace o los requisitos establecidos para la nueva contraseña pueden ajustarse según las necesidades del cliente, siempre que se mantenga un procedimiento seguro de recuperación.
- **V**: Aporta **valor** al usuario porque le permite recuperar el acceso a su cuenta cuando olvida sus credenciales, evitando la pérdida de acceso a su información y actividad personal. Además, proporciona un mecanismo de recuperación seguro y accesible que mejora la confianza en la plataforma y reduce la necesidad de solicitar asistencia para resolver problemas relacionados con las contraseñas.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican la necesidad de permitir solicitar la recuperación desde la pantalla de acceso, enviar instrucciones por correo electrónico, establecer una nueva contraseña y limitar temporalmente la validez del enlace. Esto permite identificar las tareas necesarias para desarrollar el formulario de solicitud, generar enlaces seguros, gestionar su caducidad y actualizar las credenciales del usuario.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la recuperación de contraseñas de las cuentas de usuario. Aunque incluye diferentes procesos relacionados con la solicitud de recuperación, el envío de correos electrónicos, la validación de enlaces y la modificación de credenciales, todos ellos persiguen el mismo objetivo funcional, por lo que es lo suficientemente **pequeña** como para abordarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que el usuario puede solicitar la recuperación de su contraseña desde la pantalla de inicio de sesión, que recibe un correo electrónico con las instrucciones correspondientes y que puede establecer una nueva contraseña mediante un enlace válido. También puede comprobarse que los enlaces caducados o utilizados previamente no permiten modificar las credenciales y que la nueva contraseña funciona correctamente al iniciar sesión.

#### Tamaño

La historia se considera de **tamaño mediano** porque requiere desarrollar un mecanismo de recuperación que permita solicitar el restablecimiento de contraseñas, generar enlaces seguros con una fecha de caducidad y enviar las instrucciones correspondientes mediante correo electrónico. Además, es necesario validar los enlaces utilizados, impedir su reutilización y actualizar las credenciales de forma segura. Aunque implica gestionar información sensible y establecer comprobaciones de seguridad, su complejidad es moderada porque puede aprovechar el sistema de autenticación y el servicio de correo electrónico ya utilizados para el registro de usuarios.

#### Prioridad

La historia tiene **prioridad alta** porque permite garantizar que los usuarios puedan recuperar el acceso a sus cuentas cuando olvidan sus contraseñas. Esta funcionalidad resulta importante para evitar que pierdan el acceso a sus datos personales, listas, valoraciones y reseñas, así como para ofrecer un mecanismo seguro de restablecimiento de credenciales. Aunque el sistema de autenticación puede funcionar inicialmente sin esta opción, su ausencia dificultaría la recuperación de cuentas y podría impedir que determinados usuarios continuaran utilizando la plataforma. Por ello, se considera una funcionalidad importante para garantizar la accesibilidad, la seguridad y la continuidad de uso del sistema.

---


## 7. Funcionalidades sociales


### Historia 7.1

**Como usuario, quiero seguir a otros usuarios para conocer su actividad.**

#### Criterios de aceptación

- Puedo seguir usuarios.
- Puedo dejar de seguir usuarios.
- Puedo consultar seguidores y seguidos.
- El perfil muestra estas cifras.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de cuentas de usuario y perfiles registrados en la plataforma. Sin embargo, el sistema de seguimiento puede desarrollarse de forma **independiente** utilizando las relaciones entre usuarios, sin depender directamente de otras funcionalidades sociales para aportar valor.
- **N**: La historia es **negociable**, puesto que el diseño de los botones para seguir o dejar de seguir usuarios, la forma de presentar las listas de seguidores y seguidos, la ubicación de las cifras en el perfil o los mecanismos de actualización de esta información pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al usuario porque le permite establecer conexiones con otros miembros de la plataforma y mantenerse vinculado a personas cuyos gustos y actividades culturales le interesan. Además, facilita la creación de una comunidad, favorece el descubrimiento de perfiles afines y proporciona una base para futuras funcionalidades relacionadas con el seguimiento de la actividad de otros usuarios.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican la necesidad de permitir seguir y dejar de seguir usuarios, consultar las listas de seguidores y seguidos y mostrar sus cifras en los perfiles. Esto permite identificar las tareas necesarias para gestionar las relaciones de seguimiento, almacenar la información y desarrollar los mecanismos de consulta y presentación correspondientes.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la gestión de relaciones de seguimiento entre usuarios. Aunque incluye diferentes operaciones relacionadas con la creación y eliminación de seguimientos, la consulta de usuarios relacionados y la visualización de estadísticas, todas ellas persiguen el mismo objetivo funcional, por lo que es lo suficientemente **pequeña** como para tratarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que un usuario puede seguir a otro y dejar de seguirlo correctamente, que las listas de seguidores y seguidos reflejan las relaciones existentes y que las cifras mostradas en los perfiles se actualizan cuando se producen cambios. También puede comprobarse que el sistema evita registrar seguimientos duplicados y que un usuario no puede seguirse a sí mismo.

#### Tamaño

La historia se considera de **tamaño mediano** porque requiere establecer y gestionar relaciones entre diferentes cuentas de usuario, implementar las operaciones necesarias para seguir y dejar de seguir perfiles y desarrollar mecanismos de consulta de seguidores y seguidos. Además, es necesario calcular y mostrar correctamente las cifras correspondientes en cada perfil, garantizando que se actualicen cuando cambian las relaciones de seguimiento. Aunque implica trabajar con relaciones entre entidades y mantener la coherencia de la información, su complejidad es moderada porque utiliza operaciones habituales de almacenamiento, consulta y eliminación de datos.

#### Prioridad

La historia tiene **prioridad media** porque incorpora una funcionalidad social importante que permite establecer conexiones entre usuarios y favorece la creación de una comunidad dentro de la plataforma. El seguimiento de perfiles facilita el descubrimiento de personas con intereses similares y proporciona una base para otras funcionalidades, como las notificaciones de nuevos seguidores o la consulta de actividad de otros usuarios. Sin embargo, no resulta imprescindible para las operaciones principales del sistema, como buscar obras, valorarlas, publicar reseñas o gestionar listas personales. Aunque aporta un valor significativo a la interacción social y al crecimiento de la comunidad, la plataforma puede funcionar inicialmente sin disponer de esta funcionalidad.

---

### Historia 7.2

**Como usuario, quiero enviar solicitudes de amistad para compartir contenido privado con otros usuarios.**

#### Criterios de aceptación

- Puedo enviar solicitudes.
- Puedo aceptarlas o rechazarlas.
- Puedo eliminarlas.
- Solo los amigos acceden al contenido restringido.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de cuentas de usuario y de mecanismos de privacidad que permitan restringir el acceso a determinados contenidos. Sin embargo, la gestión de solicitudes y relaciones de amistad puede desarrollarse de forma **independiente** dentro del sistema social de la plataforma, sin depender directamente de otras funcionalidades adicionales para aportar valor.
- **N**: La historia es **negociable**, puesto que el diseño de las solicitudes de amistad, la forma de notificarlas, los mecanismos utilizados para aceptarlas o rechazarlas y la presentación de las relaciones de amistad pueden ajustarse según las necesidades del cliente. También pueden negociarse los procedimientos para cancelar solicitudes pendientes o eliminar amistades existentes.
- **V**: Aporta **valor** al usuario porque le permite establecer relaciones de confianza con otros miembros de la plataforma y compartir contenido restringido únicamente con las personas que haya aceptado como amigos. Además, proporciona un mayor control sobre la privacidad de su actividad, favorece las interacciones sociales y facilita la creación de grupos de usuarios con intereses culturales compartidos.
- **E**: El esfuerzo puede **estimarse** a partir de los criterios de aceptación, que especifican la necesidad de enviar solicitudes de amistad, aceptarlas, rechazarlas o eliminarlas y restringir el acceso a determinados contenidos exclusivamente a los amigos. Esto permite identificar las tareas necesarias para gestionar los estados de las solicitudes, almacenar las relaciones de amistad y aplicar las comprobaciones de autorización correspondientes.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la gestión de relaciones de amistad entre usuarios. Aunque incluye diferentes operaciones relacionadas con las solicitudes, la confirmación de amistades y el control de acceso a contenido restringido, todas ellas persiguen el mismo objetivo funcional. Sin embargo, debido a la integración con los mecanismos de privacidad, podría dividirse en historias más **pequeñas** para facilitar su desarrollo y verificación.
- **T**: La historia puede **probarse** verificando que un usuario puede enviar solicitudes de amistad a otros usuarios, que los destinatarios pueden aceptarlas o rechazarlas y que las solicitudes pueden eliminarse correctamente. También puede comprobarse que las relaciones de amistad se registran únicamente cuando una solicitud es aceptada y que solo los usuarios reconocidos como amigos pueden acceder al contenido configurado como restringido para ellos.

#### Tamaño

La historia se considera de **tamaño grande** porque requiere desarrollar un sistema de solicitudes de amistad que permita gestionar diferentes estados, como pendiente, aceptada o rechazada, y mantener correctamente las relaciones entre usuarios. Además, es necesario implementar operaciones para enviar, aceptar, rechazar y eliminar solicitudes, evitando situaciones inconsistentes como solicitudes duplicadas o relaciones no autorizadas. La integración con los mecanismos de privacidad aumenta la complejidad, ya que es necesario comprobar las relaciones de amistad antes de permitir el acceso a determinados contenidos. Esta combinación de gestión de estados, relaciones entre usuarios y controles de autorización implica un esfuerzo considerable.

#### Prioridad

La historia tiene **prioridad media** porque mejora las posibilidades de interacción social y permite compartir contenido privado con un grupo de usuarios de confianza. Esta funcionalidad complementa los mecanismos de privacidad del perfil y favorece la creación de relaciones más cercanas dentro de la comunidad. Además, proporciona una base para gestionar contenidos visibles únicamente para amigos. Sin embargo, no resulta imprescindible para las operaciones principales de la plataforma, como buscar obras, valorarlas, publicar reseñas o gestionar listas personales. Aunque aporta un valor importante a la experiencia social y al control de la información compartida, su implementación puede realizarse después de las funcionalidades esenciales del sistema.

---

### Historia 7.3

**Como usuario, quiero comentar las reseñas de otros usuarios para intercambiar opiniones.**

#### Criterios de aceptación

- Puedo crear comentarios.
- Puedo editarlos.
- Puedo eliminarlos.
- El autor recibe una notificación.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de un sistema de reseñas y de cuentas de usuario para asociar los comentarios a sus respectivos autores. Además, necesita integrarse con el sistema de notificaciones para informar al autor de la reseña. Sin embargo, la gestión de comentarios puede desarrollarse de forma **independiente** dentro del sistema de interacción social, sin depender directamente de otras funcionalidades adicionales para aportar valor.
- **N**: La historia es **negociable**, puesto que el diseño de la sección de comentarios, la forma de presentarlos, los mecanismos utilizados para editarlos o eliminarlos y el formato de las notificaciones pueden ajustarse según las necesidades del cliente. También pueden negociarse aspectos como la longitud máxima de los comentarios o su orden de visualización.
- **V**: Aporta **valor** al usuario porque le permite intercambiar opiniones sobre las obras culturales a través de las reseñas publicadas por otros miembros de la plataforma. Además, fomenta el debate, facilita la comunicación entre usuarios y enriquece el contenido de las reseñas mediante diferentes puntos de vista. La notificación al autor favorece la continuidad de las conversaciones y contribuye a aumentar la participación dentro de la comunidad.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican la necesidad de permitir crear, editar y eliminar comentarios, así como notificar al autor de la reseña cuando recibe una nueva interacción. Esto permite identificar las tareas necesarias para gestionar los comentarios, asociarlos a las reseñas y usuarios correspondientes e integrar su creación con el sistema de notificaciones.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la interacción entre usuarios mediante comentarios en las reseñas. Aunque incluye diferentes operaciones relacionadas con la creación, modificación y eliminación de comentarios, así como la generación de notificaciones, todas ellas persiguen el mismo objetivo funcional. Por ello, es lo suficientemente **pequeña** como para abordarse como una única historia de usuario, aunque su implementación podría organizarse en tareas técnicas diferenciadas.
- **T**: La historia puede **probarse** verificando que el usuario puede publicar comentarios en las reseñas de otros usuarios, modificar sus propios comentarios y eliminarlos correctamente. También puede comprobarse que los comentarios quedan asociados a la reseña y al usuario correspondiente, que otros usuarios no pueden modificar ni eliminar comentarios ajenos y que el autor de la reseña recibe una notificación cuando se publica un nuevo comentario.

#### Tamaño

La historia se considera de **tamaño mediano** porque requiere desarrollar mecanismos para crear, editar y eliminar comentarios asociados a las reseñas, establecer relaciones entre comentarios, usuarios y reseñas e implementar comprobaciones de autorización para garantizar que cada usuario solo pueda modificar o eliminar sus propias publicaciones. Además, es necesario integrar la creación de comentarios con el sistema de notificaciones para informar al autor de la reseña. Aunque implica trabajar con diferentes entidades y funcionalidades existentes, su complejidad es moderada porque utiliza operaciones habituales de gestión de información y puede aprovechar los mecanismos de autenticación y notificaciones ya disponibles en la plataforma.

#### Prioridad

La historia tiene **prioridad media** porque mejora la interacción social dentro de la plataforma al permitir que los usuarios intercambien opiniones y participen en conversaciones sobre las reseñas publicadas. Esta funcionalidad fomenta la participación de la comunidad, enriquece el contenido generado por los usuarios y facilita el intercambio de diferentes perspectivas sobre las obras culturales. Sin embargo, no resulta imprescindible para las operaciones principales del sistema, como buscar obras, valorarlas, publicar reseñas o gestionar listas personales. Aunque aporta un valor importante a la experiencia social y al desarrollo de la comunidad, la plataforma puede funcionar inicialmente sin disponer de comentarios en las reseñas.

---

### Historia 7.4

**Como usuario, quiero indicar que una reseña me ha gustado para reconocer el contenido útil.**

#### Criterios de aceptación

- Puedo dar un "me gusta".
- Puedo retirarlo.
- El contador se actualiza.
- El autor recibe una notificación.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de un sistema de reseñas y de cuentas de usuario para registrar las interacciones. Además, necesita integrarse con el sistema de notificaciones para informar al autor de la reseña. Sin embargo, la gestión de los "me gusta" puede desarrollarse de forma **independiente** dentro del sistema de interacción social, sin depender directamente de otras funcionalidades adicionales para aportar valor.
- **N**: La historia es **negociable**, puesto que el diseño del botón de "me gusta", la forma de presentar el contador, los mecanismos utilizados para actualizarlo o el formato de las notificaciones pueden ajustarse según las necesidades del cliente. También pueden negociarse aspectos relacionados con la presentación visual de las reseñas que han recibido esta interacción.
- **V**: Aporta **valor** al usuario porque le permite reconocer las reseñas que considera interesantes o útiles y expresar su valoración positiva sobre el contenido publicado por otros miembros de la plataforma. Además, proporciona a los autores información sobre la recepción de sus opiniones, fomenta la participación de la comunidad y facilita la identificación de reseñas que han despertado mayor interés entre los usuarios.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican la necesidad de permitir dar y retirar un "me gusta", actualizar el contador correspondiente y notificar al autor de la reseña. Esto permite identificar las tareas necesarias para registrar las interacciones, gestionar su eliminación, mantener actualizado el número de valoraciones positivas e integrar la funcionalidad con el sistema de notificaciones.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la gestión de los "me gusta" en las reseñas publicadas por los usuarios. Aunque incluye diferentes operaciones relacionadas con el registro y la eliminación de interacciones, la actualización de contadores y la generación de notificaciones, todas ellas persiguen el mismo objetivo funcional, por lo que es lo suficientemente **pequeña** como para tratarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que el usuario puede dar un "me gusta" a una reseña y retirarlo posteriormente, que el contador aumenta o disminuye correctamente según la acción realizada y que el autor recibe una notificación cuando otro usuario indica que le ha gustado su reseña. También puede comprobarse que un mismo usuario no puede registrar varios "me gusta" simultáneos sobre una misma reseña.

#### Tamaño

La historia se considera de **tamaño mediano** porque requiere implementar mecanismos para registrar y eliminar los "me gusta" asociados a las reseñas, establecer relaciones entre usuarios y reseñas y mantener actualizado el contador de interacciones. Además, es necesario evitar registros duplicados y garantizar que los cambios se reflejen correctamente en la interfaz. La integración con el sistema de notificaciones añade cierta complejidad, ya que debe generarse un aviso para el autor cuando se registra una nueva interacción. Aunque implica trabajar con diferentes entidades y funcionalidades existentes, su implementación se basa principalmente en operaciones habituales de almacenamiento, consulta y eliminación de información.

#### Prioridad

La historia tiene **prioridad media** porque mejora la interacción social dentro de la plataforma al permitir que los usuarios reconozcan las reseñas que consideran útiles o interesantes. Esta funcionalidad fomenta la participación, proporciona reconocimiento a los autores y contribuye a identificar contenido valorado positivamente por la comunidad. Sin embargo, no resulta imprescindible para las operaciones principales del sistema, como buscar obras, valorarlas, publicar reseñas o gestionar listas personales. Aunque aporta un valor importante a la experiencia social y al reconocimiento del contenido generado por los usuarios, la plataforma puede funcionar correctamente sin disponer inicialmente de esta funcionalidad.

---

### Historia 7.5

**Como usuario, quiero compartir una lista pública mediante un enlace para recomendar contenido a otras personas.**

#### Criterios de aceptación

- Cada lista pública dispone de una URL única.
- Puedo copiar la URL.
- Los usuarios autorizados pueden acceder.
- La lista mantiene su configuración de privacidad.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de un sistema de gestión de listas y de mecanismos de privacidad que permitan controlar el acceso a su contenido. Sin embargo, la generación y utilización de enlaces para compartir listas públicas puede desarrollarse de forma **independiente**, aprovechando la información y los permisos ya establecidos en la plataforma, sin depender directamente de otras funcionalidades adicionales para aportar valor.
- **N**: La historia es **negociable**, puesto que el formato de las URL, el diseño del botón para copiar el enlace, la forma de presentar la opción de compartir o los mecanismos utilizados para informar al usuario de que el enlace se ha copiado correctamente pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al usuario porque le permite compartir fácilmente sus listas públicas con otras personas, facilitando la recomendación de obras culturales tanto dentro como fuera de la plataforma. Además, favorece la difusión del contenido creado por los usuarios, fomenta la interacción social y proporciona una forma sencilla de acceder a selecciones de obras organizadas según diferentes intereses y preferencias.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican la necesidad de proporcionar una URL única para cada lista pública, permitir copiarla, garantizar el acceso a los usuarios autorizados y respetar la configuración de privacidad. Esto permite identificar las tareas necesarias para generar los enlaces, incorporar la opción de compartir y comprobar los permisos de acceso correspondientes.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la posibilidad de compartir listas públicas mediante enlaces. Aunque incluye diferentes aspectos relacionados con la generación de URL, su copia y la comprobación de permisos, todos ellos persiguen el mismo objetivo funcional, por lo que es lo suficientemente **pequeña** como para tratarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que cada lista pública dispone de una URL única, que el usuario puede copiarla correctamente y que el enlace permite acceder a la lista correspondiente. También puede comprobarse que los usuarios autorizados pueden consultar su contenido y que, si la lista cambia su configuración de privacidad, el enlace sigue respetando las restricciones de acceso establecidas.

#### Tamaño

La historia se considera de **tamaño pequeño** porque requiere proporcionar una dirección única para cada lista pública, incorporar un mecanismo que permita copiarla y garantizar que el acceso mediante el enlace respete la configuración de privacidad existente. Su implementación puede aprovechar las rutas de navegación, la identificación de listas y los controles de autorización ya desarrollados en la plataforma. Aunque es necesario comprobar que los enlaces funcionan correctamente y que no permiten acceder a contenido restringido, no requiere desarrollar nuevas estructuras complejas ni implementar procesos avanzados de tratamiento de información.

#### Prioridad

La historia tiene **prioridad baja** porque proporciona una funcionalidad complementaria orientada a facilitar la difusión de listas públicas y el intercambio de recomendaciones entre usuarios. Aunque permite compartir contenido de manera sencilla y favorece la visibilidad de las listas creadas en la plataforma, no resulta imprescindible para las operaciones principales del sistema. Los usuarios pueden seguir creando, modificando y consultando sus listas, así como explorar las listas públicas de otros miembros, sin necesidad de compartirlas mediante enlaces. Por ello, aunque mejora la experiencia social y amplía las posibilidades de difusión del contenido cultural, su ausencia no afecta al funcionamiento esencial de la plataforma.

---


## 8. Moderación y administración


### Historia 8.1

**Como moderador, quiero revisar las obras enviadas por autores para garantizar la calidad del catálogo.**

#### Criterios de aceptación

- Puedo aprobar obras.
- Puedo rechazar obras.
- Puedo escribir una justificación.
- El autor recibe una notificación.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de un sistema de envío de obras por parte de los autores y de mecanismos de autenticación y autorización que permitan identificar a los moderadores. Además, necesita integrarse con el sistema de notificaciones para informar a los autores sobre las decisiones tomadas. Sin embargo, el proceso de revisión y aprobación de obras puede desarrollarse de forma **independiente** dentro de la gestión del catálogo, sin depender directamente de otras funcionalidades adicionales para aportar valor.
- **N**: La historia es **negociable**, puesto que el diseño de la interfaz de moderación, los criterios utilizados para aprobar o rechazar obras, la forma de introducir las justificaciones o el contenido de las notificaciones enviadas a los autores pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al moderador porque le permite supervisar las obras enviadas por los autores y decidir cuáles cumplen los requisitos necesarios para formar parte del catálogo. Además, contribuye a mantener la calidad y fiabilidad de la información disponible en la plataforma, evita la publicación de contenido inadecuado o incorrecto y proporciona a los autores información sobre el resultado de la revisión.
- **E**: El esfuerzo puede **estimarse** a partir de los criterios de aceptación, que especifican la necesidad de permitir aprobar y rechazar obras, registrar una justificación y notificar al autor correspondiente. Esto permite identificar las tareas necesarias para gestionar los estados de revisión, almacenar las decisiones de moderación, desarrollar la interfaz correspondiente e integrar el proceso con el sistema de notificaciones.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la revisión de obras enviadas por autores antes de su incorporación al catálogo. Aunque incluye diferentes operaciones relacionadas con la aprobación, el rechazo, la justificación de decisiones y el envío de notificaciones, todas ellas persiguen el mismo objetivo funcional, por lo que es lo suficientemente **pequeña** como para abordarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que un moderador puede consultar las obras pendientes de revisión, aprobarlas o rechazarlas y registrar una justificación asociada a su decisión. También puede comprobarse que el estado de la obra se actualiza correctamente, que únicamente los usuarios con permisos de moderación pueden realizar estas acciones y que el autor recibe una notificación con el resultado de la revisión.

#### Tamaño

La historia se considera de **tamaño grande** porque requiere desarrollar un sistema de revisión de obras que permita gestionar diferentes estados, como pendiente, aprobada o rechazada, y controlar su incorporación al catálogo. Además, es necesario implementar una interfaz específica para los moderadores, establecer permisos de acceso, almacenar las decisiones y justificaciones e integrar el proceso con el sistema de notificaciones. La combinación de gestión de estados, control de autorizaciones y comunicación con los autores introduce una complejidad considerable, especialmente por la necesidad de garantizar que únicamente las obras aprobadas se incorporen al catálogo público.

#### Prioridad

La historia tiene **prioridad alta** porque resulta fundamental para garantizar la calidad, coherencia y fiabilidad del catálogo cuando los autores pueden enviar sus propias obras. Esta funcionalidad permite supervisar el contenido antes de su publicación, evitar la incorporación de información incorrecta o inadecuada y mantener un control sobre las obras disponibles para los usuarios. Además, proporciona un procedimiento organizado para comunicar las decisiones de moderación a los autores. Su ausencia impediría establecer un proceso de validación adecuado para las obras enviadas, lo que podría afectar directamente a la calidad y credibilidad de la plataforma.

---

### Historia 8.2

**Como usuario, quiero reportar contenido inapropiado para contribuir a una comunidad segura.**

#### Criterios de aceptación

- Puedo seleccionar un motivo.
- El reporte queda registrado.
- Los moderadores pueden revisarlo.
- El sistema almacena su estado.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de contenido publicado por los usuarios y de mecanismos de autenticación y autorización que permitan identificar a los moderadores. Sin embargo, el sistema de reportes puede desarrollarse de forma **independiente** dentro de las herramientas de moderación, utilizando la información existente en la plataforma sin depender directamente de otras funcionalidades adicionales para aportar valor.
- **N**: La historia es **negociable**, puesto que los motivos disponibles para realizar un reporte, el diseño del formulario, los estados utilizados para gestionar las denuncias o la forma de presentar los reportes a los moderadores pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al usuario porque le permite comunicar la existencia de contenido que considera inapropiado y participar activamente en el mantenimiento de una comunidad segura y respetuosa. Además, facilita la detección de publicaciones problemáticas, proporciona a los moderadores información para evaluar posibles incumplimientos de las normas y contribuye a mejorar la confianza de los usuarios en la plataforma.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican la necesidad de permitir seleccionar un motivo, registrar el reporte, facilitar su revisión por parte de los moderadores y almacenar su estado. Esto permite identificar las tareas necesarias para desarrollar el formulario de reporte, gestionar su almacenamiento, establecer los permisos de revisión y mantener actualizada la información sobre su estado.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la gestión de reportes de contenido inapropiado. Aunque incluye diferentes aspectos relacionados con la creación, el almacenamiento, la revisión y el seguimiento de los reportes, todos ellos persiguen el mismo objetivo funcional, por lo que es lo suficientemente **pequeña** como para abordarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que el usuario puede seleccionar un motivo y enviar un reporte sobre un contenido determinado, que la información queda registrada correctamente y que los moderadores pueden consultarla para su revisión. También puede comprobarse que cada reporte dispone de un estado almacenado, que este se actualiza correctamente durante el proceso de moderación y que los usuarios sin permisos no pueden acceder a las herramientas de revisión.

#### Tamaño

La historia se considera de **tamaño mediano** porque requiere desarrollar un mecanismo para registrar reportes asociados a contenidos de la plataforma, permitir seleccionar motivos predefinidos y almacenar la información necesaria para su posterior revisión. Además, es necesario implementar una interfaz que permita a los moderadores consultar los reportes y gestionar sus estados, garantizando que únicamente los usuarios autorizados puedan realizar estas operaciones. Aunque implica trabajar con diferentes entidades, establecer permisos de acceso y gestionar estados, su complejidad es moderada porque utiliza principalmente operaciones habituales de creación, consulta y actualización de información.

#### Prioridad

La historia tiene **prioridad alta** porque contribuye directamente a mantener un entorno seguro y respetuoso dentro de la plataforma. Permitir que los usuarios reporten contenido inapropiado facilita la detección de posibles incumplimientos de las normas de la comunidad y proporciona a los moderadores herramientas para supervisar las publicaciones. Además, ayuda a prevenir la permanencia de contenido perjudicial y mejora la confianza de los usuarios en el sistema. Su ausencia dificultaría la identificación y gestión de comportamientos o publicaciones inadecuadas, por lo que resulta importante incorporarla como parte de las funcionalidades esenciales de seguridad y moderación.

---

### Historia 8.3

**Como administrador, quiero suspender usuarios que incumplen las normas para proteger la comunidad.**

#### Criterios de aceptación

- Puedo suspender una cuenta.
- Puedo restaurarla.
- Existe un historial de sanciones.
- Las cuentas suspendidas no pueden iniciar sesión.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de un sistema de cuentas de usuario, mecanismos de autenticación y roles de administración para gestionar las suspensiones. Sin embargo, el control de sanciones puede desarrollarse de forma **independiente** dentro de las herramientas de administración, sin depender directamente de otras funcionalidades de moderación para aportar valor.
- **N**: La historia es **negociable**, puesto que los motivos de suspensión, la duración de las sanciones, el diseño de la interfaz de administración, la información almacenada en el historial o los procedimientos utilizados para restaurar cuentas pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al administrador porque le permite actuar frente a usuarios que incumplen las normas de la plataforma, restringiendo temporal o permanentemente su acceso cuando sea necesario. Además, contribuye a proteger a la comunidad, prevenir comportamientos perjudiciales y mantener un entorno seguro y respetuoso. El historial de sanciones facilita el seguimiento de las medidas aplicadas y proporciona información útil para futuras decisiones administrativas.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican la necesidad de permitir suspender y restaurar cuentas, mantener un historial de sanciones e impedir el inicio de sesión de los usuarios suspendidos. Esto permite identificar las tareas necesarias para gestionar los estados de las cuentas, registrar las sanciones, desarrollar las herramientas de administración e integrar las restricciones con el sistema de autenticación.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la gestión de suspensiones de cuentas de usuario. Aunque incluye diferentes operaciones relacionadas con la aplicación y retirada de sanciones, el almacenamiento de su historial y la restricción del acceso, todas ellas persiguen el mismo objetivo funcional. Por ello, es lo suficientemente **pequeña** como para abordarse como una única historia de usuario, aunque su implementación podría organizarse en tareas técnicas diferenciadas.
- **T**: La historia puede **probarse** verificando que un administrador puede suspender una cuenta y restaurarla posteriormente, que cada sanción queda registrada correctamente en el historial y que los usuarios suspendidos no pueden iniciar sesión. También puede comprobarse que las cuentas restauradas recuperan el acceso, que los usuarios sin permisos administrativos no pueden aplicar sanciones y que el historial conserva la información de las suspensiones anteriores.

#### Tamaño

La historia se considera de **tamaño grande** porque requiere desarrollar mecanismos para gestionar los estados de las cuentas de usuario, aplicar y retirar suspensiones y mantener un historial de sanciones que permita consultar las medidas administrativas adoptadas. Además, es necesario integrar estas restricciones con el sistema de autenticación para impedir que las cuentas suspendidas puedan iniciar sesión y garantizar que únicamente los administradores autorizados puedan modificar su estado. La combinación de gestión de permisos, almacenamiento de sanciones, control de acceso y mantenimiento del historial introduce una complejidad considerable, especialmente por la necesidad de garantizar la seguridad y coherencia de la información.

#### Prioridad

La historia tiene **prioridad alta** porque proporciona una herramienta fundamental para proteger a la comunidad frente a usuarios que incumplen las normas de comportamiento de la plataforma. La posibilidad de suspender cuentas permite actuar ante situaciones de abuso, evitar la continuidad de conductas perjudiciales y mantener un entorno seguro para el resto de los usuarios. Además, la restauración de cuentas y el historial de sanciones facilitan una gestión organizada y controlada de las medidas administrativas. Su ausencia limitaría la capacidad de respuesta ante incumplimientos graves y podría afectar a la seguridad, la confianza y el correcto funcionamiento de la comunidad.

---


### Historia 8.4

**Como moderador, quiero nombrar y retirar moderadores para gestionar el equipo de moderación de la plataforma.**

#### Criterios de aceptación

- Puedo buscar usuarios por su nombre.
- Puedo darle el rol de moderador a otro usuario.
- Puedo quitar el rol de moderador a otro moderador.
- Solo los moderadores pueden realizar estas acciones.
- No puedo quitarme a mí mismo el rol de moderador.

#### Criterio INVEST

- **I**: Depende de la autenticación y de los roles de usuario, que ya existen. La gestión de moderadores puede desarrollarse de forma **independiente** del resto de la moderación (validación de obras, reportes y sanciones) y aporta valor por sí sola. Se separa de H8.1 porque era la parte que quedaba pendiente de esa historia.
- **N**: Es **negociable**: la interfaz de búsqueda, el número máximo de resultados o los mensajes mostrados pueden ajustarse según las necesidades del cliente, siempre que se mantengan los permisos y las restricciones indicadas.
- **V**: Aporta **valor** a los moderadores porque les permite repartir la carga de moderación y renovar el equipo sin tocar la base de datos a mano, y a la plataforma porque mantiene el control de quién puede moderar.
- **E**: Se puede **estimar** con claridad a partir de los criterios: una búsqueda de usuarios, dos operaciones (dar y quitar rol), la comprobación de permisos y una pantalla para el moderador.
- **S**: Se centra en una única funcionalidad de negocio, la gestión del rol de moderador, por lo que es lo bastante **pequeña** como para abordarse como una sola historia.
- **T**: Se puede **probar** comprobando que un moderador encuentra usuarios por nombre (con al menos 2 letras), que puede nombrar y retirar moderadores, que un usuario sin rol de moderador recibe un error de permisos, que no puede quitarse el rol a sí mismo y que un usuario inexistente da un error de "no encontrado".

#### Tamaño

La historia se considera de **tamaño mediano** porque requiere una búsqueda de usuarios, dos operaciones sobre el rol, la comprobación de permisos en el servidor y una pantalla propia, pero sin integraciones complejas con otras funcionalidades.

#### Prioridad

La historia tiene **prioridad media** porque completa la moderación (permite que haya más de una persona moderando) pero no es imprescindible para el funcionamiento principal de la plataforma, que ya puede moderarse con los moderadores existentes.

---

## 9. Gamificación

### Historia 9.1

**Como usuario, quiero conseguir insignias por mi actividad para aumentar mi motivación.**

#### Criterios de aceptación

- Existen al menos diez insignias predefinidas.
- Las insignias se conceden automáticamente cuando se cumplen sus requisitos.
- Las insignias se muestran en el perfil.
- El usuario recibe una notificación al desbloquear una insignia.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de información sobre la actividad de los usuarios y de un sistema de notificaciones para comunicar la obtención de insignias. Sin embargo, el mecanismo de concesión de insignias puede desarrollarse de forma **independiente** dentro del sistema de gamificación, utilizando los datos de actividad ya registrados en la plataforma sin depender directamente de otras funcionalidades adicionales para aportar valor.
- **N**: La historia es **negociable**, puesto que los tipos de insignias disponibles, los requisitos necesarios para conseguirlas, su diseño visual, la forma de mostrarlas en el perfil o el contenido de las notificaciones pueden ajustarse según las necesidades del cliente, siempre que se mantenga el mínimo de diez insignias y su concesión automática.
- **V**: Aporta **valor** al usuario porque le permite recibir reconocimiento por su participación y actividad dentro de la plataforma, aumentando su motivación para continuar utilizando sus funcionalidades. Además, las insignias proporcionan objetivos que alcanzar, permiten visualizar los logros obtenidos y fomentan la interacción con diferentes tipos de contenido cultural. Su presentación en el perfil también facilita compartir los logros personales con otros miembros de la comunidad.
- **E**: El esfuerzo puede **estimarse** a partir de los criterios de aceptación, que especifican la necesidad de definir al menos diez insignias, concederlas automáticamente cuando se cumplen sus requisitos, mostrarlas en el perfil y notificar al usuario cuando obtiene una nueva. Esto permite identificar las tareas necesarias para establecer las condiciones de desbloqueo, analizar la actividad registrada, almacenar las insignias obtenidas e integrar su concesión con el sistema de notificaciones.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la obtención automática de insignias por la actividad del usuario. Aunque incluye diferentes procesos relacionados con la definición de logros, la comprobación de requisitos, la concesión de recompensas y la generación de notificaciones, todos ellos persiguen el mismo objetivo funcional. Sin embargo, debido a la variedad de condiciones que pueden establecerse para las insignias, podría dividirse en historias más **pequeñas** para facilitar su desarrollo y seguimiento dentro de un sprint.
- **T**: La historia puede **probarse** verificando que existen al menos diez insignias predefinidas, que cada una se concede automáticamente cuando el usuario cumple los requisitos establecidos y que las insignias obtenidas aparecen correctamente en su perfil. También puede comprobarse que el usuario recibe una notificación al desbloquear una nueva insignia y que el sistema evita conceder varias veces una misma insignia cuando no corresponde.

#### Tamaño

La historia se considera de **tamaño grande** porque requiere desarrollar un sistema de gamificación capaz de analizar la actividad de los usuarios y comprobar automáticamente el cumplimiento de diferentes condiciones para conceder insignias. Además, es necesario definir y almacenar al menos diez logros con sus respectivos requisitos, gestionar las insignias obtenidas por cada usuario y mostrarlas en su perfil. La integración con el sistema de notificaciones y la necesidad de detectar correctamente los eventos que provocan el desbloqueo de recompensas aumentan la complejidad de la implementación. También resulta necesario garantizar que las insignias se concedan de forma coherente y que no se produzcan asignaciones duplicadas o incorrectas.

#### Prioridad

La historia tiene **prioridad baja** porque proporciona una funcionalidad complementaria de gamificación orientada a aumentar la motivación y la participación de los usuarios dentro de la plataforma. La obtención de insignias puede incentivar la realización de valoraciones, la publicación de reseñas y la exploración de nuevas obras, además de ofrecer reconocimiento por la actividad realizada. Sin embargo, no resulta imprescindible para las operaciones principales del sistema, como buscar obras, gestionar listas personales o consultar contenido cultural. Aunque puede contribuir a mejorar la participación y la fidelización de los usuarios, su ausencia no afecta al funcionamiento esencial de la plataforma.

---

### Historia 9.2

**Como usuario, quiero disponer de un nivel de experiencia para visualizar mi participación en la plataforma.**

#### Criterios de aceptación

- El sistema asigna puntos por actividades definidas en la plataforma.
- Existe un nivel asociado a la cantidad de puntos acumulados.
- Se muestra el progreso hacia el siguiente nivel.
- Otros usuarios pueden consultar el nivel alcanzado.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de información sobre las actividades realizadas por los usuarios para asignar los puntos correspondientes. Sin embargo, el sistema de experiencia y niveles puede desarrollarse de forma **independiente** dentro de los mecanismos de gamificación, utilizando la actividad registrada en la plataforma sin depender directamente de otras funcionalidades adicionales para aportar valor.
- **N**: La historia es **negociable**, puesto que las actividades que otorgan puntos, la cantidad de experiencia asignada a cada acción, los requisitos necesarios para alcanzar nuevos niveles o la forma de representar visualmente el progreso pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al usuario porque le permite visualizar su participación dentro de la plataforma mediante un sistema de puntos y niveles que refleja su actividad acumulada. Además, proporciona objetivos de progresión, fomenta la realización de nuevas actividades y aumenta la motivación para continuar interactuando con el contenido cultural. La posibilidad de mostrar el nivel alcanzado a otros usuarios también contribuye al reconocimiento de la participación dentro de la comunidad.
- **E**: El esfuerzo puede **estimarse** a partir de los criterios de aceptación, que especifican la necesidad de asignar puntos por determinadas actividades, calcular un nivel según la experiencia acumulada, mostrar el progreso hacia el siguiente nivel y permitir que otros usuarios consulten el nivel alcanzado. Esto permite identificar las tareas necesarias para definir las reglas de puntuación, registrar la experiencia obtenida, calcular los niveles y desarrollar su presentación en los perfiles.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la gestión de la experiencia y los niveles de participación de los usuarios. Aunque incluye diferentes procesos relacionados con la asignación de puntos, el cálculo de niveles, la representación del progreso y la visualización pública de los resultados, todos ellos persiguen el mismo objetivo funcional. Por ello, es lo suficientemente **pequeña** como para abordarse como una única historia de usuario, aunque su implementación podría organizarse en tareas técnicas diferenciadas.
- **T**: La historia puede **probarse** verificando que el sistema asigna correctamente los puntos establecidos cuando un usuario realiza una actividad que genera experiencia, que el nivel se calcula según la cantidad acumulada y que el progreso hacia el siguiente nivel se muestra de forma correcta. También puede comprobarse que el nivel aumenta cuando se alcanza el umbral correspondiente y que otros usuarios pueden consultar el nivel obtenido desde el perfil.

#### Tamaño

La historia se considera de **tamaño grande** porque requiere desarrollar un sistema capaz de registrar y acumular puntos de experiencia a partir de diferentes actividades realizadas por los usuarios. Además, es necesario establecer reglas de puntuación, definir los umbrales correspondientes a cada nivel y calcular automáticamente el progreso hacia el siguiente. La integración con distintas funcionalidades de la plataforma, como las valoraciones, reseñas y otras formas de participación, aumenta la complejidad de la implementación. También es necesario garantizar que los puntos se asignen correctamente, evitar duplicaciones indebidas y presentar la información de experiencia y niveles de forma clara en los perfiles de usuario.

#### Prioridad

La historia tiene **prioridad baja** porque proporciona una funcionalidad complementaria de gamificación orientada a fomentar la participación y aumentar la motivación de los usuarios. El sistema de experiencia y niveles permite reconocer la actividad realizada, establecer objetivos de progresión y favorecer la interacción continua con la plataforma. Sin embargo, no resulta imprescindible para las operaciones principales del sistema, como buscar obras, valorarlas, publicar reseñas o gestionar listas personales. Aunque puede contribuir a mejorar la participación y la fidelización de los usuarios, su ausencia no afecta al funcionamiento esencial de la plataforma.

---

### Historia 9.3

**Como usuario, quiero consultar mis logros desbloqueados para hacer seguimiento de mis objetivos dentro de la plataforma.**

#### Criterios de aceptación

- Existe una sección de logros.
- Los logros muestran su fecha de obtención.
- Los logros conseguidos se distinguen de los bloqueados.
- Puedo consultar los requisitos para conseguir cada logro.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de un sistema de logros que permita definir sus requisitos y registrar cuáles ha desbloqueado cada usuario. Sin embargo, la consulta y visualización de estos logros puede desarrollarse de forma **independiente** dentro del sistema de gamificación, utilizando la información previamente almacenada sin depender directamente de otros mecanismos adicionales para aportar valor.
- **N**: La historia es **negociable**, puesto que el diseño de la sección de logros, la forma de distinguir visualmente los logros conseguidos de los bloqueados, el formato de las fechas o la presentación de los requisitos necesarios para desbloquear cada logro pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al usuario porque le permite consultar los logros obtenidos y conocer los objetivos que todavía tiene pendientes dentro de la plataforma. Además, facilita el seguimiento de su participación, proporciona reconocimiento por las actividades realizadas y fomenta la motivación para continuar utilizando las diferentes funcionalidades disponibles. La posibilidad de consultar los requisitos de cada logro también ayuda a establecer objetivos personales y comprender qué acciones son necesarias para alcanzarlos.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican la necesidad de disponer de una sección de logros, mostrar las fechas de obtención, diferenciar los logros desbloqueados de los bloqueados y permitir consultar sus requisitos. Esto permite identificar las tareas necesarias para recuperar la información de los logros, asociarla a cada usuario, desarrollar su representación visual y mostrar los detalles correspondientes.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la consulta y el seguimiento de los logros del usuario. Aunque incluye diferentes aspectos relacionados con la presentación de logros, las fechas de obtención, sus estados y los requisitos de desbloqueo, todos ellos persiguen el mismo objetivo funcional. Por ello, es lo suficientemente **pequeña** como para abordarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que el usuario puede acceder a una sección específica de logros, que los logros desbloqueados muestran correctamente su fecha de obtención y que se distinguen visualmente de aquellos que todavía permanecen bloqueados. También puede comprobarse que los requisitos de cada logro pueden consultarse y que la información mostrada coincide con los logros realmente obtenidos por el usuario.

#### Tamaño

La historia se considera de **tamaño mediano** porque requiere desarrollar una sección específica para consultar los logros disponibles y representar su estado según la actividad de cada usuario. Además, es necesario recuperar las fechas de obtención de los logros desbloqueados, mostrar los requisitos correspondientes y establecer una diferenciación visual clara entre los logros conseguidos y los pendientes. Aunque depende de que exista un sistema previo de registro y concesión de logros, su implementación se centra principalmente en la consulta y presentación de información ya almacenada, por lo que no requiere desarrollar nuevos mecanismos complejos de cálculo o asignación de recompensas.

#### Prioridad

La historia tiene **prioridad baja** porque proporciona una funcionalidad complementaria que mejora la experiencia de gamificación y facilita el seguimiento de los objetivos personales dentro de la plataforma. La consulta de logros permite reconocer la actividad realizada, visualizar los avances conseguidos y motivar a los usuarios para continuar participando. Sin embargo, no resulta imprescindible para las operaciones principales del sistema, como buscar obras, publicar reseñas, realizar valoraciones o gestionar listas personales. Aunque complementa el sistema de insignias y contribuye a mejorar la motivación y fidelización de los usuarios, su ausencia no afecta al funcionamiento esencial de la plataforma.


---


## 10. Aspecto y utilización de la plataforma

### Historia 10.1

**Como usuario, quiero que la interfaz sea consistente en toda la aplicación para navegar más fácilmente.**

#### Criterios de aceptación

- Los elementos de navegación mantienen la misma disposición en todas las páginas.
- Los colores y estilos visuales son consistentes en toda la aplicación.
- Los resultados de búsqueda utilizan el mismo formato de presentación.
- Las fichas técnicas siguen una estructura común para mostrar la información.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de las diferentes páginas y componentes de la aplicación para poder aplicar criterios de diseño comunes. Sin embargo, la definición de una estructura visual consistente puede desarrollarse de manera **independiente** de las funcionalidades específicas de cada sección, estableciendo patrones reutilizables para la navegación, los resultados de búsqueda y las fichas técnicas. Aunque su aplicación afecta a diferentes partes del sistema, no depende directamente de la lógica de negocio de cada funcionalidad para aportar valor.
- **N**: La historia es **negociable**, puesto que la distribución de los elementos de navegación, la paleta de colores, los estilos tipográficos, el diseño de los resultados de búsqueda o la organización de las fichas técnicas pueden ajustarse según las necesidades del cliente. También pueden modificarse los componentes visuales utilizados, siempre que se mantenga una estructura coherente y reconocible en las diferentes secciones de la aplicación.
- **V**: Aporta **valor** al usuario porque le permite navegar por la plataforma de manera más sencilla e intuitiva, al encontrar elementos y estructuras visuales similares en las diferentes páginas. Además, reduce el esfuerzo necesario para familiarizarse con nuevas secciones, facilita la localización de información y mejora la comprensión de los resultados de búsqueda y las fichas técnicas. Una interfaz consistente también contribuye a transmitir una imagen más organizada y profesional de la aplicación.
- **E**: El esfuerzo puede **estimarse** a partir de los criterios de aceptación, que especifican la necesidad de mantener una disposición uniforme de los elementos de navegación, utilizar colores y estilos consistentes, presentar los resultados de búsqueda mediante un formato común y establecer una estructura compartida para las fichas técnicas. Esto permite identificar las tareas necesarias para definir los patrones de diseño, desarrollar componentes reutilizables, adaptar las diferentes páginas y comprobar que se mantienen los mismos criterios visuales en toda la aplicación.
- **S**: La historia aborda un objetivo funcional concreto, que es garantizar la consistencia de la interfaz de usuario. Sin embargo, afecta a diferentes elementos y secciones de la plataforma, como la navegación, los resultados de búsqueda y las fichas técnicas. Debido a su alcance transversal, podría dividirse en historias más **pequeñas** centradas en cada conjunto de componentes para facilitar su implementación, revisión y seguimiento dentro de un sprint.
- **T**: La historia puede **probarse** verificando que los elementos de navegación mantienen una disposición coherente en las diferentes páginas, que los colores y estilos visuales siguen los mismos criterios y que los resultados de búsqueda presentan una estructura uniforme. También puede comprobarse que las fichas técnicas de los distintos tipos de obras utilizan una organización común para mostrar la información, respetando las particularidades de cada categoría. Además, pueden realizarse pruebas de navegación entre diferentes secciones para identificar posibles inconsistencias visuales o cambios inesperados en la disposición de los elementos.

#### Tamaño

La historia se considera de **tamaño grande** porque requiere revisar y unificar diferentes componentes visuales distribuidos por toda la aplicación. Además, es necesario definir criterios comunes de diseño, establecer estilos reutilizables y adaptar las páginas existentes para garantizar que los elementos de navegación, los resultados de búsqueda y las fichas técnicas mantengan una presentación coherente. La implementación puede implicar modificaciones en numerosas vistas y componentes, así como la realización de pruebas para comprobar que los cambios no afectan negativamente a las funcionalidades existentes. Aunque no requiere desarrollar procesos complejos de negocio, su alcance transversal y la cantidad de elementos que deben revisarse introducen un esfuerzo considerable.

#### Prioridad

La historia tiene **prioridad alta** porque la consistencia de la interfaz constituye un aspecto fundamental de la usabilidad y facilita que los usuarios comprendan y utilicen correctamente las diferentes funcionalidades de la plataforma. Mantener una estructura visual uniforme reduce la confusión durante la navegación, mejora la accesibilidad de la información y proporciona una experiencia más intuitiva. Además, establecer patrones comunes desde las primeras fases del desarrollo facilita la incorporación de nuevas páginas y funcionalidades sin generar diferencias innecesarias en su presentación. Por ello, aunque no añade una operación de negocio específica, resulta importante para garantizar una experiencia de usuario adecuada y mantener la calidad general de la aplicación.

---

### Historia 10.2

**Como usuario, quiero que las fichas técnicas presenten la información de manera clara para encontrar rápidamente los datos relevantes.**

#### Criterios de aceptación

- Los datos principales de la obra aparecen en una posición destacada.
- La información está agrupada en secciones claramente diferenciadas.
- Los enlaces relacionados son fácilmente identificables.
- La ficha mantiene una estructura uniforme para todos los tipos de obra.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de las fichas técnicas de las obras y de la información almacenada en el catálogo para poder organizar su presentación. Además, está relacionada con los criterios generales de consistencia visual de la plataforma. Sin embargo, la mejora de la estructura y organización de las fichas puede desarrollarse como una funcionalidad específica, sin depender directamente de otras operaciones del sistema para aportar **valor**.
- **N**: La historia es **negociable**, puesto que la disposición de los datos principales, la organización de las secciones, los estilos utilizados para destacar la información o la presentación de los enlaces relacionados pueden ajustarse según las necesidades del cliente. También puede modificarse la distribución de los elementos en función del tipo de obra, siempre que se mantenga una estructura general uniforme y se facilite la localización de los datos relevantes.
- **V**: Aporta **valor** al usuario porque le permite consultar la información de las obras de manera rápida, clara y organizada, reduciendo el tiempo necesario para localizar los datos que le interesan. Además, facilita la comprensión de las características de cada obra y mejora la navegación hacia contenido relacionado mediante enlaces fácilmente identificables. La utilización de una estructura común también permite que los usuarios se familiaricen con la presentación de las fichas y puedan consultar diferentes tipos de contenido cultural sin tener que adaptarse a diseños completamente distintos.
- **E**: El esfuerzo puede **estimarse** a partir de los criterios de aceptación, que especifican la necesidad de destacar los datos principales, agrupar la información en secciones diferenciadas, facilitar la identificación de los enlaces relacionados y mantener una estructura uniforme para todos los tipos de obra. Esto permite identificar las tareas necesarias para reorganizar los elementos de las fichas técnicas, establecer componentes visuales comunes, adaptar la presentación de la información y comprobar que el diseño funciona correctamente en las diferentes categorías de obras.
- **S**: La historia se centra en una única funcionalidad de negocio, que es mejorar la presentación y organización de la información en las fichas técnicas. Aunque incluye diferentes aspectos relacionados con la jerarquía visual, la agrupación de datos, la identificación de enlaces y la uniformidad entre categorías, todos ellos persiguen el mismo objetivo funcional. Por ello, es lo suficientemente **pequeña** como para abordarse como una única historia de usuario, especialmente si se utilizan componentes visuales reutilizables.
- **T**: La historia puede **probarse** verificando que los datos principales de cada obra aparecen en una posición destacada, que la información está organizada en secciones claramente diferenciadas y que los enlaces relacionados pueden identificarse y utilizarse fácilmente. También puede comprobarse que las fichas técnicas de libros, películas, series y videojuegos mantienen una estructura general uniforme, respetando los campos específicos de cada categoría. Además, pueden realizarse pruebas de navegación y revisión visual para detectar problemas de organización, legibilidad o presentación de la información.

#### Tamaño

La historia se considera de **tamaño mediano** porque requiere revisar y reorganizar la presentación de las fichas técnicas para mejorar la claridad de la información y mantener una estructura uniforme entre los diferentes tipos de obra. Además, es necesario establecer una jerarquía visual que destaque los datos principales, agrupar los campos relacionados en secciones diferenciadas y facilitar la identificación de los enlaces disponibles. Aunque implica adaptar varias vistas y comprobar que el diseño funciona correctamente para libros, películas, series y videojuegos, su implementación se centra principalmente en la organización y presentación de información ya existente. Por ello, supone un esfuerzo moderado y no requiere desarrollar nuevos mecanismos complejos de procesamiento de datos.

#### Prioridad

La historia tiene **prioridad alta** porque las fichas técnicas constituyen uno de los elementos principales de consulta dentro de la plataforma y su claridad influye directamente en la experiencia de navegación de los usuarios. Una presentación organizada permite localizar rápidamente la información relevante, comprender las características de las obras y acceder con facilidad al contenido relacionado. Además, mantener una estructura uniforme entre los diferentes tipos de obra reduce la confusión y contribuye a mejorar la usabilidad general del sistema. Por ello, aunque no incorpora nuevas operaciones de negocio, resulta importante para garantizar que una de las funcionalidades esenciales de la plataforma pueda utilizarse de manera cómoda y eficiente.

---


---

# Tamaño, prioridad y estado de las HU

Tabla generada a partir de las fichas de cada historia (54 historias). **Orden** = posición en el Product Backlog, solo para historias pendientes. El orden lo fija el Product Owner.


## 1. Gestión de las obras

| Historia | Tamaño | Prioridad | Estado | Orden |
|---|---|---|---|---|
| 1.1 Estado de obra | Pequeño | Alta | Hecha en S2 (reabierta en S4) | - |
| 1.2 Ficha técnica detallada | Grande | Media | Hecha en S1 | - |
| 1.3 Subir obra | Grande | Media | Hecha en S3-S5 | - |
| 1.4 Valoración por estrellas | Pequeño | Alta | Hecha en S2 | - |
| 1.5 Reseñas | Mediano | Alta | Hecha en S2 | - |
| 1.6 Crear listas | Mediano | Media | Hecha en S2 | - |
| 1.7 Añadir obras a listas | Pequeño | Media | Hecha en S2 | - |
| 1.8 Registrar progreso | Grande | Media | Hecha en S4 | - |
| 1.9 Marcar abandonada | Muy pequeño | Media | Hecha en S2-S4 | - |
| 1.10 Estadísticas | Grande | Baja | Hecha en S4 | - |
| 1.11 Exportar datos | Mediano | Baja | Hecha en S4 | - |
| 1.12 Valoraciones asociadas al usuario | Mediano | Alta | Hecha en S2, S5 | - |
| 1.13 Reseñas asociadas al usuario | Mediano | Alta | Hecha en S2, S5 | - |

## 2. Descubrir contenido

| Historia | Tamaño | Prioridad | Estado | Orden |
|---|---|---|---|---|
| 2.1 Disponibilidad en plataformas | Grande | Media | Hecha en S4-S5 | - |
| 2.2 Buscador unificado | Mediano | Alta | Hecha en S1 | - |
| 2.3 Filtros de búsqueda | Pequeño | Media | Hecha en S2 | - |
| 2.4 Obras similares | Mediano | Media | Hecha en S4 | - |
| 2.5 Recomendaciones por gustos | Grande | Media | Hecha en S5 | - |
| 2.6 Listas públicas | Mediano | Media | Hecha en S3 | - |
| 2.7 Tendencias | Grande | Media | Hecha en S5 | - |
| 2.8 Sugerencias en búsqueda | Mediano | Media | Hecha en S2 | - |
| 2.9 Ordenación de resultados | Mediano | Alta | Hecha en S5 | - |
| 2.10 Filtrado por idioma | Mediano | Media | Hecha en S5 | - |

## 3. Fichas técnicas de creadores

| Historia | Tamaño | Prioridad | Estado | Orden |
|---|---|---|---|---|
| 3.1 Ficha de creador | Mediano | Media | Hecha en S3 | - |
| 3.2 Filmografía/Bibliografía | Mediano | Media | Hecha en S3 | - |
| 3.3 Creadores relacionados | Grande | Baja | Hecha en S4 | - |

## 4. Perfil y personalización

| Historia | Tamaño | Prioridad | Estado | Orden |
|---|---|---|---|---|
| 4.1 Obras favoritas | Mediano | Baja | Hecha en S2 | - |
| 4.2 Foto de perfil | Pequeño | Media | Hecha en S3, S5 | - |
| 4.3 Biografía | Pequeño | Baja | Hecha en S2-S3 | - |
| 4.4 Banner | Pequeño | Baja | Hecha en S3 | - |
| 4.5 Actividad reciente | Mediano | Media | Hecha en S3-S5 | - |
| 4.6 Nombre de usuario | Pequeño | Media | Hecha en S4, S5 | - |
| 4.7 Eliminar perfil | Pequeño | Media | Hecha en S4 | - |

## 5. Privacidad y notificaciones

| Historia | Tamaño | Prioridad | Estado | Orden |
|---|---|---|---|---|
| 5.1 Configuración de notificaciones | Mediano | Media | Hecha en S5 | - |
| 5.2 Notificaciones de interacción | Grande | Media | Hecha en S5 | - |
| 5.3 Privacidad del perfil | Grande | Alta | Hecha en S4 | - |
| 5.4 Privacidad de listas | Mediano | Alta | Hecha en S3-S4 | - |

## 6. Registro y autenticación

| Historia | Tamaño | Prioridad | Estado | Orden |
|---|---|---|---|---|
| 6.1 Registro | Grande | Alta | Hecha en S2, S5 | - |
| 6.2 Inicio de sesión | Mediano | Alta | Hecha en S2, S5 | - |
| 6.3 Recuperación de contraseña | Mediano | Alta | Hecha en S4 | - |

## 7. Funcionalidades sociales

| Historia | Tamaño | Prioridad | Estado | Orden |
|---|---|---|---|---|
| 7.1 Seguir usuarios | Mediano | Media | Hecha en S4 | - |
| 7.2 Solicitudes de amistad | Grande | Media | Hecha en S4-S5 | - |
| 7.3 Comentarios en reseñas | Mediano | Media | Hecha en S4 | - |
| 7.4 Me gusta en reseñas | Mediano | Media | Hecha en S4 | - |
| 7.5 Compartir listas | Pequeño | Baja | Hecha en S3 | - |

## 8. Moderación y administración

| Historia | Tamaño | Prioridad | Estado | Orden |
|---|---|---|---|---|
| 8.1 Validación de obras | Grande | Alta | Hecha en S3-S5 | - |
| 8.2 Reportar contenido | Mediano | Alta | Hecha en S5 | - |
| 8.3 Suspender usuarios | Grande | Alta | Hecha en S5 | - |
| 8.4 Gestionar moderadores | Mediano | Media | Hecha en S5 | - |

## 9. Gamificación

| Historia | Tamaño | Prioridad | Estado | Orden |
|---|---|---|---|---|
| 9.1 Insignias | Grande | Baja | Hecha en S5 | - |
| 9.2 Niveles de experiencia | Grande | Baja | Hecha en S5 | - |
| 9.3 Logros | Mediano | Baja | Hecha en S5 | - |

## 10. Aspecto y utilización de la plataforma

| Historia | Tamaño | Prioridad | Estado | Orden |
|---|---|---|---|---|
| 10.1 Consistencia visual | Grande | Alta | Hecha en S4-S5 | - |
| 10.2 Claridad de fichas técnicas | Mediano | Alta | Hecha en S4-S5 | - |

## Registro de cambios
 
Historial completo del Product Backlog, reconstruido a partir de las versiones de esta página. Cada fila indica la fecha, quién hizo el cambio, qué se cambió y cuántas historias tenía el Backlog después (cuando cambia). Los identificadores de las historias de la época anterior al 1/12/2026 son los que tenían entonces (ver la nota de la sección 10 más abajo).
 
| Fecha | Autor/a | Cambio | Historias |
|---|---|---|---|
| 04/10/2026 | Beatriz de Arriba | Se crea la página del Backlog. | 0 |
| 06/10/2026 | Paula Martínez | Reorganización de la página (se recrea como «Backlog1» a partir de «Historias de usuario»). | - |
| 06/10/2026 | Álvaro Mota | Primera versión completa del Backlog, con los criterios de aceptación de cada historia, tras presentar el proyecto en clase y pedir el profesor más historias para que el proyecto no se quede pequeño. | 44 |
| 16/10/2026 | Álvaro Mota | Se añade la sección 10 «Asistente Inteligente» (historias 10.1 a 10.10: recomendaciones, listas, análisis de gustos, resúmenes) | 54 |
| 21/10/2026 | Alba Rodríguez | Se añaden H1.12 (valoraciones asociadas a la cuenta), H2.9 «Más contenido para explorar» y H11.1 (consistencia visual), vinculadas al trabajo de usuarios del Sprint 2. | 57 |
| 27/10/2026 | Álvaro Mota | Se añaden H1.13 (reseñas asociadas a la cuenta), H2.8 (sugerencias en el buscador) y H11.2 (claridad de las fichas); se reescriben criterios de H1.12, H2.1, H2.5, H2.7, H9.1, H9.2 y H11.1. La antigua H2.9 «Más contenido» **se elimina**: la ampliación del catálogo pasa a ser una tarea técnica y no una historia. | 59 |
| 30/10/2026 | Álvaro Mota | Primera tabla de **tamaño y prioridad** de las 59 historias, al final de la página. | 59 |
| 07/11/2026 a 09/11/2026 | Beatriz de Arriba | Se añaden a cada ficha el **análisis INVEST**, el **tamaño** y la **prioridad**, con su justificación, empezando por H1.1 y H1.2 (7/11), H1.3 a H1.6 (8 y 9/11) y H1.7 a H1.10 (9/11). | 59 |
| 09/11/2026 y 10/11/2026 | Paula Martínez | Se completan INVEST, tamaño y prioridad de H4.1, H4.2, H4.4 y H4.5 (9/11), de H1.11 a H1.13 (10/11) y del resto de las historias hasta completar las 59 (10/11). Se limpian las fichas duplicadas que dejó el pegado (de 60 a 59 fichas). | 59 |
| 10/11/2026 | Alba Rodríguez | Se completan INVEST, tamaño y prioridad de H11.1 y H11.2. | 59 |
| 19/11/2026 | Álvaro Mota | Se añade **H4.6** (nombre de usuario único y modificable): al llegar el seguimiento de usuarios hacía falta identificar a cada persona. Se ajusta la justificación de prioridad de H1.1. | 60 |
| 20/11/2026 | Beatriz de Arriba | Se añade **H4.7** (eliminar perfil) con sus criterios, INVEST, tamaño y prioridad. | 61 |
| 01/12/2026 | Beatriz de Arriba | En H1.1 se retira «música» de los tipos de obra que tienen estados propios (los tipos son libro, película, serie y videojuego). | 61 |
| 01/12/2026 | Iyán Díaz | **Se eliminan las 10 historias del Asistente Inteligente** (antigua sección 10). La sección 11 «Aspecto y utilización de la plataforma» pasa a ser la **10** (H11.1 y H11.2 son ahora H10.1 y H10.2). Recorte de alcance (el motivo no se anotó en la versión). | 51 |
| 03/12/2026 | Alba Rodríguez | H1.8: se retira el criterio «en videojuegos puedo registrar porcentaje completado». H2.2: el criterio «resultados relevantes» se sustituye por «el buscador permite acceder a creadores, usuarios y listas públicas». | 51 |
| 05/12/2026 | Beatriz de Arriba | H2.7: se define «tendencia» (la obra de cada tipo con más valoraciones; en caso de empate, el criterio de desempate). | 51 |
| 07/12/2026 | Paula Martínez | H2.1 detallada (país configurable, España por defecto, país guardado entre sesiones). Se añaden **H2.9** (ordenar resultados por relevancia y popularidad) y **H2.10** (filtrar por idioma), con ficha completa. La H2.9 actual **no es** la H2.9 «Más contenido» eliminada el 27/10. | 53 |
| 10/12/2026 | Álvaro Mota | Respuesta a las revisiones técnicas (RTF): nueva sección 0 «Cómo se gestiona este Product Backlog» (fuente única de verdad, un valor de tamaño y de prioridad por historia, identificadores que no se reutilizan, orden único de las pendientes). Se añaden criterios medibles a H1.10 (géneros favoritos), H2.2, H2.4 y H5.3. Se anota en el Backlog al **Product Owner** (Álvaro Mota). La tabla final se regenera desde las fichas (se añaden H4.6 y H4.7, se corrigen los valores que no coincidían, H4.6 y H4.7 pasan de «media-alta» a «Media») y se le añaden las columnas «Estado» y «Orden». | 53 |
| 13/12/2026 | Álvaro Mota | Se crea **H8.4** (gestionar moderadores) a partir de la parte pendiente de H8.1 (nombrar moderadores), que pasa a considerarse hecha; pasan a «Hecha en S5» H8.1, H8.4, H9.1, H9.2 y H9.3. En H2.3 se retira «música» de los filtros por tipo de obra. En esa edición el nombre del Product Owner volvió a quedar como «pendiente» (se corrige el 16/12). | 54 |
| 16/12/2026 | Iyán Díaz y Álvaro Mota | Actualización final para la entrega: las 54 historias figuran como hechas, con su sprint de entrega (S2 a S5); no queda ninguna pendiente y por eso no hay orden. Se corrige el nombre del Product Owner, se completan los nombres y la prioridad de H4.6 y H4.7 en la tabla y se retira la mención a la música en la justificación INVEST de H2.3. | 54 |
 
### Historias que han salido del Backlog
 
- **10 historias del Asistente Inteligente** (10.1 a 10.10): recomendaciones personalizadas, listas, análisis de gustos, resúmenes. Añadidas el 16/10, eliminadas el 1/12/2026 (ver arriba). Su texto completo se puede consultar en la versión de esta página del 20/11/2026 («Updated Backlog», commit `32993f2` del historial de la Wiki).
- **H2.9 «Más contenido para explorar la plataforma»** (versión antigua): añadida el 21/10, eliminada el 27/10/2026; la ampliación del catálogo se hizo como tarea técnica.
 