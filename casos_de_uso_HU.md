# 📘 Documento de Historias de Usuario y Casos de Uso

---

# 1. Historias de Usuario

## HU-01 – Autenticación de Usuario
**Como** usuario registrado  
**Quiero** iniciar sesión en el sistema  
**Para** acceder a mis funcionalidades de manera segura.

### Criterios de Aceptación
- Debe validar correo y contraseña.
- Debe mostrar mensajes de error claros en caso de credenciales incorrectas.
- Debe generar un token o sesión activa.

---

## HU-02 – Registrar Usuario Nuevo
**Como** administrador  
**Quiero** registrar nuevos usuarios  
**Para** que puedan acceder al sistema con su propio rol.

### Criterios de Aceptación
- Validar campos obligatorios.
- Mostrar notificación de creación exitosa.
- No permitir correos duplicados.

---

## HU-03 – Gestionar Roles y Permisos
**Como** administrador  
**Quiero** asignar roles y permisos a los usuarios  
**Para** controlar el acceso a funcionalidades internas.

### Criterios de Aceptación
- Mostrar lista de roles disponibles.
- Permitir activar/desactivar permisos.
- Guardar cambios correctamente.

---

## HU-04 – Registrar Producto
**Como** gestor o administrador  
**Quiero** agregar un nuevo producto al catálogo  
**Para** mantener actualizado el inventario.

### Criterios de Aceptación
- Validar información del producto.
- Subir imágenes permitidas.
- Mostrar confirmación al finalizar.

---

## HU-05 – Consultar Productos
**Como** usuario general  
**Quiero** ver una lista de productos  
**Para** conocer disponibilidad y características.

### Criterios de Aceptación
- Permitir filtros y búsqueda.
- Mostrar paginación.
- Mostrar mensaje cuando no haya resultados.

---

## HU-06 – Actualizar Producto
**Como** administrador  
**Quiero** modificar la información de un producto existente  
**Para** corregir datos o actualizar inventario.

### Criterios de Aceptación
- Validar campos editados.
- Mostrar confirmación de actualización.
- Guardar logs de edición.

---

## HU-07 – Eliminar Producto
**Como** administrador  
**Quiero** eliminar o desactivar productos del sistema  
**Para** mantener un catálogo limpio y actualizado.

### Criterios de Aceptación
- Confirmación previa.
- Controlar dependencias (transacciones asociadas).
- Manejar estado activo/inactivo.

---

## HU-08 – Registrar Solicitud o Pedido
**Como** usuario registrado  
**Quiero** enviar una solicitud o pedido  
**Para** gestionar mis compras o solicitudes.

### Criterios de Aceptación
- Validar disponibilidad del producto.
- Enviar notificación por correo.
- Registrar la solicitud en la base de datos.

---

## HU-09 – Generar Reportes
**Como** analista o administrador  
**Quiero** descargar reportes en Excel o PDF  
**Para** analizar información del sistema.

### Criterios de Aceptación
- Permitir filtros de fecha, usuario, estado.
- Generar archivo descargable.
- Manejar avisos cuando no existan datos.

---

## HU-10 – Administrar Notificaciones
**Como** usuario  
**Quiero** recibir notificaciones del sistema  
**Para** mantenerme informado de mis acciones o actualizaciones.

### Criterios de Aceptación
- Ver notificaciones en tiempo real.
- Recibir correos automáticos.
- Marcar como leídas.

---


## HU-11 – Recuperar Contraseña
**Como** usuario del sistema  
**Quiero** recuperar mi contraseña mediante correo electrónico  
**Para** poder restablecer mi acceso cuando la olvide.

### Criterios de Aceptación
- Enviar un correo con enlace temporal.
- Validar que el enlace expire.
- Permitir definir una nueva contraseña segura.

---

## HU-12 – Ver Historial de Actividades
**Como** usuario autenticado  
**Quiero** ver un historial de mis acciones en el sistema  
**Para** tener control y trazabilidad de mis movimientos.

### Criterios de Aceptación
- Mostrar actividades ordenadas cronológicamente.
- Permitir filtros por fecha o tipo de actividad.
- Proteger actividades sensibles.

---

## HU-13 – Subir Archivos Adjuntos
**Como** usuario  
**Quiero** subir archivos adjuntos al sistema  
**Para** complementar mis solicitudes o documentos.

### Criterios de Aceptación
- Validar tamaño máximo de archivo.
- Aceptar ciertos formatos (PDF, JPG, PNG, DOCX).
- Mostrar vista previa cuando sea posible.

---

## HU-14 – Enviar Mensajes Internos
**Como** usuario  
**Quiero** enviar mensajes a otros usuarios dentro del sistema  
**Para** comunicarme rápidamente sin depender de correo externo.

### Criterios de Aceptación
- Debe permitir mensajes con HTML básico.
- Mostrar notificaciones al receptor.
- Guardar el historial de conversaciones.

---

## HU-15 – Generar Reporte de Actividades
**Como** administrador  
**Quiero** generar un reporte de actividades del sistema  
**Para** auditar el comportamiento de los usuarios.

