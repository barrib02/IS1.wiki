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
La historia tiene **prioridad alta** porque constituye una funcionalidad básica y fundamental para la gestión de obras dentro de la aplicación. La capacidad de marcar contenido como pendiente o completado es la base sobre la que se apoyan otras funcionalidades, como las listas personales, el seguimiento del progreso o las estadísticas de consumo. Sin esta característica, el usuario no puede organizar eficazmente su contenido, reduciendo significativamente el valor de la plataforma. Esta historia constituye un requisito esencial para que el sistema cumpla su prop
osito principal de organización de contenido. 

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

**I:** Esta historia de usuario es independiente, ya que la exportación de datos puede desarrollarse como una funcionalidad autónoma utilizando la información previamente almacenada en la plataforma. Aunque necesita acceder a los datos del usuario, no depende directamente de otras funcionalidades para aportar valor.

**N:** La historia es negociable, puesto que el formato del archivo exportado, la organización de la información, la posibilidad de seleccionar qué datos descargar o el procedimiento de exportación pueden ajustarse según las necesidades del cliente.

**V:** Aporta valor al usuario porque le permite conservar una copia de su actividad en la plataforma, incluyendo sus listas, valoraciones y reseñas. Además, facilita la consulta de esta información fuera del sistema y proporciona un mayor control sobre sus datos personales.

**E:** El esfuerzo puede estimarse con claridad gracias a los criterios de aceptación, que especifican los tipos de información que deben exportarse y la necesidad de generar un archivo descargable. Esto permite identificar las tareas necesarias para recuperar, organizar y preparar los datos para su descarga.

**S:** La historia se centra en una única funcionalidad de negocio, que es la exportación de los datos personales del usuario. Aunque incluye diferentes tipos de información, todos forman parte de un mismo proceso de generación y descarga de archivos, por lo que puede abordarse como una única historia de usuario.

**T:** La historia puede probarse verificando que el usuario puede exportar correctamente sus listas, valoraciones y reseñas, que el archivo generado contiene la información correspondiente y que la descarga se completa sin errores.

#### Tamaño

La historia se considera de tamaño mediano porque requiere recuperar y organizar diferentes tipos de información almacenada en la plataforma, generar un archivo con una estructura adecuada y permitir su descarga. Además, es necesario garantizar que los datos exportados pertenecen al usuario correspondiente y que el archivo contiene la información completa. Aunque implica trabajar con varias entidades y desarrollar un mecanismo de exportación, su complejidad es moderada porque no requiere implementar nuevas operaciones de gestión de contenido ni realizar cálculos avanzados.

#### Prioridad

La historia tiene prioridad baja porque ofrece una funcionalidad complementaria que permite al usuario conservar una copia de su información, pero no resulta imprescindible para el funcionamiento principal de la plataforma. Los usuarios pueden consultar y gestionar sus listas, valoraciones y reseñas directamente desde el sistema sin necesidad de exportarlas. Aunque esta funcionalidad mejora el control sobre los datos personales y facilita su conservación fuera de la plataforma, su ausencia no impide realizar las operaciones esenciales del sistema. Esta prioridad se refiere a su planificación dentro del producto y no elimina las posibles obligaciones legales relacionadas con el acceso y la portabilidad de los datos personales.


---


### Historia 1.12

**Como usuario, quiero que mis valoraciones estén asociadas a mi cuenta para identificarlas como propias.**

#### Criterios de aceptación

- Cada valoración pertenece a un usuario concreto.
- Solo puedo modificar mis propias valoraciones.
- La valoración aparece en mi perfil.
- La valoración aparece en la ficha de la obra correspondiente.

#### Criterio INVEST

**I:** Esta historia de usuario es independiente, ya que la asociación de valoraciones a las cuentas de usuario puede desarrollarse como una funcionalidad específica dentro del sistema de valoraciones. Aunque requiere que existan usuarios y obras registrados en la plataforma, no depende directamente de otras funcionalidades para aportar valor.

**N:** La historia es negociable, puesto que la forma de mostrar las valoraciones en el perfil y en las fichas de las obras, así como los mecanismos utilizados para identificar al usuario propietario, pueden ajustarse según las necesidades del cliente.

