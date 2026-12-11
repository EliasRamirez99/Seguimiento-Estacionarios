# Registro de cambios — Parte Equipos Estacionarios OPS

Formato: fecha · descripción del cambio / carga de datos.

## 2026-11-25

- Versión inicial del sistema puesta bajo control de versiones (GitHub).
- Lista base de 977 equipos estacionarios (17 tareas; martillos hidráulicos clasificados
  desde percutores).
- Cronograma de cargas por día (Lun Zapato · Mar Chulengo · Mié Motosoldadora y
  Motocompresores · Jue resto · Vie Generadores), vigente desde el 25/11/2026.
- App con: filtros (buscar, día de carga, estado de registro, tarea, propietario,
  estado operativo, **obra**, familia), edición por equipo con fecha de última
  actualización, botón "Sin cambios", informe PDF en hoja vertical con branding OPS,
  y estadísticas (incluida **estadística por obra**).
- Tabla ordenada: Seguimiento · Código · Ubicación · Estado · Tarea · Marca y Modelo · Propietario.
- Campo **Obra** estandarizado (desplegable) en la edición, en lugar de texto libre.
- Datos de prueba de revisiones borrados; se comienza a operar el 26/11/2026.
- `sync_api.py` listo para sincronizar desde la API de OPS cuando el endpoint v3 vuelva a responder.

## 2026-11-26

- Inicio del cronograma movido al **jueves 26/11/2026** (se empieza a cargar ese día).
  Hasta esa fecha todo figura como "Programado".

## 2026-12-10

- **Panel interactivo de estado operativo** arriba de los filtros: un botón por estado
  con la cantidad de equipos; al tocarlo filtra la lista (se pueden marcar varios a la vez)
  y refleja el resto de los filtros activos (p. ej. obra 353 + Disponible).
- **Gráficos de estadísticas interactivos**: ahora reflejan los filtros seleccionados
  (no toda la flota).
- **Historial de movimientos por equipo**: cada registro/cambio queda guardado con fecha,
  usuario, estado, obra y observación. Se ve en la ventana "Actualizar". No se pierde lo anterior.
- **Eliminar equipos del listado** (repetidos o de más): opción discreta en "Actualizar";
  queda el registro de la eliminación (quién, cuándo, motivo) y se puede restaurar
  (filtro "Eliminados"). Los eliminados no cuentan en KPIs ni informes.
- **Exportación a Excel** (botón 📊 Excel): descarga la lista **según los filtros aplicados**,
  con colores, encabezados con autofiltro y 2ª hoja de estadísticas. El CSV del informe se mantiene.
- Campo **Obra / Ubicación** en la edición es un combo: se elige de la lista o se escribe
  una nueva (ej. "Base 11"); al guardarse queda disponible para todos.
- **Orden de filtros** actualizado: Buscar equipo · Obra · Familia · Tarea · Propietario ·
  Día de carga · Estado de registro.
- **Alta de 42 equipos estacionarios de tarea ELEVADOR** (familia EQUIPOS ESTACIONARIOS,
  propietario OPS SRL), tomados de la gestión OPS. Caen en el grupo del Jueves ("el resto").
  Flota: 977 → 1019 equipos. Los datos/registros ya cargados no se tocaron (alta al final del listado).
- **Informe de Presentación** (botón 🎞 Presentación dentro de "Informe"): PDF con **una hoja
  por Familia · Tarea**, con el **estado operativo en grande** (tarjetas de color con la cantidad
  por estado) arriba y la **distribución por obra** (con cantidades y barras) abajo. Branding OPS.
  Respeta el grupo/día seleccionado (con "Sábado · Todos" cubre toda la flota).
- **Configuración (⚙ arriba a la derecha)**: permite elegir con casilleros qué **Familias** y
  **Tareas** se muestran. Todo tildado por defecto. Lo que se destilde **se oculta en todo el
  programa**: listado, filtros, KPIs, estado operativo, cronograma, estadísticas e informes
  (PDF, Presentación y Excel). La preferencia se guarda por navegador y no borra datos ni equipos
  (al volver a tildar, reaparecen).
- **Fix Configuración**: lo que se oculta **sigue apareciendo en el panel de Configuración**
  (destildado) para poder volver a mostrarlo — antes desaparecía y no se podía recuperar.
  Se agregó un aviso "Vista parcial activa" con botón **Ver todas** en la pantalla principal,
  un botón **↺ Ver todas** dentro del panel, y un resguardo que impide ocultar absolutamente todo.

<!-- Agregar aquí cada nueva carga de datos o modificación, con su fecha. -->