### Criterios de Aceptación
- Exportación en PDF o Excel.
- Filtros por fecha, usuario y tipo de actividad.
- Mostrar resumen estadístico.

---

## HU-16 – Administrar Categorías
**Como** administrador  
**Quiero** crear y editar categorías de productos  
**Para** organizar el inventario de manera adecuada.

### Criterios de Aceptación
- Validar nombres duplicados.
- Permitir activar o desactivar categorías.
- Mostrar cuántos productos hay en cada categoría.

---

## HU-17 – Dashboard de Indicadores
**Como** administrador  
**Quiero** visualizar un dashboard con métricas del sistema  
**Para** analizar rendimiento y detectar problemas.

### Criterios de Aceptación
- Gráficos en tiempo real.
- Panel responsive.
- Indicadores resumidos (ventas, usuarios activos, etc).

---

## HU-18 – Filtrar Solicitudes por Estado
**Como** analista  
**Quiero** filtrar solicitudes por estado  
**Para** priorizar mi trabajo según urgencia.

### Criterios de Aceptación
- Filtros: Pendiente, En proceso, Finalizada, Rechazada.
- Ordenamiento configurable.
- Botón para limpiar filtros.

---

## HU-19 – Exportar Base de Datos de Usuarios
**Como** administrador  
**Quiero** exportar la lista completa de usuarios  
**Para** cubrir auditorías externas.

### Criterios de Aceptación
- Exportar a CSV, XLSX o JSON.
- Incluir columnas seleccionables.
- Cifrar información sensible.

---

## HU-20 – Añadir Favoritos
**Como** usuario  
**Quiero** marcar productos o servicios como favoritos  
**Para** acceder a ellos rápidamente.

### Criterios de Aceptación
- Guardar favoritos por usuario.
- Permitir eliminarlos.
- Mostrar contador de favoritos.

---

---


# 2. Casos de Uso

## CU-01 – Autenticar Usuario
**Actor:** Usuario  
**Objetivo:** Permitir acceso seguro al sistema.

### Precondiciones
- Usuario registrado.
- Servicio de autenticación activo.

### Flujo Principal
1. Usuario ingresa correo y contraseña.
2. Sistema valida credenciales.
3. Sistema genera sesión.
4. Sistema redirige al dashboard.

### Flujos Alternos
- A1: Credenciales incorrectas → mensaje error.
- A2: Usuario inactivo → denegar acceso.
- A3: Fallo en servicio → error general.

### Postcondición
- Usuario autenticado.

---

## CU-02 – Registrar Nuevo Usuario
**Actor:** Administrador  
**Objetivo:** Crear usuarios nuevos en el sistema.

### Precondiciones
- Administrador autenticado.

### Flujo Principal
1. Accede al módulo de usuarios.
2. Selecciona “Crear usuario”.
3. Ingresa datos.
4. Sistema valida.
5. Sistema registra.
6. Sistema confirma.

### Flujos Alternos
- A1: Campos incompletos.
- A2: Correo existente.

### Postcondiciones
- Usuario registrado.

---

## CU-03 – Gestionar Roles y Permisos
**Actor:** Administrador  
**Objetivo:** Asignar roles a usuarios.

### Flujo Principal
1. Selecciona usuario.
2. Abre configuración de permisos.
3. Activa/desactiva roles.
4. Guarda cambios.
5. Confirmación.

### Alternos
- A1: Rol inexistente.

### Postcondiciones
- Roles actualizados.

---

## CU-04 – Registrar Producto
**Actor:** Gestor/Administrador  
**Objetivo:** Registrar productos nuevos.

### Flujo Principal
1. Accede a módulo productos.
2. Hace clic en “Agregar”.
3. Llena formulario.
4. Valida.
5. Guarda.
6. Confirma.

### Alternos
- A1: Campos incompletos.
- A2: Imagen inválida.

---

## CU-05 – Consultar Productos
**Actor:** Usuario  
**Objetivo:** Ver catálogo de productos.

### Flujo Principal
1. Ingresa a catálogo.
2. Aplica filtros (opcional).
3. Sistema busca datos.
4. Muestra resultados.
5. Usuario abre detalles (opcional).

### Alternos
- A1: Sin resultados.

---

## CU-06 – Actualizar Producto
**Actor:** Administrador  
**Objetivo:** Modificar datos del producto.

### Flujo Principal
1. Selecciona producto.
2. Clic en “Editar”.
3. Cambia datos.
4. Guarda cambios.
5. Confirma.

### Alternos
- A1: Producto no encontrado.
- A2: Datos inválidos.

---

## CU-07 – Eliminar Producto
**Actor:** Administrador  
**Objetivo:** Eliminar o desactivar productos.

### Flujo Principal
1. Selecciona producto.
2. Clic en “Eliminar”.
3. Confirma acción.
4. Sistema elimina o desactiva.
5. Muestra confirmación.

### Alternos
- A1: Producto con dependencias.

---

## CU-08 – Registrar Solicitud/Pedido
**Actor:** Usuario  
**Objetivo:** Enviar solicitudes o pedidos.

### Flujo Principal
1. Elige un producto.
2. Clic en “Solicitar”.
3. Completa datos.
4. Sistema valida.
5. Registra solicitud.
6. Envía correo.