**V:** Aporta valor al usuario porque permite identificar sus valoraciones como propias, consultar su actividad desde el perfil y garantizar que otros usuarios no puedan modificar sus opiniones. Además, facilita la identificación de las valoraciones dentro de las fichas de las obras y mejora la organización de la información en la plataforma.

**E:** El esfuerzo puede estimarse con claridad gracias a los criterios de aceptación, que especifican la necesidad de asociar cada valoración a un usuario, restringir su modificación al propietario y mostrarla tanto en el perfil como en la ficha de la obra correspondiente. Esto permite identificar las tareas necesarias para implementar y verificar la funcionalidad.

**S:** La historia se centra en una única funcionalidad de negocio, que es la asociación de las valoraciones a las cuentas de usuario. Aunque incluye aspectos relacionados con la identificación, los permisos de modificación y la visualización de las valoraciones, todos ellos forman parte del mismo objetivo funcional, por lo que es lo suficientemente pequeña como para tratarse como una única historia de usuario.

**T:** La historia puede probarse verificando que cada valoración queda asociada correctamente al usuario que la realiza, que únicamente su propietario puede modificarla y que aparece tanto en su perfil como en la ficha de la obra correspondiente.

#### Tamaño

La historia se considera de tamaño mediano porque requiere establecer y gestionar la relación entre las valoraciones y las cuentas de usuario, implementar comprobaciones de permisos para impedir modificaciones no autorizadas y garantizar que las valoraciones se muestran correctamente en diferentes secciones de la plataforma. Aunque implica trabajar con varias entidades y adaptar los mecanismos de consulta y modificación de valoraciones, su complejidad es moderada porque aprovecha funcionalidades de autenticación y gestión de valoraciones ya existentes.

#### Prioridad

La historia tiene prioridad alta porque garantiza la correcta identificación y protección de las valoraciones realizadas por los usuarios. Asociar cada valoración a una cuenta concreta resulta fundamental para mantener la integridad de la información, impedir que otros usuarios modifiquen opiniones ajenas y permitir que cada persona consulte sus propias valoraciones. Además, esta asociación facilita el funcionamiento de otras funcionalidades relacionadas con los perfiles y la actividad personal. Su ausencia afectaría directamente a la seguridad, la organización y la fiabilidad del sistema de valoraciones.

---


### Historia 1.13

**Como usuario, quiero que mis reseñas estén asociadas a mi cuenta para identificarlas como propias.**

#### Criterios de aceptación

- Cada reseña pertenece a un usuario concreto.
- Solo puedo modificar mis propias reseñas.
- La reseña aparece en mi perfil.
- La reseña aparece en la ficha de la obra correspondiente.

#### Criterio INVEST

**I:** Esta historia de usuario es independiente, ya que la asociación de reseñas a las cuentas de usuario puede desarrollarse como una funcionalidad específica dentro del sistema de reseñas. Aunque requiere que existan usuarios y obras registrados en la plataforma, no depende directamente de otras funcionalidades para aportar valor.

**N:** La historia es negociable, puesto que la forma de mostrar las reseñas en el perfil y en las fichas de las obras, así como los mecanismos utilizados para identificar al usuario propietario, pueden ajustarse según las necesidades del cliente.

**V:** Aporta valor al usuario porque permite identificar sus reseñas como propias, consultar sus opiniones desde el perfil y garantizar que otros usuarios no puedan modificar su contenido. Además, facilita la identificación de los autores de las reseñas dentro de las fichas de las obras y contribuye a mejorar la confianza y la transparencia de la información compartida en la plataforma.

**E:** El esfuerzo puede estimarse con claridad gracias a los criterios de aceptación, que especifican la necesidad de asociar cada reseña a un usuario, restringir su modificación al propietario y mostrarla tanto en el perfil como en la ficha de la obra correspondiente. Esto permite identificar las tareas necesarias para implementar y verificar la funcionalidad.

**S:** La historia se centra en una única funcionalidad de negocio, que es la asociación de las reseñas a las cuentas de usuario. Aunque incluye aspectos relacionados con la identificación, los permisos de modificación y la visualización de las reseñas, todos ellos forman parte del mismo objetivo funcional, por lo que es lo suficientemente pequeña como para tratarse como una única historia de usuario.

