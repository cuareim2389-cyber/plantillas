# GDA_TEMP_CODIGO – Plantilla estándar de desarrollo Jython para IBM Maximo
Versión 2025 – Estándar IMAX / GDA

## 1. Objetivo
Uniformar el estilo y buenas prácticas de todos los Automation Scripts Jython en IBM Maximo (7.6.1.2 y 9.x).

## 2. Reglas generales
- Código ASCII (sin línea de encoding ni triple comillas).
- Comentarios simples en español.
- Logger fijo: `maximo.gda`.
- Capturar `Throwable`, no `Exception`.
- Cerrar siempre los MboSets en `finally`.
- Sin `print` / `System.out`.
- `raise` limpio.

## 3. Imports base
```python
from psdi.server import MXServer
from psdi.mbo import MboConstants
from psdi.util.logging import MXLoggerFactory
from java.lang import Throwable
```

## 4. Esqueleto
```python
from psdi.server import MXServer
from psdi.mbo import MboConstants
from psdi.util.logging import MXLoggerFactory
from java.lang import Throwable

LOGGER = MXLoggerFactory.getLogger("maximo.gda")

def ejecutar(mbo):
    try:
        # Lógica principal
        pass
    except Throwable, e:
        if LOGGER.isErrorEnabled(): LOGGER.error("Error: " + unicode(e))
        raise
```

## 5. Cierre de MboSets
```python
rel = mbo.getMboSet("RELACION")
try:
    i = 0
    while i < rel.count():
        hijo = rel.getMbo(i)
        # ...
        i += 1
finally:
    rel.close()
```

## 6. Logging
```python
if LOGGER.isInfoEnabled():  LOGGER.info("Mensaje")
if LOGGER.isDebugEnabled(): LOGGER.debug("Detalle")
if LOGGER.isErrorEnabled(): LOGGER.error("Error")
```

## 7. Checklist
- Sin docstrings ni print
- Logger definido y usado
- MboSets cerrados
- try/except Throwable
- Comentarios en español
- Modular
- Probado en TEST