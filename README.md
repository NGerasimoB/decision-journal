# Decision Journal

**Дневник решений: что выбрал, на что рассчитывал и что получилось на деле.**

Codex · 2026.12.14 · [English](README.en.md)

[Возможности](#features) · [Установка](#install) · [Команды](#commands) · [FAQ](#faq)

<a name="features"></a>

## Что делает навык

```text
$decision-journal Зафиксируй решение: на месяц оставляем один канал рекламы. Через месяц сравним стоимость заявки.
```

Запись о выборе с ожидаемым результатом и критерием проверки.

## Зачем это нужно

Через месяц проще вспомнить результат, чем первоначальные ожидания. Раздельные записи позволяют проверить, насколько оправдался выбор, не переписывая прошлое.

## Как это работает

1. Укажи решение и причины.
2. Зафиксируй ожидаемый результат и срок проверки.
3. Добавь факты и сравни их с исходной записью.

<a name="install"></a>

## Установка

Скопируй в Codex:

```text
Установи в Codex навык из https://github.com/NGerasimoB/decision-journal, ветка main.
Перенеси содержимое корня с ресурсами, без .git, в $CODEX_HOME/skills/decision-journal/
(обычно ~/.codex/skills/decision-journal/). Сохрани локальные правки.
Проверь зависимости и доступность навыка. Не запускай рабочие задачи.
```

<details>
<summary><strong>Системные требования</strong></summary>

Codex · Windows / macOS / Linux

Python 3.11+, стандартная библиотека. Записи хранятся отдельно в ~/Documents/Codex/Дневник решений.

</details>

<details>
<summary><strong>Ручная установка</strong></summary>

Скачай и распакуй [ZIP](https://github.com/NGerasimoB/decision-journal/archive/refs/heads/main.zip) или выполни:

```sh
git clone --depth 1 https://github.com/NGerasimoB/decision-journal.git
```

Скопируй содержимое распакованной папки без `.git` в `$CODEX_HOME/skills/decision-journal/`. Обычный каталог Codex: `~/.codex`, на Windows `%USERPROFILE%\.codex`. Проверь путь: `skills/decision-journal/SKILL.md`.

</details>

<details>
<summary><strong>Проверка, обновление и удаление</strong></summary>

В новом чате набери `$decision-journal` и проверь, что навык появился в списке. Для обновления сохрани свои изменения и замени только папку навыка свежей копией. Для удаления убери эту папку и открой новый чат.

</details>

<a name="commands"></a>

## Готовые команды

| Запрос | Результат |
| :--- | :--- |
| `$decision-journal Покажи прошлые решения по запуску` | Список записей |
| `$decision-journal Почему мы выбрали этот вариант?` | Исходные аргументы |
| `$decision-journal Сравни ожидания с фактом` | Разбор расхождений |

<a name="faq"></a>

## FAQ

<details>
<summary><strong>Любое обсуждение сохраняется?</strong></summary>

Нет. Нужна команда на запись.

</details>

<details>
<summary><strong>Это напоминание?</strong></summary>

Нет. Дата проверки не запускает фоновое уведомление.

</details>

<details>
<summary><strong>История изменений</strong></summary>

2026.12.14 · Первая самостоятельная публикация этой сборки.

</details>

<details>
<summary><strong>Техническая документация</strong></summary>

- [SKILL.md](SKILL.md)
- [references/records.md](references/records.md)
- [scripts/journal.py](scripts/journal.py)

</details>

<details>
<summary><strong>Лицензия и источники</strong></summary>

Отдельная лицензия на этот комплект не указана.

</details>

---

Автор сборки: [NGerasimoB](https://github.com/NGerasimoB) · [Каталог навыков](https://github.com/NGerasimoB#readme)
