# Time Series Anomaly Detection — IoT T-Sensor

Учебный прототип системы прогнозирования и обнаружения аномалий
во временных рядах IoT-датчиков температуры.

## Описание проекта

**Датасет:** IoT T-Sensor Dataset for Anomaly Detection (Kaggle)  
**Период:** 01.01.2024 – 11.01.2024, интервал 5 минут  
**Устройства:** 4 датчика DHT11 (A, B, C, D), 3000 наблюдений  
**Целевой признак:** Temperature (нормализованные показания, z-score)

## Структура репозитория

```
time-series-anomaly-practice/
├── README.md
├── requirements.txt
├── notebooks/
│   └── anomaly_detection_project.ipynb
├── data/
│   └── synthetic_iot_dataset_challenging.csv
└── results/
    ├── temperature_visual_analysis.png
    ├── forecast_baseline_lr.png
    ├── forecast_rf.png
    ├── anomaly_detection_comparison.png
    ├── results_forecast.csv
    └── results_anomaly.csv
```

## Результаты

### Прогнозирование температуры

| Модель                        | MAE    | RMSE   |
| ----------------------------- | ------ | ------ |
| Линейная регрессия (baseline) | 0.5600 | 0.7223 |
| Random Forest                 | 0.5673 | 0.7281 |

### Обнаружение аномалий

| Метод               | Precision | Recall | F1-score |
| ------------------- | --------- | ------ | -------- |
| Z-score (порог=2.0) | 0.040     | 0.011  | 0.018    |
| Isolation Forest    | 0.134     | 0.134  | 0.134    |

## Запуск

### Google Colab (рекомендуется)

1. Открыть `notebooks/anomaly_detection_project.ipynb` в Google Colab
2. Runtime → Run all

### Локально

```bash
pip install -r requirements.txt
jupyter notebook notebooks/anomaly_detection_project.ipynb
```

## Данные

Датасет `synthetic_iot_dataset_challenging.csv` в папке `data/`.

## Стек

Python 3.x, pandas, numpy, matplotlib, scikit-learn
