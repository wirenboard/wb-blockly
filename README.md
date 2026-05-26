# wb-blockly

Визуальный редактор сценариев [wb-rules](https://github.com/wirenboard/wb-rules) на базе [Google Blockly](https://github.com/google/blockly). Позволяет собирать правила автоматизации Wiren Board из блоков, без написания JavaScript вручную.

## Возможности

- Подгрузка списка топиков из MQTT-брокера контроллера.
- Создание виртуальных устройств wb-rules.
- Создание функций и правил.
- Математика (округление, тригонометрия, корни и т.п.), работа со списками и переменными, циклы и таймеры.
- Сохранение/загрузка схем (`.blockly`) и экспорт результата в `.js`.

Краткая инструкция со скриншотами — в [src/assets/manual/base/wb-blockly.md](src/assets/manual/base/wb-blockly.md). Внутри приложения она же доступна на странице `/manual`.

## Стек

- Angular CLI 16
- Blockly 9.3.x
- PrimeNG 16
- ngx-mqtt

## Разработка

```bash
npm install
npm start       # ng serve, http://localhost:4200
```

Production-сборка:

```bash
npm run build_prod
# артефакты в dist/wb-blockly
```

Тесты (Karma/Jasmine):

```bash
npm test
```

## История проекта

Изначальный код написан **yaabutorin** в 2023–2025 годах и был доступен по адресу <http://yaabutorin.temp.swtest.ru/editor>. 28 апреля 2026 автор передал исходники Wiren Board для дальнейшего развития под лицензией MIT с сохранением авторства.

Все оригинальные коммиты автора сохранены в истории git до тега `upstream` включительно. Подробнее — в [NOTICE.md](NOTICE.md).

## Лицензия

MIT, см. [LICENSE](LICENSE).
