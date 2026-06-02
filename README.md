# Modelo de probabilidad de recompra — Online Retail II

**Trabajo Final del Módulo de Machine Learning** | Master en Data Science

Modelo que estima, para cada cliente, la probabilidad de que vuelva a comprar
en los próximos 6 meses. Permite diferenciar acciones comerciales: **fidelización**
para los clientes más propensos a recomprar y **retención** para los menos.

## 📊 Resultados

- **Modelo final:** XGBoost optimizado con Optuna (TPE bayesiano, 50 trials)
- **AUC-ROC en test:** ~0.81 (AUC-CV ~0.82)
- **Average Precision:** ~0.84
- **Validación de la segmentación:** la tasa real de recompra escala
  monotónicamente desde ~10% (Dormidos) hasta ~90% (VIP).

### Top 5 drivers (SHAP)
1. **Recencia** — días desde la última compra (dominante)
2. **Frecuencia + nº de meses activos** — historia transaccional
3. **Revenue total** (log) — clientes de alto gasto
4. **Devoluciones** — efecto positivo moderado (proxy de actividad)
5. **Antigüedad (tenure)** — clientes de larga data

## 🗂️ Estructura del repositorio

```
.
├── modelo_recompra_online_retail.ipynb        # Notebook principal (EDA + modelo + SHAP)
├── modelo_recompra_comparativo_ventanas.ipynb # Notebook complementario: comparación 21m+3m vs 18m+6m vs 12m+12m
├── modelo_recompra_presentacion.pptx          # Presentación final (5 slides)
├── ejercicio práctico ML.pdf                  # Enunciado del trabajo
├── online_retail_II.xlsx                      # Dataset original
├── online_retail.pkl                          # Pickle cacheado del dataset (más rápido de cargar)
└── README.md
```

## 🚀 Cómo reproducir

### Requisitos
- Python 3.11+
- Paquetes:

```bash
pip install pandas numpy scikit-learn xgboost shap optuna matplotlib seaborn \
            jupyter nbconvert openpyxl python-pptx
```

### Pasos

1. **Verificar que `online_retail.pkl` existe** (o se generará automáticamente
   desde `online_retail_II.xlsx` la primera vez que se corre el notebook).

2. **Ejecutar el notebook principal:**

   ```bash
   jupyter notebook modelo_recompra_online_retail.ipynb
   ```

   o de forma headless:

   ```bash
   jupyter nbconvert --to notebook --execute modelo_recompra_online_retail.ipynb
   ```

3. **(Opcional) Comparar ventanas temporales:**

   ```bash
   jupyter nbconvert --to notebook --execute modelo_recompra_comparativo_ventanas.ipynb
   ```

## 📐 Metodología

### Definición del problema
- **Tipo:** clasificación binaria supervisada
- **Variable objetivo:** ¿el cliente compra al menos una vez en los próximos 6 meses?
- **Universo:** clientes con `Customer ID` y al menos una compra antes del cutoff
- **Cutoff:** `2011-06-01` → 18 meses de features + 6 meses de target

### Limpieza
- Drop nulos en `CustomerID` (~22.8% del dataset)
- Drop duplicados exactos
- Filtrar `Price ≤ 0` (ajustes contables)
- Mantener facturas tipo cancelación (prefijo `C`) para construir features de devolución

### Feature engineering (18 features)
| Familia | Features |
|---|---|
| RFM clásico | `recency_days`, `frequency`, `total_revenue_log` |
| Comportamiento de compra | `avg_order_value_log`, `avg_basket_size_log`, `n_unique_products`, `products_per_order`, `avg_unit_price`, `std_unit_price`, `total_quantity_log`, `n_lines_log` |
| Devoluciones | `n_returns`, `returned_amount_log`, `return_rate` |
| Tenure / estabilidad | `tenure_days`, `n_active_months`, `avg_days_between_orders` |
| País | `is_uk` |

### Modelos comparados
- **Logistic Regression** (baseline lineal)
- **Random Forest** (bagging de árboles)
- **XGBoost** (boosting de árboles) ← **modelo final**

### Optimización de hiperparámetros
Dos técnicas en paralelo, se elige el ganador:
- **RandomizedSearchCV** (25 iteraciones, 5-fold CV)
- **Optuna TPE bayesiano** (50 trials, 5-fold CV)

### Explicabilidad
SHAP TreeExplainer aplicado al modelo final:
- Importancia global (mean |SHAP|)
- Beeswarm plot (valor de feature ↔ impacto)
- Waterfall plots de clientes individuales

### Segmentación accionable
Discretización del score en cuartiles → 4 segmentos:
**Dormidos | En riesgo | Estables | VIP**, cada uno con su acción comercial.

## 📈 Notebook comparativo de ventanas

En el notebook `modelo_recompra_comparativo_ventanas.ipynb` se prueban 3
configuraciones de ventana temporal para entender el trade-off entre
estacionalidad, accionabilidad y AUC:

| Config | Features | Target | AUC test | % positivos |
|---|---|---|---|---|
| A (21m+3m) | 21m | 3m | 0.79 | 43% |
| **B (18m+6m)** ← elegida | 18m | 6m | **0.81** | 52% |
| C (12m+12m) | 12m | 12m | 0.79 | 64% |

Los drivers principales son consistentes en las 3 ventanas → señal robusta.

## ✍️ Autor

Juan Taraciuk · Master en Data Science · 2026

---

*Dataset: [Online Retail II — UCI ML Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii)*
