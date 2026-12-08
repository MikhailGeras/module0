# Запуск: 
0. git clone https://github.com/MikhailGeras/module0.git
1. файл olist_delivery_clean.csv поместить в директорию "data/"
2. cd module0
3. uv sync
4. uv run jupyter lab
5. В jupyter lab открыть ДЗ0.ipynb и выбрать Run -> Run All Sells

## ДЗ 4. Home Credit: подготовка данных

Предсказываю наличие проблем с выплатой кредита на момент рассмотрения заявки. Метрика — ROC-AUC; `SK_ID_CURR` исключён из признаков.

### Как запустить

1. Скачать `application_train.csv` и `HomeCredit_columns_description.csv` со [страницы соревнования](https://www.kaggle.com/competitions/home-credit-default-risk/data) после входа и принятия правил.
2. Поместить оба файла в `data/` (данные в Git не добавляются).
3. В корне репозитория выполнить `uv sync`, открыть `ДЗ4.ipynb` в VS Code или через `uv run jupyter lab`, выбрать окружение проекта и запустить ячейки последовательно.

### Что сделано и что осталось

Подготовлены постановка, схема валидации, код базовых моделей, EDA и сравнение обработки на шагах 1–5. Код технически проверен на искусственных данных; на Home Credit ещё не запущен, поэтому метрик и выводов пока нет. Признаки из истории, target encoding, важности и финальная оценка ещё не сделаны.
