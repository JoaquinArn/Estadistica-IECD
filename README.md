# Trabajo Práctico Final — Inferencia Estadística

Resoluciones teóricas y simulaciones computacionales en **R Markdown** correspondientes al Trabajo Práctico Final de **Inferencia Estadística** (Licenciatura en Ciencia de Datos — FCEN, Universidad de Buenos Aires).

**Autores:** Joaquin Arango, Máximo Ballestrero, Guadalupe Cataneo

---

## Contenidos abordados

El documento desarrolla demostraciones analíticas, simulaciones de Monte Carlo y análisis sobre conjuntos de datos reales a lo largo de cinco bloques temáticos:

* **Estimación puntual y propiedades asintóticas (Práctica 2):**
  * **Ej. 14:** Estimación de la función de distribución acumulada en $\mathcal{E}(1)$ mediante FDA empírica vs. plug-in con EMV ($\lambda_{\text{MV}}$) y comparación de ECM muestral ($n = 10, 100, 1000$).
  * **Ej. 19:** Consistencia, distribución asintótica y simulación de velocidad de convergencia entre el EMV ($X_{(n)}$) y el estimador de momentos ($2\bar{X}$) en $\mathcal{U}[0, \theta]$.
* **Intervalos de confianza (Práctica 3):**
  * **Ej. 11:** Comparación empírica ($k = 2000$) de cubrimiento y longitud esperada entre el intervalo asintótico de Wald (sustituyendo $p$ por $\bar{X}$) y el intervalo de Wilson (raíces de la cuadrática) en $\text{Bi}(1, p)$.
* **Métodos Bootstrap (Práctica 4):**
  * **Ej. 1:** Derivación de estimadores *plug-in* para funcionales estadísticos ($\mu$, $\sigma^2$, $\mathbb{E}_F[r(X)]$, $\mathbb{P}_F(X \in A)$).
  * **Ej. 2:** Bootstrap paramétrico ($B = 1000$) para comparar dos estimadores de momentos en una distribución $\text{Poisson}(\lambda)$.
  * **Ej. 3:** Estimación del error estándar de la media y la mediana mediante bootstrap no paramétrico (`datos1.txt`).
  * **Ej. 4:** Testeo de equilibrio de un dado mediante intervalos Bootstrap Normal y Percentil ($B = 5000$).
  * **Ej. 5 y 7:** Bootstrap uniforme para la correlación entre precio y kilometraje (`MustangPrice`, paquete `Lock5Data`) y análisis de validez del bootstrap en la mediana vs. la media para muestras pequeñas ($n = 25$).
  * **Ej. 6:** Estimación e intervalos de confianza bootstrap ($B = 5000$) para la diferencia de medianas salariales por género usando datos de la EPH 3T 2021 (`eph21_3T.csv`).
  * **Ej. 8:** Implementación y comparación de cubrimiento/longitud de intervalos Bootstrap Normal y Percentil para la mediana poblacional en $\mathcal{N}(0, 1)$.
* **Tests de hipótesis y comparaciones múltiples (Práctica 5):**
  * **Ej. 9:** Contraste bilateral para proporciones ($W$, $T$, Cociente de Máxima Verosimilitud), dualidad con IC y funciones de potencia aproximada y simulada.
  * **Ej. 12:** Impacto del *data peeking* (mirar resultados intermedios) sobre el nivel empírico de significación y la función de potencia.
  * **Ej. 18 y 19:** Distribución uniforme $\mathcal{U}(0, 1)$ del $p$-valor bajo $H_0$ y control de falsos positivos en testeo múltiple (7129 genes).
  * **Ej. 20:** Contraste de uniformidad semanal de nacimientos mediante tests individuales, corrección de Bonferroni y test CMV multinomial ($\chi^2_6$).
  * **Ej. 21:** Nivel real y potencia del test basado en solapamiento de intervalos de confianza individuales vs. test $t$ de dos muestras, con aplicación al estudio NEAD (*Lancet Neurol*, 2013).
  * **Ej. 22:** Derivación del nivel asintótico y función de potencia del Test del Signo frente al test paramétrico normal.
  * **Ej. 23:** Análisis exploratorio (`LYVE1` y `log(LYVE1)` en `Debernardi.csv`) y comparaciones múltiples asintóticas con corrección de Bonferroni entre grupos diagnósticos.
* **Regresión lineal y selección de modelos (Práctica 6):**
  * **Ej. 7:** Selección de subconjuntos de covariables mediante partición entrenamiento/testeo (`credit.txt`).
  * **Ej. 8:** Selección entre modelos lineales y log-lineales usando validación cruzada *leave-one-out* (`glakes.csv`).
  * **Ej. 9:** Diagnóstico de multicolinealidad, reparametrización sin intercept y validación cruzada *leave-one-out* (`cemento.txt`).
  * **Ej. 10, 11 y 12:** Simulaciones sobre el efecto de la varianza del error $\sigma^2$, dispersión de covariables y estructura de correlación entre los estimadores $\hat{\beta}$ bajo distintas matrices $\Sigma$ y vectores $\mu$.

---

## Estructura del repositorio

```text
├── codigo_resolucion.Rmd   # Código fuente en R Markdown con desarrollos teóricos y simulaciones
├── resolucion_pdf.pdf      # Informe final compilado en PDF
├── practicas/
│   ├── practica_1.pdf
│   ├── practica_2.pdf
│   ├── practica_3.pdf
│   ├── practica_4.pdf
│   ├── practica_5.pdf
│   └── practica_6.pdf
├── data/                   # Datasets utilizados
│   ├── cemento.txt
│   ├── credit.txt
│   ├── datos1.txt
│   ├── Debernardi.csv
│   ├── eph21_3T.csv
│   └── glakes.csv
└── assets/                 # Imágenes embebidas en el documento
    ├── paper_lancet.png
    └── tabla_dias.png
```

---

## Ejecución y reproducción

En el repositorio los archivos están organizados en subcarpetas por un tema de claridad y orden, pero **para compilar el código se requiere que los datos, los assets y el código de R Markdown (`codigo_resolucion.Rmd`) estén todos en una misma carpeta**.

### 1. Requisitos previos
* **R** ($\ge 4.2$) y **RStudio** (opcional).
* **Distribución de LaTeX** (como TinyTeX, TeX Live o MiKTeX) con soporte para `xcolor`, `fvextra` y `hyperref` para generar el PDF.
* **Paquetes de R** necesarios:

```r
install.packages(c("MASS", "ggplot2", "knitr", "Lock5Data", "rmarkdown"))
