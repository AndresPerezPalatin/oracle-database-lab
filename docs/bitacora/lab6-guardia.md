INC-601 --- Bloqueo de una fila
-Deteccion: A las 20:34, Ticket de Ana Garcia, secretaria
-Impacto: No poder guardar la ficha de estudiante 101, durante dos minutos (hasta la intervencion)
-Diagnostico: 'enq: TX - row lock contention'; SID bloqueador 220, victima 223; 'USED_UBLK = 1' 'USED_UREC = 1'
-Causa raiz: Transaccion de APP_ACADEMIA abierta, sin confirmar ni deshacer cambios
-Intervencion: "ALTER SYSTEM KILL SESSION '220,37552' IMMEDIATE;", terminando unicamente la sesion bloqueadora y evitando reiniciar la base de datos (afectando a otros usuarios)
-Validacion: Desaparicion del bloqueo y consulta del estudiante 101 mediante la aplicacion: 'ACTIVO'
-Prevencion posible: Control de transacciones y alertas por bloqueos prolongados


INC-602 --- Servicio detenido
-Deteccion: A las 20:19, Ticket del equipo de matriculas
-Impacto: La aplicacion no puede conectarse, unos tres minutos hasta la validacion
-Diagnostico: 'ORA-12514'; servicio 'academia_app' ni arrancado ni anunciado por el listener (pero existe); CDB y PDB operativas
-Causa raiz: Servicio especifico de la aplicacion detenido; causa sin acreditar
-Intervencion: Reutilizacion de '03-servicio.sql' para arrancar els ervicio y guardar el estado de la PDB. Sentencia 'cat scripts/lab6/03-servicio.sql', para arrancar el servicio detenido (ya que la instancia y la PDB funcionaban de forma correcta)
-Validacion: Listener Ready y conexion efectiva de APP_ACADEMIA a las 20:22
-Prevencion posible: Guardar el estado y comprobar los servicios activos despues de cada arranque

INC-603 --- Cuenta de aplicacion bloqueada
-Deteccion: A las 20:26, Ticket del equipo de matriculas
-Impacto: La aplicacion no puede acceder, por 'ORA-28000'; un minuto hasta la validacion
-Diagnostico: APP_ACADEMIA en estado Locked, perfil Default y 10 intentos permitidos; servicios operativos
-Causa raiz: Bloqueo administrativo (presumiblemente provocado por el script de trimestral de bajas, que no distingue bien las cuentas de aplicacion de las personales
-Intervencion: "ALTER USER APP_ACADEMIA ACCOUNT UNLOCK;", desde FREEPDB1, para desbloquear la cuenta sin cambiar contraseña ni privilegios, ya que el problema era solo el bloqueo administrativo
-Validacion: Cuenta OPEN, conexion con credenciales originales, cosulta, y actualizacion autorizadas a las 20:27
-Prevencion posible: Diferenciar las cuentas personales y de aplicacion en los procedimientos de bajas
