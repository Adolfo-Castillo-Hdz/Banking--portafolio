# Diccionario de columnas importantes del parquet de modelado

| Columna o patrón | Tipo | Uso en el proyecto | Descripción | ¿Entra a X? |
|---|---|---|---|---|
| `ncodpers` | Identificador | Agrupación temporal | Identificador único del cliente. Se usa para ordenar observaciones y construir secuencias por cliente. | No |
| `fecha_dato` | Fecha | Orden temporal | Mes de observación del registro. Define el tiempo `t`. | No directamente |
| `fecha_prev` | Fecha auxiliar | Validación temporal | Fecha del registro anterior del cliente. Permite verificar si existe mes anterior consecutivo. | No |
| `fecha_t1` | Fecha auxiliar futura | Construcción de target | Fecha del siguiente registro del cliente. Permite verificar si existe mes siguiente consecutivo. | No |
| `es_mes_prev_consecutivo` | Binaria auxiliar | Control de calidad | Indica si el registro anterior corresponde realmente al mes previo. | No |
| `es_mes_consecutivo` | Binaria auxiliar futura | Control de calidad del target | Indica si `fecha_t1` corresponde al mes siguiente. Evita construir targets con saltos temporales. | No |
| `age` | Numérica | Feature básica | Edad del cliente en el mes `t`. | Sí |
| `antiguedad` | Numérica | Feature básica | Antigüedad del cliente en el banco. | Sí |
| `cod_prov` | Categórica/código | Imputación | Código de provincia. Se usa para imputar `renta` por mediana provincial. | No en la primera versión |
| `segmento` | Categórica | Feature básica | Segmento comercial del cliente. | Sí, codificada |
| `ind_actividad_cliente` | Binaria | Feature básica | Indica si el cliente está activo. | Sí |
| `renta` | Numérica original | Auditoría / imputación | Renta original reportada en la base. Puede tener valores faltantes. | No |
| `renta_missing` | Binaria | Feature básica | Vale `1` si `renta` venía faltante originalmente y `0` si estaba observada. | Sí |
| `renta_imputada` | Numérica procesada | Preprocesamiento | Renta rellenada con la mediana de `cod_prov`; si no existe mediana provincial, usa mediana global. | No directamente |
| `renta_log` | Numérica transformada | Feature básica | Transformación `log1p` de `renta_imputada` para reducir asimetría y escala. | Sí |
| `ind_*`, `sexo`, `tiprel_1mes`, `indresi`, `indext`, `canal_entrada`, `indfall` | Categóricas/binarias originales | Variables candidatas | Variables demográficas, relación bancaria, residencia, canal y estado. Algunas pueden incorporarse después con codificación. | Opcional |
| `*_ult1` | Productos actuales | Feature de portafolio | Columnas binarias de productos activos en el mes `t`. Ejemplo: `ind_cco_fin_ult1`. | Sí |
| `num_productos_t` | Numérica derivada | Construcción de target | Número total de productos activos en el mes actual `t`. | No directamente |
| `num_productos` | Numérica derivada | Feature temporal básica | Copia modelable de `num_productos_t`. Representa el tamaño actual del portafolio. | Sí |
| `num_productos_prev` | Numérica derivada | Feature temporal básica | Número de productos en el mes anterior consecutivo. Si no hay mes previo válido, se iguala a `num_productos`. | Sí |
| `delta_prev` | Numérica derivada | Feature temporal básica | Cambio reciente del portafolio: `num_productos - num_productos_prev`. | Sí |
| `*_ult1_t1` | Productos futuros auxiliares | Construcción de target | Estado de cada producto en el mes siguiente `t+1`. Se usa solo para crear el target multilabel. | No |
| `num_productos_t1` | Numérica futura | Construcción de target | Número total de productos en el mes siguiente `t+1`. | No |
| `delta_productos` | Target auxiliar | Construcción de clase | Diferencia `num_productos_t1 - num_productos_t`. Define si reduce, mantiene o aumenta. | No |
| `target_movimiento` | Target principal | Salida 1 del modelo | Clase de evolución del portafolio: `0 = Reduce`, `1 = Mantiene`, `2 = Aumenta`. | No, es `y_class` |
| `new_*_ult1` | Target multilabel | Salida 2 del modelo | Indica si cada producto fue adquirido en `t+1`: `1` si no existía en `t` y aparece en `t+1`. | No, es `y_multilabel` |
| `feature_cols_basic` | Lista auxiliar | Selección de variables | Lista de features temporales básicas antes de agregar productos actuales. | No es columna |
| `feature_cols_model` | Lista auxiliar | Entrada del modelo | Lista de columnas permitidas para construir `X`: features básicas más productos actuales. | No es columna |
| `future_or_target_cols` | Lista auxiliar | Prevención de fuga | Lista de columnas futuras o targets que no deben entrar al entrenamiento como variables predictoras. | No es columna |

## Variables recomendadas para la primera red neuronal

| Grupo | Columnas |
|---|---|
| Temporales básicas | `num_productos`, `num_productos_prev`, `delta_prev` |
| Cliente | `age`, `antiguedad`, `segmento`, `ind_actividad_cliente` |
| Renta | `renta_log`, `renta_missing` |
| Portafolio actual | Todas las columnas de productos `*_ult1` |

## Columnas que no deben entrar a las features

| Grupo | Columnas |
|---|---|
| Futuro | `fecha_t1`, `num_productos_t1`, `*_ult1_t1` |
| Targets | `target_movimiento`, `new_*_ult1`, `delta_productos` |
| Auxiliares de validación | `es_mes_consecutivo`, `es_mes_prev_consecutivo` |
| Identificadores | `ncodpers`, `fecha_dato`, `fecha_prev` |
