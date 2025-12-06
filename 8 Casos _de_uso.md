# CASOS DE USOS - RACCORD
## **CASOS DE USO POR MÓDULOS DEL SISTEMA**
### **MÓDULO DE GESTIÓN DE USUARIOS Y SEGURIDAD**
**Descripción:**\
Permite la gestión centralizada de usuarios del sistema con control de acceso basado en roles diferenciados según la función en la producción audiovisual. Implementa autenticación robusta con doble factor y registro completo de auditoría para cumplir con los requisitos de seguridad de material confidencial.

**Casos de Uso:**

- **CU001 – Validar Usuario:**\
  Verifica el acceso al sistema mediante correo electrónico, contraseña y código de autenticación de dos factores (2FA). Solo se permite el ingreso a usuarios activos vinculados a un proyecto específico. El sistema registra todos los intentos de acceso (exitosos y fallidos) en una tabla LOG mediante disparadores para auditoría de seguridad, incluyendo: timestamp, usuario, IP de origen, dispositivo y resultado del intento.

- **CU002 – Gestionar Usuario:**\
  Permite al Productor de Línea o jefe de Producción realizar el registro, consulta, modificación, asignación de rol y revocación de acceso de usuarios. Los usuarios pueden actualizar su perfil personal (nombre, teléfono, foto de perfil, configuración de notificaciones) pero no pueden modificar su rol ni permisos. El sistema permite tres estados de usuario: Activo, Inactivo (suspensión temporal) y Revocado (finalización de contrato, sin posibilidad de reactivación por el usuario). Solo el administrador del proyecto puede reactivar usuarios inactivos.

- **CU003 – Gestionar Roles y Permisos:**

  Permite al Productor de Línea asignar y modificar roles de usuario entre los 7 niveles disponibles: Administrador Total, Continuidad Total, jefe de Departamento, Asistente de Departamento, Dirección, Talento, y Lectura General. Cada rol tiene permisos granulares predefinidos sobre los módulos de Continuidad Visual, Calendario, Comunicación y Seguridad. El sistema valida que al menos un usuario tenga rol de Administrador Total en todo momento.

### **MÓDULO DE CONTINUIDAD VISUAL**
**Descripción:**\
` `Permite la gestión centralizada de fotografías de continuidad con sistema de etiquetado estandarizado, búsqueda avanzada, análisis automatizado mediante inteligencia artificial y protección de contenido confidencial. Este es el módulo core del sistema Raccord.

**Casos de Uso:**

- **CU004 – Gestionar Fotografías de Continuidad:**

  Permite al Script (Continuista), jefes de Departamento y sus Asistentes subir fotografías de continuidad desde dispositivos móviles o tablets. Al subir, el sistema solicita completar campos obligatorios: Proyecto, Episodio (si aplica), Escena, Toma, Personaje(s), Detalle (vestuario/maquillaje/utilería/set), Estado de Continuidad (OK/Pendiente/Error), y Comentarios adicionales. El sistema genera automáticamente la nomenclatura estandarizada: PROYECTO\_EPISODIO\_ESCENA\_TOMA\_PERSONAJE\_DETALLE\_VERSION y aplica marca de agua no removible con usuario y timestamp. Las fotografías se pueden modificar (actualizar metadatos, añadir comentarios) o marcar como "Versión anterior" cuando se sube una nueva versión del mismo detalle. Solo el Script puede eliminar fotografías (quedan en papelera por 30 días).

- **CU005 – Buscar Fotografías de Continuidad:**

  Permite a todos los usuarios autorizados buscar fotografías mediante filtros múltiples: Proyecto, Episodio, Escena, Toma, Personaje, Fecha de rodaje, Departamento (Vestuario/Maquillaje/Utilería/Set), Estado de Continuidad, o búsqueda libre en comentarios. El sistema devuelve resultados en vista de galería con miniaturas, ordenados por defecto por Escena > Toma > Personaje. El tiempo de respuesta debe ser <10 segundos incluso con 10,000+ fotografías en base de datos. Los usuarios con rol de Talento solo pueden buscar dentro de sus escenas asignadas.

