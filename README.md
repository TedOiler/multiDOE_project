# multiDOE Project – Utopia and TOPSIS Comparison

This project reproduces and extends the **Otava (2024)** split-plot design example using the [`multiDoE`](https://cran.r-project.org/web/packages/multiDoE/index.html) R package.  

The aim is to:
1. Generate a **Pareto front** across six optimality criteria (`I`, `Id`, `D`, `Ds`, `A`, `As`),
2. Select two “6-symmetrical” designs using the **Utopia point** and **TOPSIS** methods,
3. Compare all designs (the six single-criterion optima + the two 6-sym designs) across all six criteria in a single table (with the convention *lower = better*).

The main analysis is contained in [**`Matteo.Rmd`**](src/Matteo.Rmd), which can be knitted to HTML or PDF.

---

## Repository Structure

```
multiDOE_project/
├── src/
│   └── Matteo.Rmd     # Main analysis document (knit to HTML/PDF)
```

---

## Requirements

- **R (≥ 4.0)**
- Packages:
  - [`multiDoE`](https://cran.r-project.org/web/packages/multiDoE/)
  - [`dplyr`](https://cran.r-project.org/web/packages/dplyr/)
  - [`tidyr`](https://cran.r-project.org/web/packages/tidyr/)
  - [`knitr`](https://cran.r-project.org/web/packages/knitr/)

You can install them via:

```r
install.packages(c("multiDoE", "dplyr", "tidyr", "knitr"))
```

---

## Usage

1. Clone this repository:
   ```bash
   git clone https://github.com/TedOiler/multiDOE_project.git
   cd multiDOE_project/src
   ```

2. Open `Matteo.Rmd` in RStudio (or your preferred editor).

3. Knit the document to **HTML** to produces an interactive report.

---

## Output

The knitted report includes:

- Construction of the Otava (2024) split-plot example (21 runs, 7 whole plots × 3 subplots).
- A Pareto front search across six criteria (`I, Id, D, Ds, A, As`).
- Selection of designs using:
  - **Single-criterion optima**,
  - **Utopia point**,
  - **TOPSIS** (optional, may be skipped if unstable).
- A comparison table:

| Design              | D       | A       | I       | Id      | Ds      | As      |
|---------------------|---------|---------|---------|---------|---------|---------|
| D-opt from Pareto   | **…**   | …       | …       | …       | …       | …       |
| A-opt from Pareto   | …       | **…**   | …       | …       | …       | …       |
| …                   | …       | …       | …       | …       | …       | …       |
| 6-sym (Utopia)      | …       | …       | …       | …       | …       | …       |
| 6-sym (TOPSIS)*     | …       | …       | …       | …       | …       | …       |

\*TOPSIS row is included only if a valid solution is found.

---

## References

- **Package**:  
  Borrotti, M., Sambo, F., & Mylona, K. (2023). *[multiDoE: Multi-objective optimisation of split-plot designs](https://cran.r-project.org/web/packages/multiDoE/index.html)*. R package, version 2.  

- **Methodology**:  
  Borrotti, M., Sambo, F., & Mylona, K. (2023). *Multi-objective optimisation of split-plot designs*. *Quality and Reliability Engineering International*, 39(1), 161–177.  
  [DOI: 10.1002/qre.3179](https://doi.org/10.1002/qre.3179)  

- **Application Example**:  
  Otava, A., & Mylona, K. (2024). *Split-plot experiments with replicated runs in pharmaceutical synthesis*. *Pharmaceutical Statistics*, 23(2), 265–282.  
  [DOI: 10.1002/pst.2364](https://doi.org/10.1002/pst.2364)  

---

## Author

- **Tedoiler** (Theodore Ladas)  
  PhD candidate in Statistics, King’s College London

---

## License

This project is for research and educational purposes only. Please cite the original papers if you use these methods in your own work.
