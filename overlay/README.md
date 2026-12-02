# overlay

Файлы, которые накладываются на исходники dsh-go перед сборкой.

- `app/lib/l10n/parts/*_ru.arb` — 81 файл, 9165 строк русского перевода.
  Собраны из китайского шаблона и английского текста; проверены на совпадение
  ключей и плейсхолдеров, валидность ICU (plural `=1/few/many/other`, `select`).
- `app/lib/l10n/l10n.dart` — `AppLocale.ru`, `supported = [zhCN, ru, en]`,
  разбор системного языка (`resolve`) и переключение (`use`).
- `app/lib/state/locale_state.dart` — вариант `AppLanguage.ru` в настройках.
- `app/lib/ui/settings/language_tile.dart` — пункт «Русский» в выборе языка.

Переводы — черновик уровня «можно пользоваться», без вычитки носителем.
