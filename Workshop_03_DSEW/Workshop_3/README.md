# Workshop 3 · Эффективная организация анализа данных

**Для показа откройте `ru/` и не запускайте ячейки.** Все результаты сохранены в GPU-сессии NVIDIA DLI. В `original/` лежат неизменённые файлы и `manifest.json`.

Из папки `Workshop_3` запустите `jupyter lab` или `jupyter notebook`. На этом компьютере в PowerShell доступен JupyterLab по следующему пути.

```powershell
& "$HOME\study\5_семестр\dc\автоматизация\WelcomeScreen\.venv\Scripts\python.exe" -B -m jupyterlab
```

Откройте файл через дерево слева. Если появится выбор ядра, выберите **No Kernel**. В VS Code откройте папку и нужный файл через расширение Jupyter. Для EDA (около 161 МБ) предпочтителен JupyterLab. Дождитесь загрузки. Если видна только часть графика, отключите прокрутку вывода через контекстное меню.

## Порядок просмотра

**1. Обработка данных**

- [1_00_introduction.ipynb](ru/01_data_processing/1_00_introduction.ipynb)
- [1_01_data_loading.ipynb](ru/01_data_processing/1_01_data_loading.ipynb)
- [1_02_EDA.ipynb](ru/01_data_processing/1_02_EDA.ipynb)
- [1_03_categorical_feature_engineering.ipynb](ru/01_data_processing/1_03_categorical_feature_engineering.ipynb)
- [1_04_nvtabular_and_mgpu.ipynb](ru/01_data_processing/1_04_nvtabular_and_mgpu.ipynb)
- [memory_utilization.ipynb](ru/01_data_processing/memory_utilization.ipynb) — вспомогательный материал к упражнению № 1 в разделе загрузки

**2. Разработка моделей**

- [2_00_introduction.ipynb](ru/02_model_development/2_00_introduction.ipynb)
- [2_01_classification_primer.ipynb](ru/02_model_development/2_01_classification_primer.ipynb)
- [2_02_accelerated_model_development.ipynb](ru/02_model_development/2_02_accelerated_model_development.ipynb)
- [2_03_model_tuning.ipynb](ru/02_model_development/2_03_model_tuning.ipynb)
- [2_04_embedding.ipynb](ru/02_model_development/2_04_embedding.ipynb)

**3. Развёртывание**

- [3_00_introduction.ipynb](ru/03_model_deployment/3_00_introduction.ipynb)
- [3_01_model_deployment_for_inference.ipynb](ru/03_model_deployment/3_01_model_deployment_for_inference.ipynb)

**4. Итоговое задание**

- [4_00_introduction.ipynb](ru/04_assessment/4_00_introduction.ipynb)
- [assessment.ipynb](ru/04_assessment/assessment.ipynb)

## Результаты для показа

В итоговом задании последняя метрика **valid ROC-AUC = 0,63415** после 350 итераций (порог > 0,60). [Модель](ru/04_assessment/my_assessment/model.json) сохранена без изменений. Целевое кодирование до разбиения выборки соответствует шаблону задания. В реальном проекте такой порядок может привести к утечке данных.

Если вместо графика Plotly видно пустое поле, откройте PNG по ссылке ниже. В проверенной установке JupyterLab эти 13 интерактивных выводов не отобразились. PNG извлечены из тех же ячеек без перерисовки. Номера соответствуют порядку ячеек с 1.

**EDA**

- [20 · Категории, CPU](ru/01_data_processing/images/plotly/1_02_EDA_20.png) / [22 · Категории, GPU](ru/01_data_processing/images/plotly/1_02_EDA_22.png) / [26 · Цены](ru/01_data_processing/images/plotly/1_02_EDA_26.png)
- [28 · Цены в логарифмическом масштабе](ru/01_data_processing/images/plotly/1_02_EDA_28.png) / [34 · Покупки по категориям](ru/01_data_processing/images/plotly/1_02_EDA_34.png) / [38 · Покупки по часам](ru/01_data_processing/images/plotly/1_02_EDA_38.png)
- [42 · Пользователи по брендам](ru/01_data_processing/images/plotly/1_02_EDA_42.png) / [46 · Размах цен, apply](ru/01_data_processing/images/plotly/1_02_EDA_46.png) / [49 · Размах цен, agg](ru/01_data_processing/images/plotly/1_02_EDA_49.png)
- [57 · Транзакции во времени](ru/01_data_processing/images/plotly/1_02_EDA_57.png) / [60 · Активность](ru/01_data_processing/images/plotly/1_02_EDA_60.png) / [61 · Вероятность покупки](ru/01_data_processing/images/plotly/1_02_EDA_61.png)

**Эмбеддинги**

- [30 · Эмбеддинги брендов в 3D](ru/02_model_development/images/plotly/2_04_embedding_30.png)

## Ограничения

Просмотр не требует GPU или датасетов. Для повторного выполнения нужны исходные данные, окружение курса с RAPIDS, Dask-CUDA, NVTabular, XGBoost и PyTorch, а для развёртывания ещё и сервер Triton. Панели Dask, терминал, живые виджеты и отправка работы на проверку зависят от исходной среды. Англоязычные выводы и надписи на изображениях сохранены. Метки `<FIXME>` остались в условиях упражнений. Решения уже заполнены.

<details>
<summary>Изменённые ячейки по порядку в файле, начиная с 1</summary>

Номера учитывают все типы ячеек и отличаются от счётчиков выполнения. Переведены текст, комментарии, сообщения и подписи. Исполняемая логика, результаты и порядок сохранены. В `1_01` заполнено текстовое поле 76 по решению из 77. Исправлена навигация в `1_00`, `1_02`, `1_03` и `2_03`.

| Ноутбук | Изменённые ячейки |
|---|---|
| `1_00_introduction` | 1–12, 14–19 |
| `1_01_data_loading` | 1–40, 43–92, 94–106, 109–127 |
| `1_02_EDA` | 1–54, 56–66 |
| `1_03_categorical_feature_engineering` | 1–10, 12–13, 16, 19–21, 23, 26, 29, 31–33 |
| `1_04_nvtabular_and_mgpu` | 1–14, 17–22, 24–34, 37–40 |
| `memory_utilization` | 1–10 |
| `2_00_introduction` | 1–12, 14–19 |
| `2_01_classification_primer` | 1–32 |
| `2_02_accelerated_model_development` | 1–94 |
| `2_03_model_tuning` | 1–51 |
| `2_04_embedding` | 1–10, 12–33 |
| `3_00_introduction` | 1–12, 14–19 |
| `3_01_model_deployment_for_inference` | 1–8, 10–39 |
| `4_00_introduction` | 1–12, 14–19 |
| `assessment` | 1–2, 4, 7–10, 12, 15–17, 20, 23–27 |

Удалённых ячеек нет. Служебные ячейки архивации в `1_04` (41), `3_01` (40) и `assessment` (28) оставлены. Все ячейки проверены по структуре, повторно локально не выполнялись.

</details>
