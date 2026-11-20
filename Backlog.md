# Historias de Usuario

## 1. Gestión de las obras

### Historia 1.1

**Como usuario, quiero marcar una obra con un estado básico (quiero ver o leer / visto o leído) para organizar el contenido.**

#### Criterios de aceptación

- Puedo cambiar el estado del contenido en cualquier momento.
- El estado del contenido se refleja en mi perfil y en mis listas.
- El estado es diferente según el tipo de obra (libro, película, serie, videojuego o música).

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
- En videojuegos puedo registrar porcentaje completado.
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
- Puedo consultar mis géneros favoritos.
- Puedo filtrar estadísticas por periodo temporal.

#### Criterio INVEST
- **I**: Esta historia de usuario es **independiente**, ya que la consulta de estadísticas puede desarrollarse de forma autónoma utilizando información ya registrada por el usuario en la plataforma, sin depender directamente de otras funcionalidades concretas para aportar valor.
- **N**: La historia es **negociable**, puesto que los indicadores mostrados, el formato de presentación, los gráficos utilizados o los filtros temporales disponibles pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al usuario porque le permite conocer y analizar sus hábitos de consumo cultural, obteniendo información resumida sobre su actividad y sus preferencias dentro de la plataforma.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican las estadísticas mínimas que deben mostrarse y la posibilidad de filtrarlas por diferentes periodos temporales.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la visualización de estadísticas personales. Aunque requiere procesar distintos tipos de datos, todos ellos persiguen el mismo objetivo funcional, por lo que es lo suficientemente **pequeña** como para tratarse como una única historia de usuario.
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

- La disponibilidad aparece en la ficha técnica.
- La información se adapta al país configurado.
- Se muestran plataformas de streaming y tiendas digitales.
- La información de disponibilidad se actualiza al menos una vez al día.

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
- El buscador muestra resultados relevantes.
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
- Existen filtros para videojuegos y música.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta una dependencia funcional del buscador unificado, ya que los filtros se aplican sobre los resultados de búsqueda. Sin embargo, la lógica de filtrado puede desarrollarse y probarse de forma **independiente** una vez disponible el mecanismo de búsqueda, sin depender de otras funcionalidades adicionales de la plataforma.
- **N**: La historia es **negociable**, puesto que el diseño de los filtros, su ubicación en la interfaz, la posibilidad de seleccionar varios tipos de obra simultáneamente o la forma de actualizar los resultados pueden ajustarse según las necesidades del cliente.
- **V**: Aporta **valor** al usuario porque le permite limitar los resultados de búsqueda a los tipos de obras que realmente le interesan, evitando consultar contenido de otras categorías. Además, facilita la localización de libros, películas, series, videojuegos y música, mejorando la precisión de las búsquedas y reduciendo el tiempo necesario para encontrar una obra concreta.
- **E**: El esfuerzo puede **estimarse** con claridad gracias a los criterios de aceptación, que especifican los tipos de obras para los que deben existir filtros. Esto permite identificar las tareas necesarias para incorporar las opciones de filtrado en la interfaz, aplicar las condiciones correspondientes a las búsquedas y mostrar únicamente los resultados que cumplen los criterios seleccionados.
- **S**: La historia se centra en una única funcionalidad de negocio, que es el filtrado de resultados de búsqueda según el tipo de obra. Aunque contempla diferentes categorías de contenido, todas utilizan el mismo mecanismo de filtrado, por lo que es lo suficientemente **pequeña** como para desarrollarse como una única historia de usuario.
- **T**: La historia puede **probarse** verificando que existen filtros para libros, películas, series, videojuegos y música, que al seleccionar cada uno de ellos se muestran únicamente obras del tipo correspondiente y que los resultados se actualizan correctamente según el filtro aplicado.

#### Tamaño

La historia se considera de **tamaño pequeño** porque requiere incorporar opciones de filtrado sobre un buscador previamente desarrollado, utilizando los tipos de obras ya definidos en la plataforma. Su implementación consiste principalmente en añadir los controles correspondientes en la interfaz y aplicar condiciones sobre los resultados de búsqueda. Aunque es necesario comprobar que cada filtro funciona correctamente y que los resultados pertenecen a la categoría seleccionada, no requiere desarrollar nuevos mecanismos de búsqueda ni realizar operaciones complejas sobre la información almacenada.

#### Prioridad

La historia tiene **prioridad media** porque mejora la experiencia de búsqueda al permitir que los usuarios encuentren contenido de una categoría concreta de manera más rápida y precisa. Esta funcionalidad resulta especialmente útil en una plataforma que reúne diferentes tipos de obras culturales, ya que evita mostrar resultados que no se ajustan a los intereses del usuario. Sin embargo, el buscador unificado puede seguir funcionando sin filtros, permitiendo localizar obras mediante su título. Por ello, aunque aporta una mejora importante a la navegación y la usabilidad, no resulta tan esencial como la funcionalidad básica de búsqueda.

---

### Historia 2.4

**Como usuario, quiero descubrir obras similares a una que me gusta para ampliar mis opciones de consumo.**

#### Criterios de aceptación

- La ficha muestra obras relacionadas.
- Las recomendaciones siguen criterios de similitud.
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

- Se consideran mis valoraciones.
- Se consideran mis géneros favoritos.
- Las recomendaciones se recalculan cuando se registra nueva actividad relevante.
- Son accesibles desde la página principal.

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

La historia tiene **prioridad media-alta** porque mejora la experiencia de usuario y la personalización de la plataforma. Disponer de un identificador único facilita la participación en la comunidad, la creación de listas y la interacción entre usuarios, además de aportar una identidad propia dentro del sistema. Aunque la aplicación puede funcionar sin esta característica, su incorporación incrementa significativamente la usabilidad y la sensación de pertenencia de los usuarios.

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
La historia tiene **prioridad media-alta** porque permite al usuario ejercer control sobre su cuenta y sus datos personales, mejorando la confianza en la plataforma y facilitando el cumplimiento de buenas prácticas de gestión de datos. Aunque no es una funcionalidad esencial para el uso diario de la aplicación, resulta importante desde el punto de vista de la privacidad y la autonomía del usuario.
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

- Puedo elegir entre perfil público, privado o solo para amigos.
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


## 10. Asistente Inteligente

### Historia 10.1

**Como usuario, quiero pedir recomendaciones personalizadas al asistente para descubrir nuevas obras acordes a mis gustos.**

#### Criterios de aceptación

