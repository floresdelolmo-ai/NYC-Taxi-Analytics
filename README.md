# 🚖 NYC Taxi Analytics: End-to-End Data Engineering with Microsoft Fabric

<p align="center">
  <a href="#-english">🇬🇧 English</a> | <a href="#-español">🇪🇸 Español</a>
</p>


## 🇪🇸 Español

### 📖 Resumen del Proyecto
Este proyecto demuestra una solución completa de **Ingeniería de Datos y Analítica End-to-End** utilizando el ecosistema de **Microsoft Fabric**. El pipeline ingesta, limpia, transforma y modela los datos de los taxis de Nueva York para alimentar un dashboard de Power BI de alto rendimiento.

### 📊 Fuente de Datos
El dataset utilizado es el registro oficial de viajes de la **NYC Taxi & Limousine Commission (TLC)**, disponible en el [Portal de Datos Abiertos de NYC](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page). Son registros reales de millones de viajes que incluyen horarios, ubicaciones, distancias y tarifas.

### 🎯 Puntos Clave
* **Arquitectura Lakehouse:** Uso de OneLake para almacenamiento unificado.
* **Modelado en Estrella:** Transformación de archivos planos en un modelo de Hechos y Dimensiones.
* **UI de Alto Contraste:** Dashboard estilo Cyberpunk accesible para usuarios con daltonismo.
* **DAX Avanzado:** KPIs dinámicos para Ingresos, Viajes y Distancia Media.

### ⚖️ Decisiones de Modelado y Calidad de Datos

* **Grano y trazabilidad:** el modelo se orienta a un grano de **un registro por viaje** en la tabla de hechos, respaldado por dimensiones conformadas (calendario, zonas/ubicaciones y tipología). En un entorno productivo, los registros anómalos (distancias ≤ 0, tarifas incoherentes o fechas fuera de rango) se derivan a una tabla de cuarentena/auditoría en lugar de borrarse sin rastro.
* **Por qué PySpark frente a SQL o Power Query:** se eligió **PySpark** en Fabric para estandarizar esquemas, aplicar reglas de depuración reproducibles y escalar el procesado antes de publicar en Gold, evitando duplicar lógica de limpieza en Power Query o en el propio informe.
* **Ordenación semántica:** preparar `Month_Number` desde el ETL facilita el modelo, pero la ordenación real del mes en los visuales debe configurarse explícitamente en el modelo semántico (*Ordenar por columna*) sobre `Month_Name`.

### 💡 Retos y Soluciones Técnicas
#### 1️⃣ Calidad y Limpieza de Datos (El reto de los "Datos Sucios") 🧹
**Reto:** Los datos brutos contenían distancias negativas, registros con coste cero y formatos inconsistentes.
**Solución:** Script en **PySpark** para filtrar valores atípicos y errores lógicos, garantizando la fiabilidad de los datos finales.

#### 2️⃣ Implementación de Arquitectura de Medallón 🏗️
**Reto:** Gestionar la transición de datos sin perder la trazabilidad o linaje.
**Solución:** Organización en capas **Bronze, Silver y Gold**, asegurando un pipeline escalable y auditable en Fabric.

#### 3️⃣ El problema del orden de los meses 📅
**Reto:** Power BI ordenaba los meses alfabéticamente en lugar de cronológicamente.
**Solución:** Creación de la columna `Month_Number` en **PySpark** para forzar el orden cronológico correcto.

#### 4️⃣ Rendimiento y Granularidad ⚡
**Reto:** El uso de archivos planos masivos ralentizaba las consultas en los informes.
**Solución:** Rediseñé los datos en un **Esquema en Estrella** (Hechos/Dimensiones), optimizando el modelo semántico para una respuesta instantánea.

#### 5️⃣ Accesibilidad y Contraste Visual 🎨
**Reto:** Las paletas estándar no tenían suficiente contraste para modo oscuro o usuarios con daltonismo.
**Solución:** Implementé una paleta "Neon Cyan" (`#00FFFF`) sobre fondo negro puro para garantizar la máxima legibilidad y estética moderna.


---

## 🇬🇧 English

### 📖 Project Overview
This project demonstrates a complete **End-to-End Data Engineering & Analytics solution** utilizing the **Microsoft Fabric** ecosystem. The pipeline ingests, cleans, transforms, and models NYC Taxi trip data to drive a high-performance Power BI dashboard.

### 📊 Data Source
The dataset used in this project is the **official NYC Taxi & Limousine Commission (TLC)** Trip Record Data, sourced from the [NYC Open Data Portal](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page). These are real-world records of millions of trips, including pick-up/drop-off times, locations, distances, and fares.

### 🎯 Key Features
* **Lakehouse Architecture:** Utilizing OneLake for unified storage.
* **Star Schema Modeling:** Transformed flat files into a Fact/Dimension model.
* **High-Contrast UI:** Cyberpunk-style dashboard accessible for color-blind users.
* **Advanced DAX:** Dynamic KPIs for Revenue, Trips, and Average Distance.

### ⚖️ Modeling & Data Quality Decisions

* **Grain and lineage:** the semantic model targets a **one-row-per-trip** fact grain paired with conformed dimensions (calendar, zones/locations, attributes). In production, invalid records (non-positive distances, inconsistent fares, or out-of-range timestamps) should be routed to a quarantine/audit table rather than silently dropped.
* **Why PySpark over SQL or Power Query:** **PySpark** in Fabric provides reproducible cleansing rules and scalable transformations across Bronze/Silver/Gold, avoiding scattered transformation logic inside Power Query or report-level queries.
* **Semantic sorting note:** generating `Month_Number` upstream prepares the data, while chronological display of `Month_Name` still requires explicit *Sort by Column* configuration in the semantic model.

### 💡 Challenges & Technical Solutions
#### 1️⃣ Data Quality & Cleaning (The "Dirty Data" Challenge) 🧹
**Challenge:** Raw data contained negative distances, zero-fare records, and inconsistent formats.
**Solution:** I implemented a **PySpark** script to filter outliers and logical errors, ensuring the dashboard reflects realistic business operations.

#### 2️⃣ Medallion Architecture Implementation 🏗️
**Challenge:** Managing data transition from raw files to business tables without losing lineage.
**Solution:** Organized the workspace into **Bronze, Silver, and Gold** layers, ensuring a scalable and auditable pipeline within Microsoft Fabric.

#### 3️⃣ The "Month Sort" Problem 📅
**Challenge:** Power BI sorted months alphabetically (April, August...) instead of chronologically.
**Solution:** Enriched `dim_calendar` in **PySpark** with a `Month_Number` column to force the correct chronological sort order.

#### 4️⃣ Data Performance & Granularity ⚡
**Challenge:** Massive flat files caused slow query performance in visual reports.
**Solution:** Re-engineered the data into a **Star Schema** (Fact/Dimensions), optimizing the semantic model for lightning-fast responsiveness.

#### 5️⃣ Accessibility & Visual Contrast 🎨
**Challenge:** Standard palettes lacked enough contrast for dark mode or color-blind users.
**Solution:** Implemented a "Neon Cyan" palette (`#00FFFF`) on a deep black background to ensure maximum readability and a modern aesthetic.

---

## 🔗 Conectemos / Connect 
* **🌐 Portfolio:** [yatawek.vercel.app](https://yatawek.vercel.app)
* **💼 LinkedIn:** [floresdelolmo](https://www.linkedin.com/in/floresdelolmo/)
* **📧 Email:** jfloresdelolmo@gmail.com
