[English](#english) | [Русский](#russian)

---

## English

Offline single-file web app (`entropy.html`) for converting manually entered binary entropy (checkboxes) into hexadecimal.

### Features
- **No server, no internet**: open `entropy.html` directly via `file://`.
- **Configurable grid**:
  - **Total checkboxes** (`1–4096`, default `128`) — applied with the **Apply** button (active only when the value differs from the current size); existing bit states are preserved on resize.
  - **Checkboxes per row** (default `16`) — updates row grouping immediately; supports sums like `2+3` (5 columns per row with vertical dividers at each `+`, must not exceed total checkboxes).
- **Per-row & full hex**: each row is numbered on the left and converted to hex on the right; the full bit sequence is converted to hex at the bottom without row breaks (padded with leading zeros when bit length is not a multiple of 4). All hex fields (per-row and full) are editable with **Apply** / **Cancel** — applying a valid hex value automatically updates the corresponding checkboxes.
- **Privacy**: checkbox states are never stored in `localStorage` (only UI theme, language, and grid dimensions, unless saving is disabled).
- **Examples of obtaining physical entropy**: you can generate bits physically using dice (a D4 gives 2 bits, a D8 gives 3 bits) or coins (1 bit per coin).

### Usage
Open `entropy.html` in any modern browser.

---

## Russian

Автономное однофайловое веб-приложение (`entropy.html`) для перевода вручную введённой двоичной энтропии (чекбоксы) в шестнадцатеричный формат.

### Возможности
- **Без сервера и интернета**: открывается напрямую в браузере через `file://`.
- **Настраиваемая таблица**:
  - **Общее количество чекбоксов** (`1–4096`, по умолчанию `128`) — применяется кнопкой **Применить** (активна только при изменении значения); уже отмеченные биты сохраняются при изменении размера.
  - **Чекбоксов в строке** (по умолчанию `16`) — перестраивает строки сразу при вводе; поддерживает запись в виде суммы слагаемых (например, `2+3` — 5 столбцов с вертикальными разделителями по каждому `+`, сумма не может превышать общее количество чекбоксов).
- **Построчный и общий hex**: слева от каждой строки указан её номер, справа — её hex-значение; внизу выводится общий hex всей последовательности без учёта разбивки на строки (с дополнением ведущими нулями слева, если число бит не кратно 4). Все hex-поля (построчные и общий) можно редактировать кнопками **Применить** / **Отмена** — при применении нужные чекбоксы автоматически отметятся.
- **Приватность**: значения чекбоксов не сохраняются в `localStorage` (сохраняются только язык, тема и размеры сетки, если не включён запрет сохранения).
- **Примеры получения физической энтропии**: для создания энтропии можно использовать игральные кости (D4 — 2 бита, D8 — 3 бита) или монеты (1 бит на монету).

### Запуск
Откройте файл `entropy.html` в любом современном браузере.
