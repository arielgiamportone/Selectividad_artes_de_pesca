<a href="https://doi.org/10.13140/RG.2.2.10439.06562">
  <img src="assets/banner.webp" width="100%" alt="Fishing gear selectivity — selectivity curves for trawl codends and sorting grids, fitted by maximum likelihood with Excel Solver"/>
</a>

<p align="center">
  <a href="https://doi.org/10.13140/RG.2.2.10439.06562"><img src="https://img.shields.io/badge/Preprint-10.13140%2FRG.2.2.10439.06562-22d3ee?style=for-the-badge&labelColor=0b1120" alt="Preprint DOI"/></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-22d3ee?style=for-the-badge&labelColor=0b1120" alt="MIT license"/></a>
  <img src="https://img.shields.io/badge/Excel-Solver-22d3ee?style=for-the-badge&logo=microsoftexcel&logoColor=white&labelColor=0b1120" alt="Excel and Solver"/>
  <img src="https://img.shields.io/badge/Data-2015-22d3ee?style=for-the-badge&labelColor=0b1120" alt="Data from 2015"/>
</p>

<p align="center"><a href="#english"><b>English</b></a> · <a href="#español"><b>Español</b></a></p>

---

## English

**How much of each fish size does a fishing gear keep?** This workbook answers that question for four trawl configurations. It takes the length frequencies measured in experimental hauls, fits a **logistic selectivity curve** to each one by **maximum likelihood with the Excel Solver add-in**, and reports the classic selectivity parameters: the length retained 50% of the time (L50) and the selection range (SR = L75 − L25). It was built in 2015 and is described in the preprint *Optimizando la sostenibilidad pesquera: explorando la selectividad artificial* (2024).

### At a glance

| | |
|---|---|
| **Question** | Which lengths does each gear retain, and how sharply does it select? |
| **Model** | Logistic curve S(L) = 1 / (1 + e^(a − bL)), fitted by maximum likelihood |
| **Tool** | Microsoft Excel with the Solver add-in (plus the classic linear method for comparison) |
| **Gears** | Covered codend · FLEXIGRID sorting grid · DEJUPA sorting grid · tangon (shrimp) trawl with grid |
| **Outputs** | L25, L50, L75, selection range, log-likelihood and charts, one sheet per gear |

### Selectivity curves

Each dot is the proportion retained at one length (its size shows how many fish were measured); the line is the fitted curve. Rising curves mean that small fish escape and large fish are kept. In the sorting grids the grid does the opposite job, holding back the large fish, so it shows a falling curve.

<img src="assets/selectivity-curves.webp" width="100%" alt="Four selectivity charts: covered codend, FLEXIGRID grid, DEJUPA grid with net and grid retention, and hake in a tangon trawl with grid"/>

### Results

| Gear (sheet) | What is measured | L50 (cm) | Selection range (cm) |
|---|---|---|---|
| Covered codend (`Sobrecopo`) | Codend retention, small fish caught by an outer cover | 42.6 | 6.0 |
| FLEXIGRID (`FLEXIGIRD`) | Retention behind the flexible grid | 37.4 | 11.9 |
| DEJUPA (`Dejupa`) | Retention by the net | 35.1 | 14.6 |
| DEJUPA (`Dejupa`) | Retention by the grid (falling curve) | 35.9 | 14.6 |
| Tangon trawl with grid (`Tangonera`) | Hake kept in the codend after the grid (falling curve) | 29.9 | 7.2 |

<sub>Maximum-likelihood estimates as stored in the workbook. The covered codend sheet also shows the classic linear estimate (L50 41.2 cm, SR 5.5 cm).</sub>

### How to use it

1. Open [`Calculo_de_selectividad_2015.xlsx`](Calculo_de_selectividad_2015.xlsx) and choose the sheet of the gear.
2. Replace the length frequencies with your own haul data (retained and escaped fish per length class).
3. Run **Data → Solver**, maximising the sum of the log-likelihood by changing the curve parameters.
4. Read L50, L25, L75 and the selection range in the parameter block; the charts update on their own.

### Read more

