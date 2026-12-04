1: Se obtuvieron 4 errores, aunque no todos tienen por qué deberse necesariamente a asuntos graves. Para concluir su naturaleza, es preciso examinarlos y compararlos con a línea de base habitual, ya que pueden ser tan solo avisos conocidos, errores intencionales durante pruebas, y demás. Como tal, el log de B no elabora sobre la condición de los errores, sino que tan solo muestra su número, de modo que no se puede concluir, a partir de él, la razón de los cuatro errores obtenidos.

Evidencia: '20261203T184620Z\_01-turno.script.log'.



2: Comienza a las 22:00 y dura 4 horas. Las tareas son 'auto optimizar stats collection' (una recopilación de estadísticas para el optimizador), 'auto space advisor' (un análisis del aprovechamiento del espacio) y 'sql tuning advisor' (un análisis para optimizar consultas sql).

Evidencia: '20261203T184744Z\_01-automatizacion.spool.log'.



3: 'V$SPPARAMETER', que es la vista de la configuración persistente del SPFILE, obtuvo un valor de 250, mientras que 'V$PARAMETER', la vista de la configuración actualmente en uso, obtuvo un valor de 200. 'db\_files' no puede modificarse inmediatamente en memoria, de modo que sin el Reset, el siguiente arranque habría usado el valor persistente 250.

Evidencia: '20261203T184855Z\_02-parametros.script.log'.



4: 'db\_files' tenía el valor 200, pero dicho valor no estaba fijado en el SPFILE, y 'RESET' recupera la configuración original. Por otra parte, 'processes' sí estaba fijado en el archivo de parámetros. La línea exacta del PFILE era: '\*.processes=200'; eliminar dicho parámetro mediante 'RESET' no garantizaría recuperar su configuración original, y habría que restaurarlo.

Evidencias: '20261203T184938Z\_02-init\_desde\_spfile.ora' y '20261203T184855Z\_02-parametros.script.log'.



5: El error fue 'ORA-01109: database not open'. La instancia había arrancado y la CDB estaba abierta, pero FREEPDB estaba solo 'MOUNTED', ya que se había eliminado el estado guardado; además, abrir la CDB no implica abrir todas las PDB, necesariamente. De modo que se abrió la PDB y se guardó el estado, tras lo que quedó en 'READ WRITE'.

Evidencia: '20261203T184948Z\_02-estados-pdb.script.log'.



6: SID 176, SPID 2577, evento 'PL/SQL lock timer'. Username tan solo se refiere a la cuenta de base de datos, que puede ser utilizada por varias personas. Mientras tanto, los otros tres campos identifican, respectivamente, el módulo de la aplicación, la operación que se está realizando y el cliente, es decir, datos de trazabilidad.

Evidencia: '20261203T185621Z\_03-sesiones.script.log'



7: Tras 'CANCEL SQL' había una transacción abierta, y tras 'KILL SESSION', cero. El estado quedó 'ACTIVO', ya que, tras kill sesión, la sesión termina y la fila recupera su estado original.

Evidencia: '20261203T185621Z\_03-sesiones.script.log'



8: El valor es 'C##'. Ello significa que los usuarios comunes creados por el administrador en la raíz de la CDB deben tener dicho prefijo en su nombre.

Evidencia: '20261203T185613Z\_03-cuenta-app.script.log'



9:                   C##OPS\_RO en CDB$ROOT      C##OPS\_RO en FREEPDB1     APP\_ACADEMIA



'ALL\_TABLES' de                0                          0                    1

ADMIN\_ACADEMIA



'DBA\_USERS'                   37                         47                ORA-00942

'CDB\_USERS'              37 (CON\_ID 1) +            47 (CON\_ID 3)	   ORA-00942

&#x20;                        47 (CON\_ID 3)

'V$DATAFILE'                  17                         10                ORA-00942



Una diferencia es la de 'CDB\_USERS'. Desde la raíz, 'C##OPS\_RO' consulta información de distintos contenedores, pero, desde la PDB, su visión queda limitada al contenedor actual.

Evidencia: '20261203T185748Z\_04-tres-miradas.script.log'



10: Fueron unas 5.367 lecturas por recorrido (las 53.671 lecturas lógicas totales entre los 10 recorridos completos), y un DB time de 0,54s. El DB time incluye el tiempo de CPU, de modo que , si el DB CPU fue 0,50s, resulta que el 92,6% del DB time correspondió a CPU (se obtiene al dividir el DB CPU entre el DB time), lo que a su vez significa que la carga tuvo relativamente poco tiempo dedicado a esperas, y bastante al procesamiento CPU.
Evidencia: '20261203T185901Z\_04-deltas.script.log'



11: El espacio asignado, 10 MB, el libre, 3,9 MB, y el máximo, 40 MB. La mejor medida es el porcentaje del espacio utilizado respecto al máximo posible; el espacio libre dentro del asignado puede ser reducido sin problemas, ya que el tablespace puede crecer hasta el máximo, y existen posibles umbrales de aviso que se pueden configurar.

Evidencia: '20261203T190030Z\_05-almacenamiento.script.log'.



12: Quien insertó fue 'Sys', pero quien debía consumir la cuota era 'CARGA\_HIST'; el primer error se produjo porque el propietario no tenía cuota. Ampliar el tablespace no habría solucionado el segundo error, ya que la limitación no era el espacio disponible en el tablescpace, sino la cuotaa de 'CARGA\_HIST'.