- **CU006 – Visualizar y Comparar Fotografías:**

  Permite a todos los usuarios autorizados visualizar fotografías en alta resolución con zoom, rotación y navegación secuencial (anterior/siguiente). El sistema muestra metadatos completos al lado de la imagen: nomenclatura, personajes, detalle, fecha, estado, comentarios, historial de versiones. Adicionalmente, permite comparación lado a lado de hasta 4 fotografías simultáneamente para detectar inconsistencias visuales. La visualización siempre incluye marca de agua dinámica superpuesta (no descargable sin marca). Los jefes de Departamento pueden añadir comentarios específicos a cualquier fotografía.

- **CU007 – Analizar Fotografías con IA:**

  El sistema ejecuta automáticamente análisis de imágenes con inteligencia artificial al subir fotografías nuevas o a solicitud manual del Script. El análisis detecta y etiqueta automáticamente: tipo de prenda de vestuario, accesorios visibles (joyas, gafas, relojes), elementos de utilería, personas en escena. Cuando se suben múltiples tomas de la misma escena, el sistema compara automáticamente y genera alertas si detecta inconsistencias significativas (>20% de diferencia en elementos clave): "Posible inconsistencia detectada: Accesorio presente en Toma 1 no visible en Toma 3". El Script puede validar o descartar alertas. La precisión objetivo es ≥80% con mejora continua mediante reentrenamiento.
### **MÓDULO DE PLANEACIÓN Y COMUNICACIÓN**
**Descripción:**\
Permite la gestión centralizada del calendario de rodaje con desgloses detallados de escenas, sistema de notificaciones instantáneas ante cambios y comunicación interna segmentada por departamento, escena o personaje

**Casos de Uso:**

- **CU008 – Gestionar Calendario de Rodaje:** 
  
  Permite a la Primera AD de Dirección crear, modificar y eliminar eventos en el calendario centralizado. Cada evento representa una jornada de rodaje e incluye 12 campos obligatorios: Fecha, Escenas a grabar (múltiples), Locación, Personajes presentes, Hora ficticia (día/tarde/noche), Páginas de guion, Equipo técnico requerido, Vestuario específico por personaje, Maquillaje especial, Utilería clave, Notas de dirección, y Estado (Confirmado/Tentativo/Cancelado). Los Jefes de Departamento pueden añadir notas específicas a su área (ej: Vestuario añade "Vestido rojo debe estar limpio"). El calendario tiene vista diaria, semanal y mensual. Todos los usuarios pueden visualizar el calendario (Talento solo ve eventos donde están involucrados). Adicionalmente, cualquier usuario puede añadir notas personales privadas a cualquier día del calendario (ej: recordatorios personales, tareas pendientes, observaciones propias) que solo son visibles para el usuario que las creó. Estas notas privadas se distinguen visualmente con un icono de candado y no son accesibles por ningún otro usuario, ni siquiera administradores.
- **CUO09- Notificar Cambios de Calendario:**

  El sistema envía automáticamente notificaciones push instantáneas (<30 segundos) a todos los usuarios afectados cuando se modifica, crea o cancela un evento en el calendario. La notificación identifica claramente: qué cambió (fecha/locación/personajes/escenas), quién realizó el cambio, y cuándo. Los usuarios reciben notificación en la app móvil con alerta sonora y badge, y opcionalmente por email (configurable por usuario). La Primera AD puede marcar cambios como "Urgente" o "Crítico" para destacarlos visualmente. El sistema registra confirmación de lectura (timestamp) por cada usuario.

- **CU010 – Gestionar Desgloses de Escenas:** 

  Permite a la Primera AD de Dirección y al Script crear y modificar desgloses detallados por escena individual. Cada desglose incluye: Número de escena, Descripción narrativa breve, Interior/Exterior, Día/Noche, Personajes con diálogo, Personajes secundarios/extras, Vestuario requerido por personaje con estado (limpio/sucio/roto), Maquillaje especial requerido, Utilería hero (objetos clave en acción), Vehículos, Efectos especiales, Armas/elementos regulados, y Notas de producción. Los desgloses se vinculan automáticamente a las fotografías de continuidad de la misma escena. Todos los departamentos pueden visualizar desgloses completos.

- **CU011 – Comunicación Interna por Canales:** 

  Permite a todos los usuarios enviar y recibir mensajes mediante canales segmentados: Canal General (todo el equipo), Canales por Departamento (Vestuario, Maquillaje, Utilería, Fotografía, Dirección, Producción), Canales por Escena (específico de una escena en rodaje), Canales por Personaje (todo relacionado a un personaje específico), y Mensajes Directos (usuario a usuario). Los mensajes pueden incluir texto, fotografías adjuntas desde la galería de continuidad, documentos PDF, y nivel de prioridad (Normal/Urgente). Los mensajes urgentes se destacan con color rojo y generan notificación push inmediata. El sistema permite búsqueda histórica de mensajes por canal, palabra clave o usuario. Los mensajes tienen confirmación de lectura visible para el emisor.

