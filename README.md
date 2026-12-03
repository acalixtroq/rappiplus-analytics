# Análisis Integral de Rentabilidad, Retención y Experimentación A/B — RappiPlus

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/acalixtroq/rappiplus-analytics/blob/main/rappiplus_end_to_end_analysis.ipynb)  
🔗 **[Ver Dashboard Interactivo en Tableau Public](https://public.tableau.com/views/RappiPlus-AnlisisdeRentabilidadyrdenes/OverviewEjecutivo)**

## 🎯 Contexto y Objetivo del Proyecto
**RappiPlus**, plataforma de comercio electrónico multipaís en Latinoamérica, buscaba evaluar la rentabilidad real de su operación, detectar puntos de fuga en su embudo de compra, medir la recurrencia de sus usuarios y validar estadísticamente el impacto de una nueva interfaz de *checkout*.

El proyecto abarca el ciclo completo de análisis de datos: auditoría y limpieza en **Python**, modelado financiero, consultas analíticas en **PostgreSQL (SQL)**, pruebas de hipótesis (**A/B Testing**) y visualización ejecutiva en **Tableau**.

---

## 📂 Fuentes de Datos
* **`rappiplus_orders_raw.csv` (25,100 registros brutos → 24,590 limpios):** Transacciones de venta con fecha, país, dispositivo, canal de adquisición, producto, categoría, cantidad, precio y descuentos.
* **`rappiplus_catalog.csv`:** Maestro de productos con costos unitarios y proveedores.
* **`rappiplus_marketing_spend.csv` (1,620 registros):** Inversión publicitaria diaria por país, campaña y canal (`social`, `organic`, `paid_search`).
* **Base de Datos PostgreSQL (`events`, `users`, `user_activity`):** Registros de navegación de 7,796 usuarios únicos y actividad semanal por cohorte.
* **`experiment_checkout_ui.csv` (10,000 usuarios):** Resultados de experimento controlado entre la interfaz antigua (`control`) y la nueva (`tratamiento`).

---

## 🛠️ Metodología y Decisiones Técnicas
1. **Auditoría y Limpieza de Datos (`pandas`, `numpy`):**
   * Eliminación de duplicados, registros con montos no positivos y 10 pedidos anómalos con cantidades ilógicas (10,000 a 20,000 unidades por orden).
   * Estandarización de categorías (`Electronica` → `Electrónica`) e imputación de 101 valores nulos en el canal de marketing extrayendo el prefijo desde `id_campaña`.
   * Exportación de tablas depuradas (`orders_clean.csv`, `catalog_clean.csv`, `marketing_clean.csv`) para alimentación de BI.
2. **Análisis Financiero (P&L):** Cruce relacional de órdenes y catálogo para calcular costo de ventas, margen bruto y ganancia neta tras descontar el gasto total de marketing.
3. **Embudo de Conversión y Cohortes (`SQL` / `PostgreSQL`):**
   * Uso de CTEs y funciones de ventana (`LAG()`) con conteo de usuarios únicos (`COUNT(DISTINCT id_usuario)`) para medir la conversión etapa por etapa.
   * Construcción de cohortes mensuales (`DATE_TRUNC`) cruzando `users` y `user_activity` para medir la retención en las semanas 1, 2 y 3 posteriores al registro.
4. **Experimentación A/B (`statsmodels`):** Ejecución de un **Test Z para dos proporciones** ($\alpha = 0.05$) sobre la tasa de conversión binaria entre `control` (4,965 usuarios) y `tratamiento` (5,035 usuarios).
5. **Business Intelligence (`Tableau`):** Diseño de un tablero interactivo de dos niveles (*Overview Ejecutivo* y *Drill-through* con formato condicional tipo semáforo sobre la ganancia por orden).

---

## 📊 Hallazgos Clave (Insights)
* **Rentabilidad del Negocio:**
  * **Ingreso Total (Revenue):** `$9,491,675.14` | **Costo de Productos:** `$3,783,478.80`
  * **Ganancia Bruta:** `$5,708,196.34` (margen del **60.1%**)
  * **Inversión en Marketing:** `$2,871,843.53` (distribuida equitativamente entre *Social* `$976.8k`, *Organic* `$972.7k` y *Paid Search* `$922.4k`)
  * **Ganancia Neta Final:** **`$2,836,352.81`**
  * **Comportamiento de Compra:** Ticket promedio de **`$386.00`**, `1.51` unidades por orden y liderazgo de volumen en `Vacuum-Pro-Black` (`6,203` unidades).
* **Embudo de Conversión (SQL):** De `7,796` visitantes iniciales (`first_visit`), el **`80.04%`** (`6,240` usuarios) completa la compra (`purchase`). El mayor cuello de botella ocurre al pasar de `begin_checkout` (`7,208`) a `add_payment_info` (`6,250`), donde se pierde el **13.29%** de los usuarios activos en esa etapa.
* **Retención por Cohortes:** Las cohortes mensuales (enero–mayo 2025) muestran una retención estable entre el **40.1% y 44.0%** durante las primeras tres semanas posteriores al registro.
* **Resultado del Test A/B en Checkout:** El grupo `control` obtuvo una conversión del **15.69%** (779/4,965) frente al **16.29%** del `tratamiento` (820/5,035). Con un estadístico $Z = -0.8133$ y un **$p\text{-value} = 0.4161$** ($\alpha = 0.05$), **no se rechaza $H_0$**: la diferencia no es estadísticamente significativa.

---

## 💡 Recomendaciones de Negocio
1. **No desplegar la nueva UI de checkout de forma masiva:** Dado que el incremento observado (+0.60 pp) es atribuible al azar ($p = 0.4161$), se recomienda iterar sobre el diseño de la pasarela de pago antes de realizar un lanzamiento global.
2. **Optimizar el paso `begin_checkout` → `add_payment_info`:** Concentrar los esfuerzos de UX y medios de pago en esta transición, ya que representa la mayor fuga de usuarios del embudo.
3. **Monitoreo de márgenes negativos por descuento:** Utilizar la vista *Drill-through* del dashboard de Tableau para auditar órdenes con ganancia negativa y establecer topes de descuento en productos de alto costo unitario.

## 📊 Dashboard Interactivo

Haz clic en la imagen para explorar el dashboard interactivo completo en Tableau Public:

[![RappiPlus - Análisis de Rentabilidad y Órdenes](https://public.tableau.com/static/images/Ra/RappiPlus-AnlisisdeRentabilidadyrdenes/OverviewEjecutivo/1.png)](https://public.tableau.com/views/RappiPlus-AnlisisdeRentabilidadyrdenes/OverviewEjecutivo)

👉 **[Abrir Dashboard en Tableau Public](https://public.tableau.com/views/RappiPlus-AnlisisdeRentabilidadyrdenes/OverviewEjecutivo)**
