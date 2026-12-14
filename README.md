# Аналіз результатів студентів у системі LMS

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ivanhudiak-pi2501-max/cloud-lab-hudiak/blob/main/notebooks/lab_analysis.ipynb)

## Опис проєкту
Навчальний проєкт до лабораторної роботи 11 «Gemini Notebook, Google Colab і GitHub: AI та хмарне програмування» (варіант 7).
Аналіз набору даних про результати студентів у LMS засобами Python (pandas, matplotlib) у Google Colab.

**Мета:** опанувати роботу з AI-джерелами, Colab та GitHub.

## Структура репозиторію
- `notebooks/` — notebook з аналізом `lab_analysis.ipynb`
- `data/` — навчальний набір даних `lms_results.csv`
- `docs/` — діаграми (`chart.png`, `scatter.png`)
- `README.md` — опис проєкту
- `.gitignore` — шаблон Python

## Як запустити
1. Натисніть кнопку **Open in Colab** угорі.
2. Виконайте **Runtime → Run all** (Середовище виконання → Виконати всі).
3. Дані автоматично читаються з `data/lms_results.csv` за raw URL.

## Дані
Набір **вигаданий (синтетичний)**, 40 записів, 5 стовпців:

| Поле | Опис |
|---|---|
| `student_id` | умовний ідентифікатор студента (S100…S139) |
| `course` | курс: Python, Databases, Web Design, Networks, Math |
| `score` | підсумковий бал 0–100 |
| `attempts` | кількість спроб 1–5 |
| `date` | дата здачі |

## Результати
![Середній бал за курсами](docs/chart.png)

![Залежність балу від кількості спроб](docs/scatter.png)

- Найвищий середній бал — Web Design (73,4), найнижчий — Math (52,8).
- Зв'язок спроб і балу від'ємний (r = −0,38): більше спроб — нижчий бал.
- 12 записів мають бал < 60 після 3+ спроб.

## Автор
Гудяк Іван, група ПІ-25-01
