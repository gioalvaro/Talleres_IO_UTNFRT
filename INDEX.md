# 📑 Índice Detallado de Talleres

## Estructura del Repositorio

Este repositorio contiene **9 talleres prácticos** de Investigación Operativa con enunciados, datos y soluciones (cuando aplique).

---

## 01 - Taller de Programación Lineal Continua

**Objetivo:** Modelado y resolución de problemas de optimización lineal con variables continuas.

**Contenido:**
- `Taller_PL_Continuo_Enunciados.docx` — Enunciados de 10 ejercicios
- `Datos/` — 20 archivos CSV con datos para cada ejercicio
  - Problemas de producción, mezcla, asignación de recursos
  - Ejemplos: Muebles, Agrícola, Dieta, Viajes, etc.

**Temas:**
- Formulación de modelos lineales
- Método Simplex
- Análisis de sensibilidad

---

## 02 - Taller de Programación Lineal Entera

**Objetivo:** Problemas donde las variables deben ser enteras o binarias.

**Contenido:**
- `Taller_PLE_Enunciados.docx` — Enunciados de 10 ejercicios
- `Datos/` — 20 archivos CSV
  - Proyectos (Knapsack), Localización, Asignación binaria
  - Problemas complejos de optimización

**Temas:**
- Variables enteras y binarias
- Branch & Bound
- Programación con restricciones lógicas

---

## 03 - Taller de Transporte

**Objetivo:** Problemas de distribución y logística óptima.

**Contenido:**
- `Taller_Transporte_Enunciados.docx` — Enunciados de 10 ejercicios
- `Datos/` — 16 archivos CSV
  - Problemas balanceados y no balanceados
  - Múltiples centros de distribución

**Temas:**
- Método de Vogel
- Degeneración
- Optimización en redes de transporte

---

## 04 - Taller de Asignación

**Objetivo:** Asignación óptima de recursos (personas a tareas, máquinas a trabajos, etc.).

**Contenido:**
- `Taller_Asignacion_Enunciados.docx` — Enunciados de 10 ejercicios
- `Datos/` — 6 archivos CSV
  - Matrices de costo 4x4 hasta 6x6
  - Casos de maximización y minimización

**Temas:**
- Algoritmo Húngaro
- Asignación óptima
- Casos no balanceados

---

## 05 - Taller de Trasbordo

**Objetivo:** Problemas con nodos intermedios en redes de distribución.

**Contenido:**
- `Taller_Trasbordo_Enunciados.docx` — Enunciados de 10 ejercicios
- `Datos/` — 12 archivos CSV
  - Problemas multi-nivel
  - Redes con capacidades

**Temas:**
- Modelos de trasbordo
- Distribución multi-etapa
- Optimización en redes complejas

---

## 06 - Taller de Dualidad

**Objetivo:** Teoría de dualidad y análisis de sensibilidad.

**Contenido:**
- `Taller_Dualidad_Enunciados.docx` — Enunciados de 10 ejercicios

**Temas:**
- Problema primal y dual
- Interpretación económica de variables duales
- Rangos de sensibilidad

---

## 07 - Taller de Multiobjetivo

**Objetivo:** Optimización con múltiples objetivos conflictivos.

**Contenido:**
- `Taller_Multiobjetivo_Enunciados.docx` — Enunciados de 10 ejercicios

**Temas:**
- Programación multiobjetivo
- Métodos de ponderación
- Soluciones Pareto-óptimas

---

## 08 - Taller de Inventarios

**Objetivo:** Modelos de gestión de stock y políticas de reabastecimiento.

**Contenido:**
- `Taller_Inventarios_Enunciados.docx` — Enunciados de 10 ejercicios
- `Taller_Inventarios_Soluciones.docx` — Soluciones completas
- `Datos/` — 10 archivos CSV
  - Ferretería, Electrónica, Papelera, Supermercado, etc.

**Temas:**
- EOQ (Economic Order Quantity)
- EPQ (Economic Production Quantity)
- Modelos con descuentos
- Política de backorders

---

## 09 - Taller de Pronósticos

**Objetivo:** Series temporales y proyección de demanda.

**Contenido:**
- `Taller_Pronosticos_Enunciados.docx` — Enunciados de 10 ejercicios
- `Datos/` — 10 archivos CSV
  - Panadería, Farmacia, Heladería, Juguetería, etc.

**Temas:**
- Métodos de suavizado exponencial
- Series con tendencia
- Series con estacionalidad
- Tracking Signal

---

## GUIAS_TEORICAS/

Archivos complementarios para teoría:

- `Programacion_Lineal_Fundamentos.docx`
- `Guia_Transporte_Asignacion_PLE.docx`
- `Guia_Sensibilidad_Transporte_Asignacion_PLE.docx`
- `Guia_Dualidad.docx` + `.pdf`
- `Guia_Multiobjetivo.docx` + `.pdf`
- `Guia_Inventarios.docx`
- `Guia_Pronosticos.docx`
- `PL_Guia_Completa_Formulacion.docx`

---

## 📊 Estadísticas

| Taller | Ejercicios | Archivos Datos | Con Soluciones |
|--------|-----------|----------------|----------------|
| PL Continuo | 10 | 20 | No |
| PLE | 10 | 20 | No |
| Transporte | 10 | 16 | No |
| Asignación | 10 | 6 | No |
| Trasbordo | 10 | 12 | No |
| Dualidad | 10 | 0 | No |
| Multiobjetivo | 10 | 0 | No |
| Inventarios | 10 | 10 | **Sí** |
| Pronósticos | 10 | 10 | No |
| **TOTAL** | **90** | **94** | **1 taller** |

---

## 🔧 Cómo Usar los Archivos

### Abrir Enunciados
- Los archivos `.docx` se abren con Word, Google Docs o LibreOffice
- Contienen descripción detallada de cada ejercicio

### Usar Datos
- Los archivos `.csv` están estructurados para importar en Excel o Python
- Columnas claramente etiquetadas
- Pueden usarse con Solver (Excel) o librerías de Python (PuLP, Pyomo)

### Consultar Soluciones
- Actualmente solo disponibles para **Inventarios**
- Las demás se agregarán progresivamente

---

## 👨‍🏫 Información de la Cátedra

**Profesores:**
- Profesor Álvaro
- Profesora Cristina Rojas
- Dra. Guadalupe Gramajo

**Institución:** UTN — Facultad Regional Tucumán

---

**Última actualización:** Marzo 2026  
**Versión:** 1.0
