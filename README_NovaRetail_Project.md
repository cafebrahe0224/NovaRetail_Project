# NovaRetail+: drivers del comportamiento del cliente y su relación con el ingreso anual

Análisis correlacional exploratorio sobre 15,000 clientes de una plataforma de comercio electrónico en Latinoamérica (año 2024). El objetivo es identificar qué factores del comportamiento del cliente se asocian con el ingreso anual generado y traducir los resultados en recomendaciones de negocio, sin atribuir causalidad.

## Pregunta de negocio

> ¿Qué factores del comportamiento del cliente están más fuertemente asociados con el ingreso anual generado?

## Resumen de hallazgos

| # | Hallazgo | Evidencia clave |
|---|----------|-----------------|
| 1 | Las visitas se asocian con la **frecuencia** de compra, no con el valor de cada compra | Pearson 0.34 con el ingreso; 0.35 con las compras; -0.02 con el ticket. Clientes con ≤ 8 visitas: ingreso medio 24.3 y 56% compra; con > 12 visitas: 53.5 y 84% |
| 2 | Premium y satisfacción se asocian con un **mayor ticket por compra** | Ticket medio de 36.7 (premium) vs 29.4 (no premium); correlación punto-biserial 0.48. Satisfacción vs ticket: 0.32 |
| 3 | El gasto en publicidad dirigida es una **correlación engañosa** | Correlación con el ingreso de 0.20 que cae a ≈ 0.00 al controlar por visitas (el gasto sigue a la actividad del usuario, r = 0.58) |
| 4 | Premium se asocia con **menos abandono**, pero el abandono no se refleja en el ingreso 2024 | Abandono de 4.4% (premium) vs 16.8% (no premium), V de Cramér 0.12; abandono vs ingreso ≈ 0 |
| 5 | Región, dispositivo, edad y nivel de ingreso del cliente **no discriminan** el ingreso | |r| ≈ 0.02; V de Cramér ≤ 0.02; ingreso medio similar entre segmentos |

**Nota metodológica:** `compras_mes` (r ≈ 0.97 con el ingreso) no se trata como factor explicativo. `ingreso_anual` equivale aproximadamente a las compras multiplicadas por un ticket promedio de ≈ 30.4, por lo que es un componente de la variable objetivo.

## Datos

- **Fuente:** `novaretail_comportamiento_clientes_2024.csv` (15,000 registros, 12 columnas, sin nulos ni duplicados).
- **Variable objetivo:** `ingreso_anual`, ingreso anual generado por el cliente para la empresa.
- **Variables analizadas:**
  - Numéricas: `edad`, `nivel_ingreso`, `visitas_mes`, `compras_mes`, `gasto_publicidad_dirigida`, `satisfaccion`
  - Binarias: `miembro_premium`, `abandono`
  - Categóricas: `tipo_dispositivo`, `region`

## Metodología

1. **Carga y exploración:** estructura, tipos de datos, valores faltantes y rangos.
2. **Preparación y supuestos:** conversión de `edad` a entero y documentación de supuestos y límites de medición.
3. **Visualización:** heatmap de correlaciones y scatterplots de los pares relevantes.
4. **Coeficientes por tipo de variable:**
   - Pearson y Spearman (numérica–numérica)
   - Punto-biserial (binaria–numérica)
   - V de Cramér (categórica–categórica)
   - Correlación parcial para detectar correlaciones engañosas
   - Análisis complementario sobre clientes con compras y sobre el ticket por compra (`ingreso_anual / compras_mes`)
5. **Interpretación:** cada hallazgo incluye evidencia visual y numérica, interpretación no causal, límites de lo que se puede afirmar e implicación de negocio.
6. **Limitaciones y próximos pasos.**

## Limitaciones

- Análisis correlacional: no establece causalidad y es sensible a autoselección y causalidad inversa.
- `ingreso_anual` está inflada en ceros (30.4%), que coinciden con los clientes sin compras.
- Corte temporal único (2024) y `compras_mes` de un solo mes: no permite evaluar estacionalidad ni valor de vida del cliente (LTV).
- El ticket por compra es un indicador derivado que combina una ventana anual con una mensual.
- Se desconoce la definición exacta de `abandono` y las unidades de `ingreso_anual`.
- Los coeficientes son lineales o monótonos y marginales; no capturan interacciones.

## Próximos pasos

- Modelo en dos partes: probabilidad de compra (regresión logística) y ticket entre compradores (regresión lineal).
- Segmentación por cohortes de frecuencia de visitas y análisis de interacciones.
- Pruebas A/B de engagement para el segmento de baja frecuencia, de upgrade a premium y de publicidad con grupo de control.
- Incorporar fecha de abandono, antigüedad del cliente e historial mensual de compras.

## Estructura del repositorio

```
.
├── README.md
├── novaretail_analisis_correlacional.ipynb
├── data/
│   └── novaretail_comportamiento_clientes_2024.csv
└── requirements.txt
```

## Cómo ejecutarlo

```bash
git clone <url-del-repositorio>
cd <nombre-del-repositorio>
pip install -r requirements.txt
jupyter notebook novaretail_analisis_correlacional.ipynb
```

El notebook lee el dataset desde `/datasets/`. Para ejecutarlo localmente, cambia la ruta de lectura a `data/novaretail_comportamiento_clientes_2024.csv`.

## Herramientas

Python · pandas · numpy · scipy · seaborn · matplotlib · Jupyter Notebook