- Preprint: **Optimizando la sostenibilidad pesquera: explorando la selectividad artificial** (2024) · DOI [10.13140/RG.2.2.10439.06562](https://doi.org/10.13140/RG.2.2.10439.06562)
- Related: [Trawl net model in Advanced Excel](https://github.com/arielgiamportone/Trawl_net_model_in_Advanced_Excel) and its software version [trawl-design-lab](https://github.com/arielgiamportone/trawl-design-lab)
- Portfolio: [arielgiamportone.github.io](https://arielgiamportone.github.io/en/)

### Cite and reuse

MIT licence. Use **Cite this repository** (from [`CITATION.cff`](CITATION.cff)) or cite the preprint.

---

## Español

**¿Qué proporción de cada talla retiene un arte de pesca?** Este libro de Excel responde esa pregunta para cuatro configuraciones de red de arrastre. Toma las frecuencias de tallas medidas en lances experimentales, ajusta a cada una una **curva logística de selectividad** por **máxima verosimilitud con el complemento Solver** y da los parámetros clásicos de selectividad: la talla que se retiene el 50% de las veces (L50) y el rango de selección (RS = L75 − L25). Se hizo en 2015 y se describe en el preprint *Optimizando la sostenibilidad pesquera: explorando la selectividad artificial* (2024).

### En síntesis

| | |
|---|---|
| **Pregunta** | ¿Qué tallas retiene cada arte y con qué nitidez selecciona? |
| **Modelo** | Curva logística S(L) = 1 / (1 + e^(a − bL)), ajustada por máxima verosimilitud |
| **Herramienta** | Microsoft Excel con el complemento Solver (y el método lineal clásico para comparar) |
| **Artes** | Sobrecopo · grilla FLEXIGRID · grilla DEJUPA · red tangonera (langostinera) con grilla |
| **Resultados** | L25, L50, L75, rango de selección, log-verosimilitud y gráficos, una hoja por arte |

### Curvas de selectividad

Cada punto es la proporción retenida en una talla (su tamaño indica cuántos peces se midieron) y la línea es la curva ajustada. Las curvas que suben indican que los peces chicos escapan y los grandes quedan retenidos. En las grillas separadoras la grilla hace lo contrario, retiene los peces grandes, y por eso su curva baja. Las gráficas son las de la sección en inglés.

### Resultados

| Arte (hoja) | Qué se mide | L50 (cm) | Rango de selección (cm) |
|---|---|---|---|
| Sobrecopo (`Sobrecopo`) | Retención del copo; los peces chicos quedan en el sobrecopo | 42,6 | 6,0 |
| FLEXIGRID (`FLEXIGIRD`) | Retención detrás de la grilla flexible | 37,4 | 11,9 |
| DEJUPA (`Dejupa`) | Retención de la red | 35,1 | 14,6 |
| DEJUPA (`Dejupa`) | Retención de la grilla (curva descendente) | 35,9 | 14,6 |
| Red tangonera con grilla (`Tangonera`) | Merluza retenida en el copo después de la grilla (curva descendente) | 29,9 | 7,2 |

<sub>Estimaciones por máxima verosimilitud tal como están en el libro. La hoja del sobrecopo también muestra la estimación lineal clásica (L50 41,2 cm, RS 5,5 cm).</sub>

### Cómo usarlo

1. Abre [`Calculo_de_selectividad_2015.xlsx`](Calculo_de_selectividad_2015.xlsx) y elige la hoja del arte.
2. Reemplaza las frecuencias de tallas por las de tus lances (peces retenidos y escapados por clase de talla).
3. Ejecuta **Datos → Solver** maximizando la suma de la log-verosimilitud al cambiar los parámetros de la curva.
4. Lee L50, L25, L75 y el rango de selección en el bloque de parámetros; los gráficos se actualizan solos.

### Más información

- Preprint: **Optimizando la sostenibilidad pesquera: explorando la selectividad artificial** (2024) · DOI [10.13140/RG.2.2.10439.06562](https://doi.org/10.13140/RG.2.2.10439.06562)
- Relacionados: [Trawl net model in Advanced Excel](https://github.com/arielgiamportone/Trawl_net_model_in_Advanced_Excel) y su versión en software, [trawl-design-lab](https://github.com/arielgiamportone/trawl-design-lab)
- Portfolio: [arielgiamportone.github.io](https://arielgiamportone.github.io/)

### Citar y reutilizar

Licencia MIT. Usa **Cite this repository** (desde [`CITATION.cff`](CITATION.cff)) o cita el preprint.

---

<p align="center"><sub>Ariel Luján Giamportone · <a href="https://arielgiamportone.github.io">arielgiamportone.github.io</a> · <a href="https://orcid.org/0009-0000-1607-9743">ORCID</a></sub></p>