- Puedo escribir una consulta en lenguaje natural.
- El asistente utiliza mis valoraciones y listas para generar recomendaciones.
- El asistente devuelve al menos tres recomendaciones cuando existen resultados suficientes.
- Puedo acceder a la ficha técnica de las obras recomendadas.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de un catálogo de obras, un sistema de valoraciones y listas personales, así como un mecanismo capaz de interpretar consultas en lenguaje natural. Sin embargo, el asistente de recomendaciones puede desarrollarse de forma **independiente**, utilizando la información ya registrada en la plataforma para generar sugerencias personalizadas sin depender directamente de otras funcionalidades adicionales para aportar valor.
- **N**: La historia es **negociable**, puesto que el diseño de la interfaz del asistente, el método utilizado para interpretar las consultas, los criterios empleados para seleccionar las recomendaciones o la forma de presentar los resultados pueden ajustarse según las necesidades del cliente. También puede modificarse el nivel de detalle de las explicaciones proporcionadas por el asistente, siempre que se mantenga la personalización basada en las valoraciones y listas del usuario.
- **V**: Aporta **valor** al usuario porque le permite descubrir nuevas obras culturales adaptadas a sus preferencias personales mediante consultas formuladas de manera natural. Además, facilita la exploración del catálogo sin necesidad de aplicar manualmente numerosos filtros y aprovecha la información de sus valoraciones y listas para ofrecer recomendaciones más relevantes. La posibilidad de acceder directamente a las fichas técnicas también permite consultar información adicional sobre las obras sugeridas y decidir cuáles resultan más interesantes.
- **E**: El esfuerzo puede **estimarse** a partir de los criterios de aceptación, que especifican la necesidad de permitir consultas en lenguaje natural, utilizar las valoraciones y listas del usuario, proporcionar al menos tres recomendaciones cuando existan resultados suficientes y facilitar el acceso a las fichas técnicas correspondientes. Esto permite identificar las tareas necesarias para desarrollar la interfaz del asistente, recuperar las preferencias del usuario, integrar un mecanismo de generación de recomendaciones y relacionar los resultados con las obras existentes en el catálogo.
- **S**: La historia se centra en una funcionalidad de negocio concreta, que es la obtención de recomendaciones personalizadas mediante un asistente. Sin embargo, incluye diferentes procesos relacionados con la interpretación del lenguaje natural, el análisis de preferencias, la selección de obras y la presentación de resultados. Debido a su complejidad, podría dividirse en historias más **pequeñas** para facilitar su desarrollo, comenzando por un sistema básico de consultas y recomendaciones y ampliando posteriormente sus capacidades de personalización.
- **T**: La historia puede **probarse** verificando que el usuario puede introducir una consulta en lenguaje natural y que el asistente genera recomendaciones relacionadas con sus preferencias, teniendo en cuenta sus valoraciones y listas. También puede comprobarse que se devuelven al menos tres obras cuando existen resultados suficientes, que las recomendaciones corresponden a obras registradas en el catálogo y que cada una permite acceder correctamente a su ficha técnica. Además, pueden realizarse pruebas con usuarios que tengan pocas valoraciones o listas vacías para comprobar que el sistema gestiona adecuadamente la falta de información.

#### Tamaño

La historia se considera de **tamaño grande** porque requiere desarrollar e integrar un asistente capaz de interpretar consultas en lenguaje natural y generar recomendaciones personalizadas a partir de la información registrada por los usuarios. Además, es necesario recuperar y analizar sus valoraciones y listas, establecer mecanismos para seleccionar obras relevantes y garantizar que las recomendaciones correspondan a elementos existentes en el catálogo. La implementación también requiere desarrollar una interfaz de interacción con el asistente, presentar los resultados de forma comprensible y permitir el acceso directo a las fichas técnicas. La combinación de procesamiento del lenguaje natural, personalización e integración con diferentes funcionalidades de la plataforma introduce una complejidad considerable.

#### Prioridad

La historia tiene **prioridad media** porque proporciona una funcionalidad que mejora significativamente la experiencia de descubrimiento de contenido cultural y permite aprovechar las preferencias registradas por los usuarios para ofrecer recomendaciones personalizadas. El asistente facilita la búsqueda de nuevas obras y aporta una forma de interacción más flexible que los mecanismos tradicionales de búsqueda y filtrado. Sin embargo, no resulta imprescindible para las operaciones principales de la plataforma, ya que los usuarios pueden seguir explorando el catálogo mediante el buscador y las recomendaciones convencionales. Por ello, aunque representa una mejora importante en la personalización y diferenciación del sistema, su desarrollo puede abordarse después de garantizar el funcionamiento de las funcionalidades esenciales.

---

### Historia 10.2

**Como usuario, quiero solicitar recomendaciones a partir de una obra concreta para encontrar contenido similar.**

#### Criterios de aceptación

- Puedo realizar la consulta desde la ficha de una obra.
- El asistente utiliza la información de la obra seleccionada.
- El asistente devuelve una explicación breve de cada recomendación.
- Puedo acceder a las fichas técnicas recomendadas.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de un catálogo de obras con sus correspondientes fichas técnicas y de un asistente capaz de generar recomendaciones. Sin embargo, la búsqueda de contenido similar a partir de una obra concreta puede desarrollarse como una funcionalidad específica, utilizando la información de la obra seleccionada sin necesidad de depender de las valoraciones o listas personales del usuario. Aunque comparte componentes con el sistema general de recomendaciones, su funcionamiento puede implementarse y comprobarse de manera **independiente**.
- **N**: La historia es **negociable**, puesto que los criterios utilizados para determinar la similitud entre obras, el diseño de la opción para solicitar recomendaciones, el número de resultados presentados o el formato de las explicaciones proporcionadas por el asistente pueden ajustarse según las necesidades del cliente. También puede modificarse la información de la obra que se utiliza para generar las sugerencias, como su género, temática, autor o descripción.
- **V**: Aporta **valor** al usuario porque le permite descubrir nuevas obras culturales relacionadas con aquellas que ya conoce o que han despertado su interés. Además, facilita la exploración del catálogo al ofrecer recomendaciones basadas en características concretas de una obra, evitando que el usuario tenga que realizar búsquedas manuales para encontrar contenido similar. Las explicaciones proporcionadas por el asistente también ayudan a comprender por qué se recomienda cada obra y permiten tomar decisiones más informadas sobre qué contenido explorar.
- **E**: El esfuerzo puede **estimarse** a partir de los criterios de aceptación, que especifican la necesidad de permitir solicitar recomendaciones desde la ficha de una obra, utilizar su información para generar los resultados, proporcionar una explicación breve de cada sugerencia y facilitar el acceso a las fichas técnicas correspondientes. Esto permite identificar las tareas necesarias para integrar el asistente en las fichas de las obras, recuperar sus características, implementar los mecanismos de recomendación y presentar los resultados junto con sus explicaciones.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la obtención de recomendaciones de contenido similar a partir de una obra seleccionada. Aunque incluye diferentes procesos relacionados con la recuperación de información, el análisis de similitudes, la generación de explicaciones y la presentación de resultados, todos ellos persiguen el mismo objetivo funcional. Por ello, es lo suficientemente **pequeña** como para abordarse como una única historia de usuario, especialmente si se aprovechan los mecanismos de recomendación desarrollados previamente.
- **T**: La historia puede **probarse** verificando que el usuario puede solicitar recomendaciones directamente desde la ficha técnica de una obra y que el asistente utiliza sus características para seleccionar contenido relacionado. También puede comprobarse que cada recomendación incluye una explicación breve y coherente sobre su relación con la obra original, que los resultados corresponden a obras existentes en el catálogo y que los enlaces permiten acceder correctamente a sus fichas técnicas. Además, pueden realizarse pruebas con obras que tengan información limitada o para las que no existan resultados suficientemente similares.

#### Tamaño

La historia se considera de **tamaño mediano** porque requiere integrar un mecanismo de recomendaciones en las fichas técnicas de las obras y utilizar sus características para identificar contenido similar dentro del catálogo. Además, es necesario generar explicaciones breves que justifiquen las sugerencias y permitir que los usuarios accedan directamente a las fichas de las obras recomendadas. Aunque implica trabajar con mecanismos de análisis de similitudes y generación de respuestas, su complejidad se reduce si se aprovecha la infraestructura del asistente y los sistemas de recomendación desarrollados previamente. Por ello, supone un esfuerzo moderado en comparación con la implementación completa de un asistente de recomendaciones personalizadas.

