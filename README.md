# jsa-ai

Небольшой учебный репозиторий по теме **обучения без учителя** и **детекции аномалий** во временных рядах.

## Цель проекта

Показать полный учебный пайплайн детекции аномалий: от подготовки временных рядов до сравнения моделей и интерпретации ошибок на аномальных интервалах.

## Что внутри

- `notebooks/unsupervised_learning.ipynb` — основной ноутбук с заданиями:
  - подготовка и визуализация данных SKAB;
  - обучение моделей LOF, Isolation Forest, One-Class SVM;
  - оценка качества (AUC-ROC, AUC-PR, F1) и анализ результатов.
- `data/SKAB_teaser.csv` — датасет SKAB teaser.
- `assets/pump.png` — иллюстрация установки.

## Полезные ссылки

### Работа с данными
| Функция | Описание |
|---------|----------|
| [`pd.read_csv`](https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html) | Чтение CSV-файла |
| [`pd.to_datetime`](https://pandas.pydata.org/docs/reference/api/pandas.to_datetime.html) | Преобразование в datetime |
| [`pd.to_numeric`](https://pandas.pydata.org/docs/reference/api/pandas.to_numeric.html) | Преобразование в числовой тип |
| [`df.pivot`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.pivot.html) | Длинный формат → широкий |
| [`df.dropna`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.dropna.html) | Удаление строк с пропусками |
| [`StandardScaler`](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.StandardScaler.html) | Стандартизация признаков |

### Визуализация
| Функция | Описание |
|---------|----------|
| [`plt.subplots`](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.subplots.html) | Создание нескольких subplot |
| [`ax.axvspan`](https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.axvspan.html) | Закраска вертикального интервала |

### Детекция аномалий ([dtaianomaly](https://dtaianomaly.readthedocs.io/))
| Функция | Описание |
|---------|----------|
| [`LocalOutlierFactor`](https://dtaianomaly.readthedocs.io/en/latest/api/anomaly_detection.html#dtaianomaly.anomaly_detection.LocalOutlierFactor) | Детектор на основе локальной плотности |
| [`IsolationForest`](https://dtaianomaly.readthedocs.io/en/latest/api/anomaly_detection.html#dtaianomaly.anomaly_detection.IsolationForest) | Детектор на основе случайных разбиений |
| [`OneClassSupportVectorMachine`](https://dtaianomaly.readthedocs.io/en/latest/api/anomaly_detection.html#dtaianomaly.anomaly_detection.OneClassSupportVectorMachine) | Детектор на основе опорных векторов |

### Оценка качества
| Функция | Описание |
|---------|----------|
| [`FixedCutoffThreshold`](https://dtaianomaly.readthedocs.io/en/latest/api/thresholding.html#dtaianomaly.thresholding.FixedCutoffThreshold) | Фиксированный порог отсечения |
| [`AreaUnderROC`](https://dtaianomaly.readthedocs.io/en/latest/api/evaluation.html#dtaianomaly.evaluation.AreaUnderROC) | Площадь под ROC-кривой |
| [`AreaUnderPR`](https://dtaianomaly.readthedocs.io/en/latest/api/evaluation.html#dtaianomaly.evaluation.AreaUnderPR) | Площадь под PR-кривой |
| [`ThresholdMetric`](https://dtaianomaly.readthedocs.io/en/latest/api/evaluation.html#dtaianomaly.evaluation.ThresholdMetric) | Обёртка для метрик с порогом |
| [`FBeta`](https://dtaianomaly.readthedocs.io/en/latest/api/evaluation.html#dtaianomaly.evaluation.FBeta) | F-мера (F1 при beta=1.0) |
| [`plot_anomaly_scores`](https://dtaianomaly.readthedocs.io/en/latest/api/visualization.html#dtaianomaly.visualization.plot_anomaly_scores) | Визуализация баллов аномальности |
| [`plot_time_series_anomalies`](https://dtaianomaly.readthedocs.io/en/latest/api/visualization.html#dtaianomaly.visualization.plot_time_series_anomalies) | Визуализация TP / FP / FN |
