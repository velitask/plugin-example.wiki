# Velitask plugin-example — документация

[English](EN-Developer) | [Главная](Home)

Документация для [`plugin-example`](https://github.com/velitask/plugin-example) — **минимального рабочего шаблона** плагина для [Velitask](https://velitask.com). В нём один индикатор-пример (спидометр), точка входа, собственная база данных плагина, локализация и SVG-графика: всё как у настоящего плагина, но в максимально компактном виде. Идея — форкнуть шаблон и адаптировать под свой проект.

Эта wiki — **техническое описание именно этого шаблона**: как устроена точка входа, как сделан спидометр, какие ресурсы нужны и зачем. Это **не туториал** «как написать плагин с нуля»: для этого читайте wiki SDK — [Введение](https://github.com/velitask/velitask-sdk/wiki/RU-01-introduction) и [Сборка и подключение](https://github.com/velitask/velitask-sdk/wiki/RU-03-build-and-connect).

## Хочу свой плагин

Два пути:

- **Форк этого репозитория (рекомендуется).** Форкните [`plugin-example`](https://github.com/velitask/plugin-example), смените `UID` (`com.velitask.plugin.example`) и префикс ключей `KEY` в [Plagin](RU-Plagin), при необходимости переименуйте пакет (и обновите `Velitask-Plugin-Class` в `build.gradle`), перепишите спидометр под свой индикатор или добавьте новые рядом. Команда `./gradlew jar` собирает jar плагина.
- **С нуля по руководству SDK.** Прочитайте [Введение](https://github.com/velitask/velitask-sdk/wiki/RU-01-introduction) и [Сборку и подключение](https://github.com/velitask/velitask-sdk/wiki/RU-03-build-and-connect), а этот шаблон используйте как образец.

Готовый pull request с улучшением шаблона присылайте: разумные предложения мы рассматриваем.

## Сообщество

Чаты, каналы и обсуждения — на [velitask.com](https://velitask.com), в разделе community с актуальными ссылками. Ошибки и пожелания по шаблону — в [GitHub Issues](https://github.com/velitask/plugin-example/issues).

## Состав плагина

В шаблоне намеренно один индикатор, чтобы код легко читался. Полнофункциональный пример с множеством индикаторов — [plugin-official](https://github.com/velitask/plugin-official).

| Класс | JSON | Что это |
|---|---|---|
| [Plagin](RU-Plagin) | — | Точка входа плагина: идентификатор, версия, версия базы данных, дополнительные языки, список индикаторов и хук `onSourceImported`, который пишет запись об импорте в таблицу плагина. |
| [SpeedometerIndicator](RU-SpeedometerIndicator) | [JSON](RU-SpeedometerIndicator-JSON) | Круговой спидометр со стрелкой и числом. SVG-графика с настраиваемыми цветами, четыре шкалы (40, 80, 160, 320 км/ч), два скина: `night` и `racing`. |

## Ресурсы

Файлы из `src/main/resources/` — схема базы данных плагина, локализация и SVG-графика спидометра — описаны на странице [Resources](RU-Resources).

## Как читать страницы кода

Каждому Java-классу плагина соответствует страница с **полным исходником** и разбором: что хранит поле, что делает метод, в каком порядке идёт рисование, какие есть ограничения. Production-код в `src/main/java/...` намеренно **чистый** — без JavaDoc и комментариев; пояснения живут в wiki, в виде коротких комментариев внутри блока с кодом и в тексте под ним. Порядок чтения: [Plagin](RU-Plagin), затем [SpeedometerIndicator](RU-SpeedometerIndicator).

Формат сохранения индикатора в проекте и шаблоне описан на странице [SpeedometerIndicator JSON](RU-SpeedometerIndicator-JSON).

## Документация для пользователей

- [Индикаторы plugin-example](RU-User) — что показывает индикатор и какие настройки есть в интерфейсе.
- [JSON-шаблоны индикаторов](RU-User-JSON) — как вручную собрать JSON-шаблон.

## Полезные ссылки

- [README](https://github.com/velitask/plugin-example/blob/main/README.md) — быстрый старт, сборка и установка.
- [Wiki SDK](https://github.com/velitask/velitask-sdk/wiki) — концепции и руководство по разработке плагинов.
- [`plugin-official`](https://github.com/velitask/plugin-official) — полнофункциональный плагин, более крупный пример.
