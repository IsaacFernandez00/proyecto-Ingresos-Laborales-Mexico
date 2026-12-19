# Proyecto-Econometría

Econometría I — Facultad de Ciencias, UNAM · Semestre 2027-I

Elaboro: Isaac Fernandez Navarrete

## Pregunta empírica

**¿En qué medida se asocian los años adicionales de escolaridad con el ingreso laboral por hora de la población ocupada de 15 a 64 años en México durante el tercer trimestre de 2026?**

## Datos

| Campo | Descripción |
| :--- | ---: |
| Fuente | Microdatos de la **Encuesta Nacional de Ocupación y Empleo (ENOE - INEGI)**. Muestreo probabilístico, bietápico, estratificado y por conglomerados. **Recorte de muestra:** Población económicamente activa ocupada (`CLASE2 == 1`), de 15 a 64 años cumplidos ($`15 &lt;= EDA &lt;= 64`$), con reporte de ingreso por hora positivo y válido (`0 &lt; ING_X_HRS &lt; 999900`) y escolaridad reportada (`ANIOS_ESC &lt;= 25`)  |
| Archivo | .../datos/ENOE\_SDEMT326.csv  |
| Formato | CSV (.csv); se lee con pandas.read\_csv  |
| Unidad de Observación | Persona individual residente en México que forma parte de la población ocupada, México  |
| N | ~5,000 (Muestra analítica procesada tras filtros)  |
| Periodo | Tercer Trimestre 2026  |


| Variable | Significado | Unidades |
| :--- | :---: | ---: |
| `ing_x_hrs` | Ingreso laboral por hora | Pesos mexicanos por hora ($/hr) | 
| `ln_ing_x_hrs` | Logaritmo natural del ingreso por hora $(\ln(Y))$ | Logaritmo de pesos por hora | 
| `anios_esc` | Años de escolaridad acumulados y aprobados | Años de estudio (0 a 22) | 
| `eda` | Edad de la persona | Años cumplidos (15 a 64) | 
| `exper` | Experiencia laboral potencial | Años = $(\max(0, \text{eda} - \text{anios\\_esc} - 6))$ | 
| `exper2` | Experiencia potencial al cuadrado | $\text{Años}^2$ | 
| `hombre` | Sexo de la persona | Variable dicotómica ($1 = \text{Hombre}, 0 = \text{Mujer}$) | 
| `ent` | Entidad federativa de residencia | Código geográfico oficial (1 a 32) | 
| `ingocup` | Ingreso mensual por trabajo principal | Pesos mexicanos al mes ($/mes) | 
| `hrsocup` | Horas trabajadas a la semana | Horas semanales (hrs/sem) | 
| `clase2` | Condición de ocupación | Categoría ($1 = \text{Población Ocupada}$) |



## Modelo y Estimador

Función semi-logarítmica, estimada en logaritmos: 

```ln(ing_x_hrs) = b0 + b1·anios\_esc + b2·exper + b3·exper2 + b4·hombre + sum(gamma_k·ent_k) + u ```

* **Estimador:** MCO.
* **Linealidad:** El modelo es lineal en los parámetros, no en las variables. Esta distinción está en el capítulo 1 de las notas y es la razón por la que MCO aplica.
* **Errores estándar:** Robustos ante heterocedasticidad y agrupados por entidad federativa (`ent`), dada la estructura de corte transversal de la ENOE con posible correlación intra-estatal.


## Estrategia de identificación

* **Naturaleza del estudio (Declaración explícita):**

Este trabajo es de carácter **estrictamente descriptivo y asociacional**. Se declara explícitamente que no se busca realizar una afirmación de causalidad, evitando intencionalmente el uso de lenguaje causal (como "efecto causal", "impacto" o "causa") en todo el documento. 


* **Supuesto de identificación (si se buscara interpretar causalmente):**

Para otorgar una interpretación causal al coeficiente de escolaridad $\hat{\beta}_1$ estimado por Mínimos Cuadrados Ordinarios (MCO), se requeriría el supuesto de **exogeneidad condicional o independencia media del error** $E[u_i \\mid \\text{anios\\\_esc}\_i, \\text{exper}\_i, \\text{exper}\_i^2, \\text{hombre}\_i, \\mathbf{ent}\_i] =0$). Esto implicaría que, condicional a los controles incluidos, los años de escolaridad son asignados de forma exógena ("como si fuera aleatoria") respecto al ingreso laboral.

* **Qué lo pondría en duda (Amenazas a la interpretación causal):**

1. **Sesgo por habilidad no observada (Variable omitida):** Atributos no observados como la habilidad innata, la motivación individual, la persistencia y la calidad de la red socioeconómica familiar ($u\_i$) están positivamente correlacionados tanto con la escolaridad alcanzada como con los ingresos laborales. Al no incluirse en la encuesta sociodemográfica de la ENOE, MCO tiende a **sesgar hacia arriba** ($\hat{\beta}\_1 &gt; \beta\_{\text{causal}}$) la estimación del rendimiento de la educación.

2. **Sesgo de selección muestral:** Solo observamos ingresos para individuos que eligen trabajar y reportan ingresos y horas positivas (`CLASE2 == 1`). La decisión de participar en el mercado laboral no es aleatoria y depende del salario de reserva individual.

3. **Error de medición en la escolaridad:** El autoreporte de los años de estudio en encuestas puede contener error de medición, lo cual introduciría un sesgo de atenuación hacia cero.

* **Evidencia y alcance de la interpretación:**

Dado que los microdatos sociodemográficos de la ENOE no cuentan con un experimento natural ni con una variable instrumental excluida (como distancia a universidades o reformas de obligatoriedad escolar), los coeficientes se interpretan únicamente como **diferencias en el ingreso promedio por hora esperado condicional al nivel educativo**, ofreciendo una caracterización descriptiva rigurosa del mercado de trabajo mexicano.


