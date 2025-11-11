# CONVENCIONES_GDA – Nomenclatura y modularización (Jython Maximo)

## Estructura de carpetas
```
maximo-scripts/
 ├─ scripts/        # Automation Scripts
 ├─ lib/            # Librerías reutilizables
 └─ plantillas/     # Estándares y guías
```

## Nombres
- Scripts: `GDA_*`, `GDA_CRON_*`, `API_*`/`ME_*`, `GDA_MIG_*`
- Librerías: `LIB_*` (LIB_LOGGER, LIB_UTILS, ...)
- Variables: `mbo`, `mboset`/`rel`, `mboHijo`, `i`
- Helpers: prefijos `procesar_`, `crear_`, `buscar_`, `validar_`

## Modularización
- Punto de entrada: `ejecutar(mbo)` o `cronAction()`
- Helpers por responsabilidad (procesarGrupo, crearRegistro, etc.)

## Logging (siempre maximo.gda)
```python
if LOGGER.isInfoEnabled():  LOGGER.info("...")
if LOGGER.isDebugEnabled(): LOGGER.debug("...")
if LOGGER.isErrorEnabled(): LOGGER.error("...")
```

## Errores
```python
except Throwable, e:
    if LOGGER.isErrorEnabled(): LOGGER.error("Error: " + unicode(e))
    raise
```

## JSON (si aplica)
```python
from org.json.simple import JSONArray, JSONObject
```