#### Prioridad

La historia tiene **prioridad media** porque mejora la experiencia de descubrimiento de contenido cultural y facilita que los usuarios encuentren nuevas obras relacionadas con sus intereses. La posibilidad de solicitar recomendaciones directamente desde una ficha técnica proporciona una forma de exploración sencilla y contextualizada, mientras que las explicaciones del asistente permiten comprender mejor las relaciones entre las obras. Sin embargo, no resulta imprescindible para las operaciones principales de la plataforma, ya que los usuarios pueden seguir buscando contenido mediante el buscador, los filtros y las recomendaciones convencionales. Por ello, aunque aporta valor a la experiencia de navegación y complementa las funcionalidades de recomendación existentes, su desarrollo puede realizarse después de implementar las funciones esenciales del sistema.

---

### Historia 10.3

**Como usuario, quiero pedir recomendaciones adaptadas a una situación concreta para encontrar contenido adecuado a cada momento.**

#### Criterios de aceptación

- Puedo describir una situación mediante texto libre.
- El asistente interpreta la petición realizada.
- El asistente propone obras presentes en el catálogo de la plataforma.
- Las recomendaciones incluyen una breve justificación.

#### Ejemplos de uso

- "Quiero una película para ver en familia."
- "Recomiéndame una serie corta para un fin de semana."
- "Busco un libro de fantasía parecido a El Hobbit."

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de un catálogo de obras con información suficiente sobre sus características y de un asistente capaz de interpretar consultas en lenguaje natural. Sin embargo, la generación de recomendaciones adaptadas a situaciones concretas puede desarrollarse como una funcionalidad específica, utilizando las condiciones expresadas por el usuario sin necesidad de depender directamente de sus valoraciones o listas personales. Aunque puede aprovechar componentes del asistente de recomendaciones general, su funcionamiento puede implementarse y comprobarse de manera **independiente**.
- **N**: La historia es **negociable**, puesto que el diseño de la interfaz de consulta, los mecanismos utilizados para interpretar las situaciones descritas, los criterios empleados para seleccionar las obras o la forma de presentar las justificaciones pueden ajustarse según las necesidades del cliente. También puede modificarse el nivel de detalle de las respuestas y la cantidad de recomendaciones proporcionadas, siempre que estas tengan relación con la situación planteada y correspondan a obras existentes en el catálogo.
- **V**: Aporta **valor** al usuario porque le permite descubrir contenido cultural adecuado a sus necesidades y circunstancias particulares mediante consultas formuladas de manera natural. Además, facilita la búsqueda de obras para diferentes ocasiones, como actividades familiares, periodos de tiempo limitados o preferencias temáticas específicas, sin necesidad de utilizar numerosos filtros. Las justificaciones proporcionadas por el asistente también ayudan a comprender por qué cada recomendación resulta apropiada para la situación descrita y permiten tomar decisiones más informadas.
- **E**: El esfuerzo puede **estimarse** a partir de los criterios de aceptación, que especifican la necesidad de permitir consultas mediante texto libre, interpretar las situaciones planteadas, seleccionar obras existentes en el catálogo y proporcionar una breve justificación para cada recomendación. Esto permite identificar las tareas necesarias para desarrollar la interfaz de consulta, integrar mecanismos de interpretación del lenguaje natural, relacionar las condiciones expresadas con las características de las obras y generar respuestas comprensibles para el usuario.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la obtención de recomendaciones adaptadas a situaciones concretas descritas por el usuario. Aunque incluye diferentes procesos relacionados con la interpretación del lenguaje natural, la identificación de necesidades, la selección de obras y la generación de justificaciones, todos ellos persiguen el mismo objetivo funcional. Sin embargo, debido a la variedad de situaciones que pueden plantearse y a la complejidad de interpretarlas correctamente, podría dividirse en tareas o historias más **pequeñas** para facilitar su desarrollo y seguimiento.
- **T**: La historia puede **probarse** verificando que el usuario puede introducir una descripción mediante texto libre y que el asistente interpreta correctamente las condiciones expresadas para generar recomendaciones relacionadas con la situación planteada. También puede comprobarse que todas las obras recomendadas existen en el catálogo y que cada una incluye una justificación breve y coherente. Además, pueden realizarse pruebas utilizando los ejemplos de uso definidos, consultas con varias condiciones simultáneas y situaciones para las que no existan resultados adecuados, comprobando que el asistente responde correctamente en cada caso.

#### Tamaño

La historia se considera de **tamaño grande** porque requiere desarrollar un mecanismo capaz de interpretar situaciones expresadas en lenguaje natural y relacionarlas con las características de las obras disponibles en el catálogo. Además, es necesario identificar las condiciones relevantes de cada consulta, como el tipo de contenido, la duración, el género o el contexto de consumo, y utilizarlas para seleccionar recomendaciones apropiadas. La implementación también requiere generar justificaciones comprensibles y garantizar que las obras propuestas estén registradas en la plataforma. Aunque puede aprovechar la infraestructura del asistente desarrollada previamente, la variedad de situaciones posibles y la necesidad de interpretar correctamente consultas abiertas introducen una complejidad considerable.

#### Prioridad

La historia tiene **prioridad media** porque proporciona una funcionalidad que mejora la experiencia de descubrimiento de contenido cultural y permite adaptar las recomendaciones a las necesidades concretas de cada usuario. La posibilidad de describir situaciones mediante lenguaje natural facilita la interacción con la plataforma y ofrece una alternativa más flexible a los mecanismos tradicionales de búsqueda y filtrado. Sin embargo, no resulta imprescindible para las operaciones principales del sistema, ya que los usuarios pueden seguir explorando el catálogo y encontrando obras mediante el buscador, los filtros y las recomendaciones convencionales. Por ello, aunque aporta valor a la personalización y mejora la utilidad del asistente, su desarrollo puede abordarse después de garantizar el funcionamiento de las funcionalidades esenciales.

---

### Historia 10.4

**Como usuario, quiero generar listas automáticamente mediante instrucciones en lenguaje natural para ahorrar tiempo organizando contenido.**

#### Criterios de aceptación

