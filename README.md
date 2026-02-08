# Estadística inferencial: contrastes de hipótesis

Repositorio académico que contiene un informe técnico (formato *notebook*) sobre **contrastes de hipótesis** (una muestra y dos muestras), con énfasis en la interpretación de **p-valores**, **nivel de significancia** e **intervalos de confianza** dentro de un flujo reproducible de análisis.

## Objetivo

Desarrollar y documentar, a nivel de posgrado, la aplicación de contrastes de hipótesis en dos escenarios:

- **Escenario 1 (1 población / una muestra):** contraste t bilateral para evaluar si la media poblacional difiere de un valor de referencia (`μ0 = 75`).
- **Escenario 2 (2 poblaciones / dos muestras):** contraste t de Welch unilateral para evaluar si el grupo con tutoría presenta un promedio mayor que el grupo sin tutoría.

El análisis se presenta de manera trazable: planteamiento del problema, definición de hipótesis, supuestos, descriptiva, test estadístico y conclusiones en contexto.

## Contenido del repositorio

- `informe_contrastes.ipynb`
  - Informe técnico con fundamentos teóricos y desarrollo computacional.
  - Incluye generación/lectura de datos, visualizaciones y ejecución de pruebas estadísticas.
- `escenario1_calificaciones.csv`
  - Dataset del Escenario 1 con `n = 1000` observaciones.
  - Columnas: `student_id`, `score`.
- `escenario2_tutoria_vs_sin.csv`
  - Dataset del Escenario 2 con `n = 1500` observaciones.
  - Columnas: `student_id`, `group` (`tutoria` / `sin_tutoria`), `score`.

## Reproducibilidad

El notebook está diseñado para ser ejecutado de principio a fin. Para reproducir el análisis:

1. Clona el repositorio.
2. Crea/activa un entorno (recomendado: `venv` o conda).
3. Instala dependencias.
4. Abre y ejecuta `informe_contrastes.ipynb`.

### Dependencias (Python)

El notebook utiliza principalmente:

- `numpy`
- `pandas`
- `scipy`
- `matplotlib`
- `seaborn`

Instalación rápida:

```bash
pip install numpy pandas scipy matplotlib seaborn
```

> Nota: La versión exacta de Python y del kernel se encuentran en los metadatos del notebook.

## Metodología (resumen)

- **Escenario 1:**
  - Test: `t-test` de una muestra (`scipy.stats.ttest_1samp`), bilateral.
  - Reporte: estadístico `t`, `p-value`, media muestral e IC 95% para `μ`.

- **Escenario 2:**
  - Test: `t-test` de dos muestras independientes con varianzas potencialmente distintas (Welch; `scipy.stats.ttest_ind(..., equal_var=False)`).
  - Hipótesis unilateral (`μ_tutoria − μ_sin > 0`); conversión de `p-value` bilateral a unilateral.
  - Reporte: `t`, `p-value` (bilateral y unilateral) y diferencia estimada de medias.

## Consideraciones y limitaciones

- Los resultados dependen de los **supuestos** del contraste y del **diseño de los datos** (independencia, representatividad y ausencia de sesgos de selección).
- La evidencia estadística (p-valor) se interpreta junto con **magnitud del efecto** e **intervalos de confianza**.
- Si se sustituyen los datos por mediciones reales, se recomienda evaluar:
  - calidad de datos (faltantes/atípicos),
  - comparabilidad entre grupos,
  - y potenciales variables de confusión.

## Autoría

Trabajo académico elaborado por Andrea Carballo Feb 2026