<div align="center">
  <img src="assets/icon.png" width="116" alt="Зелёный куб CraftDev со знаком кода">
  <h1>CraftDev</h1>
  <p><strong>Professional Edition &nbsp;·&nbsp; 5.0.0 &nbsp;·&nbsp; qCazy</strong></p>
  <p>Разработка плагинов, модов и прокси для Minecraft в ChatGPT и Codex</p>
  <p><a href="downloads/5.0.0/craft-dev-skill-5.0.0.zip"><strong>Скачать скилл</strong></a> &nbsp; · &nbsp; <a href="downloads/5.0.0/CraftDev-5.0.0.zip"><strong>Скачать плагин</strong></a> &nbsp; · &nbsp; <a href="INSTALL.md">Установка</a> &nbsp; · &nbsp; <a href="CHANGELOG.md">Что нового</a></p>
</div>

---

CraftDev помогает изучить проект, выбрать подходящий API и проверить результат на целевой платформе. Перед изменением кода он показывает план и ждёт твоего согласия. Для ревью и объяснений можно сразу перейти к анализу.

> **Первый запрос**  
> Спланируй магазин для Paper. Что произойдёт, если два игрока одновременно купят последний предмет? Проверь, как восстановить баланс после сбоя.

В плане должны появиться условия проверки. Например, если на складе один товар за 40 монет, после двух одновременных заявок количество должно стать нулевым. Только один игрок получает предмет и платит 40 монет. Баланс второго остаётся прежним.

## Быстрый старт

| Где работаешь | Что выбрать | Как вызвать |
| --- | --- | --- |
| ChatGPT с доступом к Skills | [Скилл 5.0.0](downloads/5.0.0/craft-dev-skill-5.0.0.zip) → Plugins → Skills → Add | Выбери CraftDev через `@` |
| Codex CLI или IDE | [Скилл 5.0.0](downloads/5.0.0/craft-dev-skill-5.0.0.zip) → распакуй папку `craft-dev` в `~/.agents/skills/` | `$craft-dev` |
| Клиент с импортом плагинов | [Плагин 5.0.0](downloads/5.0.0/CraftDev-5.0.0.zip) → импорт ZIP | Выбери CraftDev в списке плагинов |

На странице ZIP в GitHub нажми **Download raw file**. Выбери один способ установки для каждого клиента. Архив плагина уже содержит скилл и иконку. Доступность импорта зависит от клиента и рабочего пространства.

## Как поставить задачу

Пиши обычным языком или укажи профиль и режим. По умолчанию действует **STANDARD**.

| Профиль | Пример запроса |
| --- | --- |
| **FAST** | Исправь опечатку в сообщении о перезарядке команды. |
| **STANDARD** | Добавь команду дома, проверь права и сохранение после перезапуска. |
| **PRODUCTION** | Подготовь выпуск магазина с проверкой повторных покупок и планом отката. |
| **AUDIT** | Найди риски потери предметов в меню без изменения файлов. |
| **LEARN** | Объясни, почему этот вызов API нельзя переносить в фоновый поток. |

**8 режимов** &nbsp; `PLAN` · `DEVELOP` · `REVIEW` · `FIX` · `REFACTOR` · `OPTIMIZE` · `RELEASE` · `LEARN`

[Примеры всех режимов](GUIDE.md) · [Выбор профиля](skills/craft-dev/references/profiles.md) · [Правила Plan First](skills/craft-dev/references/plan-first.md)

## Справочники разработчика

| Задача | Материалы |
| --- | --- |
| Сервер | [Bukkit, Spigot, Paper, Purpur, Folia и форки](skills/craft-dev/references/minecraft.md) · [Другие платформы и Bedrock](skills/craft-dev/references/other-platforms.md) |
| Моды и прокси | [Fabric и Quilt](skills/craft-dev/references/fabric.md) · [Forge и NeoForge](skills/craft-dev/references/forge-neoforge.md) · [Velocity и BungeeCord](skills/craft-dev/references/proxy.md) |
| Игровые механики | [Меню](skills/craft-dev/references/gui.md) · [Целостность данных](skills/craft-dev/references/data-integrity.md) · [Базы данных](skills/craft-dev/references/database.md) |
| Инженерные решения | [Архитектура](skills/craft-dev/references/architecture.md) · [Память проекта](skills/craft-dev/references/project-memory.md) · [Профилирование](skills/craft-dev/references/minecraft-performance.md) |
| Выпуск | [Сборка](skills/craft-dev/references/build.md) · [Приёмка и уровни L1–L5](skills/craft-dev/references/acceptance.md) · [Подготовка поставки](skills/craft-dev/references/release-ready.md) |

[Открыть указатель всех 36 справочников →](skills/craft-dev/SKILL.md)

> [!IMPORTANT]
> Успешная сборка подтверждает максимум L2. Для L4 нужен запуск интеграционных сценариев на целевой платформе. Для L5 нужны также применимые игровые проверки, испытания под нагрузкой и восстановление после сбоя.

## Архив версий

| Версия | Справочники | Загрузки | Проверка |
| --- | ---: | --- | --- |
| **5.0.0** · Professional Edition | 36 | [Скилл](downloads/5.0.0/craft-dev-skill-5.0.0.zip) · [Плагин](downloads/5.0.0/CraftDev-5.0.0.zip) | [SHA-256](downloads/5.0.0/SHA256SUMS.txt) |
| **4.0.0** · Minecraft Development Edition | 29 | [Скилл](downloads/4.0.0/craft-dev-skill-4.0.0.zip) · [Плагин](downloads/4.0.0/CraftDev-4.0.0.zip) | [SHA-256](downloads/4.0.0/SHA256SUMS.txt) |

Исходные файлы каждого выпуска доступны по тегам `v5.0.0` и `v4.0.0`. Для установки выбирай готовые архивы из таблицы. В ZIP всей ветки также входят документация и предыдущие выпуски.