- Puedo indicar una temática o criterio para la lista.
- El asistente genera una propuesta de lista basada en la petición.
- Puedo guardar la lista generada en mi perfil.
- Puedo modificar la lista antes de guardarla definitivamente.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de un catálogo de obras, un sistema de gestión de listas personales y un asistente capaz de interpretar instrucciones en lenguaje natural. Sin embargo, la generación automática de listas puede desarrollarse como una funcionalidad específica, utilizando los mecanismos de creación y almacenamiento de listas ya existentes en la plataforma. Aunque comparte componentes con otras funcionalidades del asistente, su implementación puede organizarse de manera **independiente**.
- **N**: La historia es **negociable**, puesto que el diseño de la interfaz de generación de listas, los criterios utilizados para seleccionar las obras, el número de elementos incluidos en cada propuesta o las opciones disponibles para modificarla pueden ajustarse según las necesidades del cliente. También puede modificarse la forma en que el asistente interpreta las instrucciones y presenta los resultados, siempre que el usuario pueda revisar y editar la lista antes de guardarla definitivamente.
- **V**: Aporta **valor** al usuario porque le permite crear listas de contenido cultural de manera rápida y sencilla, evitando tener que buscar y añadir manualmente cada obra. Además, facilita la organización de recomendaciones según temáticas, géneros, preferencias o situaciones concretas, permitiendo descubrir nuevas obras mientras se prepara una selección personalizada. La posibilidad de modificar la propuesta antes de guardarla garantiza que el usuario mantenga el control sobre el contenido de sus listas y pueda adaptarlas a sus necesidades.
- **E**: El esfuerzo puede **estimarse** a partir de los criterios de aceptación, que especifican la necesidad de permitir introducir una temática o criterio, generar una propuesta de lista, modificarla antes de su almacenamiento y guardarla en el perfil del usuario. Esto permite identificar las tareas necesarias para interpretar las instrucciones, seleccionar obras del catálogo, desarrollar una interfaz de edición y conectar la generación automática con el sistema de gestión de listas personales.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la creación automática de listas mediante instrucciones en lenguaje natural. Aunque incluye diferentes procesos relacionados con la interpretación de consultas, la selección de obras, la edición de propuestas y su almacenamiento, todos ellos persiguen el mismo objetivo funcional. Sin embargo, debido a la complejidad de integrar el asistente con el sistema de listas, podría dividirse en historias más **pequeñas** para facilitar su desarrollo, comenzando por la generación de propuestas y ampliando posteriormente las opciones de edición y almacenamiento.
- **T**: La historia puede **probarse** verificando que el usuario puede introducir una temática o criterio mediante lenguaje natural y que el asistente genera una propuesta de lista relacionada con la petición. También puede comprobarse que las obras propuestas existen en el catálogo, que el usuario puede añadir o eliminar elementos antes de guardar la lista y que la versión definitiva se almacena correctamente en su perfil. Además, pueden realizarse pruebas con instrucciones ambiguas, temáticas poco habituales o consultas para las que no existan suficientes obras, comprobando que el sistema gestiona adecuadamente estas situaciones.

#### Tamaño

La historia se considera de **tamaño grande** porque requiere integrar un asistente capaz de interpretar instrucciones en lenguaje natural con el sistema de gestión de listas personales de la plataforma. Además, es necesario desarrollar mecanismos para seleccionar obras del catálogo según los criterios indicados, generar una propuesta organizada y permitir que el usuario revise y modifique su contenido antes de guardarla. La implementación también debe garantizar que las obras seleccionadas existan en el catálogo y que las modificaciones realizadas se conserven correctamente al almacenar la lista definitiva. La combinación de procesamiento del lenguaje natural, generación de contenido estructurado, edición interactiva e integración con las funcionalidades existentes introduce una complejidad considerable.

#### Prioridad

La historia tiene **prioridad media** porque proporciona una funcionalidad que mejora la experiencia de organización y descubrimiento de contenido cultural, permitiendo crear listas personalizadas de forma más rápida y cómoda. La generación automática reduce el esfuerzo necesario para seleccionar obras y facilita la creación de colecciones adaptadas a diferentes intereses o necesidades. Sin embargo, no resulta imprescindible para las operaciones principales de la plataforma, ya que los usuarios pueden seguir creando, modificando y gestionando sus listas manualmente. Por ello, aunque aporta valor a la automatización y mejora la utilidad del asistente, su desarrollo puede abordarse después de garantizar el funcionamiento de las funcionalidades esenciales.

---

### Historia 10.5

**Como usuario, quiero recibir un análisis de mis gustos para conocer mejor mis preferencias culturales.**

#### Criterios de aceptación

- El asistente analiza mis valoraciones y actividad.
- Identifica mis géneros favoritos.
- Identifica mis tipos de contenido más consumidos.
- Genera un resumen comprensible para el usuario.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de información sobre las valoraciones y la actividad de los usuarios, así como de un asistente capaz de analizar estos datos y generar resúmenes comprensibles. Sin embargo, el análisis de preferencias culturales puede desarrollarse de forma **independiente**, utilizando la información ya registrada en la plataforma sin depender directamente de otras funcionalidades del asistente para aportar valor.
- **N**: La historia es **negociable**, puesto que los criterios utilizados para identificar los géneros favoritos, los métodos empleados para determinar los tipos de contenido más consumidos, el nivel de detalle del análisis o la forma de presentar los resultados pueden ajustarse según las necesidades del cliente. También puede modificarse el formato del resumen generado, siempre que la información resulte comprensible y refleje adecuadamente las preferencias culturales del usuario.
- **V**: Aporta **valor** al usuario porque le permite conocer mejor sus hábitos de consumo cultural y descubrir cuáles son los géneros y tipos de obras que predominan entre sus preferencias. Además, facilita la reflexión sobre sus intereses personales, permite identificar tendencias en su actividad y proporciona una visión general de su participación en la plataforma. Esta información también puede resultar útil para orientar futuras búsquedas y descubrir nuevas obras relacionadas con sus gustos.
- **E**: El esfuerzo puede **estimarse** a partir de los criterios de aceptación, que especifican la necesidad de analizar las valoraciones y la actividad del usuario, identificar sus géneros favoritos, determinar los tipos de contenido más consumidos y generar un resumen comprensible. Esto permite identificar las tareas necesarias para recuperar los datos relevantes, procesar la información, calcular las preferencias predominantes e integrar los resultados con el asistente para generar una explicación clara y organizada.
- **S**: La historia se centra en una única funcionalidad de negocio, que es el análisis de las preferencias culturales del usuario a partir de su actividad en la plataforma. Aunque incluye diferentes procesos relacionados con la recopilación de datos, la identificación de patrones, el cálculo de preferencias y la generación de resúmenes, todos ellos persiguen el mismo objetivo funcional. Por ello, es lo suficientemente **pequeña** como para abordarse como una única historia de usuario, aunque su implementación podría organizarse en tareas técnicas diferenciadas para facilitar el desarrollo.
- **T**: La historia puede **probarse** verificando que el asistente utiliza correctamente las valoraciones y la actividad registrada del usuario para identificar sus géneros favoritos y los tipos de contenido que consume con mayor frecuencia. También puede comprobarse que los resultados coinciden con los datos almacenados y que el resumen generado es comprensible y coherente con las preferencias detectadas. Además, pueden realizarse pruebas con usuarios que tengan poca actividad, valoraciones variadas o ausencia de datos suficientes, comprobando que el sistema gestiona adecuadamente estas situaciones sin generar conclusiones incorrectas.

#### Tamaño

La historia se considera de **tamaño grande** porque requiere desarrollar un mecanismo capaz de recopilar y analizar diferentes tipos de información sobre la actividad cultural de los usuarios. Además, es necesario establecer criterios para identificar los géneros favoritos y los tipos de contenido más consumidos, teniendo en cuenta las valoraciones realizadas y los registros de actividad disponibles. La implementación también requiere procesar los resultados obtenidos y generar un resumen en lenguaje natural que presente las conclusiones de manera clara y comprensible. La combinación de análisis de datos, identificación de patrones e integración con el asistente introduce una complejidad considerable, especialmente por la necesidad de garantizar que las conclusiones reflejen correctamente la información registrada.

#### Prioridad

