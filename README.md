# Anticipando la Crecida: seguimiento de lluvia en el barrio Don Juan (Laferrere)

Registro comunitario de precipitación en el barrio Don Juan (Laferrere, cuenca Matanza-Riachuelo), junto con la
estación Ezeiza Aero del Servicio Meteorológico Nacional (SMN).

> **Estado:** en construcción. Este repositorio es un seguimiento de lluvia hecho con la comunidad; no es un sistema
oficial de alerta

## Tablero

📊 [Ver el tablero en Looker Studio](https://datastudio.google.com/reporting/417a5bde-b5bc-4c43-b5b7-b65bb373ac22)

Muestra en un mapa la lluvia reportada por cada punto de medición. Se actualiza a medida que se cargan nuevos registros.

## Contexto

*Anticipando la Crecida* es un proyecto de extensión orientado a la alerta temprana de inundaciones en la cuenca 
Matanza-Riachuelo. Este repositorio documenta el trabajo de seguimiento de lluvia en el barrio Don Juan, donde 
vecinas y vecinos miden con pluviómetros y comparten sus lecturas. La idea es que, con el tiempo, esa serie de 
datos permita relacionar cuánto llueve con lo que ocurre en el barrio.

## Datos

**Variable:** precipitación acumulada en 24 horas, en milímetros (mm).

**Fuentes:**
- Pluviómetros comunitarios del barrio y zonas cercanas.
- Estación Ezeiza Aero (SMN), como referencia.

**Convenciones:**
- Las lecturas se hacen a las 9 am (hora local), igual que el dato diario del SMN.
- Cada fila se rotula con el **día de lectura**; el valor corresponde a las 24 horas anteriores a esa hora.
- `0` significa que se midió y no llovió. Un día sin lectura se marca como *Sin registro* y no se toma como cero.
- Cada registro tiene un estado: *Numérico*, *Numérico con aproximación*, *Cualitativo* o *Sin registro*.


## Contexto climático de referencia: Ezeiza Aero

Como referencia climática se usan dos figuras de la estación Ezeiza Aero (SMN).

**Valores climatológicos medios 1991-2020:** precipitación mensual y temperaturas máxima y mínima medias.

![Climograma de Ezeiza Aero 1991-2020](figuras/climograma_ezeiza_1991-2020.png)

**Precipitaciones extremas 1961-2025:** máxima mensual y máxima diaria registradas en cada mes.

![Precipitaciones extremas en Ezeiza Aero](figuras/precipitaciones_extremas_ezeiza_1961-2025.png)

*Fuente: Servicio Meteorológico Nacional (SMN).*

## Privacidad

La tabla de registro con las lecturas se mantiene de forma privada; el repositorio muestra el tablero y 
los resultados. Las ubicaciones son aproximadas y no corresponden a domicilios. No se publican nombres 
ni datos personales de quienes aportan las lecturas.

## Estructura del repositorio (prevista)

```
anticipando-crecida/
├── README.md
├── figuras/      # climograma y precipitaciones extremas de Ezeiza
├── scripts/      # análisis
└── resultados/   # 
```

## Próximos pasos

Registrar anegamientos junto con la lluvia para, más adelante, estudiar umbrales propios del barrio.

## Autoría

Juan Ignacio Balladares, estudiante de la Licenciatura en Ciencias de la Atmósfera (UBA), en el marco del proyecto *Anticipando la Crecida*.
