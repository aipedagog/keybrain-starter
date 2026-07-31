---
type: "index"
title: "Промпты, навигатор"
description: "Готовые промпты под типовые задачи. Прежде чем писать промпт с нуля, загляни сюда: скорее всего нужное уже есть."
tags: ["prompts"]
timestamp: 2026-06-27
---
# Промпты, навигатор

Готовые промпты под типовые задачи. Прежде чем писать промпт с нуля, загляни сюда: скорее всего нужное уже есть.

## Как пользоваться

1. Найди в таблице задачу, похожую на твою.
2. Открой файл по ссылке, там промпт целиком.
3. Скопируй его в чат агенту. Подставь свои значения в квадратных скобках `[...]`.
4. Дальше веди по подсказкам агента.

## Setup, настройка окружения

| Что надо | Промпт |
|---|---|
| Голосовой ввод и быстрые скриншоты, чтобы диктовать, а не печатать | [`setup/01-golos-i-skrinshoty.md`](./setup/01-golos-i-skrinshoty.md) |
| Звук, когда агент закончил задачу или ждёт разрешения | [`setup/02-zvukovye-huki.md`](./setup/02-zvukovye-huki.md) |
| Защита от опасных команд (массовое удаление, утечка `.env`) | [`setup/03-bezopasnost.md`](./setup/03-bezopasnost.md) |
| Заполнить личность и проект, если онбординг сбился | [`setup/04-intervyu-fallback.md`](./setup/04-intervyu-fallback.md) |
| Сгенерировать `CLAUDE.md` под свой проект | [`setup/05-claude-md.md`](./setup/05-claude-md.md) |
| Поставить скилл с аудитом безопасности | [`setup/06-skilly.md`](./setup/06-skilly.md) |
| Подключить Playwright, чтобы агент видел сайт глазами | [`setup/07-playwright.md`](./setup/07-playwright.md) |

## Launch, запуск в прод

| Что надо | Промпт |
|---|---|
| Залить код на GitHub или Gitverse | [`launch/01-github.md`](./launch/01-github.md) |
| Задеплоить проект на Amvera (или статичный инструмент на Gitverse) | [`launch/02-deploy-amvera.md`](./launch/02-deploy-amvera.md) |
| Подключить приём платежей (Робокасса, ЮKassa, CloudPayments) | [`launch/03-platezhi.md`](./launch/03-platezhi.md) |

## Methodology, рабочие приёмы

| Что надо | Промпт |
|---|---|
| Критика плана тремя субагентами, взгляд со стороны | [`methodology/01-kritika-plana.md`](./methodology/01-kritika-plana.md) |
| Стресс-тест перед важным шагом, где это сломается | [`methodology/02-stress-test.md`](./methodology/02-stress-test.md) |
| Завести в контекст уже существующий проект | [`methodology/03-import-proekta.md`](./methodology/03-import-proekta.md) |
| Спланировать неделю по целям месяца | [`methodology/04-plan-nedeli.md`](./methodology/04-plan-nedeli.md) |

## Правило

> Прежде чем писать промпт с нуля, загляни в этот INDEX.

Это правило из `CLAUDE.md`. Агент держит его сам, но и ты помни.

---

<sub>KeyBrain · Алёна Быковская · keybrain.ru</sub>