**T:** La historia puede probarse verificando que cada reseña queda asociada correctamente al usuario que la publica, que únicamente su propietario puede modificarla y que aparece tanto en su perfil como en la ficha de la obra correspondiente.

#### Tamaño

La historia se considera de tamaño mediano porque requiere establecer y gestionar la relación entre las reseñas y las cuentas de usuario, implementar comprobaciones de permisos para impedir modificaciones no autorizadas y garantizar que las reseñas se muestran correctamente en diferentes secciones de la plataforma. Aunque implica trabajar con varias entidades y adaptar los mecanismos de consulta y modificación de reseñas, su complejidad es moderada porque aprovecha funcionalidades de autenticación y gestión de reseñas ya existentes.

#### Prioridad

La historia tiene prioridad alta porque garantiza la correcta identificación y protección de las reseñas publicadas por los usuarios. Asociar cada reseña a una cuenta concreta resulta fundamental para mantener la integridad de la información, impedir que otros usuarios modifiquen opiniones ajenas y permitir que cada persona consulte sus propias reseñas. Además, esta asociación facilita el funcionamiento de otras funcionalidades relacionadas con los perfiles y la actividad personal. Su ausencia afectaría directamente a la seguridad, la organización y la fiabilidad del sistema de reseñas.

---

## 2. Descubrir contenido

### Historia 2.1

**Como usuario, quiero conocer en qué plataformas está disponible una obra para acceder a ella fácilmente.**

#### Criterios de aceptación

- La disponibilidad aparece en la ficha técnica.
- La información se adapta al país configurado.
- Se muestran plataformas de streaming y tiendas digitales.
- La información de disponibilidad se actualiza al menos una vez al día.

---

### Historia 2.2

**Como usuario, quiero disponer de un buscador unificado para encontrar obras rápidamente.**

#### Criterios de aceptación

- El buscador admite búsquedas por título.
- El buscador muestra resultados relevantes.
- El buscador permite acceder a las fichas técnicas.
- Los resultados aparecen agrupados por tipo.

---

### Historia 2.3

**Como usuario, quiero filtrar los resultados de búsqueda por tipo de obra para encontrar contenido más fácilmente.**

#### Criterios de aceptación

- Existen filtros para libros.
- Existen filtros para películas.
- Existen filtros para series.
- Existen filtros para videojuegos y música.

---

### Historia 2.4

**Como usuario, quiero descubrir obras similares a una que me gusta para ampliar mis opciones de consumo.**

#### Criterios de aceptación

- La ficha muestra obras relacionadas.
- Las recomendaciones siguen criterios de similitud.
- Puedo acceder a las fichas de las obras sugeridas.
- Se muestran al menos cinco recomendaciones.

---

### Historia 2.5

**Como usuario, quiero recibir recomendaciones basadas en mis valoraciones para descubrir contenido afín a mis gustos.**

#### Criterios de aceptación

- Se consideran mis valoraciones.
- Se consideran mis géneros favoritos.
- Las recomendaciones se recalculan cuando se registra nueva actividad relevante.
- Son accesibles desde la página principal.

---

### Historia 2.6

**Como usuario, quiero consultar las listas públicas de otros usuarios para encontrar nuevas recomendaciones.**

#### Criterios de aceptación

- Puedo acceder a listas públicas.
- Puedo abrir las fichas de las obras que contienen.
- Puedo ver quién creó la lista.
- Las listas muestran una descripción.

---

### Historia 2.7

**Como usuario, quiero consultar las tendencias del momento para descubrir contenido popular.**

#### Criterios de aceptación

- Existe una sección de tendencias.
- Las tendencias están separadas por tipo de obra.
- Puedo acceder a la ficha técnica desde la tendencia.
- Las tendencias se actualizan al menos una vez cada 24 horas.

---

### Historia 2.8

**Como usuario, quiero recibir sugerencias de obras durante una búsqueda para encontrarlas más rápidamente.**

#### Criterios de aceptación

