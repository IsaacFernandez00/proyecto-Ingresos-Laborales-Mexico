# Proyecto-Econometría

Econometría I — Facultad de Ciencias, UNAM · Semestre 2027-I

Elaboro: Isaac Fernandez Navarrete

## Pregunta empírica

**¿En qué medida se asocian los años adicionales de escolaridad con el ingreso laboral por hora de la población ocupada de 15 a 64 años en México durante el tercer trimestre de 2026?**

## Datos

| Campo | Descripción |
| :--- | ---: |
| Fuente | Microdatos de la **Encuesta Nacional de Ocupación y Empleo (ENOE - INEGI)**. Muestreo probabilístico, bietápico, estratificado y por conglomerados. **Recorte de muestra:** Población económicamente activa ocupada (`CLASE2 == 1`), de 15 a 64 años cumplidos (`15 &lt;= EDA &lt;= 64`), con reporte de ingreso por hora positivo y válido (`0 &lt; ING\_X\_HRS &lt; 999900`) y escolaridad reportada (`ANIOS\_ESC &lt;= 25`)  |
| Archivo | .../datos/ENOE\_SDEMT326.csv  |
| Formato | CSV (.csv); se lee con pandas.read\_csv  |
| Unidad de Observación | Persona individual residente en México que forma parte de la población ocupada, México  |
| N | ~5,000 (Muestra analítica procesada tras filtros)  |
| Periodo | Tercer Trimestre 2026  |


| Variable | Significado | Unidades |
| :--- | :---: | ---: |
| `ing\_x\_hrs` | Ingreso laboral por hora | Pesos mexicanos por hora ($/hr) | 
| `ln\_ing\_x\_hrs` | Logaritmo natural del ingreso por hora ($\ln(Y)$) | Logaritmo de pesos por hora | 
| `anios\_esc` | Años de escolaridad acumulados y aprobados | Años de estudio (0 a 22) | 
| `eda` | Edad de la persona | Años cumplidos (15 a 64) | 
| `exper` | Experiencia laboral potencial | Años ($\max(0, \text{eda} - \text{anios\_esc} - 6)$) | 
| `exper2` | Experiencia potencial al cuadrado | $\text{Años}^2$ | 
| `hombre` | Sexo de la persona | Variable dicotómica ($1 = \text{Hombre}, 0 = \text{Mujer}$) | 
| `ent` | Entidad federativa de residencia | Código geográfico oficial (1 a 32) | 
| `ingocup` | Ingreso mensual por trabajo principal | Pesos mexicanos al mes ($/mes) | 
| `hrsocup` | Horas trabajadas a la semana | Horas semanales (hrs/sem) | 
| `clase2` | Condición de ocupación | Categoría ($1 = \text{Población Ocupada}$) |



## Modelo y Estimador

Función semi-logarítmica, estimada en logaritmos: 
```text ln(ing\_x\_hrs) = b0 + b1·anios\_esc + b2·exper + b3·exper2 + b4·hombre + sum(gamma\_k·ent\_k) + u ```

* **Estimador:** MCO.
* **Linealidad:** El modelo es lineal en los parámetros, no en las variables. Esta distinción está en el capítulo 1 de las notas y es la razón por la que MCO aplica.
* **Errores estándar:** Robustos ante heterocedasticidad (Huber-White / HC1) y agrupados por entidad federativa (`ent`), dada la estructura de corte transversal de la ENOE con posible correlación intra-estatal.


## Estrategia de identificación

## Resultados principales

## Verificación

## Cómo reproducir

## Declaración del uso de inteligencia artificial

## Contribuciones

## Referencias
