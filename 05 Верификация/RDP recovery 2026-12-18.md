---
tags:
  - software
  - verification
  - csp
  - sil
status: verified-with-limitations
updated: 2026-12-18
---

# RDP recovery 2026-12-18

Связи: [[Срез ПО a80e8a8b]], [[Сборка и исполнение приложения]], [[Проверки MVP]], [[Релиз ПО MVP]], [[Границы ПО и репозиториев]].

> [!success] Transport gate, не M03
> Два настоящих CSP Runner после потери DATA/ACK, terminal outcome и cleanup снова выполняют handshake и точный обмен на тех же runners/resources/client/listener. Перезапуска приложения нет. **M03 не объявлен PASS**: SFP, snapshot/bulk и consume архива в этом изменении отсутствуют.

## Ревизия и доказательства

Проверено 2026-12-18 исполнителем. Git HEAD `a80e8a8bfc3e730b2a03c4fbc62ffa7e7ad6a663`, незакоммиченный working change `tmyqsmpq` поверх него, Linux WSL/rustc 1.97.1. Это не результат одного чистого HEAD. Прежние изменения документов, удаление LICENSE-MIT и bookmark conflict feat/adcs сохранены. Commit/push/PR и WEEEK не выполнялись.

- [Фактический отчёт, команды, pinned libcsp rules и ограничения](file:///home/lynx/dev/1440/sat-fsw/docs/RDP_RECOVERY_RESULT_RU.md).
- [Воспроизведение до правки: ожидаемый FAIL после DATA timeout](file:///home/lynx/dev/1440/sat-fsw/docs/evidence/2026-12-18-rdp-before.log).
- [Завершающий повтор 18 RDP tests + adapter](file:///home/lynx/dev/1440/sat-fsw/docs/evidence/2026-12-18-rdp-final-directed.log).
- [Полный текущий host/M01 прогон](file:///home/lynx/dev/1440/sat-fsw/docs/evidence/2026-12-18-rdp-host.log).
- [Format, Clippy, MCU compile](file:///home/lynx/dev/1440/sat-fsw/docs/evidence/2026-12-18-rdp-checks.log).
- [Firmware check](file:///home/lynx/dev/1440/sat-fsw/docs/evidence/2026-12-18-rdp-firmware.log), [client release ELF](file:///home/lynx/dev/1440/sat-fsw/docs/evidence/2026-12-18-rdp-client.log), [измерение памяти](file:///home/lynx/dev/1440/sat-fsw/docs/evidence/2026-12-18-rdp-sizes.log).

Логи локальные, не опубликованы. Прогон 14.12 с 85 tests остаётся отдельной исторической проверкой, не выдаётся за этот результат.

## Что изменилось

- DATA timeout больше не сохраняет псевдорабочий Open. Native recv/try_recv возвращают Result; terminal outcome доходит через CspRdpSession в GroundService, который снова принимает connection.
- Close/Drop и валидный peer RST завершают connection; неверные peer/ports/sequence/ACK/control не закрывают её. ACK|RST и CLOSE_WAIT опираются на pinned libcsp v2.1 `48f7fb0b57f610bf65bab1aa2d1357c3b9722782`, без копирования C ownership/OS architecture.
- Runner по-прежнему владеет protocol state. Local generations не передаются по wire и не позволяют old handles/queued messages/completions обслужить новую connection. Initial sequence seed после cleanup продвигается, entropy source не добавлен.
- Idle recv/accept безопасно отменять в select. Отмена polled connect/send консервативно закрывает connection, даже если успешный completion уже queued. DATA мог быть доставлен: отмена не означает rollback и не разрешает слепой повтор команды.
- НС reconnect без остановки runners/resources и без автоматического replay команды. GS-маяк сохраняет прежнюю политику: пауза во время команды/send, разрешён при idle receive. Архивный wire не менялся.

## Гарантии и таймеры

Rust send **по-прежнему ждёт ACK текущего DATA**; это намеренно сильнее pinned csp_send/csp_rdp_send. ACK — очередь RDP peer, не обработка/сохранение приложением НС. MTU 255, payload до 244 bytes, window 1, immediate ACK, один active slot.

Раздельные условия с нынешними host defaults: retry 1 s; pending handshake/DATA deadline 10 s; inactivity открытой connection без pending DATA 10 s от последнего peer DATA/ACK; CLOSE_WAIT ещё до 10 s. Inactivity завершает и здоровую, но молчащую connection; вызовы/отмена recv таймер не перезапускают. Connect до освобождения slot возвращает Busy. Это **не RF-профиль**. Для bounds нужны продолжающиеся Runner/clock и не зависший interface.

## Проверки

- CSP: **42 tests PASS**, в том числе 18 направленных RDP tests (7 first-delivery/regression + 11 recovery), управляемое время и wall deadlines.
- Host-sil: **5 tests PASS**, M01 + новый adapter recovery + lib/bins. Adapter сохраняет short-buffer retry, но после close отбрасывает pending сообщение; новый accept и request/reply работают.
- Subsystems: **25 tests PASS**. Examples payload_commands/cdh_system/cdh_beacon: **12 tests PASS**; csp_rdp host run PASS.
- CSP format/Clippy и thumbv7em compile PASS; затронутый MCU csp_rdp example compile PASS; firmware `check --lib --bins` и client release ELF PASS.
- M01 снова: один RAM append; source `3:11`, length `9`, bytes `4d 30 31 00 41 53 50 ff 01`; два одинаковых ответа без удаления. Никакого consume не добавлено.

На thumbv7em: RdpResources<255> **688→728 B (+40)**, Runner без carrier **380→416 B (+36)**, Connection **8→12 B (+4)**; client/listener без роста. Production heap/unsafe/new dependencies не добавлены. Async task frames отдельно не измерены.

> [!warning] Границы
> C/Rust interop-стенд, отдельная интерактивная CLI fault-проверка, firmware link/MCU run, RF tuning, LoRa cancellation safety и physical flash не выполнялись. Нет exactly-once/абсолютной replay protection через wrap/reboot и нет application receipt. Fatal interface error остаётся задачей supervisor, а не этого transport recovery. SFP/bulk/M02/M03 не реализованы и не приняты этим результатом.
