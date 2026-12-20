ПЗ-11. Приложение «Список задач» (Jetpack Compose)
Проект: pz11ButakovPR24103

Как открыть
1. Распаковать архив.
2. Android Studio -> File -> Open -> выбрать папку pz11ButakovPR24103.
3. Дождаться Gradle Sync (нужен интернет), выбрать эмулятор/телефон и нажать Run.

Что реализовано
- Задание 2: поле ввода, кнопка, список карточек (флажок, текст, кнопки «календарь» и «удалить»),
  счётчик задач; шрифт Ubuntu (res/font); светлая и тёмная тема (ui/theme/Color.kt, Theme.kt).
- Задание 3: запрет пустых задач + сообщение (Snackbar), ограничение 50 символов, смена состояния
  «Новая / Выполнено», подсчёт «Выполнено X из Y», удаление, запись в календарь (Intent).
- Логотип приложения: AndroidManifest.xml -> @mipmap/ic_launcher (res/mipmap-anydpi-v26, res/drawable).

Сохранение в git (Задание 1.4)
  git init
  git add .
  git commit -m "ПЗ-11: список задач"
  git branch -M main
  git remote add origin <ссылка на ваш репозиторий на github.com>
  git push -u origin main

Шрифт Ubuntu распространяется по Ubuntu Font Licence.
