# USB PD EPR 240W Lab — inuchanbt

Independent research on USB Power Delivery: EPR / 240 W measurements,
protocol analysis, open-source tools, and firmware experiments for USB testers.

**Lab site: [pd240lab.com](https://pd240lab.com)** — measurements, guides and
project pages in English / 日本語 / 中文.

## APDO DOOM — DOOM on USB testers

DOOM / Freedoom running natively on USB power meters.

| Device | Repository | Lab page |
| --- | --- | --- |
| ATORCH T3P | [apdo-doom-on-t3p](https://github.com/inuchanbt/apdo-doom-on-t3p) | [APDO DOOM series](https://pd240lab.com/apdo-doom/) |
| POWER-Z KM003C | [apdo-doom-on-km003c](https://github.com/inuchanbt/apdo-doom-on-km003c) | [KM003C](https://pd240lab.com/apdo-doom/km003c/) |
| KWS-X1 | [apdo-doom-on-kws-x1](https://github.com/inuchanbt/apdo-doom-on-kws-x1) | [KWS-X1](https://pd240lab.com/apdo-doom/kws-x1/) |
| WITRN C5 | [apdo-doom-on-c5](https://github.com/inuchanbt/apdo-doom-on-c5) | [APDO DOOM series](https://pd240lab.com/apdo-doom/) |

## Tools & firmware

- [km003c-fw-extensions](https://github.com/inuchanbt/km003c-fw-extensions) — QR export & lossless screen capture for stock KM003C firmware · [KM003C guide](https://pd240lab.com/km003c/guide.en.html)
- [t3p-standalone-rs](https://github.com/inuchanbt/t3p-standalone-rs) — Rust firmware for the ATORCH T3P
- [c5-standalone-rs](https://github.com/inuchanbt/c5-standalone-rs) — Rust firmware for the WITRN C5
- [km003c-pd-interrogator](https://github.com/inuchanbt/km003c-pd-interrogator) — capture PD data with a KM003C, import on your phone via QR · [PD Interpreter](https://pd240lab.com/pd-interpreter/)
- [ch32h417-pd-interrogator](https://github.com/inuchanbt/ch32h417-pd-interrogator) — a PD interrogator that poses as a Sink to reveal Source capabilities
- [pd-musicus](https://github.com/inuchanbt/pd-musicus) — hear PD negotiations as music · [PD Musicus](https://pd240lab.com/pd-musicus/)

## Analyzer CLIs

Command-line control & capture for USB PD analyzers:
[cy4500-cli](https://github.com/inuchanbt/cy4500-cli) (CY4500 / CY4500-EPR) ·
[KM003C-CLI](https://github.com/inuchanbt/KM003C-CLI) ·
[ET240-CLI](https://github.com/inuchanbt/ET240-CLI) ·
[YG-625-CLI](https://github.com/inuchanbt/YG-625-CLI) ·
[TI-PD-ANALYZER-CLI](https://github.com/inuchanbt/TI-PD-ANALYZER-CLI) ·
[SP580-CLI](https://github.com/inuchanbt/SP580-CLI) ·
[PT480-Nano-UART-logger](https://github.com/inuchanbt/PT480-Nano-UART-logger) ·
[EZ-PD-Protocol-Analyzer-Patch](https://github.com/inuchanbt/EZ-PD-Protocol-Analyzer-Patch)

## Learn USB PD

Plain-language explainers, from charger labels to EPR and AVS:
**[pd240lab.com/learn](https://pd240lab.com/learn/)**

Unofficial, experimental projects. Check your exact device and the recovery
instructions before flashing any firmware.
