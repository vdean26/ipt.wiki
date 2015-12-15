# Manual del Usuario del IPT

**Versión del IPT: 2.3**

# Tabla de contenidos
+ [[Introducción|IPT2ManualNotes.wiki#introducción]]
  + [[Acerca del IPT de GBIF|IPT2ManualNotes.wiki#acerca-del-ipt-de-gbif]]
  + [[¿Cómo usar este manual?|IPT2ManualNotes.wiki#cómo-usar-este-manual]]
+ [[Guía de Instalación|IPT2ManualNotes.wiki#guía-de-instalación]]
  + [[Requerimientos|IPT2ManualNotes.wiki#requerimientos]]
    + [[Conexión a Internet|IPT2ManualNotes.wiki#conexión-a-internet]]
    + [[URL fija|IPT2ManualNotes.wiki#url-fija]]
    + [[Memoria|IPT2ManualNotes.wiki#memoria]]
    + [[Espacio en disco|IPT2ManualNotes.wiki#espacio-en-disco]]
    + [[Java|IPT2ManualNotes.wiki#java]]
    + [[Contenedor de servlet|IPT2ManualNotes.wiki#contenedor-de-servlet]]
  + [[Instalación del IPT|IPT2ManualNotes.wiki#instalación-del-ipt]]
    + [[Preparar el Servidor|IPT2ManualNotes.wiki#preparar-el-servidor]]
    + [[Descargar el IPT|IPT2ManualNotes.wiki#descargar-el-ipt]]
    + [[Desplegar el IPT en el contenedor de servlet|IPT2ManualNotes.wiki#desplegar-el-ipt-en-el-contenedor-de-servlet]]
    + [[Ejecutar la aplicación del IPT|IPT2ManualNotes.wiki#ejecutar-la-aplicación-del-ipt]]
  + [[Configuración inicial del IPT|IPT2ManualNotes.wiki#configuración-inicial-del-ipt]]
    + [[Configuración del IPT I|IPT2ManualNotes.wiki#configuración-del-ipt-I]]
    + [[Configuración del IPT II|IPT2ManualNotes.wiki#configuración-del-ipt-II]]
  + [[Reiniciar el IPT|IPT2ManualNotes.wiki#reiniciar-el-ipt]]
+ [[Guía de referencia rápida|IPT2ManualNotes.wiki#guía-de-referencia-rápida]]
  + [[Antes de iniciar|IPT2ManualNotes.wiki#antes-de-iniciar]]
  + [[Características comunes|IPT2ManualNotes.wiki#características-comunes]]
    + [[Controles de la interfaz del usuario|IPT2ManualNotes.wiki#controles-de-la-interfaz-del-usuario]]
      + [[Carga de archivos|IPT2ManualNotes.wiki#carga-de-archivos]]
    + [[Controles que aparecen en todas las páginas|IPT2ManualNotes.wiki#controles-que-aparecen-en-todas-las-páginas]]
      + [[Encabezado|IPT2ManualNotes.wiki#encabezado]]
      + [[Pie de página|IPT2ManualNotes.wiki#pie-de-página]]
  + [[Menú de Inicio (visible para todos los usuarios)|IPT2ManualNotes.wiki#menú-de-inicio-(visible para todos los usuarios)]]
    + [[Tabla de recursos Públicos|IPT2ManualNotes.wiki#tabla-de-recursos-públicos]]
    + [[RSS feed|IPT2ManualNotes.wiki#rss-feed]]
    + [[Inventario de Recursos registrados|IPT2ManualNotes.wiki#inventario-de-recursos-registrados]]
    + [[Página principal del Recurso|IPT2ManualNotes.wiki#página-principal-del-recurso]]***
      + [[Página de historial de versiones|IPT2ManualNotes.wiki#página-de-historial-de-versiones]]
  + [[Menú Gestión de Recursos (visible para usuarios con el rol Administrador)|IPT2ManualNotes.wiki#menú-gestión-de recursos-(visible-para-usuarios-con-el-rol-administrador)]]
    + [[Tabla de Recursos que puede administrar|IPT2ManualNotes.wiki#tabla-de-recursos-que-puede-administrar]]***
    + [[Creación de un Nuevo Recurso|IPT2ManualNotes.wiki#creación-de-un-nuevo-recurso]]
      + [[Cargar un Archivo Darwin Core|IPT2ManualNotes.wiki#cargar-un-archivo-darwin-core]]
      + [[Cargar una carpeta comprimida con un recurso IPT configurado|IPT2ManualNotes.wiki#cargar-una-carpeta-comprimida con-un-recurso-ipt-configurado]]
      + [[Cargar un archivo de Metadatos|IPT2ManualNotes.wiki#cargar-un-archivo-de-metadatos]]
    + [[Editar un Recurso existente|IPT2ManualNotes.wiki#editar-un-recurso-existente]]
    + [[Vista General del Recurso|IPT2ManualNotes.wiki#vista general del recurso]]
      + [[Conjunto de datos|IPT2ManualNotes.wiki#conjunto-de-datos]]
        + [[Conjunto de datos desde un Archivo|IPT2ManualNotes.wiki#conjunto-de-datos-desde-un-archivo]]***
        + [[Conjunto de datos desde una Bese de datos|IPT2ManualNotes.wiki#conjunto-de-datos-desde-una-bese-de-datos]]***
      + [[Mapeo Darwin Core|IPT2ManualNotes.wiki#mapeo-darwin-core]]
        + [[Página de vista general del Conjunto de datos|IPT2ManualNotes.wiki#página-de-vista-general-del-conjunto-de-datos]]
        + [[Página de vista general del Mapeo del Conjunto de datos|IPT2ManualNotes.wiki#página-de-vista-general-del-mapeo-del-conjunto-de-datos]]
        + [[Página de Traducción del Valor|IPT2ManualNotes.wiki#página-de-traducción-del-valor]]
        + [[Página de Vocabulario Controlado|IPT2ManualNotes.wiki#página-de-vocabulario-controlado]]
      + [[Metadatos|IPT2ManualNotes.wiki#metadatos]]
        + [[Metadatos Básicos|IPT2ManualNotes.wiki#metadatos-básicos]]
        + [[Cobertura Geográfica|IPT2ManualNotes.wiki#cobertura-geográfica]]
        + [[Cobertura Taxonómica|IPT2ManualNotes.wiki#cobertura-taxonómica]]
        + [[Cobertura Temporal|IPT2ManualNotes.wiki#cobertura-temporal]]
        + [[Palabras Clave|IPT2ManualNotes.wiki#palabras-clave]]
        + [[Partes Asociadas|IPT2ManualNotes.wiki#partes-asociadas]]
        + [[Datos del Proyecto|IPT2ManualNotes.wiki#datos-del-proyecto]]
        + [[Métodos de Muestreo|IPT2ManualNotes.wiki#métodos-de-muestreo]]
        + [[Referencias|IPT2ManualNotes.wiki#referencias]]
        + [[Datos de la Colección|IPT2ManualNotes.wiki#datos-de-la-colección]]
        + [[Enlaces Externos|IPT2ManualNotes.wiki#enlaces-externos]]
        + [[Metadatos Adicionales|IPT2ManualNotes.wiki#metadatos-adicionales]]
      + [[Versiones del Archivo Darwin Core|IPT2ManualNotes.wiki#versiones-del-archivo-darwin-core]]
      + [[Visibilidad|IPT2ManualNotes.wiki#visibilidad]]
      + [[Migración de un Recurso|IPT2ManualNotes.wiki#migración-de-un-recurso]]
      + [[Administrador del Recurso|IPT2ManualNotes.wiki#administrador-del-recurso]]***
      + [[Eliminar un Recurso|IPT2ManualNotes.wiki#eliminar-un-recurso]]
  + [[Menú Administración (visible únicamente para usuarios con el rol Administrador)|IPT2ManualNotes.wiki#menú-administración-(visible-únicamente-para-usuarios-con-el-rol-administrador)]]
    + [[Configuración de las opciones del IPT|IPT2ManualNotes.wiki#configuración-de-las-opciones-del-ipt]]
    + [[Publicar todos los Recursos|IPT2ManualNotes.wiki#publicar-todos-los-recursos]]
    + [[Configurar Cuentas de Usuario|IPT2ManualNotes.wiki#configurar-cuentas-de-usuario]]
      + [[Crear un Nuevo Usuario|IPT2ManualNotes.wiki#crear-un-nuevo-usuario]]
      + [[Modificar un Usuario existente|IPT2ManualNotes.wiki#modificar-un-usuario-existente]]
      + [[Eliminar un Usuario|IPT2ManualNotes.wiki#eliminar-un-usuario]]
  + [[Configurar opciones del Registro GBIF|IPT2ManualNotes.wiki#configurar-opciones-del-registro-gbif]]
  + [[Editar el Registro GBIF|IPT2ManualNotes.wiki#editar-el-registro-gbif]]
  + [[Configurar Organizaciones|IPT2ManualNotes.wiki#configurar-organizaciones]]
    + [[Editar una Organización|IPT2ManualNotes.wiki#editar-una-organización]]
    + [[Agregar una Organización|IPT2ManualNotes.wiki#agregar-una-organización]]***
  + [[Configurar Estándares y Extensiones|IPT2ManualNotes.wiki#configurar-estándares-y-extensiones]]
    + [[Sincronizar Extensiones y Vocabularios|IPT2ManualNotes.wiki#sincronizar-extensiones-y-vocabularios]]
    + [[Ver detalles de una Extensión|IPT2ManualNotes.wiki#ver-detalles-de-una-extensión]]
    + [[Instalar una Extensión|IPT2ManualNotes.wiki#instalar-una-extensión]]
    + [[Eliminar una Extensión|IPT2ManualNotes.wiki#eliminar-una-extensión]]
    + [[Actualizar una Extensión|IPT2ManualNotes.wiki#actualizar-una-extensión]]
  + [[Ver actividad del Sistema del IPT|IPT2ManualNotes.wiki#ver-actividad-del-sistema-del-ipt]]
  + [[Menú Acerca de (visible para todos los usuarios)|IPT2ManualNotes.wiki#menú-acerca-de-(visible-para-todos-los-usuarios)]]
+ [[Acerca del IPT|IPT2ManualNotes.wiki#acerca-del-ipt]]
  + [[¿Cómo citar este manual?|IPT2ManualNotes.wiki#cómo-citar-este-manual]]
  + [[Derechos de Autor|IPT2ManualNotes.wiki#derechos-de-autor]]
  + [[Licencia|IPT2ManualNotes.wiki#licencia]]
+ [[Recursos|IPT2ManualNotes.wiki#recursos]]
  + [[Documentación de un Archivo Darwin Core|IPT2ManualNotes.wiki#documentación-de-un-archivo-darwin-core]]
  + [[Mesa de Ayuda GBIF|IPT2ManualNotes.wiki#mesa-de-ayuda-gbif]]
  + [[Registro GBIF|IPT2ManualNotes.wiki#registro-gbif]]
  + [[Sitio del Código IPT|IPT2ManualNotes.wiki#sitio-del-código-ipt]]
  + [[Documentación para Desarrolladores del IPT|IPT2ManualNotes.wiki#documentación-para-desarrolladores-del-ipt]]
  + [[Grupo de expertos del IPT en el sitio web de la Comunidad GBIF|IPT2ManualNotes.wiki#grupo-de-expertos-del-ipt-en-el sitio-web-de-la-Comunidad-gbif]]***
  + [[Seguimiento a problemas del IPT|IPT2ManualNotes.wiki#seguimiento-a-problemas-del-ipt]]
  + [[Lista de correos del IPT|IPT2ManualNotes.wiki#lista-de-correos-del-ipt]]
  + [[Preparación del servidor del IPT|IPT2ManualNotes.wiki#preparación-del-servidor-del-ipt]]
  + [[Bases de Datos soportadas por el IPT|IPT2ManualNotes.wiki#bases-de-datos-soportadas-por-el-ipt]]
  + [[Instalación de Prueba del IPT|IPT2ManualNotes.wiki#instalación-de-prueba-del-ipt]]
+ [[Referencias|IPT2ManualNotes.wiki#referencias]]
+ [[Glosario|IPT2ManualNotes.wiki#glosario]]

---

# Introducción

## Acerca del IPT de GBIF
El Integrated Publishing Toolkit (IPT) de GBIF es una aplicación web de código abierto, disponible de forma gratuita, que facilita compartir cuatro tipos de información sobre biodiversidad: 

1. Datos primarios sobre registros biológicos
2. Listas de chequeo taxonómico
3. Datos de Eventos de muestreo
4. Metadatos de conjuntos de datos

Una instancia del IPT, así como los datos y metadatos registrados a través del mismo, están conectados al Sistema Global de Descubrimiento de Recursos sobre Biodiversidad (GBRDS, conocido también como el Registro GBIF), indexados por consulta a través de la red y el portal GBIF, y disponibles para uso público. Puede encontrar más información sobre el IPT de GBIF en http://www.gbif.org/informatics/infrastructure/publishing/.

Fundada y financiada por los gobiernos en el año 2001, la Infraestructura Mundial de Información en Biodiversidad (GBIF) es la iniciativa multilateral más grande del mundo, creada para facilitar el acceso libre a datos sobre biodiversidad a través de Internet. Entre los diversos [Aliados de GBIF](http://www.gbif.org/participation/participant-list) se incluyen principalmente países y organizaciones internacionales. GBIF también ha constituido alianzas formales con importantes organismos que son producto de tratados internacionales. La misión de GBIF consiste en promover y facilitar el acceso libre y gratuito a datos sobre biodiversidad en todo el mundo, a través de Internet, para apoyar a la ciencia, la conservación y el desarrollo sostenible. Puede obtener más información acerca de GBIF en http://www.gbif.org/.

Múltiples factores han servido como motivación para que GBIF lidere el desarrollo del IPT:
  * Las limitaciones de aplicaciones y protocolos anteriores (DiGIR, TAPIR, ABCD) para publicar y transferir fácilmente conjuntos de datos de gran tamaño;
  * La necesidad de reducir la carga en los servidores de los publicadores y de GBIF durante el proceso de indexación. Esto se debe a que el proceso de indexación desde DiGIR, TAPIR, o BioCASE se convierte en una carga pesada debido a las interacciones requerimiento-respuesta HTTP repetidas;
  * La necesidad de agilizar el proceso de indexación de los conjuntos de datos sobre biodiversidad;
  * La necesidad de ofrecer beneficios y servicios adicionales a los publicadores de datos para incentivar la publicación;
  * La carencia de herramientas apropiadas para la publicación de determinado tipo de datos sobre biodiversidad, tales como nombres, listas de chequeo y metadatos.

## [[¿Cómo usar este manual?|IPT2ManualNotes.wiki#¿Cómo-usar-este-manual?]]
Este manual consta de tres componentes principales: una introducción con información de contexto, una serie de tutoriales y una completa guía de referencia, incluyendo la sección "Guía de Instalación" y unas secciones que describen detalladamente los diferentes elementos de la herramienta.

Se invita a todos los usuarios a revisar esta sección introductoria y a que posteriormente, dependiendo del papel que cumplan en la instalación del IPT, se dirijan a las secciones específicas. El IPT (y este manual) distingue tres tipos de usuarios:

  * **Administradores**: A cargo de la instalación y configuración del IPT. Estos usuarios podrán hacer cambios a cualquier instancia del IPT. Los administradores deberán remitirse a las secciones "Guía de Instalación" y "Menú Administración" de la "Guía de Referencia Rápida".
  * **Administradores de recursos**: Tienen la posibilidad de crear, editar, eliminar y manejar los recursos (conjuntos de datos y metadatos). Dependiendo de los ajustes, estos usuarios pueden tener o no, derechos de registro para publicar recursos a través de la red de GBIF. Los administradores de recursos deberán consultar los diferentes tutoriales, dependiendo del tipo de datos que deban administrar (metadatos, registros biológicos, tipos especiales de datos a través de extensiones, etc.). El "Menú Gestión de Recursos" en la "Guía de Referencia Rápida" también será útil para los administradores de recursos.
  * **Usuarios básicos**: Sólo podrán navegar a través de los recursos publicados en una instalación del IPT. En futuras versiones del IPT, estos usuarios adquirirán derechos adicionales. Para los usuarios básicos, el IPT funcionará como una aplicación web sencilla, de manera que no se incluirá una explicación más detallada en este manual.

---

# [[Guía de Instalación|IPT2ManualNotes.wiki#Guía-de-Instalación]]
Esta "Guía de Instalación" está dirigida a aquellos interesados quienes por primera vez, instalarán y ejecutarán una instancia IPT. Si desea ver una instalación funcional del IPT, puede utilizar el ejemplo de prueba para el público de la última versión general en http://ipt.gbif.org/. De ser así, deberán consultar la [[Guía de referencia rápida|IPT2ManualNotes.wiki#guía-de-referencia-rápida]] para obtener detalles sobre cómo utilizar las pantallas que visualizarán. Los desarrolladores que deseen trabajar con la última revisión del código fuente deberán consultar la sección “Desarrolladores” del sitio de la wiki del IPT de GBIF en Google Code (http://code.google.com/p/gbif-providertoolkit/wiki/HowToContribute).

## [[Requerimientos|IPT2ManualNotes.wiki#requerimientos]]
### [[Conexión a Internet|IPT2ManualNotes.wiki#Conexión-a-Internet]]
El IPT está diseñado bajo el supuesto que el servidor desde el cual se ejecuta, cuenta con una conexión constante a Internet. Aunque muchas de las funciones del IPT trabajan incluso cuando no hay conexión, algunos aspectos del IPT (registro en GBIF, instalación de una extensión, vocabularios controlados, y bases de datos externas para datos de origen), requieren comunicación con recursos externos de Internet. Desde la perspectiva de la administración del IPT, la velocidad de la conexión a Internet sólo afecta a este tipo de comunicaciones. El acceso a la aplicación web del IPT y sus servicios por fuera de una intranet local, también requiere conectividad constante, y una conexión lenta puede tener efectos adversos sobre estos aspectos, sobre todo cuando se transfieran conjuntos de datos de gran tamaño.
### [[URL fija|IPT2ManualNotes.wiki#URL-fija]]
A pesar de que puede ser utilizado simplemente como una herramienta para generar archivos Darwin Core (ver http://rs.tdwg.org/dwc/terms/guides/text/), el IPT fue diseñado para ser una aplicación y un servicio web de descubrimiento y acceso. Para apoyar esta funcionalidad, el servidor en el que está instalado el IPT debe facilitar el acceso a las aplicaciones y servicios a través de una URL estable.
### [[Memoria|IPT2ManualNotes.wiki#Memoria]]
El servidor que aloja la instalación del IPT debe tener como mínimo, 256 MB de memoria RAM disponibles para la aplicación.
### [[Espacio en disco|IPT2ManualNotes.wiki#Espacio-en-disco]]
El espacio requerido por la aplicación del IPT es menor a 20 MB. El contenido del directorio de datos del IPT después de la instalación, requiere menos de 1 MB de almacenamiento en disco, generados por el IPT. No obstante, el contenido del directorio de datos crecerá a medida que se creen recursos, y requerirá un espacio equivalente al tamaño de los archivos o tablas que contienen los conjuntos de datos importados. Una estimación razonable para el tamaño de un conjunto de datos relativamente nutrido, es de un kilobyte por registro. El uso normal del IPT anexa información a los archivos de registro, que crecerán con el tiempo, pero que generalmente requieren un mínimo espacio en disco.
### [[Java|IPT2ManualNotes.wiki#java]]
El servidor que aloja el IPT debe tener una versión de Java 6 o más reciente, instalada y en funcionamiento antes de la instalación del IPT.
### [[Contenedor de servlet|IPT2ManualNotes.wiki#Contenedor-de-servlet]]
La aplicación IPT viene empaquetada con Jetty y por lo tanto no requiere un contenedor de servlets adicional. No obstante, el IPT puede ser desplegado en otro contenedor de servlets (por ejemplo Tomcat) que ya esté en uso. Información acerca de cómo utilizar diferentes contenedores de servlets con el IPT, se puede encontrar [aquí (página en inglés)]( http://code.google.com/p/gbif-providertoolkit/wiki/IPTServerPreparation.).

## [[Instalación del IPT|IPT2ManualNotes.wiki#Instalación-del-IPT]]
### [[Preparar el Servidor|IPT2ManualNotes.wiki#Preparar-el-Servidor]]
Antes de instalar el IPT, asegúrese de que el servidor previsto para el alojamiento cumpla con las especificaciones mínimas que se describen en las secciones del capítulo de "Requerimientos".
### [[Descargar el IPT|IPT2ManualNotes.wiki#Descargar-el-IPT]]
La última versión del software del IPT está disponible para su descarga como un archivo con el nombre ipt.war en la [página del IPT (en inglés)]( http://code.google.com/p/gbif-providertoolkit/downloads/list). Se deberá descargar este archivo en el servidor en el que se ejecutará el IPT. Los desarrolladores o quienes deseen utilizar la última revisión del código fuente, deberán consultar la sección “Desarrolladores” del sitio de la wiki del IPT de GBIF en Google Code [Cómo Contribuír (en inglés)] (http://code.google.com/p/gbif-providertoolkit/wiki/HowToContribute).
### [[Desplegar el IPT en el contenedor de servlet|IPT2ManualNotes.wiki#Desplegar-el-IPT-en-el-contenedor-de-servlet]]
Siga el proceso habitual para desplegar una aplicación web en un contenedor de servlets. Una página wiki con mayor información acerca de instalaciones específicas está disponible [aquí (página en inglés)](http://code.google.com/p/gbif-providertoolkit/wiki/IPTServerPreparation).
### [[Ejecutar la aplicación del IPT|IPT2ManualNotes.wiki#ejecutar-la-Aplicación-del-IPT]]
Un despliegue exitoso del IPT en el contenedor de servlets, hará que el IPT esté disponible a través de un buscador web en una URL determinada por la URL base del servlet, seguida de /ipt (por ejemplo, http://localhost:8080/ipt). Si la instalación fue exitosa, la página de inicio de la configuración del IPT aparecerá en un buscador utilizando la URL del IPT.
## Configuración inicial del IPT|IPT2ManualNotes.wiki#Configuración-inicial-del-IPT
### Configuración del IPT I
La primera vez que el IPT sea ejecutado, se presentarán unos pasos simples para preparar el IPT para su uso. La página de instalación del IPT (ver imagen de la pantalla a continuación) es la primera de dos páginas de instalación y requiere una ubicación en la que se puedan almacenar los datos para la instalación del IPT. El formato de la ubicación introducida en la página debe cumplir con el estándar para una ruta absoluta a un directorio en el sistema operativo en el que está instalado el IPT, este formato no soporta rutas relativas. Por ejemplo, utilice una ruta como "c:\datadir" para entornos Windows o "/usr /datadir" para entornos Unix y MacOSX. El IPT debe tener permiso de escritura en la ubicación seleccionada. Si lo tiene, la ruta se puede introducir en el cuadro de texto y luego hacer clic en el botón "Guardar", con lo cual se creará el directorio en caso de que este no exista. Es posible crear primero el directorio de datos con los permisos de escritura adecuados, y a continuación introducir la ruta absoluta al directorio en el cuadro de texto y hacer clic en el botón "Guardar".

Nota 1: no seleccione un directorio de datos que sea vulnerable a cambios o eliminaciones accidentales. No utilice /tmp, por ejemplo, en sistemas en los que se elimine el contenido de esta carpeta en un reinicio del sistema. Se deberá realizar una copia de seguridad del directorio de datos con regularidad, de acuerdo con un plan apropiado de recuperación ante desastres. La pérdida de los contenidos del directorio de datos tendrá como resultado la pérdida de recursos, del usuario y de otra información de configuración y personalizaciones a la instalación IPT.

Nota 2: si usted tiene un directorio de datos de un IPT de la misma versión, previamente ejecutado, y desea utilizar esa configuración anterior (incluyendo a usuarios y recursos), puede introducir la ruta absoluta del mismo directorio de datos en este primer paso de la configuración del IPT (véase también la sección "Reiniciar" de esta "Guía de Instalación"). En este caso, al hacer clic en "Guardar" se pasará por alto la página titulada "Instalación del IPT (II)" y se presentará la página de Administración del IPT (véase la imagen de la pantalla en el “Menú Administración" de la "Guía de Referencia Rápida").

Nota 3: haga clic en el nombre del idioma que está en la esquina superior derecha para verificar si el idioma de su preferencia está disponible para usar el IPT.

<img src='http://gbif-providertoolkit.googlecode.com/svn/trunk/gbif-ipt-docs/ipt2/v22/es/es/es/IPTSetup1.PNG' />

### Configuración del IPT II
Si el paso inicial de asignación de directorio de datos se realizó correctamente, el IPT presentará una segunda página de instalación (véase imagen de la pantalla a continuación) en la que deberá ser ingresada la información del administrador predeterminado en el IPT, junto con la información acerca del modo en el que debe ser ejecutado y cómo acceder al IPT a través de Internet. A continuación están las explicaciones de los elementos encontrados en la segunda página de instalación:
  * Administrador predeterminado - El Administrador predeterminado tendrá un nombre de usuario definido y la autoridad para realizar cambios en todos los aspectos de la instalación del IPT. Puede crear cuentas de usuario adicionales, incluyendo otros administradores que tengan la misma autoridad para hacer cambios. Aunque los administradores pueden ser añadidos y eliminados, el IPT siempre debe tener al menos un responsable asignado.
    * **Correo electrónico** - La dirección de correo electrónico completa y activa del administrador predeterminado en la instalación del IPT.
    * **Nombre** - El nombre del administrador predeterminado.
    * **Apellido** - El apellido del administrador predeterminado.
    * **Contraseña** - Una contraseña para el administrador predeterminado. **Nota**: La contraseña debe ser segura y estar a salvo de perderse, ya que no es recuperable desde la aplicación del IPT.
    * **Verificar contraseña** - Una copia exacta de la contraseña tal como se ingresó en el cuadro de texto Contraseña, para confirmar que se haya ingresado correctamente.
  * Modo del IPT - El modo del IPT determina si los recursos alojados serán o no indexados por GBIF, con el fin de facilitar el acceso público. GBIF recomienda a los administradores del IPT, usar en un principio el modo Prueba para entender el proceso de registro, y luego reinstalarlo en modo Producción para efectuar publicaciones formales. Advertencia: para una instalación dada, esta selección es definitiva y no puede ser cambiada posteriormente. Para cambiar del modo Prueba al modo Producción o viceversa, tendrá que reinstalar su IPT y repetir las configuraciones hechas (véase la sección "Reiniciar" de la Guía de Instalación).

    * **Modo del IPT** - Elija entre el modo Prueba y el modo Producción. El Modo Prueba (Test) es para evaluar el IPT o para ejecutarlo en un escenario de entrenamiento. Los registros se realizarán en un Registro de prueba y los recursos no serán indexados. Por otro lado, el Modo Producción (Production) es para publicar recursos formalmente; donde los recursos son registrados en el Registro GBIF y serán indexados.
    * **URL Base para este IPT** - La URL que dirige a la raíz de instalación de este IPT. La dirección URL es detectada automáticamente en la medida de lo posible, pero debe ser cambiada en los sistemas de producción para ser accesible a través de Internet, de manera que el IPT pueda funcionar plenamente. Configurando la URL base del IPT para utilizar el localhost, por ejemplo, no permitirá que la instancia del IPT sea registrada en GBIF, no permitirá que el IPT esté asociado con una organización y que los recursos sean de acceso público.
    * **Dirección del Proxy** - Si el servidor en el que ha sido instalado el IPT es dirigido a través de un servidor proxy o un host virtual. Ingrese la dirección del host y el número de puerto mediante los cuales se puede acceder al IPT vía Internet, usando una URL en el formato protocolo:host:puerto, por ejemplo, http://proxy.gbif.org:8080.

<img src='http://gbif-providertoolkit.googlecode.com/svn/trunk/gbif-ipt-docs/ipt2/v205/es/es/IPTSetup2.PNG' />

Cuando toda la información en la página esté completa y correcta, haga clic en el botón "Guardar" para completar el proceso de instalación del IPT. Si se presenta algún problema, aparecerá un mensaje de error en la parte superior de la página con recomendaciones acerca de cómo resolverlo. Siempre y cuando el problema haya sido resuelto, al reiniciar el servidor web este mensaje de error desaparecerá. Si la configuración fue exitosa, aparecerá una página de confirmación de la configuración.

<img src='http://gbif-providertoolkit.googlecode.com/svn/trunk/gbif-ipt-docs/ipt2/v205/es/es/IPTSetupFinished.PNG' />

Haga clic en el botón "Continuar" para abrir la página de Administración del IPT (véase a continuación la imagen de la pantalla), en la que se pueden realizar configuraciones adicionales. Por favor revise la explicación de todas las funciones de Administración antes de continuar. Detalles sobre las opciones presentadas en esta pantalla se muestran en la sección “Menú Administración" de la Guía de Referencia Rápida. Antes de añadir fuentes de datos al IPT, el administrador debe, como mínimo, verificar la configuración del IPT, definir las opciones de registro en GBIF, y asociar el IPT con una organización. El botón “Organizaciones” estará desactivado predeterminadamente hasta que se hayan establecido las opciones de registro en GBIF.

<img src='http://gbif-providertoolkit.googlecode.com/svn/trunk/gbif-ipt-docs/ipt2/v205/es/es/IPTAdminBeforeRegistration.PNG' />

Una vez se hayan completado los pasos de esta "Guía de Instalación", el IPT estará listo para agregar recursos (conjuntos de datos y metadatos). Es recomendable revisar los tutoriales para entender cómo se llevan a cabo las tareas comunes del IPT. Para una explicación detallada de cualquier otro aspecto del IPT, consulte la "Guía de Referencia Rápida" de este manual de usuario.

## Reiniciar
Es relativamente fácil reiniciar el IPT y comenzar nuevamente con la primera página de configuración siguiendo estos pasos:
  * Cerrar la sesión de los usuarios que hayan ingresado al IPT y tengan la sesión activa.
  * Eliminar el archivo llamado datadir.location de la carpeta en la que fue creado por el IPT (normalmente WEB-INF en el directorio base de instalación del IPT - no en el directorio de datos del IPT que fue conformado en el paso inicial de la configuración).
  * La persona que tenga la información y conocimiento de administrador predeterminado de la instalación del IPT, debe abrir el IPT en un navegador web. Esto le mostrará nuevamente la página "Configuración Inicial del IPT" (véase la sección "Instalación del IPT" de esta "Guía de Instalación").
  * Si el usuario ingresa por la misma ruta absoluta al directorio de datos como lo hizo anteriormente, la configuración anterior será completamente restaurada, suponiendo que las actualizaciones de las versiones del IPT han sido compatibles entre el momento en que el directorio de datos se utilizó por última vez y cuando se utiliza para volver a iniciar el IPT.
  * Si se prefiere que la ubicación del directorio de datos sea la misma, pero sin que presente la configuración anterior del IPT, se deberá trasladar el contenido de ese directorio de datos a una ubicación diferente o eliminarlo completamente antes de hacer clic en "Guardar" en la página "Configuración Inicial del IPT".
  * Si se utiliza un nuevo directorio de datos, entonces la configuración procederá tal y como se describe en la sección "Instalación del IPT" de esta "Guía de Instalación".

# Guía de Referencia Rápida
## Antes de iniciar
Esta "Guía de Referencia Rápida" explica en detalle las características de un IPT que ha sido instalado, ejecutado por primera vez y verificado en su funcionamiento de acuerdo con la "Guía de Instalación". Los detalles de esta guía se presentan en cuatro secciones que corresponden a los cuatro menús disponibles en la interfaz del IPT. Algunas pestañas sólo pueden verse cuando un usuario, con los permisos adecuados, se ha identificado en el sistema.

## Características comunes
### Controles de la interfaz del usuario
La mayoría de los controles de la interfaz del usuario tienen los modos “habilitado” e “inhabilitado”. Si el control está habilitado, realizará una acción cuando se haga clic (un botón, por ejemplo), o permitirá que se realicen cambios a los valores que se vinculen al control (un texto o recuadro de selección o chequeo, por ejemplo). En este último caso, los cambios se guardarán, si es posible, cuando la forma en que aparecen sea guardada, lo que generalmente se realiza en una determinada página haciendo clic en el botón "Guardar". Los controles inhabilitados muestran el valor de la información asociada, pero no permiten que la información sea guardada bajo las condiciones vigentes en el momento en que aparecen. El objetivo de la mayoría de los controles de interfaz de usuario, se indica mediante una etiqueta asociada que aparece sobre y/o a la izquierda del control. En algunas ocasiones, información adicional también está disponible mediante un ícono de información asociada.</li></ul></li></ul>

**Menús** - En el IPT, una barra de menú aparece en casi todas las páginas, bajo el logotipo de GBIF. En la barra de menú se encuentran los menús que orientan al usuario en cuanto a temas fundamentales. Los ítems del menú aparecerán sólo en las páginas con permisos de visualización según el rol del usuario. El menú activo es de color notorio, mientras que los menús inactivos son de color gris. Haga clic en un menú para abrir y activar la página para esa temática.

Barra de menú antes de iniciar sesión o después de que un usuario sin una función especial inicia sesión, con el "Menú Inicio" activo:

<img src='http://gbif-providertoolkit.googlecode.com/svn/trunk/gbif-ipt-docs/ipt2/v21/es/IPTMenuBarHomeAbout.PNG' />

Menú después de que inicie sesión, un usuario con función de Administrador con o sin derechos para registrar recursos, con el "Menú Gestión de Recursos" activo:

<img src='http://gbif-providertoolkit.googlecode.com/svn/trunk/gbif-ipt-docs/ipt2/v205/es/es/IPTMenuBarHomeManageAbout.PNG' />

Menú después de que inicie sesión, un usuario con función de Administrador, con el "Menú Administración" activo:

<img src='http://gbif-providertoolkit.googlecode.com/svn/trunk/gbif-ipt-docs/ipt2/v205/es/es/IPTMenuBarHomeManageAdminAbout.PNG' />

**Cuadros de texto** - Permiten establecer un valor como visto, como verdadero (cuando es marcada) o falso (cuando no ha sido marcada).

Ejemplo de cuadros de verificación y de etiqueta para indicar que el IPT puede publicar los recursos:

<img src='http://gbif-providertoolkit.googlecode.com/svn/trunk/gbif-ipt-docs/ipt2/v205/es/es/Control-CheckboxExample.PNG' />

**Cuadros de verificación** - Permiten establecer un valor como visto, como verdadero (cuando es marcada) o falso (cuando no ha sido marcada).

Ejemplo de cuadros de verificación y de etiqueta para indicar que el IPT puede publicar los recursos:

<img src='http://gbif-providertoolkit.googlecode.com/svn/trunk/gbif-ipt-docs/ipt2/v205/es/es/Control-CheckboxExample.PNG' />

**Cuadros de selección** - Permiten visualizar o seleccionar un valor de una lista de valores predefinidos. Un cuadro de selección puede contener un texto explicativo acerca de la escogencia de un valor seleccionable. En este caso, la selección iniciará con la palabra "Seleccione" (por ejemplo, "Seleccione un país, territorio o isla"). Haga clic en el cuadro de selección para desplegar la lista de posibles valores. Haga clic en una de las opciones para fijar ese valor.

Ejemplo de cuadro de selección y de etiqueta para el rol del usuario, con la opción Administrador seleccionada:

<img src='http://gbif-providertoolkit.googlecode.com/svn/trunk/gbif-ipt-docs/ipt2/v205/es/es/Control-SelectBoxExample.PNG' />

**Enlaces** - Abre una página diferente a la que contiene el enlace. Los enlaces pueden abrir la nueva página en la misma ventana del navegador (o pestaña) o en una ventana separada (o pestaña).

Ejemplo de enlace a la página de información de la cuenta del usuario conectado:

<img src='http://gbif-providertoolkit.googlecode.com/svn/trunk/gbif-ipt-docs/ipt2/v205/es/es/Control-LinkExample.PNG' />

**Ícono de Información** - Muestra un mensaje que explica la intención del control junto al que aparece. Haga clic en el ícono situado junto a cualquier elemento para ver un mensaje de ayuda acerca de ese control. Haga clic de nuevo para que el mensaje desaparezca. Algunos mensajes de información incluyen un enlace, que de ser seleccionado, ingresará el valor apropiado para la selección.

Ejemplo de ícono de información para la codificación de caracteres, después de seleccionar el enlace de UTF-8:

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/Information-CharacterEncoding.png' />

**Ícono de Documentación** - Este ícono indica que hay una página de información detallada acerca del tema asociado con ese ícono. Haga clic en el ícono para abrir la página en una nueva ventana del navegador.

**Ícono de Papelera** - Este ícono se asocia con otros controles en la página. Al hacer clic en el ícono se eliminarán los datos asociados.

**Ícono de Calendario** Este ícono se asocia con un elemento de texto destinado a contener una fecha. Al hacer clic en el ícono, se abrirá un pequeño calendario con controles que permiten al usuario desplazarse hacia adelante y hacia atrás a partir del mes y año seleccionado. Seleccione los cuadros para elegir otro mes, año y día de la semana según el calendario estándar de la Nueva Era. La selección de un día concreto transformará la fecha al formato correcto en el cuadro de texto asociado.

Ejemplo del calendario asociado a un cuadro de texto llamado "Fecha Final" en el que 19 de julio 2013 es la fecha actual, pero aún no ha sido seleccionada:

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/Control-TextBoxWithCalendarOpen.png' />

**Tabla ordenable** - Una tabla que permite ordenar las filas según los valores de una columna seleccionada en orden ascendente o descendente. Los encabezados de las columnas son las etiquetas de las columnas que aparecen como enlaces. Haga clic en un encabezado de columna para ordenar la tabla con los valores de esa columna. Haga clic nuevamente en el encabezado de la misma columna para ordenar la tabla en la dirección opuesta.

Ejemplo de tabla ordenable en orden ascendente según la columna etiquetada "Nombre". 
<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/Control-TableSortedAscending.png' />

Ejemplo de tabla ordenable en orden descendente según la columna etiquetada "Tipo".
<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/Control-TableSortedDescending.png' />

#### Carga de archivos
La carga de archivos al IPT se puede hacer por medio de dos acciones: [[creando un nuevo recurso|IPT2ManualNotes.wiki#Creación de un Nuevo Recurso]], o cuando se [[agregan nuevos archivos de conjuntos de datos|IPT2ManualNotes.wiki#Conjunto de datos desde un Archivo]].

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/es/Control-UploadCreateResource.png' />

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/es/Control-UploadSourceData.png' />

El IPT tiene un limite de 100MB para la carga de archivos. Sin embargo no se tienen lìmites de tamaño para los Archivos Darwin Core que se deseen exportar o publicar a través del IPT. Para la carga en el IPT de conjuntos de datos de un tamaño mayor a los 100MB, se recomiendan las siguientes alternativas:
* Complrimir el archivo (con zip o gzip)
* Cargar los datos a una de las [[bases de datos soportadas por el IPT (página en iglés)|IPT2DatabaseConnection.wiki]]
* Dividir el archivo en varias partes

### Controles que aparecen en todas las páginas
Esta sección describe diversas características que son  accesibles en el encabezado y el pie de página de la mayoría de las páginas del IPT.


#### Encabezado
La sección "Encabezado" del IPT aparece en la esquina superior derecha de la mayoría de las páginas y permite un control básico del IPT, incluyendo el quién lo usa y en qué idioma. A continuación, se presentan dos imágenes de la pantalla que muestran los dos posibles estados en los que puede se puede encontrar el encabezado – sesión iniciada, y no iniciada.

Encabezado, no ha iniciado sesión, idioma español seleccionado para la interfaz de usuario:

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v205/es/IPTHeaderNotLoggedIn.png' />

Encabezado, sesión iniciada, idioma español seleccionado para la interfaz de usuario:

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v205/es/IPTHeaderLoggedIn.png' />

* **Iniciar sesión** - Un usuario que se ha creado en esta instancia del IPT, puede iniciar sesión ingresando la dirección de correo electrónico y contraseña en la esquina superior derecha de la página, y haciendo clic en el vínculo "Iniciar sesión". Nuevos usuarios podrán ser creados únicamente por un usuario existente que tiene el rol Administrador. El proceso de creación de los nuevos usuarios se explica en el encabezado "Configurar Cuentas de Usuario" en la sección "Menú Administración". El proceso de iniciar el IPT asignará el rol Administrador al primer usuario.
* **Cerrar sesión** - Si alguien inicia sesión en el IPT, la dirección de correo electrónico de la persona que se registra se mostrará en la esquina superior derecha de la página, junto con el enlace "Cerrar sesión".
* **Cuenta** - Para visualizar este enlace y la página a la que conduce, debe iniciar sesión en el IPT. La página muestra los detalles de la información de la cuenta para la persona que inicia sesión en el IPT y permite que estos sean cambiados. Los detalles de los elementos de esta página se podrán encontrar en el encabezado "Configurar Cuentas de Usuario" en la sección "Menú Administración".
* **Selección del idioma** - En la esquina superior derecha de la página está el nombre del idioma en el que se visualiza actualmente el IPT. El IPT se visualizará predeterminadamente en idioma inglés. El idioma de la interfaz del usuario se puede cambiar haciendo clic en el idioma deseado, si está disponible. GBIF busca activamente que el IPT sea traducido a otros idiomas. Para obtener más información, consulte la sección [Cómo contribuir (en inglés)] (http://code.google.com/p/gbif-providertoolkit/wiki/HowToContribute) del sitio de la wiki del IPT de GBIF en Google Code.


#### Pie de Página
La sección "Pie de Página" del IPT aparece en la parte inferior de la mayoría de las páginas y contiene información acerca de la versión del IPT y de enlaces a recursos importantes.

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/IPTFooter.png' />

* **Versión** - A la izquierda de "Pie de Página" en la parte inferior de la página se encuentra la versión del IPT que se está ejecutando en el momento. La información de la versión se puede utilizar para determinar qué características están incluidas en el IPT y los errores existentes. Esta es la información de la versión que se solicita al momento de generar los informes de error.
* **Acerca del proyecto IPT** - Este enlace lleva al sitio en Google Code (http://code.google.com/p/gbif-providertoolkit/), donde puede obtener información adicional sobre el IPT, incluyendo la última versión de este manual, temas pendientes, código fuente, y documentación relacionada.
* **Manual de Usuario** - Este enlace abrirá la versión más reciente publicada en línea del Manual de Usuario del IPT.
* [**Reportar un error**](https://github.com/gbif/ipt/issues/new) -  Este enlace abrirá la [lista de los temas pendientes para el IPT](http://code.google.com/p/gbif-providertoolkit/issues/list/). Si cree que ha encontrado un error, revise la lista de problemas conocidos para verificar si este error ya ha sido reportado. Si es así, es posible añadir nueva información a manera de comentario al reporte de error existente, lo cual podría ayudar a los ingenieros a diagnosticar y corregir el problema. Si en la lista no hay ningún error similar al que encontró en el IPT, puede crear un nuevo informe de errores, haga clic en el enlace "Nuevos Errores". Al reportar un nuevo error, se recomienda incluir la versión del IPT que está utilizando (ver la explicación de "Versión").**************
* [**Solicitar nueva característica**](https://github.com/gbif/ipt/issues/new) - Este enlace abre un formulario específico de la sección [Seguimiento de errores(en inglés)](http://code.google.com/p/gbif-providertoolkit/issues/entry?template=Feature%20request) del IPT que puede ser diligenciado para solicitar una opción con la que el IPT no cuente actualmente.
* **Derechos de Autor ** - GBIF posee los derechos de autor del software del IPT. Un enlace a la página principal de GBIF está disponible. Los detalles de los derechos de autor y las licencias se podrán ver en la sección "Acerca del IPT" de este manual de usuario.


## Menú Inicio (visible para todos los usuarios)

Esta página permite a los usuarios ver una lista de los recursos públicos, si los hay, y ver los metadatos detallados de cualquier recurso en la lista.


<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v205/es/IPTHome.png' />

### Tabla de Recursos Públicos
Si hay recursos públicos, estos serán relacionados en una tabla que tiene las siguientes columnas:

* **Logo** - El logo del recurso (se puede configurar en la página "Metadatos Adicionales" de los metadatos del recurso).
* **Nombre** - El título del recurso tal como figura en el Título de la entrada de los metadatos del recurso. El nombre aparece como un enlace, que abrirá una "Página Visualización de Metadatos" (ver más adelante) para el recurso seleccionado.
* **Organización** - La organización bajo la cual el recurso ha sido registrado. Si el recurso no está registrado, el valor en la columna de Organización será "No registrado". Revise la información en el encabezado “Organizaciones”, en la sección de "Menú Administración" para obtener más información acerca del registro de las organizaciones y del registro de un recurso en una organización.
* **Tipo** - El tipo de recurso como figura en la lista desplegable de Tipo en la página [[Metadatos Básicos|IPT2ManualNotes.wiki#Metadatos Básicos]] de los metadatos del recurso.
* **Subtype** - El subtipo del recurso como figura en la lista desplegable de Subtipo en la página [[Metadatos Básicos|IPT2ManualNotes.wiki#Metadatos Básicos]] de los metadatos del recurso.
* **Registros** - El número de filas de datos de la última publicación del Archivo Darwin Core para el recurso.
**Última modificación** - Ya sea la fecha en la que fue creado el recurso o la fecha en la que los datos o los metadatos fueron modificados, aquella que sea más reciente.
* **Última publicación**- La fecha en la que el recurso fue publicado por última vez.
* **Próxima publicación** - La fecha en la que el recurso será publicado próximamente.

### RSS Feed
El IPT apoya la agremiación a través de RSS para aquellos que desean monitorear los cambios en la configuración de los recursos. La fuente RSS está disponible haciendo clic en el enlace que aparece debajo de la lista de recursos públicos alojados. Puede ser leída en cualquier cliente estándar de RSS.

### Inventario de recursos registrados
El IPT provee un inventario JSON de todos los recursos registrados. Esta característica no se muestra en la interfaz de usuario. Para verla, simplemente adjunte /inventory/dataset a la URL básica del IPT e.g. <a href='http://ipt.gbif.org/inventory/dataset'>http://ipt.gbif.org/inventory/dataset</a>. GBIF utiliza este inventario para el monitoreo de la correcta indexación de los recursos a través de la comparación entre las cuentas de los objetivos y los registros indexados.********

### Página principal del Recurso
La Página principal del Recurso está dirigida a los usuarios externos de un recurso. En esta, se muestra una lista de todos los metadatos de la versión seleccionada del recurso, provee los enlaces de descarga de los datos/metadatos de las versiones y exhibe el historial de versiones del recurso. 

Para ver la página principal de un recurso, el usuario puede hacer clic en el enlace del nombre en la lista de recursos de la página de inicio. Otra forma de acceder a la página principal de un recurso es utilizando el DOI: cuando un número DOI es asignado a un recurso a través del IPT, éste siempre remite al usuario a la página principal del recurso que representa.***

Por favor recuerde que sólo usuarios con el rol de Administrador u otros tipos de roles administrativos (con y sin derecho de registro) pueden editar los metadatos de un recurso. Para conocer más, refiérase a la información en la sección "Editar un recurso existente" en el "Menú Gestión de Recursos".

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/IPTHomeMetadataOverview.png' />

#### Página de historial de versiones
Para ver una versión anterior de los metadatos de un recurso, solamente debe añadir al final de la URL el parámetro '&v=n', donde v representa la 'versión' y n es reemplazado por el número de la versión, e.g., "http://ipt.gbif.org/resource.do?r=occ&v=5". De esta forma, pueden ser recuperadas versiones específicas de los archivos EML, RTF y DWCA de un recurso. Tenga en cuenta que el Modo Archivo del IPT debe estar activado para que las versiones anteriores del DWCA sean guardadas (véase la sección [Configuración de las opciones del IPT|IPT2ManualNotes.wiki#configuración-de-las-opciones-del-ipt]]).

La tabla del historial de versiones muestra todas las versiones de un recurso que han sido publicadas, permitiendole a los usuarios hacer el seguimiento de los cambios en el recurso a lo largo del tiempo y descargar las versiones previas de datos/metadatos. Solo las versiones con acceso al público pueden ser vistas por usuarios externos, mientras que los administradores del recurso podrán ver todas las versiones. A continuación encontrará mas información acerca de las columnas de la tabla. 

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/IPTVersionHistoryTable.png' />

A continuación se encuentran las explicaciones de las columnas de la tabla de versiones:

* **Versión** - El número de la versión publicada, el cual usa el formato major_version.minor_version. La versión del recurso que se está viendo actualmente se indica con una flecha. Para abrir la página de inicio de una versión específica, haga clic en el número de la versión. **Nota**: un cambio considerable en comparación con la última versión publicada indica que ha ocurrido un cambio científicamente significativo.****
* **Publicado en** - La fecha de publicación de la versión.
* **Registros** - El número de registros que contiene la versión publicada.
* **Resumen de cambios** - Resumen de los cambios realizados desde la última versión publicada.
* **Handle del DOI** - El handle DOI asignado a la versión publicada **Nota**: si el DOI obtenido es diferente al DOI de la última versión publicada, indica que se han realizado cambios científicamente significativos al recurso. 
* **Última modificación por** - Usuario del IPT que modificó por última vez la versión publicada.

## Menú Gestión de Recursos (visible para usuarios con el rol Administrador)
Esta página permite, a usuarios que cumplan el rol que corresponde (Administradores), realizar cambios en los recursos existentes o crear nuevos recursos.

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/IPTManageResources.png' />

### Tabla Gestión de Recursos
Cuando la página "Gestión de Recursos" se abre por primera vez, muestra una tabla de los recursos existentes que el usuario actual tiene permiso para modificar, incluidos los creados por este usuario y aquellos que este usuario pueda administrar por invitación de otros usuarios. Consulte la información en la sección [[Tabla de recursos Públicos|IPT2ManualNotes.wiki#tabla-de-recursos-disponibles]] para obtener una explicación detallada acerca de las columnas Nombre, Organización, Tipo, Subtipo, Registros, Última modificación, Última publicación y Próxima publicación. Además, la "Tabla Gestión de Recursos" incluye las siguientes columnas de información básica sobre los recursos:

* **Visibilidad** - Una categoría que establece quién tiene acceso a la visualización del recurso. Si el recurso es "Público", todos los usuarios podrán verlo en la [[Tabla de recursos Públicos|IPT2ManualNotes.wiki#tabla-de-recursos-disponibles]] en la página de Inicio. Si el recurso es "Privado", será visible en la "Tabla Gestión de Recursos" sólo para el usuario que lo creó, para quienes han sido invitados a administrarlo, y para los usuarios que tienen el rol Administrador. Detalles acerca de cómo invitar a otros a administrar un recurso se encuentran en la sección "Administradores de Recursos" bajo el encabezado "Vista General del Recurso" en la sección "Gestión de Recursos".

* **Autor** - El usuario del IPT que creó el recurso.

### Creación de un Nuevo Recurso

Debajo de la "Tabla Gestión de Recursos" hay un formulario que puede ser utilizado para crear un nuevo recurso. Antes que nada, se deberá proporcionar un "nombre corto" único para el recurso. Este nombre corto se utilizará para identificar de manera única, el recurso en la instancia del IPT, y será utilizado en la URL para acceder al recurso a través de Internet. El nombre corto deberá contener al menos tres caracteres, estos podrán ser caracteres alfanuméricos, pero no deberá incluir espacios en blanco o puntuación, excepto guiones o guiones bajos (por ejemplo, "primerrecurso" o "primer_recurso", pero no "primer recurso" o “primerrecurso!"). Segundo, un tipo de recurso (opcional) puede ser indicado. Tenga en cuenta que cuando un recurso DWCA es cargado, (véase a continuación) el tipo será determinado automáticamente y se sobrescribe sobre el tipo seleccionado previamente. Tercero, un recurso que ya esté en formato DWCA (.zip) puede ser cargado. Las siguientes secciones describen los 3 tipos diferentes de recursos archivados, de los cuales puede ser derivado un nuevo recurso: [[un Archivo Darwin Core|IPT2ManualNotes.wiki#cargar-un-archivo-darwin-core]], [[una carpeta comprimida con un recurso IPT configurado|IPT2ManualNotes.wiki#cargar-una-carpeta-comprimida con-un-recurso-ipt-configurado]] o [[un archivo de metadatos|IPT2ManualNotes.wiki#Cargar-un-archivo-de-metadatos]].

De igual forma, siempre se puede crear un recurso completamente nuevo sin tener que cargar un recurso existente. Con esta opción, la configuración del recurso tendrá que ser creada en su totalidad a través del IPT, incluyendo la carga de un archivo fuente de datos (limite 100MB) o una base de datos y mapear los nombres de las columnas con la extensión o extensiones apropiadas. **Recuerde que aunque el IPT tiene un límite de carga para archivos de 100MB,no existe un límite para el tamaño de los Archivos Darwin Core que pueden ser exportados/publicados en el IPT.** Consulte la sección [[Carga de archivos|IPT2ManualNotes.wiki#carga-de-archivos]] para más información sobre 

Para hacerlo, hay que comenzar ingresando un nombre corto para el nuevo recurso, como se describió anteriormente, y luego hacer clic en el botón "Crear". Se abrirá inmediatamente la página de Vista General del Recurso. Proceda a completar las diferentes secciones de la página gestión del recurso teniendo en cuenta las descripciones bajo el encabezado "Vista General del Recurso" de la sección "Menú Gestión de Recursos".

#### Cargar un Archivo Darwin Core
El IPT puede importar y exportar archivos válidos del tipo Darwin Core de hasta 100MB. Puede encontrar más información sobre archivos Darwin Core en el [sitio web de Darwin Core (en inglés)](http://rs.tdwg.org/dwc/terms/guides/text/), junto con información sobre su uso en el IPT, del [sitio de la wiki del IPT de GBIF en Google Code (en inglés)] (http://code.google.com/p/gbif-providertoolkit/wiki/DarwinCore). Para importar un archivo Darwin Core, haga clic en el botón "Examinar", a continuación busque y seleccione el archivo. Después de seleccionar el archivo, el nombre aparecerá junto al botón "Examinar". 

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/IPTManageResourceUploadDwcA.png' />

Haga clic en el botón "Crear". Si surge algún problema al importar el archivo seleccionado, un mensaje de error notificará al usuario. Si la importación es exitosa, una página "Vista General del Recurso" aparecerá con un mensaje informativo en la parte superior, que describe los resultados del proceso de importación.

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/IPTManageResourceUploadDwCASuccess.png' />

#### Cargar una carpeta comprimida con un recurso IPT configurado
Es posible crear una copia de un recurso a partir de una carpeta comprimida con el recurso IPT configurado. La única condición es que el recurso debe haber sido creado bajo una versión compatible del IPT. De manera efectiva, este copiará todos los metadatos del recurso, los datos del recurso, y el mapeo. No copiará la información de registro del recurso, administradores, ni conservará el nombre corto del recurso.

Para hacerlo, solamente siga estas instrucciones:

1. Localice la carpeta comprimida del recurso que desea copiar. Las carpetas de los recursos configurados están guardadas dentro de la carpeta $directorio-datos/recursos, y nombrado con el nombre corto del recurso. Por ejemplo, si el recurso tiene el nombre corto "ants", este puede ser encontrado en $directorio-datos/recursos/ants.

2. Comprima la carpeta del recurso configurado: ants/ -> ants.zip
3. En la sección "Creación de un Nuevo Recurso" de la página "Menú Gestión de Recursos":

  1. Ingrese un nombre corto para el nuevo recurso. Puede mantener el nombre corto del recurso comprimido, siempre y cuando no exista ya en su IPT.
  2. Haga clic en el botón "Examinar", busque y seleccione la carpeta comprimida del recurso IPT configurado.
  3. Después de seleccionar el archivo, la ruta donde se encuentra aparecerá al lado del botón "Examinar". Ahora haga clic en el botón "Crear". Si se presenta un problema importando el archivo seleccionado, aparecerá un mensaje de error. Si la importación es exitosa, aparecerá una página de Vista General del Recurso con el metadato, la fuente de datos y el mapeo del recurso, que fueron copiados del recurso comprimido al nuevo recurso.


#### Cargar un archivo de metadatos
TEl IPT puede importar y exportar archivos válidos de metadatos de conjuntos de datos que se ajusten al Perfil de Metadatos de GBIF. La información acerca del Perfil de Metadatos EML de GBIF puede ser encontrado en el <a href='http://www.gbif.org/orc/?doc_id=2820'>GBIF Metadata Profile Reference Guide</a>.***** La información acerca de cómo crear un documento de metadatos que se ajuste al Perfil de Metadatos de GBIF Darwin Core, se puede encontrar en el <a href='http://www.gbif.org/orc/?doc_id=2821'>GBIF Metadata Profile How To Guide</a>.***** Para importar un archivo de metadatos, seleccione el tipo de recurso "solamente metadatos" y haga clic en el botón "Examinar", busque y seleccione el archivo de metadatos deseado. Después de seleccionar el archivo, el nombre aparecerá junto al botón de "Examinar". 

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/IPTManageResourceUploadEml.png' />

Haga clic sobre el botón "Crear". Si existe un problema importando el archivo seleccionado, un mensaje de error alertará al usuario. Si la importación es exitosa, la página vista General del Recurso aparecerá con los metadatos que habían sido documentados. Las secciones de fuente de datos y mapeo permanecerán ocultas debido a que es un recurso de solo metadatos. Si usted más adelante decide agregar un conjunto de datos primarios, sólo cambie el tipo de recurso en la página de Metadatos en la sección de los[[Metadatos Básicos|IPT2ManualNotes.wiki#Metadatos Básicos]].

### Edición de un Recurso Existente
La tabla de recursos existentes muestra sólo aquellos recursos que pueden ser editados por el usuario actual. Para editar un recurso, haga clic en el nombre del recurso en la "Tabla Gestión de Recursos". El enlace abrirá la página "Vista General del Recurso" del recurso seleccionado. Consulte las descripciones en el encabezado "Vista General del Recurso", de la sección "Menú Gestión de Recursos" para conocer los detalles acerca de cómo editar diversos aspectos del recurso.

### Vista General del Recurso
Esta página permite a los usuarios con permiso de administración, realizar cambios en varios aspectos de la configuración de un recurso. El nombre del recurso se encuentra en la parte superior de la página, debajo de la barra de menú. Si no se ha asignado un nombre al recurso, el nombre corto del mismo estará en la parte superior de la página y funcionará a manera de título. A continuación del nombre del recurso, en el costado izquierdo, hay una tabla que muestra las categorías de la configuración del recurso con información resumida a la derecha. Cada una de estas categorías está configurada separadamente, como se explica en detalle en las secciones siguientes.

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/IPTManageResourceOverview.png' />

#### Conjunto de datos
Esta área de la página "Vista General del Recurso" permite al usuario importar datos primarios al IPT a partir de archivos o bases de datos. Si un recurso no tiene fuente de datos, es considerado un recurso de metadatos con información acerca de un conjunto de datos o una colección, pero sin ningún tipo de datos primarios. Es posible conectar un recurso a más de una fuente de datos, si estas están relacionadas entre sí. Encontrará más información sobre la relación entre múltiples fuentes de datos en la sección Guía de Implementación <a href='http://rs.tdwg.org/dwc/terms/guides/text/index.htm#implement'>Implementation Guide</a> de la "Guía de Texto" de Darwin Core. A continuación se encuentran las explicaciones de la etapa preliminar para seleccionar la fuente de datos, ya sea de archivos de texto o de fuentes de bases de datos:

##### Archivo como fuente de datos 
El IPT puede importar archivos de texto delimitado no comprimidos (csv, tab, y archivos con cualquier otro delimitador) o archivos comprimidos con zip o gzip. Archivos de Excel también son soportados. Haga clic en el botón "Examinar" para buscar y seleccionar el archivo que desea importar. El nombre del archivo solo debe componerse de caracteres (A-Z, 0-9), espacios, puntos, paréntesis, guiones y guiones bajos. Después de seleccionar el archivo, el nombre del mismo aparecerá a la derecha del botón "Examinar".

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/IPTManageResourceSourceData.png' />

Haga clic en el botón "Limpiar" para eliminar el archivo seleccionado y volver al estado anterior a la selección del archivo fuente. Haga clic en el botón "Agregar" para abrir la página detallada "Archivo de Fuente de Datos" (si existe el riesgo de sobrescribir un archivo con el mismo nombre, se abre un diálogo que pide al usuario confirmar que realmente desea sobrescribir). Esta página mostrará el nombre del recurso, junto con un resumen de las características del archivo (opción de lectura, número de columnas detectadas, ruta absoluta de acceso al archivo, tamaño del archivo, tamaño de filas, y fecha en la que el archivo se cargó en el IPT). El archivo de fuente de datos de la página de detalles permite al usuario ver y editar los parámetros que describen el contenido del archivo seleccionado, y utilizar estos ajustes para analizar y obtener una vista previa del archivo.

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v23/IPTManageResourceSourceDataFormat.png' />

* **Nombre de la Fuente** - El nombre del archivo seleccionado, sin la extensión de archivo.
**Se puede leer ** - Este ícono indica si los datos están disponibles utilizando la información de formato del archivo provisto en esta página.
* **Columnas** - El número de columnas en el conjunto de datos como se ha configurado usando los parámetros en esta página.
* **Archivo** - La ruta completa a la ubicación del archivo que desea utilizar como fuente de datos.
* **Tamaño** - El tamaño del archivo.
* **Filas** - El número de filas que se encuentran en el archivo de datos. (Nota: este número ayuda a comprobar si todos los registros fueron identificados.)
* **Modificado** - El sello de la fecha que indica el momento en el que el archivo se guardó por última vez.
* **Reporte de la Fuente ** - Este enlace descarga el archivo que contiene el registro generado, al procesar el archivo utilizando la información contenida en esta página. Cualquier problema que surja durante el procesamiento del archivo, tal como datos faltantes y formateo inesperado, estarán en este archivo de registro.
* **Analizar** - Haga clic en este botón para generar un resumen de los datos basado en la configuración de la conexión de la base de datos, en esta página. El análisis indicará si la base de datos tiene posibilidad de lectura, y si es así, el número de columnas que hay en los resultados de la sentencia SQL.
* **Vista previa** <img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/preview.png' /> - Haga clic en este botón para ver una interpretación de los datos, basada en la configuración de conexión de la base de datos de esta página.**********
* **Número de Filas de Encabezado** - 0 si el archivo no contiene una fila con los nombres de columna, 1 si el archivo contiene una fila de encabezado.
* **Delimitador de Campo** - El o los caracteres que indican una ruptura entre columnas de datos.
* **Codificación de caracteres** - El sistema que determina definiciones en términos de byte, de los caracteres en los datos (por ejemplo, la norma ISO 8859-5 se refiere al alfabeto cirílico).
* **Citas de Campos ** - Sólo un carácter (o ninguno) utilizado para delimitar el contenido de una columna en los datos (por ejemplo, 'o"). Por favor note que esto no abarcará con precisión las columnas con contenidos que incluyan newline characters (\n) or carriage returns (\r).*****************
* **Delimitador Multivalor** - Sólo un carácter utilizado para delimitar el contenido de un campo multivalor (e.g.,| o ;--****************
* **Formato de Fechas ** - Un código que describe el formato de los elementos que tienen un tipo de datos de fecha (por ejemplo, AAAA-MM-DD para año de cuatro dígitos, mes de dos dígitos, y día de dos dígitos, separados por guiones).
* **Hoja de cálculo seleccionada** - (sólo archivos Excel) en esta lista de selección se mostrarán los nombres de todas las hojas de cáluclo en el archivo/libro de trabajo de Excel. Sólo puede utilizarse una hoja de cálculo como fuente de datos, por defecto será la primera hoja de cálculo del archivo.****************
Después de ajustar los parámetros de la fuente de datos para que el archivo se interprete correctamente, haga clic en el botón "Guardar" para almacenar esta configuración. Si el almacenamiento se realiza correctamente, aparecerá la página "Vista General del Recurso", con información resumida acerca del archivo en la columna de la derecha del área "Fuente de Datos". El botón "Editar" también aparecerá con el resumen de la información del archivo de la fuente de datos en la columna de la derecha, permitiendo al usuario volver a abrir la página detallada "Archivo de Fuente de Datos".

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/IPTManageResourceSourceSummary.png' />

En caso de que el usuario desee eliminar esta fuente, puede volver a abrir la página detallada "Archivo de Fuente de Datos" y hacer clic en el botón "Eliminar el archivo fuente". Tenga en cuenta sin embargo, que el enlace asociado a este archivo también será eliminado.

Si la fuente de datos se encuentra en varios archivos de texto, el proceso descrito en esta sección se puede repetir para cada uno de los archivos que desea importar. Un archivo comprimido con varios archivos de texto también puede ser importado para añadir varios archivos fuente en un mismo intento.

##### Base de Datos como fuente de datos
El IPT puede utilizar conexiones de bases de datos para importar datos de tablas o vistas. Una lista de las conexiones de [[Bases de Datos Soportadas por el IPT|IPT2DatabaseConnection.wiki]]--------disponible a través del sitio de la wiki del IPT de GBIF en Google Code. Para configurar una base de datos como fuente de datos, haga clic en el botón "Conectar a BD" en la columna de la izquierda del área "Fuente de Datos" de la página "Vista General del Recurso". Esto abrirá una página detallada de Fuente de Base de Datos. 

La página detallada de Fuente de Base de Datos muestra el nombre del recurso, junto con un resumen de las características de la base de datos (opción de lectura, número de columnas detectadas) y permite al usuario ver y editar los parámetros que describen cómo acceder a los datos de la base de datos, y utilizar estas opciones para analizar y obtener una vista previa de los datos.

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v23/IPTManageResourceSourceDatabase.png' />

* **Nombre de la Fuente** - El nombre de la fuente de datos. A diferencia de una fuente de datos de archivo, esto puede ser editado y dado cualquier nombre por el usuario.
* **Se puede leer** - Este ícono indica si los datos están disponibles usando la información de conexión proporcionada en esta página.
* **Columnas** - El número de columnas en el conjunto de datos como se configuró usando los parámetros en esta página.
* **Analizar** - Haga clic en este botón para generar un resumen de datos basado en la configuración de conexión de bases de datos en esta página. El análisis indicará si la base de datos tiene opción de lectura, y si es así, el número de columnas que figura en los resultados de la sentencia SQL.
* **Vista Previa ** <img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/preview.png' /> - ********haga clic en este botón para ver una interpretación de los datos basada en los ajustes de conexión de base de datos en esta página.
* **Sistema de la Base de Datos** - El sistema de administración de base de datos relacional al que el IPT debe conectarse para recuperar los datos.
* **Host** - La dirección del servidor de la base de datos, que opcionalmente incluye el número de puerto no predeterminado (por ejemplo, localhost o mysql.gbif.org: 1336). Para las conexiones ODBC, esto no es necesario.
* **Base de Datos** - El nombre de la base de datos en el sistema de administración de base de datos, o el DSN para una conexión ODBC.
* **Usuario de la base de datos** - El nombre del usuario de la base de datos utilizado cuando este se conecta a la base de datos.
* **Contraseña de la Base de datos** -  La contraseña utilizada por el usuario para conectarse a la base de datos.
* **Sentencia SQL** - La sentencia de Lenguaje de Consulta Estructurado utilizada para leer los datos de la fuente de base de datos. La sentencia se enviará como está, a la base de datos configurada, por lo cual usted puede utilizar cualquier característica local de la base de datos como funciones, agrupación de documentos, límites, o uniones, si están admitidos. Ejemplo: 'SELECT * from especimenes join taxones on taxones_fk = taxones.id`. Al momento de probar una fuente de datos de gran tamaño es buena idea incluir el lenguaje apropiado en la sentencia SELECT para limitar el número de filas arrojadas por la consulta - por ejemplo, en MySQL, 'SELECT * from especimenes join taxones on taxones_fk = taxones.id LIMIT 10. Cuando la sentencia ha sido totalmente probada con el enlace de Darwin Core (consulte la siguiente sección de la "Guía de Referencia Rápida"), cambie la sentencia SQL para arrojar el conjunto completo de datos previsto.
* **Character Encoding** - El sistema que determina definiciones en términos de byte de los caracteres en los datos (por ejemplo, Latin1, UTF-8).
* **Formato de fecha ** - Un código que describe el formato de los elementos que tienen un tipo de datos de fecha (por ejemplo, AAAA-MM-DD para año de cuatro dígitos, mes de dos dígitos, y día de dos dígitos, separados por guiones).
* **Delimitador Multivalor** - Sólo un carácter utilizado para delimitar el contenido de un campo multivalor (e.g.,| o ;--****************

Después de establecer los parámetros de la fuente de datos de manera que haya un acceso adecuado a los datos, haga clic en el botón "Guardar" para conservar esta configuración. Si el proceso de guardado se realiza correctamente, aparecerá la página "Vista General del Recurso", con información resumida acerca de los datos, en la columna de la derecha del área "Fuente de Datos". Un botón "Editar" también aparecerá con la información resumida de la fuente de datos, permitiendo al usuario volver a abrir la página detallada Fuente de Base de Datos.

#### Mapeo Darwin Core

Esta área de la página "Vista General del Recurso", permite al usuario mapear los elementos de los datos de entrada con los elementos de las extensiones instaladas, e identificar los elementos que aún no han sido mapeados. Esta opción no estará disponible hasta que por lo menos, una fuente de datos haya sido agregada con éxito y por lo menos una extensión haya sido instalada. 

Una vez cumplidas estas condiciones, la columna de la izquierda del área de Mapeo Darwin Core contendrá un cuadro de selección con una lista de Estándares y Extensiones que hayan sido instaladas. Seleccione un Estándar y realice el enlace antes de seleccionar una extensión para mapear. Seleccione la extensión adecuada que contenga los elementos que coincidan con aquellos a mapear en la fuente de los datos. Si el estándar o la extensión adecuada no aparecen en el cuadro de selección, tendrá que ser instalado antes de proceder. Consulte la información del encabezado "Configuración de Estándares y Extensiones" en la sección "Menú Administración" para obtener una explicación de cómo instalar las extensiones.

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v23/IPTManageResourceDwCMapping.png' />

Después de que el estándar o la extensión deseada haya sido seleccionada, haga clic en el botón "Agregar" para abrir la [[Página de selección del Conjunto de Datos|IPT2ManualNotes.wiki#Página de selección del Conjunto de Datos]]. 

##### Página de selección del Conjunto de Datos
Esta página ofrece una explicación del tipo de datos que la extensión soporta, y muestra un cuadro de selección que contiene una lista de todas las fuentes de datos configuradas.
**Nota 1**: Un recurso debe usar solamente un tipo de core*****: Elija "Lista de Chequeo Darwin Core" cuando la base del recurso sean nombres de taxones o elija "Darwin Core Ocurrence" cuando la base del recurso sean observaciones en campo o especímenes en una colección. Sólo cuando el core deseado haya sido mapeado, será posible mapear otras extensiones. 
**Nota 2**: Es posible mapear otro tipo de core como una extensión, siempre y cuando éste sea diferente al tipo del core mapeado inicialmente.********

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v23/IPTManageResourceSourceSelect.png' />

Seleccione el conjunto de datos a mapear y luego haga clic en el botón "Guardar". Esto abrirá la Página inicial de Mapeo del Conjunto de Datos (ver [[Página de vista general del Mapeo del Conjunto de Datos|IPT2ManualNotes.wiki#Página de vista general del Mapeo del Conjunto de Datos]] abajo para ayuda acerca del mapeo).

Luego de que se ha agregado un nuevo mapeo, éste será visible en la columna de la derecha del área Mapeo Darwin Core. Esta área tendrá una lista de todos los mapeos del recurso, divididos en mapeos del estándar y mapeos de las extensiones. Haga clic en el botón "Editar" junto a un mapeo para modificarlo o haga clic en el ícono de " Vista previa"<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/preview.png' /> para tener una vista preliminar del mapeo. Se recomienda que el administrador del recurso utilice la vista previa para hacer una revisión del mapeo antes de publicar una nueva versión. 

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v23/IPTManageResourceDwCMapping2.png' />

##### Página de vista general del Mapeo del Conjunto de Datos
Después de que se a realizado el mapeo entre el conjunto de datos y los elementos del Core o la extensión, se abrirá esta página.En ésta se mostrará un mensaje de estado indicando cuántos elementos de la fuente de los datos se mapearon automáticamente a los elementos de las extensiones.  Los elementos se mapearán automáticamente, si los nombres de los elementos, convertidos a minúsculas, coinciden entre sí.

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v23/IPTManageResourceSourceMapping.png' />

La página Mapeo de Datos permite al usuario especificar exactamente cómo se configuran los datos disponibles a través de este recurso IPT, con base en la extensión seleccionada.  El nombre del conjunto de datos es un enlace a la página de edición del conjunto de datos. Por otra parte el nombre de la extensión es un enlace a la descripción de la extensión.

La barra lateral al lado izquierdo de la página contiene los enlaces para acceder a sets específicos de campos relacionados (clases/grupos) en la extensión. Además cuenta con filtros para mostrar u ocultar campos. 


La columna de la derecha contiene íconos de información y controles (cuadros de selección, cuadros de texto) para establecer el valor que debería tener el elemento de la extensión. En los cuadros de selección y de texto puede haber un texto de explicación acerca del elemento de la extensión. Adicionalmente, si el nombre de un elemento ha sido elegido en el cuadro de selección de elemento de fuente de datos, aparecerá un texto etiquetado como "Ejemplo de Fuente" y un botón "Traducir". Las descripciones de los controles que pueden aparecer en la columna al costado derecho de la tabla de mapeo de los datos, estará por debajo de la imagen de la pantalla.

* **Cuadro de selección del elemento de la fuente de los datos** - el cuadro de selección de la izquierda está en blanco o contiene el nombre de un campo del origen de datos. El IPT diligencia tantas selecciones como sea posible a partir de los nombres de elementos de la extensión que coincidan con el nombre del elemento de la fuente de los datos. Todos los cuadros restantes de selección del elemento fuente, se dejarán en blanco, lo que significa que el elemento de la extensión no se ha mapeado a un elemento de la fuente de los datos. Si un nombre de elemento es seleccionado cuando se publique el recurso, el recurso utilizará el valor de ese elemento en la fuente de datos como el valor para el elemento de la extensión en el Archivo Darwin Core creado por el IPT.
* **Cuadro de selección del elemento de la fuente de los datos - ** - ID del elemento - este elemento puede ser asignado a un campo en la fuente de datos, o puede seleccionarse el valor "Sin ID" lo cual significa que el elemento no será mapeado a un campo en la fuente de datos. El ID es requerido para relacionar registros provenientes de dos fuentes. El ID puede ser generado automáticamente a partir del "Número de linea" o del "Generador UUID", esta característica es exclusiva del ID del Taxón cuando se realiza un mapeo de una fuente de datos al Taxon Core.
* **Cuadro de texto de Valor Constante** - para establecer el valor publicado de cualquier elemento no identificador de la extensión como valor único para cada registro de la fuente de los datos, asegúrese de que ningún valor sea seleccionado en el cuadro de selección del elemento fuente, e ingrese el valor constante deseado para el elemento de la extensión en el cuadro de texto a la derecha del cuadro de selección del elemento fuente. Ejemplo:
<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/IPTManageResourceMappingConstant.png' />
* **Cuadro de selección de Valor constante controlado** - si la columna de la derecha para el elemento de la extensión contiene un segundo cuadro de selección en lugar de un cuadro de texto, esto significa que el elemento se rige por un vocabulario controlado. En este caso, escoja un valor de la lista de vocabulario para utilizar como un valor constante en lugar de simplemente introducir una constante en un cuadro de texto.
<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/IPTManageResourceMappingSelectConstant.png' />
* **Usar el DOI del recurso** - (Special constant controlled value)Es posible fijar el valor predeterminado del ID del conjunto de datos para que este sea igual al DOI del recurso. Esta opción solo aplica para extensiones que contengas el termino Darwin Core term <a href='http://rs.tdwg.org/dwc/terms/#datasetID'>datasetID</a>, como la extensión Occurrence. Para activar el cuadro de selección, asegúrese que no haya seleccionado ningún campo del conjunto de datos y que ningún valor constante haya sido ingresado. 
<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/IPTManageResourceMappingSourceDatasetID.png' />
* **Botón Detalle del Vocabulario** - los elementos de extensión que se rigen por un vocabulario controlado, tendrán un ícono entre el ícono de información y el cuadro de selección del elemento fuente. Haga clic en este ícono para abrir una página de Detalle de Vocabulario en una nueva ventana del navegador (o pestaña) en la que se encuentra una lista de los valores aceptados para el elemento de extensión con explicaciones y sinónimos alternativos en varios idiomas.
* **Muestra de los datos** - esta área muestra los valores reales de los primeros registros del elemento seleccionado de la fuente de datos, separados por espacios y el carácter “|”. Esto ayuda al usuario a comprender si el contenido del elemento de la fuente de datos es apropiado para el elemento de extensión al que ha sido mapeado.
<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/IPTManageResourceMappingSourceSample.png' />
* **Traducción** - haga clic en el botón "Agregar" para abrir una página de Traducción del Valor, en la que distintos valores del elemento seleccionado de la fuente de datos, pueden ser traducidos a nuevos valores en el archivo generado por el IPT para este recurso de datos. Después de que las traducciones se han ingresado y guardado, la página Mapeo de Datos volverá a aparecer, y mostrará el texto como un enlace en lugar del botón "Agregar" para mostrar el número de valores que han sido traducidos con valores diferentes de los originales. Haga clic en este enlace para volver a abrir la página de , [[Traducción del Valor|IPT2ManualNotes.wiki#Traducción del Valor]] para este elemento de extensión.

* **Filtro** - el filtro permite al usuario incluir sólo los registros que coincidan con un criterio establecido para uno de los elementos de la fuente de datos. Para utilizar el filtro, primero seleccione en la lista desplegable, si desea que el filtro se aplique **Después de traducción** o **Antes de traducción** (en otras palabras, después de aplicar la traducción en la fuente de datos, o antes – consulte la sección Traducción para obtener más detalles acerca de la traducción). A continuación, seleccione el elemento en el que se basa el criterio, utilizando el cuadro de selección a la izquierda. El cuadro de texto a la derecha puede contener un valor para comparar el valor del elemento en la fuente de datos. No incluya el valor con signos de puntuación. El segundo cuadro de selección permite al usuario elegir un operador de comparación entre los que figuran:
  * **IsNull** - Este operador es verdadero si el elemento de la fuente de datos está vacío. En este caso no se necesita un valor en el cuadro de texto de la derecha. Si hay un valor en el cuadro de texto, se ignorará.
  * **IsNotNull** - Este operador es verdadero si el elemento de la fuente de datos no está vacío. En este caso no se necesita un valor en el cuadro de texto de la derecha. Si hay un valor en el cuadro de texto, se ignorará.
  * **Equals** - Este operador es verdadero si el elemento de la fuente de datos es igual al valor en el cuadro de texto de la derecha. La equivalencia se evalúa basándose en la correspondencia de palabras, por lo tanto, si el valor de la fuente de datos para un registro es de 2.0 y el valor en el cuadro de texto es 2, el registro no se incluirá en el conjunto de datos filtrado.
  * **NotEquals** - Este operador es verdadero si el elemento de la fuetne de datos no es igual al valor en el cuadro de texto de la derecha. La equivalencia se evalúa basándose en la correspondencia de palabras, por lo tanto, si el valor de la fuente de datos para un registro es de 2.0 y el valor en el cuadro de texto es 2, el registro se incluirá en el conjunto de datos filtrado.
<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/IPTManageResourceSourceFilter.png' />
<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/IPTManageResourceSourceFilterEquals.png' />
* **Elementos requeridos ** - Si hay propiedades requeridas que deban ser mapeadas para el Estándar o Extensión, estos tendrán sus nombres resaltados. Tenga en cuenta que la publicación fallará si el elemento basisOfRecord <a href='http://rs.tdwg.org/dwc/terms/#basisOfRecord'>basisOfRecord</a> no ha sido mapeada para el core de Occurrence. Además, un caso especial ocurre para el elemento del ID, el cual solo es requerido cuando se vinculan registros de dos fuentes.
Adicional a la información explicativa acerca de la extensión en la parte superior de la página y las dos columnas descritas anteriormente, la página Mapeo de Datos puede tener otras secciones, enlaces y botones:
* **Título del Recurso** - Haciendo clic en este enlace regresará a la página Vista General del Recurso, sin guardar los cambios pendientes.
* **Esconder Campos no Mapeados** - Este enlace eliminará de la vista en esta página, todos los elementos que aún no han sido mapeados, dejando sólo los que tienen un mapeo finalizado. Para ver nuevamente aquellos campos que no han sido mapeados, haga clic en el enlace "Mostrar todo".
* **Mostrar todo** - Este enlace hará que todos los elementos sean visibles, ya sean mapeados o no. Este enlace sólo aparece después de invocar el enlace "Esconder Campos no Asignados".
* **Ocultar clases redundantes** - Este filtro/enlace ocultará todos los campos que representen clases/grupos con términos redundantes. Una clase es redundante, si ya está incluida en la extensión del estándar. Para ver nuevamente los campos redundantes, haga clic en el enlace " Mostrar todas las clases".  (NO APARECE) *******************
* **Mostrar todas las clases** - Este filtro/enlace hará visibles todos campos que representan clases/grupos con términos redundantes. Este enlace sólo aparece después que se ha invocado el enlace " Ocultar clases redundantes".***************
* **Guardar** - hacer clic en cualquiera de los potenciales botones etiquetados "Guardar" realizará los cambios pendientes en la página.
* **Eliminar** - Hacer clic en este botón eliminará el enlace de una fuente de datos, no sólo los elementos mapeados, y volverá a la página "Vista General del Recurso".
* **Volver** - al hacer clic en este botón, se abandonará todos los cambios que se han hecho en esta página desde que fue guardada por última vez y volverá a la página "Vista General del Recurso".
* **Columnas sin mapear** - Esta sección contiene una lista de las columnas del conjunto o tabla de datos que no han sido mapeados. Esta lista puede ayudar a determinar si todos los datos que estaban destinados a ser mapeados lo lograron.*************
<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v23/IPTManageResourceMappingUnmappedColumns.png' />
* **Redundant term classes** - this section contains a list of classes whose terms are redundant, meaning that these classes already appear in the core extension. Ideally, a term that has been mapped in the core extension doesn't need to be re-mapped again in an extension. Hiding redundant terms also has the additional benefit of making the mapping page easier to use for the user. (NO APARECE) ****************
<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v23/IPTManageResourceMappingRedundantClasses.png' />

##### Página de Traducción del Valor
Cuando está página se abre por primera vez, se muestra un mensaje en la parte superior que indica el número de valores de los elementos seleccionados en la fuente de datos, hasta 1000 valores. La página muestra el nombre y la descripción de la extensión de campo para el que se están realizando traducciones. Si el elemento se rige por un vocabulario controlado, aparecerá en la descripción del elemento, información sobre dicho vocabulario y un ícono para abrir una página de Detalle del Vocabulario (vea la explicación del botón Detalle del Vocabulario, arriba). Debajo de la descripción del elemento hay una tabla que muestra los distintos valores del elemento que se encuentra en la fuente de datos con el encabezado "Fuente del Valor" con cuadros de texto con el encabezado "Valor Traducido". Ingrese el valor al que debe ser traducido la Fuente del Valor en el cuadro de texto. El ícono en la izquierda del valor traducido del cuadro de texto indica si un valor suministrado existe en el vocabulario para este término. 

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/IPTManageResourceSourceTranslation.png' />

Vinculando la tabla de arriba y abajo con el siguiente conjunto de botones:
  * **Guardar** - Haga clic en este botón para guardar todos los cambios que se han hecho en esta página y volver a la página Mapeo de Datos.
  * **Eliminar** - Haga clic en este botón para eliminar todas las traducciones de este elemento y volver a la página Mapeo de Datos.
  * **Recargar** - Haga clic en este botón para buscar nuevamente la fuente de datos por valores distintos. Las traducciones existentes se conservan y los nuevos valores de la fuente de datos aparecen en la lista sin traducción.
  * **Autoasignar** - Este botón aparece sólo si el elemento se rige por un vocabulario controlado. Haga clic en este botón para diligenciar los Valores Traducidos automáticamente con los valores estándar, basados en sinónimos conocidos. Los valores de la fuente de datos para los cuales no existen sinónimos conocidos, permanecerán en blanco.
  * **Cancelar** - Haga clic en este botón para cerrar la página Traducción del Valor sin guardar ninguno de los cambios que se han realizado.

##### Página de Conceptos del Vocabulario
Esta página muestra una lista de los conceptos que se encuentran dentro del vocabulario. En el contexto del mapeo de los datos, muestra una lista de valores aceptados que pueden ser utilizados para los campos de la extensión. Cada concepto contiene una descripción, elementos Preferidos (en varios idiomas),  además de elementos alternativos (en varios idiomas).

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v23/IPTManageResourceVocabularyDetail.png' />

#### Metadatos
Esta área de la página "Vista General del Recurso" permite al usuario ver en el panel de la derecha la información básica de los metadatos del recurso, además de examinar y editar estos y otros metadatos en detalle, haciendo clic sobre el botón “Editar” que se encuentra en el panel izquierdo. Para más información acerca de los metadatos del recurso en el contexto GBIF, véase http://www.gbif.org/informatics/discoverymetadata/. Para ser publicados en la Red GBIF, todos los recursos requieren de un conjunto mínimo de metadatos descriptivos. Si falta alguno de los metadatos requeridos, la página "Vista General del Recurso" se abrirá con un mensaje de advertencia en el área de los "Metadatos".

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/IPTManageResourceMetadataMissing.png' />

Haciendo clic en el botón “Editar”, se abre la página "Metadatos Básicos", la primera de una serie de páginas de metadatos. Cada página aparecerá en secuencia cuando se hace clic en el botón “Guardar”, una vez haya finalizado el ingreso de los datos en cualquiera de las páginas de metadatos. Guardando los metadatos al final de las páginas de metadatos, regresará nuevamente a la página "Metadatos Básicos". En cualquiera de las páginas de metadatos, al hacer clic sobre el botón “Cancelar”, no se tendrá en cuenta los cambios hechos en aquella página y retornará a la página "Vista General del Recurso". Para una referencia y navegación fácil, a la derecha de cada página de metadatos hay una columna con la lista de enlaces a todas las páginas de metadatos. Haciendo clic en los enlaces indicados, se puede abrir cualquiera de las páginas de metadatos.

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/IPTManageResourceMetadataPagesList.png' />

A continuación se encuentra una lista de las páginas de metadatos y sus contenidos:

#### Metadatos Básicos
Esta es la única página de metadatos que contiene campos que son obligatorios para el IPT. El título y la descripción del recurso son obligatorios. Los tres principales contactos del recurso también deben ser descritos aquí: Contacto del Recurso, Creador del Recurso y Proveedor de los Metadatos. Para cada contacto, se debe suministrar mínimo el apellido, una posición o una organización, antes de lograr hacer público el recurso. Para que el recurso sea publicado efectivamente, la(s) persona(s) u organización(es) responsable(s) de la creación del recurso, también deben ser adicionadas como una parte asociada bajo el rol “publicador”.
Todos los campos de esta página deben ser completados. Por favor note que para cada contacto se debe proporcionar al menos un apellido, una posición o una organización.**************

<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v23/IPTManageResourceMetadataBasicMetadata.png' />

* **Título (obligatorio) ** - El título del recurso. Este título aparecerá como el Nombre del recurso en todo el IPT. El título también aparecerá en el Registro GBIF.
* **Organización Publicadora** - La organización responsable de la publicación (producción, liberación, mantenimiento) este recurso. Se utilizará como organización publicadora del recurso cuando se haga el registro en GBIF y al someter los metadatos durante el registro de los DOI. También se utilizará para generar la referencia del recurso (si la generación automática está activada), así que considere la importancia de este rol. Por favor tenga en cuenta que su selección no puede ser cambiada después de que el recurso haya sido registrado en GBIF o que le haya sido asignado un DOI.
* **Frecuencia de actualización** - La frecuencia con la que se realizan cambios en el recurso luego de que el recurso inicial ha sido publicado. Para su comodidad, este valor se asignará por defecto para el intervalo de la autopublicación (si se ha activado la autopublicación), sin embargo, este puede ser modificado posteriormente. Por favor tenga en cuenta que una descripción de la frecuencia de mantenimiento del recurso también se pueden documentar en la sección de Metadatos Adicionales.
* **Tipo** - El tipo del recurso. El valor de este campo depende del mapeo del recurso y no es posible editarlo si el mapeo Darwin Core ya se ha hecho. Si el tipo de recurso deseado no se encuentra en la lista, puede elegir el campo "otro". Puede ver más información en el título"Configurar Estándares y Extensiones" de la sección "Menú Administración".***************
* **Subtipo** - El subtipo del recurso. Las opciones de este elemento dependen del elemento Tipo. Si el subtipo deseado no se encuentra en la lista, puede dejar el campo con la selección por defecto.***************
* **Idioma de los Metadatos** - El idioma en que está escrito el documento de los metadatos.
* **Idioma de los Datos** - El idioma principal de los datos. (No el documento de los metadatos).
* **Licencia de los datos** - La licencia que se aplica a un conjunto de datos proporciona una forma estandarizada de definir el uso apropiado de su trabajo. GBIF invita a los publicadores a adoptar la licencia menos restrictiva posible entre tres opciones de lectura mecánica (CC0 1.0, CC-BY 4.0 o CC-BY-NC 4.0), para fomentar de la manera más amplia posible el uso y aplicación de los datos. Infórmese aquí(ENLACE)*******. Si no es posible que usted elija una de las tres opciones y su conjunto de datos contiene registros biológicos, no podrá registrar su conjunto de datos en GBIF o hacerlo globalmente visible a través de GBIF.org. Si considera que no puede seleccionar alguna de las tres opciones, póngase en contacto con el Secretariado de GBIF en participation@gbif.org. para más información acerca de cómo aplicar una licencia a nivel de registro consulte [[How To Apply a License To a Dataset|IPT2ApplyingLicense.wiki]] en la página del wiki del IPT. Para cambiar el set de licencias que aparecen por predeterminadas consulte [[How To Add a New License|IPT2License.wiki]] en la página del wiki del IPT.**************
* **Descripción** - Una breve descripción del recurso que está siendo documentado, separado en párrafos. Debe proveer suficiente información para ayudar a los potenciales usuarios de los datos a entender si estos pueden ser de su interés. 
* **Resource Contacts** - La lista de contactos representa a las personas y organizaciones que custodian o deben ser contactadas para obtener más información sobre el recurso, de la misma manera son aquellos que deberían resolver los posibles problemas con el recurso o sus datos. 
<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/IPTManageResourceMetadataResourceContact.png' />
  * **Añadir nuevo(a) contacto del recurso** - Hacer clic en este enlace abre un nuevo formato para ingresar un contacto del recurso adicional.
  * **Eliminar esta(e) contacto del recurso** -Hacer clic en este enlace hará que se elimine el formato de contacto que se encuentra inmediatamente debajo del enlace.
  * **Nombre** - El nombre del contacto del recurso.
  * **Apellido** (obligatorio si se dejan vacíos la Posición y la Organización, obligatorio si es suministrado el Nombre) - El apellido del contacto del recurso.
  * **Posición** (obligatorio si se dejan vacíos el Apellido y la Organización) - El título relevante o cargo que tiene el contacto del recurso.
  * **Organización** (obligatorio si se dejan vacíos el Apellido y la Posición) - La organización o institución con la cual está asociado el contacto del recurso. Si la organización o institución es una de las registradas en el Registro GBIF, esta no será obligatoria. De lo contrario, la organización debe ser ingresada en el campo de texto en vez de seleccionarla de una lista de organizaciones registradas.
  * **Dirección** -  Dirección física del contacto del recurso.
  * **Ciudad** - la ciudad, municipio o localidad física similar de la dirección del contacto del recurso.
  * **Estado/Provincia** - el departamento, estado, provincia o región geográfica similar de la dirección del contacto del recurso.
  * **País** - El nombre del país o región administrativa de primer nivel de la dirección del contacto del recurso.
  * **Código Postal** -  El código postal (e.g., código zip) de la dirección del contacto del recurso.
  * **Teléfono** - El número de teléfono internacional preferido del contacto del recurso.
  * **Correo Electrónico** - La dirección de correo electrónica preferida del contacto del recurso.
  * **Página Web** - La URL a una página web del contacto del recurso.
  * **Perfil en linea** - La URL del perfil en línea al que pertenece el identificador personal. Hay cuatro directorios predeterminados para escoger: ORCID, ResearchID, LinkedIn, y Google Scholar. Si desea cambiar los directorios predeterminados del IPT consulte [[How To Add a New User ID Directory|IPT2UserId.wiki]]en la página del wiki del IPT.
  * **Identificador Personal** - Un ID ORCID de 16 dígitos (por ejemplo 0000-0002-1825-0097) u otro identificador que enlaza esta persona con el repositorio del perfil en línea especificado.
* **Creadores del Recurso** - La lista de creadores representa a las personas y organizaciones que han creado el recurso, en orden de prioridad. La lista será utilizada para generar la referencia del recurso (si la generación automática está activada). Si la persona o la organización es la misma del contacto del recurso, todos los detalles anteriores pueden ser copiados a los campos equivalentes en la sección creadores del recurso haciendo clic en el enlace "Copiar los datos del contacto del recurso". 
El formato de creadores del recurso tiene los mismos campos obligatorios que el contacto del recurso. Consulte las explicaciones de los campos que se encuentran el la parte superior en los detalles del Contacto del recurso.**Nota**: la persona(s) u organizaciones responsables de la creación del recurso, como aparece en el IPT y para la publicación efectiva del recurso pueden agregarse como partes asociadas con el rol de 'publicador'.*******
* **Proveedor de los Metadatos** - El proveedor de los metadatos es la persona u organización responsable de producir los metadatos del recurso. Si la persona u organización es la misma del contacto del recurso, todos los detalles de este último pueden ser copiados en los campos equivalentes para el proveedor de los metadatos, haciendo clic sobre el enlace llamado “copiar datos del contacto”. El proveedor de los metadatos tiene los mismos campos y requerimientos del contacto del recurso. Consulte las explicaciones de los campos que se encuentran el la parte superior en los detalles del Contacto del recurso.

#### Cobertura Geográfica
Esta página de metadatos contiene información acerca del área geográfica cubierta por el recurso. La página contiene un mapa y campos asociados que permiten al usuario establecer la cobertura geográfica. A continuación se muestra una imagen del contenido de la página "Cobertura Geográfica", seguida por una explicación de los campos.
<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/IPTManageResourceMetadataGeographicCoverage.png' />
* **Mapa de cobertura** - Si está conectado a Internet, aparecerá en la página "Cobertura Geográfica", un Mapa Google de la Tierra. Este mapa muestra un recuadro con puntos de control (marcadores) en las esquinas opuestas. Las esquinas corresponden a los valores de Latitud y Longitud de los campos explicados a continuación. Haciendo clic sobre uno de los marcadores y desplazándolo a una nueva posición, se podrán establecer los límites geográficos del recuadro. Los valores correspondientes a latitud y longitud cambiarán a los establecidos en el mapa con el recuadro. Ambos marcadores pueden ser desplazados en este sentido. El mapa tiene características de visualización comunes a las de un Mapa Google, incluyendo una barra de escala, un menú para seleccionar los diferentes estilos de visualización (mapa, imagen satélite, etc.), y botones para acercar (+) y alejar (-).
* **Establecer cobertura global** - Haciendo clic en este cuadro, la cobertura geográfica cambia a una cobertura entera de la Tierra.
* **Longitud Mínima/Longitud Máxima/Latitud Mínima/Latitud Máxima** - Estos cuatro cuadros de texto corresponden a las esquinas del recuadro que delimitan el área cubierta por el recurso. Los valores a ingresar en estos campos deben ser grados decimales (e.g., 45.2345), con los valores límites estándar de latitud -90 a +90 (Latitud Mínima/Latitud Máxima) y longitud -180 a +180 (Longitud Mínima/Longitud Máxima), con latitudes positivas en el hemisferio norte y longitudes positivas al oriente del Meridiano de Greenwich de la Línea internacional de cambio de fecha. Estos valores podrán ser establecidos en el mapa manipulando los marcadores del recuadro delimitador, pero si se desea, valores válidos pueden ser ingresados en los campos de texto directamente. El mapa se actualizará cuando la información en la página haya sido guardada, haciendo clic en “Guardar”.

#### Cobertura Taxonómica
Esta página de metadatos permite al usuario ingresar información acerca de uno o más grupos de taxa cubiertos por el recurso, donde cada uno es llamado como una cobertura taxonómica. Cada cobertura consiste en una descripción y lista de taxa, donde cada taxón consta de un nombre del taxón (nombre científico o común) y una categoría taxonómica. Antes de que sea creada alguna cobertura taxonómica, la página mostrará un enlace denominado “Añadir nuevo(a) cobertura taxonómica”. Haciendo clic sobre este enlace, se mostrará un cuadro de texto para la descripción y varios enlaces. A continuación se muestra una imagen de la página "Cobertura Taxonómica" antes de ingresar algún dato, seguida por explicaciones para los campos vistos en la página en este estado.
<img src='https://github.com/gbif/ipt/wiki/gbif-ipt-docs/ipt2/v22/es/IPTManageResourceMetadataTaxonomic.png' />
* **Eliminar cobertura taxonómica** -  Haciendo clic en este enlace, se elimina la cobertura taxonómica que está inmediatamente debajo del enlace, incluyendo la descripción, la lista y todos los taxones ingresados.
* **Descripción** - Una descripción textual de una categoría taxonómica de los taxones representados por el recurso. Cada cobertura taxonómica tiene su propia descripción. Est