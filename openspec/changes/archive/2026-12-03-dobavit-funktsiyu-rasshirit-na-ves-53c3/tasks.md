## 1. Состояние и раскладка

- [x] 1.1 В `app/src/renderer/src/screens/run/util.ts` добавить чистую функцию `splitLayout({ open, closing, expanded })`, возвращающую `'closed' | 'open' | 'expanded'`: при `closing` или без открытой стадии — `'closed'`, развёрнуто только при открытой и не закрывающейся панели
- [x] 1.2 В `useStageDrawer.ts` добавить состояние `expanded` и `toggleExpanded`; вернуть их из хука (тип `StageDrawerState` обновится сам)
- [x] 1.3 Сбрасывать `expanded` в `false` в `close` (по окончании анимации), `reset` и при открытии стадии из закрытой панели; при `open` уже открытой панели (↑/↓) режим сохранять
- [x] 1.4 Esc: если `expanded` — только свернуть (`expanded = false`), иначе закрыть панель как сейчас; исключения для полей ввода, Monaco и модификаторов не трогать

## 2. Интерфейс

- [x] 2.1 В `StageDrawer.tsx` перед кнопкой «Свернуть детали» добавить `Button tone="quiet"` с иконкой `Maximize2` / `Minimize2`, `title` «Развернуть на всю карточку» / «Вернуть рядом с таймлайном», `aria-pressed={expanded}`
- [x] 2.2 В `Run.tsx` строить класс `.split` из `splitLayout` (`is-open`, `is-open is-expanded`); на `.split-left` в развёрнутом режиме ставить `inert` и `aria-hidden`, чтобы таймлайн не получал фокус
- [x] 2.3 Не менять `key` у `StageDrawer` при переключении режима — комментарии, выбранная попытка и живой вывод не должны пересоздаваться

## 3. Стили и читаемость

- [x] 3.1 `timeline.css`: `.split.is-open.is-expanded { grid-template-columns: 0fr minmax(0, 1fr) }`, у `.split-left` в этом режиме `visibility: hidden` после перехода; учесть `prefers-reduced-motion`
- [x] 3.2 Ширина левой колонки в обычном режиме — `clamp(280px, 26vw, 380px)`; убрать дублирующее правило `.split.is-open` в `screens.css` (~строка 570) или привести его к тому же значению
- [x] 3.3 `run.css` `.output` и `screens.css` `.repro .output`: шрифт 13px, `line-height` 1.6; в развёрнутом режиме `max-height` у `.repro .output` поднять (например, до 50vh)
- [x] 3.4 В `.details` уменьшить горизонтальные отступы `.tests`, `.review`, `.repro`, `.plan` (с `--s-8` до `--s-5`/`--s-6`), чтобы колонка текста стала шире
- [x] 3.5 В развёрнутом режиме ограничить содержимое `.drawer-body` читаемой шириной (~1120px) и центрировать его; шапка панели остаётся во всю ширину

## 4. Тесты

- [x] 4.1 В `app/src/renderer/src/screens/run/util.test.ts` добавить тест `splitLayout`: закрыта, открыта, развёрнута, закрывается при `expanded` — `'closed'`
- [x] 4.2 В `app/e2e/run.spec.ts` добавить сценарий: открыть стадию на таймлайне, нажать «Развернуть на всю карточку» — `.split-left` скрыт, вкладка «Таймлайн» видна; Esc — таймлайн снова виден, панель открыта; второй Esc — панель закрыта
- [x] 4.3 Прогнать `cd app && npx tsx --tsconfig tsconfig.web.json --test "src/renderer/src/screens/run/*.test.ts"`, затем `npm run check` (как требует `CONTRIBUTING.md`)

## 5. Перед PR

- [ ] 5.1 Проверить оба режима в `npm run dev` на стадиях «Проверки», «Воспроизведение»/«Подтверждение причины» и «План» на гейте; приложить скриншоты к PR
