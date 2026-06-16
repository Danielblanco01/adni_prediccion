# Predicción y caracterización de la reversión cognitiva MCI → Normal

Un enfoque de *machine learning* sobre la cohorte **ADNI (TADPOLE D1/D2)** para predecir y
caracterizar qué pacientes con deterioro cognitivo leve (MCI) revierten a cognición normal.

> Proyecto final · *Programación en Lenguaje Estadístico* · Implementación en Python

---

## Motivación

La mayoría de los estudios con ADNI predicen la **progresión** de MCI a demencia —un problema
muy estudiado—. Este trabajo aborda el fenómeno inverso y poco explorado: la **reversión** de MCI
a cognición normal. Se apoya en la observación de Winalai et al. (2026) de que casi la mitad de
las transiciones diagnósticas en ADNI son mejorías, no empeoramientos.

La reversión de MCI está documentada en la literatura (tasas del 14–31 % según el entorno) y
responde a causas tratables (depresión, sueño, medicación) o a la corrección de diagnósticos
limítrofes. Entender *quién* revierte y *por qué* tiene valor clínico directo.

## Pregunta de investigación

> Entre los pacientes con MCI en su visita basal, ¿quiénes revierten a cognición normal, y qué
> variables basales los caracterizan?

Es un problema de **clasificación binaria** con un fuerte desbalance de clases (~16:1).

## Estructura del proyecto

El análisis está en un único notebook, organizado en seis fases:

| Fase | Contenido |
|------|-----------|
| **0** | Construcción de la cohorte y la etiqueta de reversión (control del sesgo de seguimiento) |
| **1** | Preparación de predictores (basales) y split estratificado |
| **2** | Análisis univariado — el perfil del reversor |
| **3** | Modelado: Regresión Logística, Random Forest y XGBoost + GridSearch |
| **4** | Interpretabilidad (SHAP) y estabilidad (bootstrap) |
| **5** | Análisis de supervivencia (Kaplan–Meier, Cox) |

## Resultados principales

- **Perfil del reversor consistente** entre cinco métodos: parte de un MCI más leve (menor
  ADAS13/FAQ, mejor RAVLT), más joven y educado.
- **Random Forest** fue el mejor clasificador (AUPRC ≈ 0.37, ≈6× el azar; AUROC ≈ 0.88).
- **Cox** con c-index ≈ 0.80; ADAS13 y RAVLT como factores temporales robustos.
- **XGBoost quedó último**: con pocos eventos, los modelos simples e interpretables son preferibles.

## Énfasis metodológico

- Control del **sesgo de seguimiento** (ventana fija + filtro + censura).
- Manejo del **desbalance** con métricas apropiadas (AUPRC) y `class_weight`, verificado empíricamente.
- **Sin *data leakage***: preprocesamiento dentro de *pipelines*, test intacto hasta el final.
- **Estabilidad** evaluada con bootstrap; limitaciones reportadas con honestidad (41 eventos).

## Cómo ejecutar

```bash
# 1. Clonar el repositorio
git clone <url-del-repo>
cd <repo>

# 2. Crear entorno e instalar dependencias
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt

# 3. Colocar el dataset TADPOLE_D1_D2.csv en la raíz del proyecto
#    (descargable desde adni.loni.usc.edu, requiere solicitud de acceso)

# 4. Abrir el notebook
jupyter notebook Proyecto_Reversion_MCI_FINAL.ipynb
```

## Datos

Se usa el dataset **TADPOLE D1/D2**, derivado de ADNI. Por las políticas de ADNI, los datos **no
se incluyen** en el repositorio; deben solicitarse en [adni.loni.usc.edu](https://adni.loni.usc.edu).

## Limitaciones

- Pocos eventos de reversión (41) → poder estadístico limitado; resultados indicativos.
- ADNI es una cohorte de clínica/investigación → menor tasa de reversión que cohortes comunitarias.
- MMSE y CDRSB son parcialmente circulares con el diagnóstico (forman parte del criterio ADNI).

## Licencia

Proyecto académico con fines educativos.
