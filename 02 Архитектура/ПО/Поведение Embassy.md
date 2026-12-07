# Поведение Embassy

> [!warning] Исторический срез b9a6208
> Схема ниже относится к прежнему Payload и сохранена как история. Текущий Payload использует один select-цикл и Watch; актуальные деревья запуска и пути данных: [[Сборка и исполнение приложения]].

Срез master b9a6208, статическая инспекция. В firmware/src/app.rs запускаются CDH, ADCS и EPS. service_radio, service_handle и flash_device удерживаются в _reserved. В firmware/src/tasks/cdh.rs CDH получает две RAM-очереди. В host-sil/src/bin/sat/main.rs запущены CDH, CSP runner и часы RDP. Тракт ПН требуется подключить в обеих точках сборки.

```mermaid
flowchart TD
  C["Канал команд ПН"] --> W["run_control"]
  W -->|Signal| B["run_beacons"]
  W -->|Signal| R["run_client_receiver"]
  S["Сокет АСП"] --> R
  R --> Q["QueueStorage"]
  R --> E["Канал событий ПН"]
  B --> T["Сокет маяка"]
```

В subsystems/src/payload/system.rs три future выполняются через join3. Signal будит ветвь при изменении настройки; данные кадра приходят через DatagramSocket. Приёмник ожидает сокет или изменение режима через select. После успешной записи в очередь он формирует ClientRecordStored. Долговечность определяется подключённым хранилищем.

**Предлагаемое подключение.** ПН пишет запись, обработчик выгрузки читает тот же архив. На M02 проверить приём во время передачи. Выбрать владельца доступа к flash после сверки drivers/src/storage/shared.rs и контракта QueueStorage. Передачу по радио выполнять вне критической секции доступа к памяти. Удаление после прерванного сеанса — открытое решение.