La historia tiene **prioridad baja** porque proporciona una funcionalidad complementaria orientada al autoconocimiento de las preferencias culturales y a la mejora de la experiencia personalizada del usuario. El análisis de gustos permite visualizar tendencias de consumo, identificar intereses predominantes y comprender mejor la actividad realizada dentro de la plataforma. Sin embargo, no resulta imprescindible para las operaciones principales del sistema, como buscar obras, realizar valoraciones, publicar reseñas o gestionar listas personales. Aunque puede contribuir a mejorar la personalización y fomentar la participación, su ausencia no afecta al funcionamiento esencial de la plataforma, por lo que puede desarrollarse después de las funcionalidades principales del asistente.

---

### Historia 10.6

**Como usuario, quiero descubrir obras fuera de mis hábitos habituales para ampliar mis intereses.**

#### Criterios de aceptación

- El asistente analiza mis preferencias actuales.
- Propone obras de géneros o categorías poco frecuentes para mí.
- Explica por qué pueden resultarme interesantes.
- Las recomendaciones pertenecen al catálogo de la plataforma.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de información sobre las preferencias culturales de los usuarios, un catálogo de obras y un asistente capaz de generar recomendaciones. Sin embargo, la búsqueda de contenido fuera de los hábitos habituales puede desarrollarse de forma **independiente** dentro del sistema de recomendaciones, utilizando los datos de actividad y preferencias ya registrados. Aunque puede aprovechar los mecanismos de análisis de gustos y recomendación personalizada, su objetivo es diferente y puede implementarse y comprobarse de manera independiente.
- **N**: La historia es **negociable**, puesto que los criterios utilizados para identificar los géneros o categorías poco frecuentes, el grado de diferencia respecto a las preferencias habituales, el número de recomendaciones proporcionadas o la forma de presentar las explicaciones pueden ajustarse según las necesidades del cliente. También puede modificarse el equilibrio entre ofrecer contenido novedoso y mantener cierta relación con los intereses conocidos del usuario, siempre que las recomendaciones favorezcan el descubrimiento de nuevas experiencias culturales.
- **V**: Aporta **valor** al usuario porque le permite descubrir obras culturales que normalmente no encontraría mediante recomendaciones basadas únicamente en sus preferencias habituales. Además, fomenta la exploración de nuevos géneros, temáticas y tipos de contenido, contribuyendo a ampliar sus intereses y enriquecer su experiencia cultural. Las explicaciones proporcionadas por el asistente también ayudan a comprender por qué una obra diferente de sus elecciones habituales podría resultarle interesante, facilitando que el usuario se anime a explorar contenido desconocido.
- **E**: El esfuerzo puede **estimarse** a partir de los criterios de aceptación, que especifican la necesidad de analizar las preferencias actuales del usuario, identificar géneros o categorías poco frecuentes en su actividad, recomendar obras relacionadas con ellos y proporcionar explicaciones sobre su posible interés. Esto permite identificar las tareas necesarias para recuperar y analizar los datos del usuario, establecer criterios de diversidad en las recomendaciones, seleccionar obras del catálogo y generar justificaciones comprensibles.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la recomendación de obras alejadas de los hábitos culturales habituales del usuario. Aunque incluye diferentes procesos relacionados con el análisis de preferencias, la identificación de categorías poco exploradas, la selección de contenido y la generación de explicaciones, todos ellos persiguen el mismo objetivo funcional. Por ello, es lo suficientemente **pequeña** como para abordarse como una única historia de usuario, especialmente si se aprovechan los mecanismos de análisis y recomendación desarrollados previamente, aunque su implementación podría organizarse en tareas técnicas diferenciadas.
- **T**: La historia puede **probarse** verificando que el asistente analiza correctamente las preferencias registradas del usuario y propone obras pertenecientes a géneros o categorías poco frecuentes en su actividad habitual. También puede comprobarse que cada recomendación incluye una explicación coherente sobre los motivos por los que podría resultarle interesante y que todas las obras sugeridas existen en el catálogo. Además, pueden realizarse pruebas con usuarios que tengan preferencias muy definidas, gustos variados o poca actividad registrada, comprobando que el sistema adapta adecuadamente sus recomendaciones a cada situación.

#### Tamaño

La historia se considera de **tamaño grande** porque requiere desarrollar un mecanismo capaz de analizar las preferencias culturales del usuario e identificar aquellos géneros o categorías que aparecen con menor frecuencia en su actividad. Además, es necesario establecer criterios para seleccionar obras que representen una alternativa a sus hábitos habituales, manteniendo al mismo tiempo cierta relación con sus intereses para que las recomendaciones resulten relevantes. La implementación también requiere generar explicaciones comprensibles que justifiquen las sugerencias y garantizar que todas las obras recomendadas pertenezcan al catálogo de la plataforma. Aunque puede aprovechar los sistemas de análisis de gustos y recomendaciones personalizadas desarrollados previamente, la necesidad de equilibrar diversidad y relevancia introduce una complejidad considerable.

#### Prioridad

La historia tiene **prioridad baja** porque proporciona una funcionalidad complementaria orientada a ampliar los intereses culturales de los usuarios y mejorar la diversidad de las recomendaciones ofrecidas por la plataforma. La posibilidad de descubrir obras alejadas de las preferencias habituales fomenta la exploración de nuevos contenidos y evita que las recomendaciones se limiten siempre a géneros o categorías conocidos. Sin embargo, no resulta imprescindible para las operaciones principales del sistema, ya que los usuarios pueden seguir explorando el catálogo mediante el buscador, los filtros y las recomendaciones convencionales. Aunque aporta valor a la personalización y enriquece la experiencia de descubrimiento cultural, su desarrollo puede abordarse después de implementar las funcionalidades esenciales y los mecanismos básicos de recomendación.

---

### Historia 10.7

**Como usuario, quiero preguntar qué obra debería consumir a continuación entre varias opciones para recibir ayuda en la decisión.**

#### Criterios de aceptación

- Puedo proporcionar varias obras candidatas.
- El asistente compara las opciones disponibles.
- El asistente recomienda una o varias alternativas.
- La respuesta incluye una breve justificación.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de un catálogo de obras con información suficiente sobre sus características y de un asistente capaz de interpretar consultas y comparar diferentes opciones. Sin embargo, la comparación de obras candidatas puede desarrollarse como una funcionalidad específica dentro del sistema de recomendaciones, utilizando la información de las obras seleccionadas sin depender directamente de otras funcionalidades adicionales. Aunque puede aprovechar los mecanismos de análisis y recomendación existentes, su funcionamiento puede implementarse y comprobarse de manera **independiente**.
- **N**: La historia es **negociable**, puesto que el número de obras que pueden compararse, los criterios utilizados para evaluar las alternativas, el diseño de la interfaz de consulta o el formato de las justificaciones pueden ajustarse según las necesidades del cliente. También puede modificarse la forma en que el asistente presenta las ventajas de cada opción o selecciona las recomendaciones finales, siempre que proporcione una comparación comprensible y ayude al usuario a tomar una decisión.
- **V**: Aporta **valor** al usuario porque le permite recibir orientación cuando tiene varias obras culturales entre las que elegir y no sabe cuál consumir a continuación. Además, facilita la comparación de alternativas teniendo en cuenta sus características, como el género, la temática, la duración o el tipo de contenido, evitando que el usuario tenga que consultar manualmente toda la información disponible. Las justificaciones proporcionadas por el asistente también permiten comprender los motivos de la recomendación y tomar una decisión más informada.
- **E**: El esfuerzo puede **estimarse** a partir de los criterios de aceptación, que especifican la necesidad de permitir introducir varias obras candidatas, comparar sus características, recomendar una o varias alternativas y proporcionar una breve justificación. Esto permite identificar las tareas necesarias para interpretar las opciones indicadas, recuperar su información del catálogo, establecer criterios de comparación y generar una respuesta clara que explique las recomendaciones seleccionadas.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la comparación de varias obras para ayudar al usuario a decidir cuál consumir a continuación. Aunque incluye diferentes procesos relacionados con la identificación de las obras, el análisis de sus características, la selección de alternativas y la generación de justificaciones, todos ellos persiguen el mismo objetivo funcional. Por ello, es lo suficientemente **pequeña** como para abordarse como una única historia de usuario, especialmente si se aprovechan los mecanismos de recomendación desarrollados previamente.
- **T**: La historia puede **probarse** verificando que el usuario puede proporcionar varias obras candidatas y que el asistente identifica correctamente las opciones para comparar sus características. También puede comprobarse que la respuesta recomienda una o varias de las alternativas proporcionadas e incluye una justificación breve y coherente con la información disponible. Además, pueden realizarse pruebas con obras de diferentes géneros o categorías, opciones muy similares y consultas que incluyan obras no registradas en el catálogo, comprobando que el sistema gestiona adecuadamente estas situaciones.

