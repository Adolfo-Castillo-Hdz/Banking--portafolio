# Banking--portafolio

Predicción de la **evolución del portafolio de productos de clientes bancarios** con deep learning: una red multitarea (MLP + CNN) entrenada sobre **más de 13 millones de registros transaccionales mensuales** que anticipa si un cliente reducirá, mantendrá o aumentará su portafolio el mes siguiente, y qué productos nuevos adquirirá.

**Autor:** Adolfo Ángel Castillo Hernández — Licenciatura en Física, UNAM.

## Resultado principal

Con **validación temporal** (entrenar en meses pasados, evaluar en meses futuros, como ocurriría en producción) y un desbalance de clases del **95 %**, el modelo alcanzó **F1 de 0.84** y **balanced accuracy de 73.6 %** en la tarea de movimiento del portafolio.

## Problema

Cada registro es un cliente en un mes `t`, con su perfil (edad, antigüedad, segmento, renta imputada, actividad) y su portafolio actual de productos (`ind_*_ult1`). El modelo predice dos salidas simultáneas para `t+1`:

1. **Movimiento del portafolio** (`target_movimiento`): `0 = Reduce`, `1 = Mantiene`, `2 = Aumenta`.
2. **Adquisiciones nuevas** (`new_*_ult1`): salida multilabel, un indicador por producto que el cliente no tenía en `t` y aparece en `t+1`.

La construcción del target exige mes siguiente consecutivo (`es_mes_consecutivo`), para no etiquetar con saltos temporales, y las columnas futuras están explícitamente excluidas de `X` para evitar fuga de información. El detalle completo de columnas está en `docs/diccionario_columnas_importantes.md`.

## Método

- **Ingeniería de variables temporales:** tamaño del portafolio actual y previo, cambio reciente (`delta_prev`), renta imputada por mediana provincial con indicador de faltante y transformación `log1p`.
- **Arquitectura multitarea MLP + CNN:** tronco compartido con dos cabezas (clasificación de movimiento y multilabel de adquisiciones), en Python/SQL con TensorFlow/Keras.
- **Validación temporal:** partición por fecha, no aleatoria, para medir desempeño realista bajo deriva temporal.
- **Desbalance 95 %:** la clase "Mantiene" domina; por eso se reporta balanced accuracy además de F1, y no exactitud cruda.
- **Tablero Power BI** para explorar resultados por segmento y producto (fuera del repo).

## Estructura

```text
.
├── README.md
├── requirements.txt
├── docs/
│   ├── diccionario_columnas_importantes.md
│   └── diccionario_columnas_importantes.csv
├── notebooks/
│   ├── EvolucionPortafolioClientesBancarios.ipynb   # flujo completo
│   └── ProyectoDeepLearning.ipynb                   # modelado
├── results/
│   └── resultados.md
└── src/
    └── evolucionportafolioclientesbancarios.py      # script de entrenamiento
```

## Datos

Los datos crudos (13M+ registros) **no se incluyen** en el repositorio por tamaño y por tratarse de información bancaria de clientes. `docs/` describe cada columna y su rol (feature, target o auxiliar excluida) para reproducir el flujo con una fuente equivalente.

## Instalación

```bash
pip install -r requirements.txt
```

Stack: Python, TensorFlow/Keras, scikit-learn, NumPy, pandas, SQL.

## Licencia

MIT. Ver `LICENSE`.
