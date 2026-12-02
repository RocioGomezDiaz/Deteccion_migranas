# Detección de migraña a partir de EEG y ECG

Clasificador **sano / migraña** a partir de registros de EEG frontal y ECG, desarrollado en el
PSF Challenge 2025-2026 (Grado en Ingeniería Biomédica, Universidad Rey Juan Carlos).

El modelo final es un **Naïve Bayes gaussiano con 4 features** y obtiene **0,684 de accuracy en el
conjunto de test de Kaggle**, frente a 0,605 del modelo inicial de 12 features.

## Resultados

| Modelo | Nº features | Accuracy CV (5 particiones × 10 repeticiones) | Accuracy test (Kaggle) |
|---|---|---|---|
| Modelo inicial | 12 | 0,665 ± 0,100 | 0,605 |
| Sin features redundantes | 6 | 0,690 ± 0,119 | — |
| **Modelo final** | **4** | **0,767 ± 0,092** | **0,684** |

Features del modelo final:

| Señal | Feature | Descripción |
|---|---|---|
| ECG | `log_RMSSD` | Variabilidad cardíaca a corto plazo (logaritmo de RMSSD) |
| ECG | `Mean_RR` | Intervalo RR medio |
| EEG | `SampEn_Fz` | Entropía muestral del canal Fz |
| EEG | `rel_theta_cen` | Potencia relativa en theta (4–8 Hz), canales FCz/FC2 |

Validación cruzada sin sesgo hacia ninguna clase (umbral 0,5):

|  | Predicho sano | Predicho migraña |
|---|---|---|
| **Sano** | 33 | 9 |
| **Migraña** | 9 | 27 |

## Conclusiones

- **La variabilidad cardíaca es lo que mejor separa las clases.** RMSSD, pNN50, SDNN y el RR
  medio son más altos en sanos (AUC ≈ 0,64–0,74, p < 0,05). Ninguna feature de EEG frontal
  supera AUC 0,59 por sí sola.
- **Quitar features redundantes mejora Naïve Bayes.** El modelo supone que las features son
  independientes, y en los datos varios canales son prácticamente la misma señal
  (Fz≈F2 y FCz≈FC2 con r = 1,00; F1≈FC1 con r = 0,98), al igual que SDNN, RMSSD y pNN50
  (r > 0,93). Repetir la misma información hace que el modelo cuente dos veces la misma evidencia.
- **Añadir muchas features empeora el resultado.** Con 78 pacientes, meter todas las features
  candidatas baja la accuracy en validación cruzada a 0,546.
- **La accuracy sobre el propio train es engañosa.** El modelo inicial daba 0,705 en train,
  pero 0,665 con validación cruzada y 0,605 en test.

## Datos

78 pacientes de entrenamiento (42 sanos, 36 con migraña) y 38 de test. Cada registro
contiene 6 canales de EEG frontal (F1, FC1, Fz, F2, FCz, FC2) y un ECG a 512 Hz, en reposo o
durante estimulación visual y auditiva a 4 y 6 Hz.

Los datos proceden del dataset de Carnegie Mellon University *Ultra high-density EEG recording
of interictal migraine and controls: sensory and rest*
([DOI: 10.1184/R1/12636731](https://doi.org/10.1184/R1/12636731)), asociado al artículo de
Chamanzar et al., *Abnormalities in cortical pattern of coherence in migraine detected using
ultra high-density EEG*.

**Los datos no se incluyen en este repositorio.** Para ejecutar el notebook, colócalos con
esta estructura:

```
dataset/
├── training/        # ficheros pXX.mat
├── test/            # ficheros pXX.mat
└── training.xlsx    # columnas ID, class (0 = sano, 1 = migraña)
```

## Metodología

1. **Filtrado** Butterworth paso banda: EEG 0,1–70 Hz y ECG 0,5–40 Hz (`src/filtros.py`).
2. **Ventanas** de 90 s con un 50 % de solape. Las features se calculan por ventana y se
   resumen con la mediana de cada paciente.
3. **Features de EEG:** potencia relativa por bandas (Welch, resolución 0,25 Hz), ratio
   alpha/theta, frecuencia del pico alpha, coherencia entre regiones, respuesta a la
   estimulación a 4 y 6 Hz y entropía muestral.
4. **Features de ECG:** detección de picos R con NeuroKit2, corrección de latidos anómalos
   y métricas de variabilidad cardíaca (SDNN, RMSSD, pNN50, RR medio, LF/HF).
5. **Selección de features:** AUC univariante y correlación entre features para quitar las
   redundantes.
6. **Modelo:** pipeline de imputación por mediana, estandarización y GaussianNB, evaluado
   con validación cruzada estratificada repetida (5 particiones × 10 repeticiones).

## Estructura del repositorio

```
├── notebooks/
│   └── deteccion_migranas.ipynb   # análisis completo, del filtrado a la predicción
├── src/
│   └── filtros.py                 # filtros Butterworth para EEG y ECG
├── results/
│   └── submission.csv             # predicciones del modelo final para el test
├── requirements.txt
└── README.md
```

## Cómo ejecutarlo

```bash
git clone https://github.com/<tu-usuario>/<nombre-del-repo>.git
cd <nombre-del-repo>
pip install -r requirements.txt
jupyter notebook notebooks/deteccion_migranas.ipynb
```

El notebook se desarrolló en Google Colab. Para ejecutarlo en local, cambia las rutas
`training_path`, `test_path` y `cache_dir` para que apunten a tu carpeta `dataset/`, y
omite las celdas que montan Google Drive.

## Limitaciones

- Con 78 pacientes de entrenamiento la varianza es alta: en cada partición de la validación
  cruzada, un paciente equivale a unos 6 puntos de accuracy.
- La combinación final de features se eligió comparando varias opciones con la misma
  validación cruzada, por lo que el 0,767 es algo optimista. El 0,684 de test es la
  estimación más fiable.
- Solo se dispone de 6 canales frontales, no del EEG de alta densidad completo del estudio
  original.

## Autora

**Rocío Gómez Díaz** — Grado en Ingeniería Biomédica, Universidad Rey Juan Carlos.

Proyecto realizado en el marco del PSF Challenge 2025-2026, a partir del notebook base
proporcionado en la asignatura.