Evidencia: '20261203T190030Z\_05-almacenamiento.script.log'.



13: Unos 14 segundos, desde el inicio registrado por la aplicación tras la hora exacta de suspensión (20:00:38) a las 20:00:39, hasta las 20:00:53. El alert log dejó evidencia de la suspensión y la reanudación: 'statement in resumable session 'carga-historico' was suspended due to...' y 'statement in resumable session 'carga-historico' was resumed', respectivamente.

Evidencia: '20261203T190038Z\_05-resumable.script.log'.



14: Antes del DELETE, eran 20.000 filas, 2.944 bloques y 23 MB de espacio consumido; después del DELETE, 2.000 filas, 2.944 bloques y 23 MB; después del SHRINK, 2.000 filas, 304 bloques y 2,4 MB. El DELETE elimina las filas, pero no reduce el tamaño del segmento ni baja la High Water MArk, de modo que los bloques siguen asignados al segmento pese a estar parcialmente vacíos.

Evidencia: '20261203T190219Z\_05-hwm-shrink.script.log'.



15: Para el perfil 'DEFAULT', los FAILED\_LOGIN\_ATTEMPTS fueron 10, el INACTIVE\_ACCOUNT\_TIME fueron 365 días, el PASSWORD\_GRACE\_TIME fueron 7 días, el PASSWORD\_LIFE\_TIME fueron 180 días, el PASSWORD\_LOCK\_TIME fue un día, el PASSWORD\_REUSE\_MAX era UNLIMITED, el PASSWORD\_REUSE\_TIME era UNLIMITED, el PASSWORD\_ROLLOVER\_TIME era 0, y el PASSWORD\_VERIFY\_FUNCTION era NULL. Dos límites podrían ser, por una parte, FAILED\_LOGIN\_ATTEMPTS = 3, limitando así los intentos consecutivos de acceso (dificultando así ataques por fuerza bruta), y, por otra parte, INACTIVE\_ACCOUNT\_TIME = 90, permitiendo bloquear cuentas que llevan 90 días sin usarse, reduciendo los riesgos que pudieran derivarse de cuentas abandonadas.

Evidencia: '20261203T190736Z\_06-gobierno-acceso.script.log'



16: Por el privilegio heredado ('SELECT ANY TABLE ON SCHEMA ADMIN\_ACADEMIA') mediante la jerarquía de roles vigente. Al cambiar el nombre del alumno, obtuvo 'ORA-41900: missing UPDATE privilege', ya que su permiso de actualización estaba limitado a la columna 'ESTADO'.

Evidencia: '20261203T191158Z\_06-probar-acceso.script.log'.



17: Se invalidaron 'V\_CONTACTO\_LAB6', 'V\_ACTIVOS\_LAB6' y 'F\_TOTAL\_ACTIVOS\_LAB6'. Los resultados son acumulativos, y V\_CONTACTO\_LAB6 ya estaba invalidada cuando se modificó 'nombres'. Además, añadir una columna que ningún objeto dependiente utiliza no requiere invalidar los objetos. Al modificar 'email\_institucional', se invalidó la vista que usaba esa columna, y al modificar nombres, se invalidó V\_ACTIVOS\_LAB6 y, en cascada, la función que dependía de ella.

Evidencia: '20261203T191352Z\_07-objetos.script.log'.



18: Según los datos, duplicar la SGA no aporta mejora, ya que tanto el factor de DB time como las lecturas físicas estimadas permanecen iguales, y, para la PGA, el menor tamaño evaluado sin sobreasignaciones serían 384 MB; los tamaños inferiores sí presentan sobreasignaciones.

Evidencia: '20261203T191443Z\_07-memoria.spool.log'.



19: 247 lecturas lógicas. La línea es la siguiente: 'FETCH #125542541266616:c=2835,e=1874,p=0,cr=247,cu=0,mis=0,r=1,dep=0,og=1,plh=3163684005,tim=8592648877'

Evidencia: '20261203T191504Z\_07-adr-trazas.script.log'.



20: Para el incidente INC-601:

* Evidencia clave: 'enq: TX - row lock contention', bloqueador 220, víctima 223.
* Intervención: "ALTER SYSTEM KILL SESSION '220,37552' IMMEDIATE".
* Validación: Desparición del bloqueo y fila 101 en 'ACTIVO'.

Para el incidente INC-602:

* Evidencia clave: 'ORA-12514', servicio 'academia\_app' detenido.
* Intervención: Reutilización de '03-servicio.sql'.
* Validación: Listener en 'READY' y conexión efectiva.

Para el incidente INC-603:

* Evidencia clave: 'ORA-28000', cuenta 'APP\_ACADEMIA' en 'LOCKED'.
* Intervención: 'ALTER USER APP\_ACADEMIA ACCOUNT UNLOCK'.
* Validación: Cuente 'OPEN', conexión y actualización autorizada.

Evidencias: '20261203T193554Z\_08-inc601-intervencion.script.log' para INC-601, '20261203T192214Z\_08-inc602-intervencion.script.log' para INC-602 y '20261203T192706Z\_08-inc603-intervencion.script.log' para INC-603.

