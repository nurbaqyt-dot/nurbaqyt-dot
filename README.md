<div align="center"> <img src="banner.svg" alt="Nurbaqyt Oralbay — Flutter & Mobile Developer" width="100%" /> <br/>

<a href="https://t.me/nurbakyttt"><img src="https://img.shields.io/badge/Telegram-@nurbakyttt-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" /></a> <a href="https://www.linkedin.com/in/nurbaqyt-oralbay-a25728437/"><img src="https://img.shields.io/badge/LinkedIn-Nurbaqyt%20Oralbay-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a> <a href="mailto:kojlanismailova@gmail.com"><img src="https://img.shields.io/badge/Gmail-Write%20me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail" /></a>

</div> <img src="divider.svg" alt="" width="100%" />
👋 Обо мне

Я Flutter-разработчик. Делаю мобильные приложения на Dart и учусь строить их так, как это делают в продакшене: с разделением на слои, тестами, облачным backend и подготовкой к релизу.

📱 Пишу приложения на Flutter / Dart с адаптивным интерфейсом, светлой и тёмной темой
☁️ Подключаю Firebase: авторизация, Firestore, правила доступа
🧱 Разделяю код на domain / data / presentation, чтобы UI не зависел от API и базы
🧪 Пишу unit-, widget- и integration-тесты
<img src="divider.svg" alt="" width="100%" />
🛠 Технологии
<p align="center"> <img src="https://skillicons.dev/icons?i=flutter,dart,firebase,sqlite,git,github,vscode" alt="Tech stack" /> </p> <p align="center"> <img src="https://img.shields.io/badge/Riverpod-00B4AB?style=flat-square" alt="Riverpod" /> <img src="https://img.shields.io/badge/BLoC%20%2F%20Cubit-0175C2?style=flat-square" alt="BLoC / Cubit" /> <img src="https://img.shields.io/badge/Provider-02569B?style=flat-square" alt="Provider" /> <img src="https://img.shields.io/badge/GetIt-6C5CE7?style=flat-square" alt="GetIt" /> <img src="https://img.shields.io/badge/Freezed-8E44AD?style=flat-square" alt="Freezed" /> <img src="https://img.shields.io/badge/go__router-2D50F5?style=flat-square" alt="go_router" /> <img src="https://img.shields.io/badge/Clean%20Architecture-0E7C86?style=flat-square" alt="Clean Architecture" /> </p> <table> <tr> <td><b>Архитектура</b></td> <td>Clean Architecture, repository + use case, внедрение зависимостей через GetIt</td> </tr> <tr> <td><b>State management</b></td> <td>Riverpod (с кодогенерацией), BLoC / Cubit, Provider</td> </tr> <tr> <td><b>Данные</b></td> <td>SQLite, SharedPreferences, Cloud Firestore, JSON-модели (json_serializable, Freezed)</td> </tr> <tr> <td><b>Backend</b></td> <td>Firebase Auth (email и Google), Firestore, Storage, правила безопасности Firestore</td> </tr> <tr> <td><b>API</b></td> <td>REST Countries, Open-Meteo, Claude API, карты на flutter_map / OpenStreetMap</td> </tr> <tr> <td><b>Качество</b></td> <td>flutter analyze, unit / widget / integration тесты, форматирование dart format</td> </tr> </table> <img src="divider.svg" alt="" width="100%" />
⭐ Главный проект: TripMate
<p> <a href="https://github.com/nurbaqyt-dot/tripmate"><b>TripMate</b></a> — планировщик путешествий на Flutter: поездки с фото-обложками, бюджет, чек-лист вещей, страны для посещения, погода, документы и синхронизация с Firebase. </p> <p> <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter" /> <img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart" /> <img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase" /> <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" /> <img src="https://img.shields.io/badge/Riverpod-00B4AB?style=flat-square" alt="Riverpod" /> <img src="https://img.shields.io/badge/BLoC-0175C2?style=flat-square" alt="BLoC" /> </p>

Что внутри

🧳 Поездки: CRUD, поиск, фильтры, сортировка, pull-to-refresh и отмена удаления (Undo)
✅ Чек-лист: категории, отметки, редактирование и сохранение порядка
🌍 Explore: поиск стран через REST Countries, регионы, избранное, добавление страны в поездку
⛅ Погода: Open-Meteo по городу, поездке и текущему местоположению, прогноз на неделю
📄 Документы: WebView со ссылками и локальным HTML, который общается с Flutter через JavaScript-канал
👤 Профиль: тема, валюта (USD / EUR / KZT), экспорт и импорт данных в JSON
🔐 Вход: email и пароль, Google Sign-In или режим гостя
📴 Работает без Firebase: гостевой режим, SQLite и демо-данные; при входе поездки синхронизируются с облаком