#### Tamaño

La historia se considera de **tamaño mediano** porque requiere desarrollar un mecanismo que permita identificar varias obras propuestas por el usuario, recuperar sus características y compararlas para generar una recomendación razonada. Además, es necesario establecer criterios de comparación y presentar una respuesta comprensible que explique las ventajas de las alternativas seleccionadas. Aunque implica interpretar consultas y analizar información de diferentes obras, su complejidad se reduce al trabajar con un conjunto limitado de opciones proporcionadas por el propio usuario. Asimismo, puede aprovechar la infraestructura del asistente y los mecanismos de recomendación existentes, por lo que supone un esfuerzo moderado en comparación con funcionalidades que requieren explorar automáticamente todo el catálogo.

#### Prioridad

La historia tiene **prioridad media** porque proporciona una funcionalidad que mejora la experiencia de selección de contenido cultural y facilita la toma de decisiones entre diferentes alternativas. La posibilidad de comparar obras mediante el asistente permite aprovechar la información del catálogo y recibir recomendaciones justificadas de manera rápida y sencilla. Sin embargo, no resulta imprescindible para las operaciones principales de la plataforma, ya que los usuarios pueden consultar las fichas técnicas y comparar manualmente las obras que les interesan. Por ello, aunque aporta valor a la utilidad del asistente y complementa las funcionalidades de recomendación existentes, su desarrollo puede abordarse después de garantizar el funcionamiento de las funcionalidades esenciales.

---

### Historia 10.8

**Como usuario, quiero recibir un resumen generado automáticamente de mi actividad mensual para conocer mi evolución dentro de la plataforma.**

#### Criterios de aceptación

- El sistema analiza la actividad registrada durante el mes.
- El resumen incluye estadísticas relevantes.
- El resumen identifica géneros predominantes.
- Puedo consultar el resumen desde mi perfil.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de un sistema que registre la actividad de los usuarios, incluyendo información sobre las obras consumidas, las valoraciones realizadas y otras interacciones dentro de la plataforma. También necesita mecanismos para procesar estos datos y generar resúmenes automáticamente. Sin embargo, el análisis mensual puede desarrollarse de forma **independiente**, utilizando la información ya almacenada sin depender directamente de otras funcionalidades del asistente para aportar valor.
- **N**: La historia es **negociable**, puesto que las estadísticas incluidas en el resumen, los criterios utilizados para identificar los géneros predominantes, el formato de presentación o el nivel de detalle de las conclusiones pueden ajustarse según las necesidades del cliente. También puede modificarse la forma de representar visualmente la evolución del usuario o el momento en que se genera el resumen, siempre que se mantenga el análisis de la actividad mensual y su disponibilidad desde el perfil.
- **V**: Aporta **valor** al usuario porque le permite conocer su actividad cultural durante cada mes y observar cómo evolucionan sus hábitos de consumo y participación dentro de la plataforma. Además, facilita la identificación de los géneros más frecuentes, proporciona estadísticas sobre las actividades realizadas y permite reflexionar sobre los intereses culturales desarrollados a lo largo del tiempo. La posibilidad de consultar esta información desde el perfil también favorece el seguimiento personal y puede motivar al usuario a continuar explorando nuevas obras.
- **E**: El esfuerzo puede **estimarse** a partir de los criterios de aceptación, que especifican la necesidad de analizar la actividad registrada durante el mes, calcular estadísticas relevantes, identificar los géneros predominantes y permitir consultar el resumen desde el perfil. Esto permite identificar las tareas necesarias para recuperar los datos correspondientes al periodo, procesar la información, generar los resultados y desarrollar una sección donde puedan visualizarse de forma clara y organizada.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la generación automática de resúmenes mensuales sobre la actividad del usuario. Aunque incluye diferentes procesos relacionados con la recopilación de datos, el cálculo de estadísticas, la identificación de preferencias y la presentación de resultados, todos ellos persiguen el mismo objetivo funcional. Por ello, es lo suficientemente **pequeña** como para abordarse como una única historia de usuario, aunque su implementación podría organizarse en tareas técnicas diferenciadas para facilitar el desarrollo.
- **T**: La historia puede **probarse** verificando que el sistema analiza únicamente la actividad correspondiente al mes seleccionado y genera estadísticas coherentes con los datos registrados. También puede comprobarse que el resumen identifica correctamente los géneros predominantes, que la información presentada resulta comprensible y que el usuario puede acceder a ella desde su perfil. Además, pueden realizarse pruebas con usuarios que tengan poca actividad o que no hayan registrado ninguna interacción durante el mes, comprobando que el sistema gestiona adecuadamente estas situaciones.

#### Tamaño

La historia se considera de **tamaño grande** porque requiere desarrollar un mecanismo capaz de recopilar y procesar automáticamente la actividad de los usuarios durante periodos mensuales. Además, es necesario establecer criterios para calcular estadísticas relevantes, identificar los géneros predominantes y generar un resumen comprensible que refleje correctamente la información registrada. La implementación también requiere integrar los resultados con el perfil del usuario y garantizar que los datos correspondan al periodo analizado. La combinación de procesamiento periódico de información, análisis de actividad, generación automática de resúmenes y presentación de estadísticas introduce una complejidad considerable, especialmente por la necesidad de mantener la coherencia de los resultados a lo largo del tiempo.

#### Prioridad

La historia tiene **prioridad baja** porque proporciona una funcionalidad complementaria orientada al seguimiento de la actividad cultural y a la mejora de la experiencia personalizada del usuario. Los resúmenes mensuales permiten visualizar estadísticas, identificar tendencias de consumo y conocer la evolución de los intereses culturales, lo que puede contribuir a aumentar la motivación y la participación en la plataforma. Sin embargo, no resultan imprescindibles para las operaciones principales del sistema, como buscar obras, realizar valoraciones, publicar reseñas o gestionar listas personales. Aunque aportan valor al análisis de hábitos y enriquecen las funcionalidades del asistente, su ausencia no afecta al funcionamiento esencial de la plataforma, por lo que pueden desarrollarse después de las funcionalidades principales.

---

### Historia 10.9

**Como usuario, quiero pedir recomendaciones basadas en mis amigos para descubrir contenido con gustos similares.**