- El buscador muestra sugerencias durante la escritura.
- Las sugerencias coinciden con títulos existentes.
- Puedo acceder directamente a una obra desde una sugerencia.

---

## 3. Fichas técnicas de creadores

### Historia 3.1

**Como usuario, quiero acceder a la ficha de un creador desde una obra para conocer más información sobre él.**

#### Criterios de aceptación

- El nombre del creador es un enlace.
- La ficha incluye una fotografía.
- La ficha incluye una biografía.
- La ficha muestra sus obras relacionadas.

---

### Historia 3.2

**Como usuario, quiero consultar la filmografía o bibliografía completa de un creador para explorar toda su trayectoria.**

#### Criterios de aceptación

- Las obras están ordenadas por año.
- Se muestran las tres obras más relevantes.
- Existen enlaces a las fichas de cada obra.
- La información está agrupada por tipo de contenido.

---

### Historia 3.3

**Como usuario, quiero navegar entre creadores relacionados para descubrir colaboraciones y conexiones.**

#### Criterios de aceptación

- Las fichas muestran colaboradores frecuentes.
- Puedo acceder a sus perfiles mediante enlaces.
- Se indican los proyectos compartidos.
- Los enlaces funcionan correctamente.

---

## 4. Perfil y personalización

### Historia 4.1

**Como usuario, quiero fijar mis obras favoritas en mi perfil para mostrar mis preferencias principales.**

#### Criterios de aceptación

- Puedo fijar hasta cinco obras por categoría.
- Las obras aparecen destacadas.
- Puedo cambiar el orden.
- Puedo sustituirlas por otras.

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

---

## 5. Privacidad y notificaciones

### Historia 5.1

**Como usuario, quiero configurar qué notificaciones recibo para evitar información irrelevante.**

#### Criterios de aceptación

- Puedo activar o desactivar notificaciones.
- Existen categorías configurables.
- Los cambios se guardan automáticamente.
- La configuración persiste entre sesiones.

---

### Historia 5.2

**Como usuario, quiero recibir una notificación cuando alguien interactúe con mi contenido para mantenerme informado.**

#### Criterios de aceptación

- Recibo notificaciones por comentarios.
- Recibo notificaciones por nuevos seguidores.
- Recibo notificaciones por valoraciones recibidas.
- Puedo acceder al contenido relacionado.

---

### Historia 5.3

**Como usuario, quiero configurar la privacidad de mi perfil para controlar quién ve mi actividad.**

#### Criterios de aceptación

- Puedo elegir entre perfil público, privado o solo para amigos.
- La configuración se aplica inmediatamente.
- Los usuarios no autorizados no acceden al contenido restringido.
- La configuración se conserva entre sesiones.

---

### Historia 5.4

**Como usuario, quiero controlar quién puede ver mis listas para gestionar mejor mi privacidad.**

#### Criterios de aceptación

- Puedo configurar cada lista como pública o privada.
- Puedo modificar la visibilidad posteriormente.
- Los cambios se reflejan inmediatamente.
- Los usuarios sin permisos no pueden acceder.

---

## 6. Registro y autenticación

### Historia 6.1

**Como usuario, quiero registrarme mediante correo electrónico para disponer de una cuenta personal.**

#### Criterios de aceptación

- Debo proporcionar un correo válido.
- Recibo un correo de verificación.
- No puedo registrar correos duplicados.
- La cuenta queda activa tras la validación.

---

### Historia 6.2

**Como usuario, quiero iniciar sesión para acceder a mis datos personales.**

#### Criterios de aceptación

- Puedo acceder utilizando correo y contraseña.
- El sistema valida las credenciales.
- Se muestra un mensaje en caso de error.
- Mi sesión permanece iniciada según la configuración elegida.

---

### Historia 6.3

**Como usuario, quiero recuperar mi contraseña para recuperar el acceso a mi cuenta cuando la olvide.**

#### Criterios de aceptación

- Puedo solicitar la recuperación desde la pantalla de acceso.
- Recibo instrucciones por correo electrónico.
- Puedo establecer una nueva contraseña.
- El enlace de recuperación tiene una fecha de caducidad.

---

## 7. Funcionalidades sociales

