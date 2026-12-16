# Análisis exploratorio de ventas minoristas 2018

Análisis exploratorio (EDA) de ~51.000 líneas de venta de un comercio online durante 2018, para entender **qué categorías generan la ganancia, cómo evolucionan las ventas y cómo influyen los descuentos en la rentabilidad**.

**Herramientas:** Python · pandas · matplotlib · seaborn · SciPy (test de Mann-Whitney U)

📓 Notebook: [`notebooks/01_eda_ventas_retail.ipynb`](notebooks/01_eda_ventas_retail.ipynb)

## Preguntas que busca responder

1. ¿Cuánto se vendió y cuán rentable es el negocio?
2. ¿Qué categorías y productos concentran la ganancia?
3. ¿Hay estacionalidad en las ventas?
4. ¿Los descuentos erosionan el margen?
5. ¿Cómo se comportan los clientes (género, dispositivo, recurrencia)?

## Datos

- Archivo: [`data/retail_sales.csv`](data/retail_sales.csv) — 51.290 filas × 16 columnas (fecha, cliente, género, dispositivo, categoría, producto, ventas, cantidad, descuento, ganancia, costo de envío, prioridad y método de pago).
- Fuente: [completar: link de la fuente y licencia del dataset]
- Supuesto: `Sales` y `Profit` son valores **por unidad**, por lo que los totales se calculan como valor × `Quantity`.
- Limpieza: se eliminaron 8 filas con nulos y 2 con valores inconsistentes (`Aging` = 10,5 y método de pago `not_defined`). Quedaron 51.280 filas (99,98 %).

## Hallazgos principales

| Indicador | Valor |
|---|---|
| Ventas totales | $19,63 M |
| Ganancia total | $8,58 M |
| Margen | 43,7 % |
| Clientes únicos | 38.988 (26,1 % recurrentes) |

- **Fashion concentra ~60 % de la ganancia** y además tiene el mejor margen (45,5 %). Las otras categorías rondan el 41–43 %.
- **Estacionalidad marcada:** picos en mayo, julio y noviembre; piso en febrero. La venta promedio por línea se mantiene estable (~$380), así que la variación mensual viene del **volumen**, no del ticket.
- **Los descuentos reducen el margen:** baja de ~49 % con 10 % de descuento a ~41–43 % con 30 % o más.
- **Canal muy concentrado:** 93 % de las ventas por web y 96 % de clientes registrados como miembros.
- **Género:** las mujeres gastan algo más por línea ($390 vs $377), pero los hombres generan más ventas totales por ser más numerosos. Las diferencias son estadísticamente significativas pero **de tamaño de efecto mínimo** (~0,53), por lo que no justifican segmentar por género.

### Gráficos

![Evolución mensual](images/evolucion_mensual.png)
![Rentabilidad por categoría](images/rentabilidad_categoria.png)
![Margen según descuento](images/margen_por_descuento.png)

## Recomendaciones

- Priorizar el stock y la comunicación de Fashion, la categoría más rentable.
- Reforzar inventario y campañas antes de mayo, julio y noviembre; usar febrero para promociones de rotación.
- Limitar descuentos altos: a partir del 30 % el margen cae varios puntos.
- Reducir la dependencia del canal web y del segmento de miembros.

## Limitaciones

- Solo cubre un año (2018): no permite separar estacionalidad de tendencia.
- No hay costos fijos ni de adquisición: el "margen" es sobre la ganancia informada en el dataset.
- Correlación no implica causalidad (por ejemplo, descuentos y margen).

## Cómo ejecutarlo

```bash
git clone https://github.com/<tu-usuario>/analisis-ventas-retail-2018.git
cd analisis-ventas-retail-2018
pip install -r requirements.txt
jupyter notebook notebooks/01_eda_ventas_retail.ipynb
```

## Autor

[completar: tu nombre] · [completar: LinkedIn / email]
