# Proyecto: Radiografía del Mercado Laboral para Data Analysts
**Autor:** Karina  
**Objetivo:** Analizar las tendencias salariales y las habilidades más demandadas en el sector de análisis de datos para diseñar una estrategia de empleabilidad efectiva.

---

## 1. El Desafío de los Datos (Limpieza y Auditoría)
Para este proyecto se analizó un dataset de Kaggle con miles de ofertas de empleo. El mayor reto no fue analizar los datos, sino limpiarlos para asegurar conclusiones reales. El proceso incluyó:
* **Eliminación de Ruido Masivo:** Se identificaron y eliminaron **22,191 registros duplicados**, limpiando el dataset de vacantes repetidas entre plataformas como LinkedIn y Upwork.
* **Detección de Outliers Extremos:** Se auditaron salarios atípicos superiores a los $500,000 USD. Se descubrió que correspondían a roles de otra especialidad (Quantitative Researchers) o errores de extrapolación de tarifas por hora en Upwork. El dataset se limitó a un rango real de **$300,000 USD**.
* ## 2. Radiografía del Mercado Salarial (El Histograma)
Al graficar la distribución de los salarios estandarizados, descubrimos que el mercado de Data Analysts no sigue una curva tradicional, sino una **Distribución Bimodal con Sesgo Positivo**:

* **El Primer Pico (~$70,000 USD):** Representa el mercado base, ideal para posiciones Junior y Mid-Level. Es el punto de entrada más común en la industria.
* **El Segundo Pico (~$120,000 USD):** Muestra el mercado especializado y Senior. Aquí es donde se estabilizan los profesionales que dominan arquitecturas de datos complejas.
* **La Cola Larga (Sueldos > $200,000 USD):** Son anomalías reales pero escasas, reservadas para puestos directivos o roles de alta especialización en empresas gigantes tecnológicas.

## 3. Habilidades Premium vs. Herramientas Tradicionales
![Comparativa de Habilidades y Salarios](comparativa_habilidades_salarios.png)
Comparamos el impacto en el salario mediana de las tres herramientas reina del análisis de datos (SQL, Python y Excel) basándonos en los requisitos del título del puesto:

* **Excel (238 vacantes / Mediana: $64,480 USD):** Sigue siendo la herramienta más solicitada en volumen debido a la operación diaria de las empresas, pero es la que tiene la mediana salarial más baja, atrapada en el primer escalón del mercado.
* **SQL (141 vacantes / Mediana: $75,000 USD):** Aunque aparece menos en los títulos, el mercado premia esta habilidad con un salto de **$10,000 USD adicionales al año** en la mediana. SQL es el verdadero boleto para escalar al siguiente nivel profesional.

## 4. Conclusión Estratégica para el Mercado Internacional
Aunque el dataset presenta un sesgo 100% estadounidense en sus salarios, más del **70% de la oferta total está catalogada como "Anywhere" (Remoto Global)**. 

**Estrategia de Empleabilidad:** Para un analista basado en Latinoamérica, dominar **SQL** y apuntar a vacantes remotas en el mercado internacional representa la oportunidad más lucrativa, permitiendo acceder a sueldos competitivos en dólares sin la necesidad de reubicación geográfica.
