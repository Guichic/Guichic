# 📑 Especificación de Requisitos de Software (SRS)
## Marco Estocástico sin Malla para Placas FG-CNTRC (Pedestal Bomba OH2)

**Versión:** 1.0  
**Autor:** Guillermo Medrano  
**Estado:** En desarrollo / Borrador  
**Estándar de referencia:** IEEE 830 (adaptado)

---

## 1. Introducción

### 1.1 Propósito
El presente documento especifica los requisitos funcionales y no funcionales del software *Meshless Stochastic Framework for FG-CNTRC*. Este sistema está diseñado para realizar análisis probabilísticos de vibraciones libres y flexión estática de placas de materiales compuestos funcionalmente graduados reforzados con nanotubos de carbono (FG-CNTRC) con porosidad, aplicado al pedestal de la bomba centrífuga horizontal OH2.

### 1.2 Alcance
El software implementa un enfoque cliente-servidor. El núcleo (backend) realiza los cálculos matemáticos complejos (HSDT, KL, RPIM, MPSM) en Python, mientras que la interfaz de usuario (frontend) se construye en HTML/JS/CSS. La persistencia de los datos de configuración y resultados se maneja mediante archivos JSON.

### 1.3 Definiciones y Acrónimos
*   **FG-CNTRC:** Functionally Graded Carbon Nanotube-Reinforced Composite.
*   **HSDT:** Higher-Order Shear Deformation Theory (Teoría de Reddy).
*   **KL:** Expansión de Karhunen-Loève.
*   **RPIM:** Radial Point Interpolation Method (Método sin malla).
*   **MPSM:** Modified Stochastic Perturbation Method.
*   **OH2:** Bomba centrífuga horizontal según norma API 610.

---

## 2. Descripción General

### 2.1 Perspectiva del Producto
El sistema sustituye los métodos deterministas tradicionales y las costosas simulaciones de Monte Carlo por un enfoque de perturbación de segundo orden. Permite identificar parámetros críticos (espesor, módulo de Young de la cerámica y fracción de volumen) mediante análisis de sensibilidad (Índices de Sobol).

### 2.2 Funciones Principales
1.  **Módulo de Entrada de Datos:** Configuración geométrica de la placa y propiedades del material.
2.  **Módulo Matemático (Core):** Discretización espacial (RPIM), modelado de campos aleatorios (KL) y propagación de incertidumbre (MPSM).
3.  **Módulo de Visualización:** Interfaz gráfica (Workspace Unificado) para la configuración y lectura de resultados.

### 2.3 Restricciones de Diseño
*   **Lenguaje Backend:** Python 3.10+ (Uso de NumPy, SciPy).
*   **Frontend:** HTML5, CSS3 y JavaScript ES2022 (Interfaz limpia, sin dependencias pesadas).
*   **Persistencia:** Archivos JSON (los cuales están excluidos del control de versiones por seguridad).

---

## 3. Requisitos Específicos

### 3.1 Requisitos Funcionales (RF)

| ID | Nombre | Descripción | Prioridad |
| :--- | :--- | :--- | :--- |
| **RF-01** | **Configuración del Material** | El sistema debe permitir ingresar las propiedades del material (E, ρ, porosidad) tanto para la matriz como para los nanotubos de carbono (CNT). | Alta |
| **RF-02** | **Generación de Campos Aleatorios** | El sistema debe discretizar las propiedades variables (E, ρ) usando la Expansión de Karhunen-Loève, permitiendo configurar el número de términos $M$ (ej. $M=10$). | Alta |
| **RF-03** | **Cálculo de Frecuencias Naturales** | El backend debe calcular las frecuencias naturales de vibración libre utilizando la Teoría HSDT de Reddy y el método RPIM. | Alta |
| **RF-04** | **Propagación de Incertidumbre** | El sistema debe aplicar el método MPSM de segundo orden para calcular la media y la desviación estándar de las frecuencias obtenidas. | Alta |
| **RF-05** | **Análisis de Sensibilidad** | El sistema debe calcular los Índices de Sobol para identificar qué variable (espesor, módulo de cerámica, fracción de volumen, etc.) afecta más la respuesta estructural. | Media |
| **RF-06** | **Exportación de Resultados** | El sistema debe guardar los resultados del análisis y las gráficas generadas (convergencia KL, índices de Sobol) en formato JSON y PDF. | Media |

### 3.2 Requisitos No Funcionales (RNF)

| ID | Categoría | Descripción |
| :--- | :--- | :--- |
| **RNF-01** | **Rendimiento** | El cálculo del análisis estocástico con $M=10$ términos de KL no debe superar los 5 segundos en un procesador estándar. |
| **RNF-02** | **Seguridad** | El acceso al repositorio y a los datos de simulación debe ser mediante invitación (repositorio privado). Los archivos `.json` generados no deben subirse al repositorio de código. |
| **RNF-03** | **Usabilidad** | La interfaz web (Workspace Unificado) debe permitir al usuario visualizar los resultados sin necesidad de editar el código fuente. |
| **RNF-04** | **Mantenibilidad** | El código Python debe seguir los estándares PEP 8 y estar modularizado (carpetas `core`, `frontend`, `tests`). |

---

## 4. Plan de Implementación y Validación

El desarrollo y validación del software se divide en las siguientes fases (T1 - T5), según lo establecido en el proyecto:

*   **T1 (Núcleo Determinista):** Implementación de las matrices de rigidez y masa usando HSDT y RPIM. Validación contra resultados analíticos.
*   **T2 (Núcleo Estocástico - KL):** Integración de la expansión de Karhunen-Loève para generar campos aleatorios. Validación de convergencia en media cuadrática.
*   **T3 (Propagación - MPSM):** Implementación del método de perturbación de segundo orden. Validación de momentos estadísticos frente a simulaciones de Monte Carlo (Muestreo de Hipercubo Latino).
*   **T4 (Análisis de Sensibilidad):** Cálculo de índices de Sobol y generación de gráficas de convergencia.
*   **T5 (Integración y Frontend):** Desarrollo del *Workspace Unificado* en HTML/JS/CSS y validación con el caso de estudio real (Pedestal Bomba OH2 a 3600 RPM).

---

## 5. Caso de Estudio: Validación de Resonancia (Pedestal OH2)

El software debe ser capaz de alertar si el diseño propuesto entra en resonancia. Para la bomba OH2 operando a **3600 RPM (60 Hz)**:
*   La frecuencia natural del pedestal calculada debe ser de **~25 Hz (1500 CPM)**.
*   El software debe verificar que la frecuencia natural está alejada de la zona de resonancia crítica (Frecuencia de excitación 1X = 60 Hz).

---
*Fin del documento SRS.*