- **CU012 – Gestionar Comunicados Generales:**

  Permite a la Primera AD de Dirección, Director y Productor de Línea enviar comunicados oficiales a todo el equipo o grupos específicos (todos los departamentos, solo departamentos creativos, solo producción, solo talento). Los comunicados se destacan visualmente en la app con icono especial y permanecen fijados en la parte superior del canal General hasta ser archivados. Ejemplos de comunicados: cambios de protocolo en set, recordatorios de seguridad, actualizaciones de cronograma general, felicitaciones por hitos alcanzados. Los comunicados requieren confirmación de lectura obligatoria (checkbox) y el sistema genera reporte de quién ha leído el comunicado.

- **CU013 - Gestionar Notas Personales en Calendario:**

  Permite a cualquier usuario crear, modificar y eliminar notas personales privadas asociadas a cualquier día del calendario. Estas notas son completamente privadas y solo visibles para el usuario que las creó, sin importar su rol en el sistema. Las notas personales pueden incluir: recordatorios de tareas pendientes, observaciones propias sobre el rodaje, ideas personales, o cualquier anotación que el usuario considere relevante para su trabajo. Las notas se muestran en el calendario con un icono distintivo (candado o nota privada) visible solo para su creador. El sistema permite búsqueda de notas personales por fecha o contenido. Estas notas NO son incluidas en reportes de producción ni son accesibles en auditorías, garantizando privacidad absoluta del usuario.

### **MÓDULO DE GESTIÓN DE GUIONES**
**Descripción:**\
Permite la visualización segura de guiones, control de versiones, anotaciones colaborativas y vinculación con fotografías de continuidad por escena.

**Casos de Uso:**

- **CU0014 – Gestionar Versiones de Guion:**

  Permite a la Primera AD de Dirección y al Script subir versiones del guion en formato PDF. Cada versión tiene: número de versión (ej: v1.0, v1.1, v2.0), fecha de emisión, descripción de cambios principales, y estado (Borrador/Revisión/Aprobado/En Rodaje). El sistema mantiene historial completo de versiones con posibilidad de descargar versiones anteriores (solo para roles autorizados). Solo la versión marcada como "En Rodaje" es visible para Talento. El guion siempre se visualiza dentro de la app con marca de agua dinámica (usuario + timestamp). El sistema desactiva capturas de pantalla en apps móviles y click derecho en web.

- **CU015 – Visualizar Guion con Anotaciones:**

  Permite a todos los usuarios autorizados visualizar el guion en visor PDF integrado dentro de la app. Los usuarios pueden realizar anotaciones personales (notas, resaltados, marcadores) que solo ellos ven. Los jefes de Departamento pueden crear anotaciones departamentales (visibles para todo su equipo) en secciones relevantes (ej: Vestuario resalta escena donde personaje cambia de ropa). El Script puede crear anotaciones generales visibles para todos los roles. Las anotaciones se sincronizan entre dispositivos del mismo usuario. El Talento solo puede anotar en sus escenas asignadas.

- **CU016 – Comparar Versiones de Guion:** 

  Permite al Script y la Primera AD visualizar diferencias entre dos versiones del guion mediante comparación visual lado a lado (diff). El sistema resalta en colores: texto eliminado (rojo), texto nuevo (verde), texto modificado (amarillo). Esto permite identificar rápidamente cambios de diálogo, descripciones de acción o escenas completas añadidas/eliminadas. El Script puede generar un "Reporte de Cambios" en PDF que lista todas las diferencias entre versiones, útil para comunicar actualizaciones a los departamentos.

- **CU017 – Vincular Guion con Continuidad:**

  El sistema vincula automáticamente cada escena del guion con las fotografías de continuidad correspondientes (match por número de escena). Al visualizar una escena en el guion, el usuario puede hacer clic en "Ver Continuidad" y el sistema abre una vista lateral con todas las fotografías de esa escena organizadas por personaje y detalle. Esto permite que cualquier departamento revise simultáneamente qué dice el guion y cómo se ejecutó visualmente en rodaje. El vínculo es bidireccional: desde las fotografías también se puede acceder a la escena correspondiente del guion.