> English version (authoritative): [README.md](README.md)

# 🦀 Microcore Audit SDK (Rust)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> **В разработке, пользоваться пока нечем.** Это порт на Rust оригинального
> [Microcore Audit SDK](https://github.com/go-microcore/audit-sdk), написанного на Go.
> Пока в репозитории правила проекта, проверки и черновик спеки. Кода крейтов
> нет: он появится после одобрения спеки. API и структура будут меняться.

Microcore Audit — сервис, который хранит записи аудита: кто, что, когда и с каким
результатом сделал. Этот SDK позволяет сервису на Rust писать такие записи. Сам сервис
audit остаётся на Go и не переписывается.

## Что будет уметь
- **Клиент аудита:** отправляет запись в сервис аудита через шину сообщений.
- **Данные из запроса:** операция, кто вызвал, данные клиента и id трассы подставляются сами.
- **Два способа записи:** с ошибкой для вызвавшего или с неудачей только в логе.

## Как будет подключаться
SDK опирается на [рантайм Microcore для Rust](https://github.com/rust-microcore/runtime-rs),
[controller-sdk-rs](https://github.com/rust-microcore/controller-sdk-rs) и
[auth-sdk-rs](https://github.com/rust-microcore/auth-sdk-rs).
Пока крейты не опубликованы, они подключаются из git. Планируемый вид, сейчас ещё не
работает:

```toml
[dependencies]
microcore-runtime = { git = "https://github.com/rust-microcore/runtime-rs" }
microcore-audit-sdk = { git = "https://github.com/rust-microcore/audit-sdk-rs" }
```

Сервис подключает только те части, которые ему нужны.

## Оригинал (источник правды)
[github.com/go-microcore/audit-sdk](https://github.com/go-microcore/audit-sdk),
тег `v1.0.0-rc.6`. Если что-то расходится — верен код оригинала.

## С чего начать
- **[`specs/project.ru.md`](specs/project.ru.md)** — правила проекта, исходная структура и
  планируемые крейты. Читать первой.
- [`specs/audit-sdk.ru.md`](specs/audit-sdk.ru.md) — черновик спеки SDK.
- `make check` — все проверки, те же, что в CI.

## License

This project is licensed under the terms of the [MIT License](LICENSE).

Copyright (c) 2025 Microcore (оригинал на Go)\
Copyright (c) 2026 rust-microcore (этот порт)