### Historia 7.1

**Como usuario, quiero seguir a otros usuarios para conocer su actividad.**

#### Criterios de aceptación

- Puedo seguir usuarios.
- Puedo dejar de seguir usuarios.
- Puedo consultar seguidores y seguidos.
- El perfil muestra estas cifras.

---

### Historia 7.2

**Como usuario, quiero enviar solicitudes de amistad para compartir contenido privado con otros usuarios.**

#### Criterios de aceptación

- Puedo enviar solicitudes.
- Puedo aceptarlas o rechazarlas.
- Puedo eliminarlas.
- Solo los amigos acceden al contenido restringido.

---

### Historia 7.3

**Como usuario, quiero comentar las reseñas de otros usuarios para intercambiar opiniones.**

#### Criterios de aceptación

- Puedo crear comentarios.
- Puedo editarlos.
- Puedo eliminarlos.
- El autor recibe una notificación.

---

### Historia 7.4

**Como usuario, quiero indicar que una reseña me ha gustado para reconocer el contenido útil.**

#### Criterios de aceptación

- Puedo dar un "me gusta".
- Puedo retirarlo.
- El contador se actualiza.
- El autor recibe una notificación.

---

### Historia 7.5

**Como usuario, quiero compartir una lista pública mediante un enlace para recomendar contenido a otras personas.**

#### Criterios de aceptación

- Cada lista pública dispone de una URL única.
- Puedo copiar la URL.
- Los usuarios autorizados pueden acceder.
- La lista mantiene su configuración de privacidad.

---

## 8. Moderación y administración

### Historia 8.1

**Como moderador, quiero revisar las obras enviadas por autores para garantizar la calidad del catálogo.**

#### Criterios de aceptación

- Puedo aprobar obras.
- Puedo rechazar obras.
- Puedo escribir una justificación.
- El autor recibe una notificación.

---

### Historia 8.2

**Como usuario, quiero reportar contenido inapropiado para contribuir a una comunidad segura.**

#### Criterios de aceptación

- Puedo seleccionar un motivo.
- El reporte queda registrado.
- Los moderadores pueden revisarlo.
- El sistema almacena su estado.

---

### Historia 8.3

**Como administrador, quiero suspender usuarios que incumplen las normas para proteger la comunidad.**

#### Criterios de aceptación

- Puedo suspender una cuenta.
- Puedo restaurarla.
- Existe un historial de sanciones.
- Las cuentas suspendidas no pueden iniciar sesión.

---

## 9. Gamificación

### Historia 9.1

**Como usuario, quiero conseguir insignias por mi actividad para aumentar mi motivación.**

#### Criterios de aceptación

- Existen al menos diez insignias predefinidas.
- Las insignias se conceden automáticamente cuando se cumplen sus requisitos.
- Las insignias se muestran en el perfil.
- El usuario recibe una notificación al desbloquear una insignia.

---

### Historia 9.2

**Como usuario, quiero disponer de un nivel de experiencia para visualizar mi participación en la plataforma.**

#### Criterios de aceptación

- El sistema asigna puntos por actividades definidas en la plataforma.
- Existe un nivel asociado a la cantidad de puntos acumulados.
- Se muestra el progreso hacia el siguiente nivel.
- Otros usuarios pueden consultar el nivel alcanzado.

---

### Historia 9.3

**Como usuario, quiero consultar mis logros desbloqueados para hacer seguimiento de mis objetivos dentro de la plataforma.**

#### Criterios de aceptación

- Existe una sección de logros.
- Los logros muestran su fecha de obtención.
- Los logros conseguidos se distinguen de los bloqueados.
- Puedo consultar los requisitos para conseguir cada logro.

---

## 10. Asistente Inteligente

### Historia 10.1

**Como usuario, quiero pedir recomendaciones personalizadas al asistente para descubrir nuevas obras acordes a mis gustos.**

#### Criterios de aceptación

- Puedo escribir una consulta en lenguaje natural.
- El asistente utiliza mis valoraciones y listas para generar recomendaciones.
- El asistente devuelve al menos tres recomendaciones cuando existen resultados suficientes.
- Puedo acceder a la ficha técnica de las obras recomendadas.

