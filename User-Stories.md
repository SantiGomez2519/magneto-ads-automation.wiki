## HU1: Crear AD
- **Descripción**: Como usuario, quiero poder crear un nuevo anuncio ingresando detalles como título, descripción, imagen, presupuesto y duración, para iniciar una campaña publicitaria de manera estructurada.
- **Criterio de aceptación**: 
  - El sistema debe permitir ingresar título, descripción, imagen y presupuesto del anuncio.
  - El anuncio debe guardarse correctamente en la base de datos.
  - El usuario debe recibir un mensaje de confirmación tras la creación del anuncio.
  - El sistema no debe permitir la creación de anuncios sin campos obligatorios.

## HU2: Editar AD
- **Descripción**: Como usuario, quiero poder modificar los detalles de un anuncio ya creado, para corregir información o actualizar la estrategia de la campaña.
- **Criterio de aceptación**:
  - El sistema debe permitir la edición de los campos de un anuncio existente.
  - Los cambios deben guardarse correctamente en la base de datos.
  - Se debe mostrar un mensaje de confirmación al actualizar un anuncio.
  - No se debe permitir la edición si el anuncio ya ha sido publicado.

## HU3: Listar ADS
- **Descripción**: Como usuario, quiero visualizar una lista de todos mis anuncios creados, con sus respectivos estados, para gestionar mejor mis campañas publicitarias.
- **Criterio de aceptación**:
  - El sistema debe mostrar una lista con los anuncios creados.
  - La lista debe incluir información clave: título, estado, presupuesto y fecha de publicación.
  - Se debe permitir aplicar filtros de búsqueda (por estado, fecha, etc.).
  - La interfaz debe permitir ordenar los anuncios por criterios como fecha o presupuesto.

## HU4: Eliminar AD
- **Descripción**: Como usuario, quiero poder eliminar anuncios obsoletos o incorrectos, para mantener un control eficiente de mis campañas activas.
- **Criterio de aceptación**:
  - Se debe permitir eliminar anuncios que no hayan sido publicados.
  - El usuario debe confirmar la eliminación antes de proceder.
  - Los anuncios eliminados no deben aparecer en la lista de anuncios activos.
  - Se debe registrar la eliminación en el historial de actividades.

## HU5: Programar publicación automática
- **Descripción**: Como usuario, quiero programar la fecha y hora de publicación de mis anuncios, para automatizar su lanzamiento sin intervención manual.
- **Criterio de aceptación**:
  - El sistema debe permitir seleccionar una fecha y hora de publicación.
  - El anuncio debe publicarse automáticamente en la fecha programada.
  - Se debe enviar una notificación al usuario al momento de la publicación.
  - Si la publicación falla, se debe registrar el error y notificar al usuario.

## HU6: Integrar con API de redes sociales
- **Descripción**: Como usuario, quiero que mis anuncios se publiquen automáticamente en redes sociales como Meta y Google Ads, para maximizar el alcance de mis campañas.
- **Criterio de aceptación**:
  - El sistema debe conectarse con las APIs de Meta y Google Ads.
  - La publicación del anuncio debe reflejarse en la red social seleccionada.
  - Se debe registrar el estado de la publicación en la plataforma.
  - Si la API de la red social falla, se debe notificar al usuario.

## HU7: Configurar reglas de publicación
- **Descripción**: Como usuario, quiero definir reglas de publicación, como segmentación por audiencia y restricciones horarias, para optimizar el impacto de mis anuncios.
- **Criterio de aceptación**:
  - El sistema debe permitir configurar audiencias objetivo basadas en ubicación, edad e intereses.
  - Se debe permitir establecer horarios específicos de publicación.
  - La configuración debe guardarse correctamente y aplicarse a los anuncios programados.
  - Se debe mostrar un resumen de las reglas configuradas antes de aplicar los cambios.

## HU8: Dashboard de interacciones
- **Descripción**: Como usuario, quiero ver un tablero con métricas en tiempo real sobre el rendimiento de mis anuncios, para evaluar su impacto.
- **Criterio de aceptación**:
  - El dashboard debe mostrar impresiones, clics y conversiones de los anuncios.
  - Se debe actualizar la información en tiempo real o con intervalos predefinidos.
  - El usuario debe poder filtrar datos por período de tiempo o tipo de interacción.
  - Se debe permitir exportar los datos en formato CSV o PDF.

## HU9: Notificaciones automáticas
- **Descripción**: Como usuario, quiero recibir notificaciones automáticas sobre el desempeño de mis anuncios, para tomar decisiones oportunas.
- **Criterio de aceptación**:
  - Se debe enviar una notificación cuando un anuncio alcance cierto número de clics o impresiones.
  - El usuario debe poder configurar alertas personalizadas.
  - Si un anuncio tiene un bajo rendimiento, se debe notificar al usuario con recomendaciones.
  - Las notificaciones deben registrarse en un historial accesible para el usuario.

## HU10: Reportes detallados de rendimiento
- **Descripción**: Como usuario, quiero generar reportes detallados del rendimiento de mis anuncios, para analizar resultados y mejorar mis estrategias.
- **Criterio de aceptación**:
  - Se debe permitir generar reportes con métricas clave (clics, impresiones, conversiones).
  - Los reportes deben poder filtrarse por fechas y tipo de campaña.
  - Se debe ofrecer la opción de exportar reportes en formatos PDF y Excel.
  - Los reportes deben incluir gráficos visuales para facilitar la interpretación de datos.

## HUNF11: Interfaz intuitiva
- **Descripción**: Como usuario, quiero que la interfaz de la plataforma sea clara, moderna e intuitiva, para facilitar la gestión de mis anuncios.
- **Criterio de aceptación**:
  - La interfaz debe seguir principios de diseño UX/UI para mejorar la usabilidad.
  - Los botones y acciones deben estar claramente etiquetados y ser accesibles.
  - Se debe permitir la navegación fluida entre secciones sin recargar la página.
  - La plataforma debe ser compatible con pantallas de distintos tamaños (responsive design).

## HUNF12: Protección y seguridad de los datos
- **Descripción**: Como usuario, quiero que mis datos y anuncios estén protegidos, para evitar accesos no autorizados y cumplir con normativas de seguridad.
- **Criterio de aceptación**:
  - Se debe implementar autenticación segura para el acceso a la plataforma.
  - Los datos de los anuncios y usuarios deben almacenarse de forma cifrada.
  - Se debe registrar cada acción realizada por los usuarios en un historial de actividad.
  - La plataforma debe cumplir con normativas de privacidad como GDPR o CCPA.
