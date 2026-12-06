[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mandrus-ai/intro-to-ai/blob/main/lab1/notebooks/lab1.ipynb)

# Практическое занятие 1. Рабочее окружение

Автор: Мандрусенко Андрей Валерьевич, группа 251-952

## Структура папки lab1

Папка data содержит данные, папка notebooks – ноутбук lab1.ipynb, файл requirements.txt – список библиотек.

## Запуск на локальном компьютере

В папке lab1:

1. Создать окружение: python -m venv .venv
2. Включить окружение: .venv\Scripts\activate (macOS и Linux: source .venv/bin/activate)
3. Установить библиотеки: pip install -r requirements.txt
4. Открыть notebooks/lab1.ipynb в VS Code и выбрать ядро .venv

## Сравнение VS Code и Colab

| | VS Code | Colab |
|---|---|---|
| Версия Python | 3.12.10 | 3.13.18 |
| Версия pandas | 2.2.3 | 2.2.3 |
| Где хранятся файлы | На компьютере, в папке проекта lab1 | Во временной файловой системе облачной среды, рабочая папка /content |
| Что потребовалось для запуска | Python 3.12, VS Code с расширением Jupyter, ядро .venv и зависимости | Вход в Google, открытие ноутбука из GitHub и запуск всех ячеек в облачной среде |