Инженерная часть

Три слоя на каждую фичу: domain → data → presentation. Экран не импортирует HTTP, SQLite и Firebase
Репозиторий сам выбирает источник: Firestore для вошедшего пользователя, SQLite для гостя
Правила Firestore пускают в данные только владельца, ключи и конфиги не лежат в Git
Адаптивный интерфейс (телефон и планшет), светлая и тёмная тема, поддержка reduced motion
Unit-, widget- и integration-тесты
<details> <summary><b>Структура проекта</b></summary>
text
lib/
  core/            темы, маршруты, DI, storage, общие виджеты
  features/
    auth/          вход, гость, локальные и Firebase-источники
    trips/         поездки и чек-лист (SQLite / Firestore)
    places/        REST Countries, избранное, поиск
    weather/       Open-Meteo, геолокация
    documents/     WebView и JavaScript bridge
    profile/       настройки, backup, учебные лаборатории
packages/trip_utils/   локальный пакет форматирования дат
test/ · integration_test/
firestore.rules
</details> <p> <a href="https://github.com/nurbaqyt-dot/tripmate"><img src="https://img.shields.io/badge/Открыть%20репозиторий-TripMate-2D50F5?style=for-the-badge&logo=github&logoColor=white" alt="Открыть репозиторий TripMate" /></a> </p> <img src="divider.svg" alt="" width="100%" />
📱 Другие проекты
<table> <tr> <td width="50%" valign="top"> <b><a href="https://github.com/nurbaqyt-dot/final_app_mobile">🗓 FlowDay</a></b><br/> Планировщик с ИИ-помощником на Claude API. Авторизация email и Google, Firestore, Storage, графики.<br/><br/> <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter" /> <img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase" /> <img src="https://img.shields.io/badge/Provider-02569B?style=flat-square" alt="Provider" /> </td> <td width="50%" valign="top"> <b><a href="https://github.com/nurbaqyt-dot/kaspi_mobile_copy">💳 Kaspi Mobile Copy</a></b><br/> Копия банковского приложения. Firestore с 17 коллекциями, вход через email и Google, PIN-блокировка, сканер QR.<br/><br/> <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter" /> <img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase" /> <img src="https://img.shields.io/badge/Riverpod-00B4AB?style=flat-square" alt="Riverpod" /> </td> </tr> <tr> <td width="50%" valign="top"> <b><a href="https://github.com/nurbaqyt-dot/clubs_app_mobile">🎓 Clubs App</a></b><br/> Приложение студенческих клубов: события, объявления, роли member и head, обновления в реальном времени, правила Firestore.<br/><br/> <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter" /> <img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase" /> <img src="https://img.shields.io/badge/Riverpod-00B4AB?style=flat-square" alt="Riverpod" /> </td> <td width="50%" valign="top"> <b><a href="https://github.com/nurbaqyt-dot/indrive_copy_application">🚕 inDrive Copy</a></b><br/> Копия приложения для заказа поездок. Карта на flutter_map и OpenStreetMap, Firebase, несколько сервисов: курьер, межгород, грузоперевозки.<br/><br/> <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter" /> <img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase" /> <img src="https://img.shields.io/badge/Riverpod-00B4AB?style=flat-square" alt="Riverpod" /> </td> </tr> <tr> <td width="50%" valign="top"> <b><a href="https://github.com/nurbaqyt-dot/fit_flow_mobile">💪 FitFlow</a></b><br/> Мобильное приложение на Flutter. Firebase Auth, Firestore и Storage, 5 коллекций, Riverpod.<br/><br/> <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter" /> <img src="https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase" /> <img src="https://img.shields.io/badge/Riverpod-00B4AB?style=flat-square" alt="Riverpod" /> </td> <td width="50%" valign="middle" align="center"> <a href="https://github.com/nurbaqyt-dot?tab=repositories"><b>Все репозитории →</b></a> </td> </tr> </table> <img src="divider.svg" alt="" width="100%" />
🎯 Сейчас
🚀 Довожу TripMate до релиза: подпись сборки, Firebase для Android и iOS, сборки APK / AAB
🧪 Усиливаю тесты и архитектуру в новых проектах
📚 Прохожу курс по Flutter и применяю каждую тему в живом приложении
<img src="divider.svg" alt="" width="100%" /> <div align="center">
📫 Давайте на связи

<a href="https://t.me/nurbakyttt"><img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" /></a> <a href="https://www.linkedin.com/in/nurbaqyt-oralbay-a25728437/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a> <a href="mailto:kojlanismailova@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail" /></a>

<sub>Открыт к предложениям и совместным проектам на Flutter</sub>

</div>