## Resultados principales

A continuación se presentan las tres afirmaciones empíricas fundamentales derivadas del modelo econométrico, expresadas con su magnitud traducida en porcentaje exacto, sus unidades de medida y su margen de error (Intervalo de confianza al 95%): 

1. **Rendimiento de la Educación:** Cada año adicional de escolaridad formal aprobada se asocia condicionalmente con un incremento promedio del **2.55%** en el ingreso laboral por hora (IC 95%: **2.36% a 2.73%**, $\hat{\beta}\_1 = 0.025141$, error estándar robusto = $0.000926$, $p-value &lt; 0.001$). 

2. **Brecha de Ingresos por Género:** Manteniendo constantes los años de escolaridad, la experiencia laboral y la entidad federativa de residencia, los hombres perciben en promedio un ingreso laboral por hora **8.58%** superior en comparación con las mujeres (IC 95%: **7.75% a 9.41%**, $\hat{\beta}\_4 = 0.082304$, error estándar robusto = $0.003890$, $p-value &lt; 0.001$). 

3. **Trayectoria de la Experiencia Laboral (Concava):** La experiencia laboral potencial muestra rendimientos marginales decrecientes significativos. Un año adicional de experiencia inicial incrementa el ingreso por hora en un **2.22%** (IC 95%: **2.12% a 2.31%**, $\hat{\beta}\_2 = 0.021919$), pero decrece a una tasa marginal acumulada de **-0.04%** por año al cuadrado (IC 95%: **-0.04% a -0.04%**, $\hat{\beta}\_3 = -0.000425$, $p-value &lt; 0.001$), confirmando la concavidad de la ecuación salarial en el ciclo de vida.


## Verificación

De las tres alternativas de comprobación metodológica establecidas en el manual (`04_Verificar_resultados`), se aplico la **Doble implementación independiente que debe coincidir exactamente**: 

* **Implementaciones comparadas:** 

1. **Implementación A (Vía Librería de Alto Nivel):** Estimación econométrica mediante `statsmodels.formula.api.ols` especificando la matriz de covarianza robusta ante heterocedasticidad de Huber-White (`HC1`). 

2. **Implementación B (Vía Álgebra Matricial Directa en `numpy`):** Cálculo explícito del estimador desde sus ecuaciones matriciales fundamentales: $$\hat{\beta} = (X^T X)^{-1} X^T Y, \quad \text{Var}(\hat{\beta})\_{\text{HC1}} = (X^T X)^{-1} \left( \sum\_{i=1}^N e\_i^2 x\_i x\_i^T \right) (X^T X)^{-1} \times \left(\frac{N}{N-K}\right)$$ 

* **Resultado numérico y tolerancia:** 

* Coeficiente de escolaridad ($\hat{\beta}\_1$) en Statsmodels: **0.02514085** 
* Coeficiente de escolaridad ($\hat{\beta}\_1$) en Álgebra Matricial Numpy: **0.02514085** 
* Discrepancia absoluta obtenida: **$5.40 \times 10^{-15}$** 

* **Conclusión:** La coincidencia es matemática y numéricamente exacta (muy por debajo de la tolerancia exigida de $10^{-6}$), garantizando que los resultados presentados no son fruto de errores de sintaxis o artefactos del software.

## Cómo reproducir

####  A. Estructura y Orden del Repositorio 

* [x] **Carpetas estándar creadas:** El repositorio cuenta con las tres carpetas requeridas (`codigo/`, `datos/` y `resultado/`).

* [x] **Sin archivos sueltos:** El notebook de google colab esta en `codigo/`, los CSV en `datos/` y los reportes de salida en `resultado/`.

* [x] **Portada en `README.md`:** Incluye pregunta empírica, ficha, datos, modelo, estrategia, resultados, verificación y pasos de reproducción.


#### B. Código y Entorno de Ejecución 

* [x] **Ejecución fluida en Colab / Python 3:** El codigo `estimacion_modelo.py` se ejecuta sin errores de sintaxis.
  
* [x] **Dependencias fijas (`requirements.txt`):** Se entregan versiones usadas de `pandas`, `numpy`, `statsmodels` y `matplotlib`.

* [x] **Ausencia de rutas absolutas locales:** Se eliminaron referencias tipo `C:/Users/...`. El código descarga los datos vía URL pública de GitHub


#### C. Datos y Descarga 

* [x] **Carga transparente:** Descarga automática desde la carpeta `datos/` del repositorio público en GitHub.
  
* [x] **Ficha y Diccionario de Variables:** Todas las variables de la ENOE (`SDEMT326`) y las transformaciones  están documentadas con sus unidades.

#### D. Resultados e Identificación Econométrica 

* [x] **Generación automática de salidas:** Los resultados de la regresión y la comprobación se exportan a `resultado/tabla_regresion.txt` y `resultado/verificacion_resultados.txt`.

* [x] **Verificación independiente:** Doble implementación verificada (Statsmodels y Álgebra Matricial-Numpy) con coincidencia de \\\(5.40 \\\times 10^{-15}\\\).

* [x] **Declaración del carácter del estudio:** Se explicita que el trabajo es **descriptivo / asociacional**, eliminando cualquier término de causalidad directa.

#### E. Declaración de IA y Verificación Bibliográfica 

* [x] **Transparencia en el uso de IA:** Archivo `declaracion_ia.md` redactado especificando los alcances de la asistencia recibida.

* [x] **Citas verificadas:** Todas las referencias bibliográficas fueron cotejadas contra las páginas originales de las *Notas de Econometría (UNAM)* y el *Manual de Práctica del Proyecto Final*.

## Declaración del uso de inteligencia artificial



## Contribuciones

## Referencias
