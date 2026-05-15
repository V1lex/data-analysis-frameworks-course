# Лабораторная работа №3

## Изображения и видео

## Цель

Извлечь существующую визуализированную разметку объектов из видео `output.mp4`, сохранить найденные bounding box'ы в формате COCO, сравнить качество извлечения с оригинальной разметкой по IoU, обучить модель детекции объектов на основе `torchvision.models.detection` и оценить ее качество по mAP.

## Что сделано в работе

В ноутбуке выполнены этапы работы:

1. Проверены исходные данные: наличие `input.mp4`, `output.mp4` и `annotations.xml`, базовые параметры двух видео и согласованность `input.mp4` с `output.mp4` по числу кадров, FPS и размеру кадра.
2. Декодированы `input.mp4` и `output.mp4` в последовательности PNG-кадров с одинаковой нумерацией для дальнейшего попарного сравнения.
3. Прочитана оригинальная XML-разметка, сопоставлена шкала кадров XML с текущими видео и сформирована таблица bbox с классами объектов, идентификаторами треков и номерами кадров.
4. Оригинальная XML-разметка сохранена в формате COCO с описанием изображений, bbox-аннотаций и категорий объектов.
5. Извлечены bbox первым методом на основе разницы между кадрами `input.mp4` и `output.mp4`; результат сохранен в формате COCO.
6. Извлечены bbox вторым методом на основе HSV-маски цветных элементов разметки; результат сохранен в формате COCO.
7. Извлечены bbox третьим методом на основе контуров границ на изображении разницы; результат сохранен в формате COCO.
8. Извлечены bbox четвертым методом на основе готовой модели YOLO; результат сохранен в формате COCO.
9. Извлечены bbox пятым методом на основе заданных цветов визуализированных рамок; результат сохранен в формате COCO.
10. Пять методов извлечения bbox сравнены с оригинальной COCO-разметкой по IoU; выбран лучший метод и сохранена итоговая извлеченная разметка.
11. Подготовлен train/val split для обучения детектора на оригинальной COCO-разметке.
12. Добавлен этап обучения Faster R-CNN из `torchvision.models.detection` на оригинальной разметке с validation loss, графиком потерь и early stopping.
13. Добавлен этап оценки обученного Faster R-CNN на валидационной выборке по mAP с сохранением метрик и предсказаний модели.
14. Добавлен этап визуализации результатов детектора: сохраняются удачные и ошибочные validation-кадры с оригинальными bbox и предсказаниями модели.
15. Добавлен этап формирования итогового видео с предсказаниями обученной Faster R-CNN модели через OpenCV.
16. Сформулирован итоговый вывод по полному пайплайну.

## Структура каталога

- [notebook.ipynb](./notebook.ipynb) - основное решение лабораторной работы
- [pyproject.toml](./pyproject.toml) - зависимости проекта
- [data/raw/input.mp4](./data/raw/input.mp4) - исходное видео без bounding box'ов
- [data/raw/output.mp4](./data/raw/output.mp4) - видео с визуализацией чужой разметки
- [data/raw/annotations.xml](./data/raw/annotations.xml) - оригинальная разметка для проверки качества извлечения
- [data/annotations/original_annotations_coco.json](./data/annotations/original_annotations_coco.json) - оригинальная разметка в формате COCO
- [data/annotations/method_diff_coco.json](./data/annotations/method_diff_coco.json) - извлеченная разметка методом разницы кадров в формате COCO
- [data/annotations/method_hsv_coco.json](./data/annotations/method_hsv_coco.json) - извлеченная разметка методом HSV-маски в формате COCO
- [data/annotations/method_contours_coco.json](./data/annotations/method_contours_coco.json) - извлеченная разметка методом контуров в формате COCO
- [data/annotations/method_yolo_coco.json](./data/annotations/method_yolo_coco.json) - извлеченная разметка методом YOLO в формате COCO
- [data/annotations/method_lines_coco.json](./data/annotations/method_lines_coco.json) - извлеченная разметка методом заданных цветов визуализированных рамок в формате COCO
- [data/annotations/final_extracted_coco.json](./data/annotations/final_extracted_coco.json) - итоговая извлеченная разметка в формате COCO
- [data/dataset/train_original_coco.json](./data/dataset/train_original_coco.json) - обучающая часть оригинальной COCO-разметки
- [data/dataset/val_original_coco.json](./data/dataset/val_original_coco.json) - валидационная часть оригинальной COCO-разметки
- [data/dataset/dataset_split.json](./data/dataset/dataset_split.json) - список кадров train/val split
- [outputs/metrics/bbox_extraction_metrics.csv](./outputs/metrics/bbox_extraction_metrics.csv) - метрики сравнения методов извлечения bbox
- [outputs/metrics/detection_training_history.csv](./outputs/metrics/detection_training_history.csv) - история обучения детектора
- [outputs/metrics/detection_map_metrics.csv](./outputs/metrics/detection_map_metrics.csv) - mAP-метрики обученного детектора на validation
- [outputs/figures/detection_training_loss.png](./outputs/figures/detection_training_loss.png) - график train/val loss
- [outputs/figures/detection_examples](./outputs/figures/detection_examples) - визуализации удачных и ошибочных детекций
- [outputs/videos/model_predictions_full_video.mp4](./outputs/videos/model_predictions_full_video.mp4) - итоговое видео с предсказаниями обученной Faster R-CNN модели
- [outputs/checkpoints/fasterrcnn_mobilenet_v3_large_fpn_highres_best.pt](./outputs/checkpoints/fasterrcnn_mobilenet_v3_large_fpn_highres_best.pt) - лучший чекпоинт обученного детектора
- [data/annotations/model_val_predictions_coco.json](./data/annotations/model_val_predictions_coco.json) - предсказания обученного детектора на validation в COCO-подобном формате
- [data/annotations/model_full_video_predictions_coco.json](./data/annotations/model_full_video_predictions_coco.json) - предсказания обученного детектора на всех кадрах `input.mp4`

## Установка зависимостей

### Вариант 1: через `pip`

```bash
cd computer_vision
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
```

Если нужен отдельный kernel для Jupyter:

```bash
python -m ipykernel install --user --name computer-vision-lab3
```

### Вариант 2: через `uv`

```bash
cd computer_vision
uv venv
uv sync
```

Если нужен отдельный kernel для Jupyter:

```bash
uv run python -m ipykernel install --user --name computer-vision-lab3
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

## Данные

Исходные файлы лежат в [data/raw](./data/raw):

- `input.mp4` - оригинальное видео без отрисованных bbox
- `output.mp4` - видео с визуализированной разметкой
- `annotations.xml` - оригинальная разметка для расчета IoU

Промежуточные кадры, COCO-аннотации, метрики, графики, веса модели и финальные видео создаются в каталоге лабораторной при выполнении ноутбука.
