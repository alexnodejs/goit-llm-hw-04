# GoIT — LLM Homework 04

Домашнє завдання з курсу GoIT *Master of Science: AI and ML — Generative and Agentic AI*, Тема 4: **LLM для аналізу та генерації текстів**.

Розв'язання містить 3 завдання, що використовують LLM через OpenRouter для витягування структурованої інформації з коротких українських текстів зі строгим JSON-виводом:

1. **Persona + Tone** — витягнути ім'я людини і визначити тональність висловлювання (`позитивна / нейтральна / негативна`).
2. **Product + Priority** — тріаж відгуків: продукт (`Atlas / Core / Desk`) і пріоритет (`високий / середній / низький`).
3. **Title + Category** — згенерувати лаконічний заголовок (≤ 8 слів) і обрати категорію (`реліз / інцидент / рекомендація`).

## Стек

- Python 3.11+
- `openai` SDK (через `base_url=https://openrouter.ai/api/v1`)
- Модель: `google/gemini-2.0-flash-001`
- `jupytext` для конвертації `.py` ↔ `.ipynb`

## Запуск

```bash
pip install openai jupytext jupyter

# Конвертація .py → .ipynb (опціонально, якщо .ipynb уже є)
jupytext --to notebook dz_topic_04_Oleksandr_Vasyleiko.py

# Виконання усіх клітинок
export OPENROUTER_API_KEY=sk-or-v1-...
jupyter nbconvert --to notebook --execute dz_topic_04_Oleksandr_Vasyleiko.ipynb \
  --output dz_topic_04_Oleksandr_Vasyleiko.ipynb

# Або інтерактивно
jupyter notebook dz_topic_04_Oleksandr_Vasyleiko.ipynb
```

## Файли

- `dz_topic_04_Oleksandr_Vasyleiko.ipynb` — фінальний ноутбук із виконаними клітинками.
- `dz_topic_04_Oleksandr_Vasyleiko.py` — джерельний скрипт у форматі jupytext (з cell-маркерами `# %%`).

## Техніки промптингу

- `temperature=0` + `response_format={"type":"json_object"}` для стабільного JSON.
- Role prompting: модель отримує конкретну роль ("екстрактор", "система тріажу", "редактор").
- Закриті множини значень прямо у системному промпті з прикладами правил вибору.
- Нормалізація на боці моделі: `Atlas Pro → Atlas`, `Core 3.1 → Core`.
- Розділювачі `<<< ... >>>` навколо тексту користувача — захист від випадкової промпт-ін'єкції.
- Один DRY-хелпер `analyze(texts, system_prompt, user_template)` із retry на JSON-decode error.

## Автор

Олександр Василейко