### Alternos
- A1: Producto no disponible.

---

## CU-09 – Generar Reportes
**Actor:** Administrador/Analista  
**Objetivo:** Obtener reportes descargables.

### Flujo Principal
1. Selecciona tipo de reporte.
2. Define filtros.
3. Solicita generación.
4. Sistema procesa.
5. Descarga archivo.

### Alternos
- A1: Sin datos.

---

## CU-10 – Gestionar Notificaciones
**Actor:** Sistema / Usuario  
**Objetivo:** Enviar y visualizar notificaciones.

### Flujo Principal
1. Evento dispara notificación.
2. Sistema la genera.
3. Se almacena.
4. Se muestra o envía por correo.

### Alternos
- A1: Error en envío → registrar en log.


## CU-11 – Recuperar Contraseña
**Actor:** Usuario  
**Objetivo:** Permitir restablecer acceso al sistema.

### Precondiciones
- El usuario debe tener un correo registrado.

### Flujo Principal
1. Usuario hace clic en “Olvidé mi contraseña”.
2. Ingresa su correo.
3. Sistema valida y envía enlace temporal.
4. Usuario abre el enlace.
5. Usuario establece una nueva contraseña.
6. Sistema confirma el cambio.

### Flujos Alternos
- A1: Correo no registrado → mostrar error.
- A2: Enlace expirado → generar uno nuevo.

---

## CU-12 – Consultar Historial de Actividades
**Actor:** Usuario  
**Objetivo:** Mostrar registros de acciones realizadas.

### Flujo Principal
1. Usuario accede a “Historial”.
2. Sistema carga actividades.
3. Usuario aplica filtros.
4. Sistema actualiza resultados.

### Alternos
- A1: No existen registros → mostrar aviso.

---

## CU-13 – Subir Archivos Adjuntos
**Actor:** Usuario  
**Objetivo:** Adjuntar archivos al sistema.

### Flujo Principal
1. Usuario selecciona “Subir archivo”.
2. Elige archivo desde su dispositivo.
3. Sistema valida tipo y tamaño.
4. Sistema sube archivo.
5. Muestra confirmación.

### Alternos
- A1: Archivo demasiado grande.
- A2: Formato no permitido.

---

## CU-14 – Enviar Mensaje Interno
**Actor:** Usuario  
**Objetivo:** Comunicar mensajes a otros usuarios.

### Flujo Principal
1. Usuario abre módulo de mensajes.
2. Redacta un mensaje.
3. Selecciona receptor.
4. Envia mensaje.
5. Sistema guarda el mensaje.
6. Sistema notifica al receptor.

### Alternos
- A1: Receptor inexistente.
- A2: Mensaje excede límite permitido.

---

## CU-15 – Generar Reporte de Actividades
**Actor:** Administrador  
**Objetivo:** Descargar un reporte de auditoría.

### Flujo Principal
1. Accede a “Reportes”.
2. Selecciona “Actividades”.
3. Aplica filtros.
4. Sistema procesa datos.
5. El archivo se descarga.

### Alternos
- A1: No hay datos.
- A2: Error al generar el archivo.

---

## CU-16 – Administrar Categorías
**Actor:** Administrador  
**Objetivo:** Crear, editar y desactivar categorías.

### Flujo Principal
1. Accede al módulo de categorías.
2. Selecciona acción (crear/editar/desactivar).
3. Modifica datos.
4. Guarda cambios.
5. Sistema confirma.

### Alternos
- A1: Categoría duplicada.
- A2: Categoría asociada a productos activos.

---

## CU-17 – Ver Dashboard de Indicadores
**Actor:** Administrador  
**Objetivo:** Ver métricas visuales.

### Flujo Principal
1. Entra al dashboard.
2. Sistema carga estadísticas.
3. Se muestran gráficos interactivos.
4. Usuario navega entre métricas.

### Alternos
- A1: Fallo en carga de datos.

---

## CU-18 – Filtrar Solicitudes por Estado
**Actor:** Analista  
**Objetivo:** Buscar solicitudes según estado.

### Flujo Principal
1. Accede a módulo de solicitudes.
2. Elige estado(s) del filtro.
3. Sistema muestra resultados.
4. Usuario selecciona una solicitud.

### Alternos
- A1: Ninguna solicitud coincide.

---

## CU-19 – Exportar Usuarios
**Actor:** Administrador  
**Objetivo:** Obtener listado descargable de usuarios.

### Flujo Principal
1. Entra al módulo de usuarios.
2. Selecciona “Exportar”.
3. Elige formato.
4. Sistema genera archivo.
5. Archivo se descarga.

### Alternos
- A1: Error durante la exportación.
- A2: Información sensible no cifrada → advertencia.

---

## CU-20 – Gestionar Favoritos
**Actor:** Usuario  
**Objetivo:** Añadir o quitar elementos favoritos.

### Flujo Principal
1. Usuario abre producto.
2. Clic en “Agregar a favoritos”.
3. Sistema guarda en la lista.
4. Usuario puede ver lista de favoritos.

### Alternos
- A1: Producto ya marcado como favorito.

---