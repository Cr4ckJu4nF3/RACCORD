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

