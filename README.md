# NovaRetail Consumer Analysis

## 📌 Proyecto
Este proyecto forma parte del análisis exploratorio de datos para **NovaRetail+**, con el objetivo de identificar y comprender los principales drivers de comportamiento de los clientes.

## 🎯 Objetivos
- Explorar relaciones entre métricas clave (compras, ingresos, visitas, publicidad).
- Evaluar correlaciones con métodos estadísticos (Pearson, Spearman, punto-biserial, V de Cramér).
- Identificar patrones y segmentaciones relevantes para el comportamiento del consumidor.

## 📊 Hallazgos principales
1. **Compras mensuales vs Ingreso anual**  
   - Correlación Pearson y Spearman ≈ 0.97  
   - Relación muy fuerte y consistente.  
   - No podemos afirmar causalidad directa.  
   - Implicación: investigar factores externos que influyan en las compras.

2. **Visitas mensuales vs Publicidad dirigida**  
   - Correlación Pearson ≈ 0.58, Spearman ≈ 0.56  
   - Relación positiva moderada, con variabilidad.  
   - No podemos afirmar que más gasto siempre genere más visitas.  
   - Implicación: explorar otros factores que afectan las visitas.

3. **Variables binarias (abandono, premium)**  
   - Correlaciones punto-biserial cercanas a 0 y no significativas.  
   - No muestran relación directa con métricas económicas.

4. **Región vs Tipo de dispositivo**  
   - V de Cramér ≈ 0.012 → asociación prácticamente nula.  
   - No existe dependencia entre región y dispositivo.

## ⚠️ Limitaciones
- La correlación no implica causalidad.  
- El análisis se realizó sobre datos agregados, sin segmentaciones profundas.  
- Factores externos (satisfacción, promociones, estacionalidad) no fueron incluidos.

## 🔜 Próximos pasos
- Segmentar análisis por región, tipo de dispositivo y nivel de ingreso.  .   
- Documentar hallazgos con visualizaciones adicionales.

## 🛠️ Tecnologías utilizadas
- Python (pandas, numpy, scipy, matplotlib, seaborn)  
- Jupyter Notebook  
- GitHub para control de versiones y documentación

---