#### Criterios de aceptación

- El asistente tiene en cuenta las valoraciones de mis amigos.
- Identifica coincidencias de gustos entre los usuarios.
- Recomienda obras populares entre usuarios afines.
- Explica brevemente el motivo de cada recomendación.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de un sistema de amistades, valoraciones de obras y un asistente capaz de generar recomendaciones personalizadas. Además, necesita acceder a la información de los usuarios relacionados, respetando los permisos y las configuraciones de privacidad establecidos. Sin embargo, las recomendaciones basadas en gustos compartidos pueden desarrollarse de forma **independiente** dentro del sistema de recomendaciones, utilizando los datos existentes sin depender directamente de otras capacidades del asistente para aportar valor.
- **N**: La historia es **negociable**, puesto que los criterios utilizados para determinar la similitud entre usuarios, la importancia asignada a las valoraciones de los amigos, el número de recomendaciones proporcionadas o la forma de presentar las explicaciones pueden ajustarse según las necesidades del cliente. También puede modificarse el método empleado para identificar obras populares entre usuarios afines, siempre que las recomendaciones tengan en cuenta las coincidencias de gustos y respeten la privacidad de la información utilizada.
- **V**: Aporta **valor** al usuario porque le permite descubrir nuevas obras culturales a partir de las preferencias y experiencias de sus amigos, aprovechando las coincidencias de gustos existentes dentro de su entorno social. Además, facilita el descubrimiento de contenido que ha recibido valoraciones positivas entre personas con intereses similares, proporcionando recomendaciones que pueden resultar más relevantes y cercanas. Las explicaciones del asistente también ayudan a comprender por qué se recomienda cada obra y fomentan la interacción entre los miembros de la comunidad.
- **E**: El esfuerzo puede **estimarse** a partir de los criterios de aceptación, que especifican la necesidad de analizar las valoraciones de los amigos, identificar coincidencias de gustos, seleccionar obras populares entre usuarios afines y proporcionar una justificación para cada recomendación. Esto permite identificar las tareas necesarias para recuperar las relaciones de amistad, comparar las preferencias de diferentes usuarios, establecer criterios de afinidad, seleccionar obras relevantes y generar explicaciones comprensibles.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la generación de recomendaciones culturales basadas en las preferencias de los amigos y en las coincidencias de gustos entre usuarios. Aunque incluye diferentes procesos relacionados con el análisis de valoraciones, la identificación de afinidades, la selección de obras y la generación de explicaciones, todos ellos persiguen el mismo objetivo funcional. Sin embargo, debido a la complejidad del análisis de similitudes entre usuarios y de la integración con las relaciones sociales, podría dividirse en historias más **pequeñas** para facilitar su desarrollo y seguimiento.
- **T**: La historia puede **probarse** verificando que el asistente utiliza las valoraciones accesibles de los amigos del usuario e identifica correctamente las coincidencias de gustos entre ellos. También puede comprobarse que las obras recomendadas tienen una valoración favorable entre usuarios afines y que cada sugerencia incluye una explicación breve y coherente. Además, pueden realizarse pruebas con usuarios que tengan pocos amigos, preferencias muy diferentes o información insuficiente, así como comprobar que el sistema respeta las restricciones de privacidad y no utiliza valoraciones a las que el usuario no tenga acceso.

#### Tamaño

La historia se considera de **tamaño grande** porque requiere desarrollar un mecanismo capaz de analizar las valoraciones de varios usuarios, identificar coincidencias entre sus preferencias y generar recomendaciones a partir de las obras mejor valoradas por personas con gustos similares. Además, es necesario integrar el sistema de recomendaciones con las relaciones de amistad, establecer criterios para calcular la afinidad entre usuarios y garantizar que únicamente se utilice información accesible según las configuraciones de privacidad. La implementación también requiere seleccionar obras relevantes y generar explicaciones comprensibles que justifiquen cada sugerencia. La combinación de análisis de datos sociales, comparación de preferencias, personalización y control de privacidad introduce una complejidad considerable.

#### Prioridad

La historia tiene **prioridad media** porque proporciona una funcionalidad que mejora la personalización de las recomendaciones y aprovecha las relaciones sociales de la plataforma para facilitar el descubrimiento de nuevas obras culturales. La posibilidad de recibir sugerencias basadas en los gustos de los amigos fomenta la interacción entre usuarios y permite encontrar contenido respaldado por personas con intereses similares. Sin embargo, no resulta imprescindible para las operaciones principales del sistema, ya que los usuarios pueden seguir explorando el catálogo mediante el buscador, los filtros y otros mecanismos de recomendación. Por ello, aunque aporta valor a la experiencia social y complementa las funcionalidades del asistente, su desarrollo puede abordarse después de garantizar el funcionamiento de las funcionalidades esenciales y del sistema de amistades.

---

### Historia 10.10

**Como usuario, quiero hacer preguntas sobre un creador para obtener información resumida rápidamente.**

#### Criterios de aceptación

- Puedo acceder al asistente desde la ficha de un creador.
- El asistente utiliza la información disponible en la plataforma.
- La respuesta incluye datos relevantes de su trayectoria.
- La respuesta proporciona enlaces a obras relacionadas cuando estén disponibles.

#### Criterio INVEST

- **I**: Esta historia de usuario presenta ciertas dependencias funcionales, ya que requiere disponer de fichas de creadores con información sobre su trayectoria y sus obras, así como de un asistente capaz de interpretar preguntas en lenguaje natural. Sin embargo, la consulta de información sobre creadores puede desarrollarse como una funcionalidad específica dentro del asistente, utilizando los datos ya registrados en la plataforma. Aunque comparte componentes con otras funcionalidades del asistente, su funcionamiento puede implementarse y comprobarse de manera **independiente**.
- **N**: La historia es **negociable**, puesto que el diseño de la interfaz de consulta, los tipos de preguntas admitidas, el nivel de detalle de las respuestas o la forma de presentar los enlaces a las obras relacionadas pueden ajustarse según las necesidades del cliente. También puede modificarse la estructura de los resúmenes generados, siempre que incluyan información relevante sobre la trayectoria del creador y utilicen los datos disponibles en la plataforma.
- **V**: Aporta **valor** al usuario porque le permite obtener información sobre un creador de manera rápida y sencilla, sin necesidad de revisar manualmente todos los datos de su ficha. Además, facilita el conocimiento de su trayectoria profesional, sus obras más relevantes y su participación en diferentes proyectos culturales. La posibilidad de acceder directamente a las fichas técnicas de las obras mencionadas también favorece la exploración del catálogo y el descubrimiento de contenido relacionado con el creador consultado.
- **E**: El esfuerzo puede **estimarse** a partir de los criterios de aceptación, que especifican la necesidad de acceder al asistente desde la ficha de un creador, utilizar la información disponible en la plataforma, generar respuestas con datos relevantes de su trayectoria y proporcionar enlaces a obras relacionadas cuando existan. Esto permite identificar las tareas necesarias para integrar el asistente en las fichas de creadores, recuperar la información correspondiente, interpretar las preguntas y generar respuestas que incluyan referencias a las obras registradas.
- **S**: La historia se centra en una única funcionalidad de negocio, que es la consulta de información sobre creadores mediante un asistente. Aunque incluye diferentes procesos relacionados con la interpretación de preguntas, la recuperación de información, la generación de resúmenes y la presentación de enlaces, todos ellos persiguen el mismo objetivo funcional. Por ello, es lo suficientemente **pequeña** como para abordarse como una única historia de usuario, especialmente si se aprovechan los mecanismos de procesamiento del lenguaje natural y generación de respuestas desarrollados previamente.
- **T**: La historia puede **probarse** verificando que el usuario puede acceder al asistente desde la ficha de un creador y formular preguntas relacionadas con su trayectoria. También puede comprobarse que las respuestas utilizan correctamente la información registrada en la plataforma, incluyen datos relevantes y proporcionan enlaces funcionales a las fichas técnicas de las obras relacionadas cuando estén disponibles. Además, pueden realizarse pruebas con creadores que tengan información limitada, preguntas sobre datos no registrados o creadores con numerosas obras, comprobando que el asistente responde adecuadamente sin proporcionar información inventada.

