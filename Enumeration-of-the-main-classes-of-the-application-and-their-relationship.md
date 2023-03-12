# Перечисление основных классов приложения и их взаимосвязь
## Класс, отвечающий за запуск приложения:
- [TelegramBotAnimalShelterApplication]

## Классы, загружаемые до запуска основного класса, обеспечивающего работу приложения:
- [TelegramBotConfiguration] - загрузка конфигурации бота (токена и имени бота).

## Класс для создание встроенной клавиатуры и назначения кнопок меню для Telegram-бота
- [KeyBoardShelter.java]

## Класс для назначения основных параметров Telegram-бота 
- [TelegramBotUpdatesListener]

## Классы, обеспечивающие хранение данных и сохранение их в БД:
### Классы-модели:
- [Cat.java] 
- [Dog.java]
- [PersonCat.java]
- [PersonDog.java]
- [ReportData.java]
- [Status.java]

### Классы - репозитории (здесь - интерфейсы):
- [CatRepository.java]
- [DogRepository.java]
- [PersonCatRepository.java]
- [PersonDogRepository.java]
- [ReportDataRepository]

## Классы-контроллеры:
- [CatController.java]
- [DogController.java]
- [PersonCatController.java]
- [PersonDogController.java]
- [ReportDataController.java]

## Классы-сервисы:
- [CatService.java]
- [DogService.java]
- [PersonCatService.java]
- [PersonDogService.java]
- [ReportDataService.java]

## Файл конфигурации БД и настроек бота:
 - `src/main/resources/application.properties` - содержит токен бота, имя бота и настройки для соединения с БД (используется PostgresSql).

