# Listado de Clases, Atributos y Métodos

1. **Clase Empleado**
   - **Atributos:** id, nombre, apellido, cargo, área, turno, uniforme, etc.
   - **Métodos:** asignarRol(), actualizarDatos(), registrarAcceso()

2. **Clase Rol**
   - **Atributos:** id, nombre, descripción, permisos (lista de áreas autorizadas)
   - **Métodos:** crearRol(), editarRol(), eliminarRol(), asignarPermisos()

3. **Clase ControlAcceso**
   - **Atributos:** id, empleado, área, fecha_hora, ingreso (entrada/salida)
   - **Métodos:** validarAcceso(), registrarAcceso(), generarReporte()

4. **Clase Auditoria**
   - **Atributos:** id, empleado, ingreso, fecha_hora, detalles
   - **Métodos:** registrarCambio(), consultarRegistros(), filtrarRegistros()

5. **Clase SeguridadAcceso**
   - **Atributos:** usuario, contraseña, permisos
   - **Métodos:** autenticarUsuario(), autorizarAcceso()