#### Tamaño

La historia se considera de **tamaño mediano** porque requiere integrar el asistente en las fichas de los creadores y desarrollar mecanismos para recuperar y resumir la información disponible sobre su trayectoria profesional. Además, es necesario interpretar las preguntas formuladas por los usuarios, seleccionar los datos relevantes y generar respuestas comprensibles que incluyan enlaces a las obras relacionadas cuando corresponda. Aunque implica trabajar con procesamiento del lenguaje natural y generación de respuestas, su complejidad se reduce al utilizar información estructurada y previamente almacenada en la plataforma. Asimismo, puede aprovechar la infraestructura del asistente y las relaciones existentes entre creadores y obras, por lo que supone un esfuerzo moderado en comparación con funcionalidades que requieren análisis avanzados o recomendaciones personalizadas.

#### Prioridad

La historia tiene **prioridad media** porque proporciona una funcionalidad que mejora el acceso a la información sobre los creadores y facilita la exploración de sus trayectorias y obras. La posibilidad de formular preguntas directamente desde una ficha permite obtener respuestas resumidas y contextualizadas, reduciendo el tiempo necesario para localizar información relevante. Sin embargo, no resulta imprescindible para las operaciones principales de la plataforma, ya que los usuarios pueden seguir consultando las fichas de los creadores y las obras relacionadas de manera convencional. Por ello, aunque aporta valor a la experiencia de navegación y complementa las funcionalidades del asistente, su desarrollo puede abordarse después de garantizar el funcionamiento de las funcionalidades esenciales.

---


## 11. Aspecto y utilización de la plataforma

### Historia 11.1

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

### Historia 11.2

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



# Tamaño y prioridad de las HU
## 1. Gestión de las obras

| Historia | Tamaño | Prioridad |
|-----------|----------|----------|
| 1.1 Estado de obra | Pequeño | Alta |
| 1.2 Ficha técnica detallada | Grande | Alta |
| 1.3 Subir obra | Grande | Media |
| 1.4 Valoración por estrellas | Pequeño | Alta |
| 1.5 Reseñas | Mediano | Alta |
| 1.6 Crear listas | Mediano | Media |
| 1.7 Añadir obras a listas | Pequeño | Media |
| 1.8 Registrar progreso | Grande | Media |
| 1.9 Marcar abandonada | Muy pequeño | Media |
| 1.10 Estadísticas | Grande | Baja |
| 1.11 Exportar datos | Mediano | Baja |
| 1.12 Valoraciones asociadas al usuario | Muy pequeño | Alta |
| 1.13 Reseñas asociadas al usuario | Muy pequeño | Alta |

## 2. Descubrir contenido

| Historia | Tamaño | Prioridad |
|-----------|----------|----------|
| 2.1 Disponibilidad en plataformas | Muy grande | Baja |
| 2.2 Buscador unificado | Grande | Alta |
| 2.3 Filtros de búsqueda | Pequeño | Media |
| 2.4 Obras similares | Mediano | Media |
| 2.5 Recomendaciones por gustos | Muy grande | Baja |
| 2.6 Listas públicas | Mediano | Media |
| 2.7 Tendencias | Grande | Baja |
| 2.8 Sugerencias en búsqueda | Pequeño | Media |

## 3. Fichas técnicas de creadores

| Historia | Tamaño | Prioridad |
|-----------|----------|----------|
| 3.1 Ficha de creador | Mediano | Media |
| 3.2 Filmografía/Bibliografía | Mediano | Media |
| 3.3 Creadores relacionados | Grande | Baja |

## 4. Perfil y personalización

| Historia | Tamaño | Prioridad |
|-----------|----------|----------|
| 4.1 Obras favoritas | Pequeño | Media |
| 4.2 Foto de perfil | Pequeño | Alta |
| 4.3 Biografía | Muy pequeño | Alta |
| 4.4 Banner | Pequeño | Media |
| 4.5 Actividad reciente | Mediano | Media |

## 5. Privacidad y notificaciones

| Historia | Tamaño | Prioridad |
|-----------|----------|----------|
| 5.1 Configuración de notificaciones | Mediano | Baja |
| 5.2 Notificaciones de interacción | Grande | Baja |
| 5.3 Privacidad del perfil | Mediano | Media |
| 5.4 Privacidad de listas | Pequeño | Media |

## 6. Registro y autenticación

| Historia | Tamaño | Prioridad |
|-----------|----------|----------|
| 6.1 Registro | Mediano | Alta |
| 6.2 Inicio de sesión | Pequeño | Alta |
| 6.3 Recuperación de contraseña | Mediano | Media |

## 7. Funcionalidades sociales

| Historia | Tamaño | Prioridad |
|-----------|----------|----------|
| 7.1 Seguir usuarios | Mediano | Media |
| 7.2 Solicitudes de amistad | Grande | Baja |
| 7.3 Comentarios en reseñas | Mediano | Media |
| 7.4 Me gusta en reseñas | Pequeño | Media |
| 7.5 Compartir listas | Pequeño | Media |

## 8. Moderación y administración

| Historia | Tamaño | Prioridad |
|-----------|----------|----------|
| 8.1 Validación de obras | Grande | Baja |
| 8.2 Reportar contenido | Mediano | Baja |
| 8.3 Suspender usuarios | Mediano | Baja |

## 9. Gamificación

| Historia | Tamaño | Prioridad |
|-----------|----------|----------|
| 9.1 Insignias | Grande | Baja |
| 9.2 Niveles de experiencia | Grande | Baja |
| 9.3 Logros | Mediano | Baja |

## 10. Asistente Inteligente

| Historia | Tamaño | Prioridad |
|-----------|----------|----------|
| 10.1 Recomendaciones personalizadas | Muy grande | Baja |
| 10.2 Recomendaciones desde una obra | Grande | Baja |
| 10.3 Recomendaciones por situación | Muy grande | Baja |
| 10.4 Generación automática de listas | Muy grande | Baja |
| 10.5 Análisis de gustos | Grande | Baja |
| 10.6 Descubrir obras fuera de hábitos | Muy grande | Baja |
| 10.7 Ayuda para decidir | Mediano | Baja |
| 10.8 Resumen mensual | Grande | Baja |
| 10.9 Recomendaciones basadas en amigos | Muy grande | Baja |
| 10.10 Preguntas sobre creadores | Grande | Baja |

## 11. Aspecto y utilización de la plataforma

| Historia | Tamaño | Prioridad |
|-----------|----------|----------|
| 11.1 Consistencia visual | Pequeño | Alta |
| 11.2 Claridad de fichas técnicas | Pequeño | Alta |