---

### Historia 10.2

**Como usuario, quiero solicitar recomendaciones a partir de una obra concreta para encontrar contenido similar.**

#### Criterios de aceptación

- Puedo realizar la consulta desde la ficha de una obra.
- El asistente utiliza la información de la obra seleccionada.
- El asistente devuelve una explicación breve de cada recomendación.
- Puedo acceder a las fichas técnicas recomendadas.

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

---

### Historia 10.4

**Como usuario, quiero generar listas automáticamente mediante instrucciones en lenguaje natural para ahorrar tiempo organizando contenido.**

#### Criterios de aceptación

- Puedo indicar una temática o criterio para la lista.
- El asistente genera una propuesta de lista basada en la petición.
- Puedo guardar la lista generada en mi perfil.
- Puedo modificar la lista antes de guardarla definitivamente.

---

### Historia 10.5

**Como usuario, quiero recibir un análisis de mis gustos para conocer mejor mis preferencias culturales.**

#### Criterios de aceptación

- El asistente analiza mis valoraciones y actividad.
- Identifica mis géneros favoritos.
- Identifica mis tipos de contenido más consumidos.
- Genera un resumen comprensible para el usuario.

---

### Historia 10.6

**Como usuario, quiero descubrir obras fuera de mis hábitos habituales para ampliar mis intereses.**

#### Criterios de aceptación

- El asistente analiza mis preferencias actuales.
- Propone obras de géneros o categorías poco frecuentes para mí.
- Explica por qué pueden resultarme interesantes.
- Las recomendaciones pertenecen al catálogo de la plataforma.

---

### Historia 10.7

**Como usuario, quiero preguntar qué obra debería consumir a continuación entre varias opciones para recibir ayuda en la decisión.**

#### Criterios de aceptación

- Puedo proporcionar varias obras candidatas.
- El asistente compara las opciones disponibles.
- El asistente recomienda una o varias alternativas.
- La respuesta incluye una breve justificación.

---

### Historia 10.8

**Como usuario, quiero recibir un resumen generado automáticamente de mi actividad mensual para conocer mi evolución dentro de la plataforma.**

#### Criterios de aceptación

- El sistema analiza la actividad registrada durante el mes.
- El resumen incluye estadísticas relevantes.
- El resumen identifica géneros predominantes.
- Puedo consultar el resumen desde mi perfil.

---

### Historia 10.9

**Como usuario, quiero pedir recomendaciones basadas en mis amigos para descubrir contenido con gustos similares.**

#### Criterios de aceptación

- El asistente tiene en cuenta las valoraciones de mis amigos.
- Identifica coincidencias de gustos entre los usuarios.
- Recomienda obras populares entre usuarios afines.
- Explica brevemente el motivo de cada recomendación.

---

### Historia 10.10

**Como usuario, quiero hacer preguntas sobre un creador para obtener información resumida rápidamente.**

#### Criterios de aceptación

- Puedo acceder al asistente desde la ficha de un creador.
- El asistente utiliza la información disponible en la plataforma.
- La respuesta incluye datos relevantes de su trayectoria.
- La respuesta proporciona enlaces a obras relacionadas cuando estén disponibles.

---

## 11. Aspecto y utilización de la plataforma

### Historia 11.1

**Como usuario, quiero que la interfaz sea consistente en toda la aplicación para navegar más fácilmente.**

#### Criterios de aceptación

- Los elementos de navegación mantienen la misma disposición en todas las páginas.
- Los colores y estilos visuales son consistentes en toda la aplicación.
- Los resultados de búsqueda utilizan el mismo formato de presentación.
- Las fichas técnicas siguen una estructura común para mostrar la información.

---

### Historia 11.2

**Como usuario, quiero que las fichas técnicas presenten la información de manera clara para encontrar rápidamente los datos relevantes.**

#### Criterios de aceptación

- Los datos principales de la obra aparecen en una posición destacada.
- La información está agrupada en secciones claramente diferenciadas.
- Los enlaces relacionados son fácilmente identificables.
- La ficha mantiene una estructura uniforme para todos los tipos de obra.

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
