# 📊 Dashboard de Recursos Humanos en Power BI

## 📌 Descripción del Proyecto

Este proyecto consiste en el desarrollo de un dashboard interactivo en Power BI orientado al análisis de indicadores clave de Recursos Humanos (HR Analytics).

El objetivo principal es proporcionar una visión clara del estado de la organización mediante el seguimiento de métricas como headcount, rotación de personal, costos de nómina y desviaciones respecto al presupuesto.

---

## 🎯 Objetivos del Dashboard

* Analizar el número total de empleados (Headcount)
* Evaluar la rotación de personal
* Monitorear el costo total de nómina
* Comparar presupuesto vs gasto real
* Identificar tendencias y desviaciones
* Permitir análisis por tiempo y departamento

---

## 🧠 Modelado de Datos

Se implementó un modelo tipo **estrella (Star Schema)** para optimizar el rendimiento y facilitar el análisis:

* **Tablas de dimensión:**

  * Dim_Employee
  * Dim_Department
  * Dim_Position
  * Calendar

* **Tablas de hechos:**

  * Fact_Headcount
  * Fact_Payroll
  * Fact_Budget
  * Fact_Movements

---

## 📐 Medidas DAX Principales

### 👥 Headcount

```DAX
Headcount = DISTINCTCOUNT(Fact_Headcount[employeeID])
```

### 🔄 Rotación

```DAX
Rotacion = COUNT(Fact_Movements[employeeID])
```

### 💰 Costo de Nómina

```DAX
Costo Nomina = SUM(Fact_Payroll[Costo Total])
```

### 📊 Presupuesto

```DAX
Presupuesto = SUM(Fact_Budget[Presupuesto])
```

### 📉 Variación

```DAX
Variacion = [Costo Nomina] - [Presupuesto]
```

### 📈 % Variación

```DAX
% Variacion = DIVIDE([Variacion], [Presupuesto])
```

---

## 📊 Visualizaciones Incluidas

### 🟣 Página 1: Resumen Ejecutivo

* KPIs principales:

  * Headcount
  * Rotación
  * Costo de Nómina
  * Presupuesto
  * Variación
* Gráfico de columnas:

  * Comparación Presupuesto vs Costo Real por mes
* Filtro por año

---

### 🔵 Página 2: Análisis de Personal

* Rotación por departamento
* Headcount por departamento
* Segmentación por departamento
* Análisis comparativo entre áreas

---

## 🎨 Diseño y Experiencia de Usuario

* Uso de una paleta de colores corporativa (azul, gris, verde, rojo)
* Formato condicional para resaltar desviaciones
* Tooltips personalizados para enriquecer el análisis
* Layout limpio y organizado
* Separación por páginas (visión ejecutiva vs análisis detallado)

---

## 🛠 Herramientas Utilizadas

* Power BI Desktop
* DAX (Data Analysis Expressions)
* Modelado de datos tipo estrella

---

## 📂 Estructura del Repositorio

```
/project
  ├── dashboard.pbix
  ├── dataset.xlsx
  ├── preview.pdf
  └── README.md
```

---

## 🚀 Resultados

Este dashboard permite:

* Identificar áreas con alta rotación
* Analizar el comportamiento del headcount
* Evaluar el control de costos
* Detectar desviaciones presupuestarias de forma visual

---

## 💼 Autor

**Carlos Liriano**

---

## 📬 Contacto

Si deseas conocer más sobre el proyecto o colaborar, no dudes en contactarme.
# powerbi-hr-dashboard
