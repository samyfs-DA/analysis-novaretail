# **NovaRetail+**

NovaRetail+ es una plataforma de comercio electrónico en Latinoamérica con millones de usuarios.

## **Explorando factores de comportamiento en NovaRetail+**

<img width="48" height="48" src="https://img.icons8.com/clouds/100/python.png" alt="python"/> <img width="42" height="42" src="https://img.icons8.com/color/48/pandas.png" alt="pandas"/> <img width="42" height="42" src="https://img.icons8.com/color/48/numpy.png" alt="numpy"/> <img width="42" height="42" src="https://img.icons8.com/color/48/matplotlib.png" alt="matplotlib"/> <img width="42" height="42" src="https://raw.githubusercontent.com/gilbarbara/logos/refs/heads/main/logos/seaborn-icon.svg"/>

Para el cierre de este año 2024, el equipo de Crecimiento y Retención busca entender:

¿Qué factores del comportamiento del cliente están más fuertemente asociados con el ingreso anual generado?

Para ello, harás un análisis correlacional completo sobre un nuevo dataset en español.

## **Objetivo**

Construir un análisis correlacional estructurado que combine variables de comportamiento del cliente, segmentación y valor económico para usuarios de NovaRetail+ durante 2024.

El objetivo es generar un reporte de análisis de correlación claro, responsable y accionable, que permita entender qué comportamientos del cliente están más fuertemente asociados con el ingreso generado, sin caer en interpretaciones causales incorrectas.

### **Flujo general del proyecto**

Paso |	Acción	| Resultado 
----|----|----|
1 |	Cargar y explorar el dataset |	Entender estructura, columnas, tipos y métricas clave
2	| Preparar datos y documentar supuestos |	Datos sin errores y listos para el reporte. <br> Definir variables relevantes y reglas del análisis.
3 |	Visualizar relaciones iniciales |	Heatmap para patrones globales y Scatterplots
4 |	Calcular correlaciones adecuadas	| Pearson/Spearman <br> Punto biserial <br> V de Cramér
5 |	Interpretar resultados |	Evidencia → interpretación responsable → implicación
6 |	Limitaciones y próximos pasos |	Qué no se puede concluir + qué harías después

### **Detalles Clave**

- Tabla principal: dataset de comportamiento de clientes `('/analysis-novaretail/novaretail_comportamiento_clientes_2024.csv')`.
  - Métrica foco: ingresos_mensuales (valor generado por cada cliente).
  - Naturaleza del análisis: correlacional y exploratorio, no causal.
  - Tipos de relaciones analizadas:
  - Numéricas (lineales y monotónicas)
  - Binarias vs. numéricas
  - Categóricas
- Resultado final: un reporte de análisis de correlación que combine:
  - Evidencia visual
  - Evidencia numérica
  - Interpretación responsable
  - Implicaciones de negocio

## **✅ Hallazgos**

### **Hallazgo 1 - Ingreso anual y Visitas mes**

**Evidencia visual:**<br>
<img width="320" alt="image" src="https://github.com/user-attachments/assets/4cce27fb-12a7-455c-a229-50bf117d8e21" />

**Evidencia numérica**<br>
Pearson: 0.337

**Interpretación**<br>
Las visitas al mes tienden a impactar el ingreso anual, sin embargo, no se puede determinar colinealidad dado que la relación que se observa es moderada.

**No podemos afirmar**<br>
Que aumentar visitas cause directamente más ingreso anual

**Implicación de negocio**<br>
Explorar estrategias con el fin de aumentar las visitas y ver la tendencia si se aumentan las compras; se debe evaluar si hay clientes nuevos con membresía que sean los que más visitas generan y aumentan sus compras.

### **Hallazgo 2 — Ingreso anual y miembro premium**

**Evidencia numérica:**<br>
Punto-biserial: 0.0931 (positiva, débil)

**Interpretación**<br>
La asociación es débil, no hay relación entre miembros premium e ingresos anuales.

**No podemos afirmar**<br>
Que los miembros premium realmente sean los que logren los ingresos anuales más altos.

**Implicación de negocio**<br>
La membresía no debe usarse como criterio único de segmentación, conviene analizar a detalle si los miembros premium son los que generan los ingresos anuales altos.

## **Limitaciones y próximos pasos**

**🛑 Limitaciones**

* Correlación ≠ causalidad
* Variables no controladas (clientes nuevos, membresías adquiridas, el abandono del cliente)
* Efectos de segmentación no explorados.

**⏩ Próximos pasos**

* Probar segmentación adicional
* Análisis por cohortes.
* Segmentación por región y tipo de membresía.
* Segmentación de membresía y tipo de dispositivo que se utiliza.





