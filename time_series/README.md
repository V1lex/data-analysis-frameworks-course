# Лабораторная работа №2

## Временные ряды

## Цель

Восстановить аккуратный согласованный датафрейм из вручную отредактированного Excel-файла с погодными временными рядами, провести анализ ряда и построить модели для многошагового прогноза температуры на одну неделю вперёд.

## Что сделано в работе

В ноутбуке выполнены основные этапы работы:

1. Получен доступ ко всем листам Excel-файла с помощью `openpyxl` и `pandas`.
2. Данные очищены и унифицированы: восстановлен смещённый блок на втором листе, исправлена кодировка и названия городов, листы объединены в один датафрейм, построен единый почасовой индекс, обработаны пропуски и выбросы.
3. Проведён анализ временного ряда: визуализация температуры, проверка стационарности, STL-декомпозиция на тренд/сезонность/остатки, FFT, STFT-спектрограмма и вейвлет-скалограмма.
4. Извлечены признаки для прогнозирования: календарные признаки, one-hot кодирование города, лаги, разности, rolling-статистики, признаки `tsfresh` с `EfficientFCParameters` по rolling-окнам, целевые переменные для рекурсивной и прямой стратегий, хронологическая разметка `train`/`val`/`test`.
5. Построены дерево решений, случайный лес и бустинг; гиперпараметры подобраны через `Optuna` с 30 попытками и expanding time-series cross-validation, сравнены recursive и direct стратегии на недельном горизонте.
6. Оценено качество прогноза на test-отрезке: выбранная по validation модель заново обучена на `train + val`, рассчитаны WAPE, MAE, MAPE, directional accuracy и directional R2, построены графики прогноза, ошибок и остатков.

## Структура каталога

- [notebook.ipynb](./notebook.ipynb) — основное решение лабораторной работы
- [pyproject.toml](./pyproject.toml) — зависимости проекта
- [data/have_fun.xlsx](./data/have_fun.xlsx) — исходный Excel-файл

## Установка зависимостей

### Вариант 1: через `pip`

```bash
cd time_series
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
```

Если нужен отдельный kernel для Jupyter:

```bash
python -m ipykernel install --user --name time-series-lab2
```

### Вариант 2: через `uv`

```bash
cd time_series
uv venv
uv sync
```

Если нужен отдельный kernel для Jupyter:

```bash
uv run python -m ipykernel install --user --name time-series-lab2
```

## Запуск ноутбука

После установки через `pip`:

```bash
jupyter notebook
```

После установки через `uv`:

```bash
uv run jupyter notebook
```

Затем нужно открыть [notebook.ipynb](./notebook.ipynb).

## Проверка установленных библиотек

После установки через `pip`:

```bash
python -m pip list
```

После установки через `uv`:

```bash
uv pip list
```

## Данные

Исходный Excel-файл лежит в [data/have_fun.xlsx](./data/have_fun.xlsx).

В файле есть лишние видимые пустые листы и скрытые листы. Чтобы прочитать все листы, используется `pandas.read_excel` с `sheet_name=None`:

```python
raw_sheets = pd.read_excel("data/have_fun.xlsx", sheet_name=None, engine="openpyxl")
```

При первичной диагностике видно, что непустые данные есть ровно на трёх листах.
