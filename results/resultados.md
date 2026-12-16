# Resultados

## Métricas principales

| Métrica | Valor |
|---|---:|
| Registros transaccionales mensuales | 13M+ |
| F1 (movimiento del portafolio) | 0.84 |
| Balanced accuracy | 73.6 % |
| Desbalance de clases | 95 % (clase "Mantiene") |
| Validación | Temporal (pasado → futuro) |

## Diseño de evaluación

- **Validación temporal:** el modelo se entrena con meses anteriores y se evalúa en meses posteriores; una partición aleatoria inflaría las métricas por fuga temporal entre registros del mismo cliente.
- **Targets sin saltos:** solo se etiquetan clientes con mes siguiente consecutivo.
- **Sin fuga de columnas futuras:** las variables `*_ult1_t1`, `num_productos_t1` y derivadas se usan únicamente para construir el target y están excluidas de `X` (ver `docs/diccionario_columnas_importantes.md`).
- **Métricas honestas bajo desbalance:** con 95 % de una clase, la exactitud cruda no informa; se reportan F1 y balanced accuracy.
