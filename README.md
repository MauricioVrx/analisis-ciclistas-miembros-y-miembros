
# 🚴 Estrategia de Conversión: Del Ciclista Casual al Miembro Anual

[![Status](https://img.shields.io/badge/Estado-Finalizado-success.svg)](README.md)
[![Python](https://img.shields.io/badge/Hecho_con-Python_3.11-blue)](https://www.python.org/)
[![Tableau](https://img.shields.io/badge/Visualización-Tableau_Public-orange)](https://public.tableau.com/app/profile/mauricio.villanueva/viz/AnlisisComparativoCiclistasCasualesvs_Socio/)
[![Análisis](https://img.shields.io/badge/Análisis-Jupyter_Notebook-red)](https://www.kaggle.com/code/mvr513/an-lisis-comparativo-ciclistas-casuales-vs-socio)

---

## 🎯 1. Resumen Ejecutivo y Pregunta de Negocio

El proyecto se enfoca en resolver una pregunta clave para Cyclistic: impulsar la **conversión del 8.7% de usuarios ocasionales a Miembros Anuales** para asegurar ingresos recurrentes.

- **Pregunta Clave:** ¿Cómo difieren los **patrones de uso** (duración, temporalidad) del **Ciclista Casual** respecto al **Miembro Anual**, y qué *insights* pueden usarse para diseñar una estrategia de conversión efectiva?
- **Impacto Buscado:** Definir el comportamiento del usuario Casual (ocio vs. transporte) para **personalizar ofertas** y funcionalidades, maximizando la tasa de conversión.

---

## 💡 2. Hallazgos Cuantitativos Clave (El Insight)

El análisis comparativo (basado en 784.285 viajes válidos) reveló diferencias claras que indican una **motivación de uso opuesta** entre ambos grupos, siendo la clave para la estrategia de *marketing*:

| Métrica | Patrón del Miembro (Socio) | Patrón del Casual (Ocasional) | Implicación de Negocio |
| :--- | :--- | :--- | :--- |
| **Mediana de Duración** | ~ 8$ minutos | ~ 23$ minutos | **Miembro:** Busca **eficiencia** (transporte). **Casual:** Busca **tiempo de uso** (ocio). |
| **Patrón Horario** | Bimodal (Picos AM/PM laborales) | Pico único ancho (12 PM - 5 PM) | **Miembro:** Uso laboral. **Casual:** Uso recreativo/turismo. |
| **Días de Uso** | Consistente Lunes-Viernes | Fuerte concentración Sábados/Domingos | La estrategia de conversión debe ser dirigida a los **fines de semana**. |

---

## 🚀 3. Recomendaciones Accionables (Fase Actuar)

Basado en el perfil de "usuario de ocio, fin de semana y viajes largos" del Ciclista Casual, se proponen dos acciones directas:

1.  **Prioridad de Conversión en Ocio:** Dirigir la promoción de membresía anual **solo en fines de semana** y destacar el "valor por hora extra" o "viajes ilimitados de larga duración" en la publicidad.
2.  **Mejora de Producto y Colocación:** Concentrar la disponibilidad de bicicletas en **puntos de interés turístico y parques** durante los fines de semana (donde los Casuales buscan experiencia), en lugar de optimizar únicamente las estaciones de conmutación laboral.

---

## ⚙️ 4. Stack Tecnológico y Metodología

-   **Herramientas:** Python (Pandas, NumPy, Seaborn), Tableau Public (Dashboard Interactivo).
-   **Análisis:** Se siguió el ciclo de vida del dato (Preguntar, Preparar, Procesar, Analizar, Compartir).
-   **Rigor:** Aplicación de un **filtro estricto** en la duración del viaje (> 59$ segundos) y **homologación** de columnas para garantizar la integridad de las métricas.
-   **Datos Fuente:** Viajes de Q1 2019 y Q1 2020 (Divvy Bikeshare, licencias de Motivate International Inc.).

---

## 🔗 Navegación

| Recurso | Enlace |
| :--- | :--- |
| **Análisis Completo (Notebook)** | [Ver el Notebook de Kaggle]([kaggle.com/code/mvr513/an-lisis-comparativo-ciclistas-casuales-vs-socio) |
| **Autor** | [Mauricio Villanueva Rivera](linkedin.com/in/mauricio-villanueva-rivera]) |