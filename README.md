# RecipeComposeApp

[![Android CI](https://github.com/dlitun/RecipeComposeApp/actions/workflows/ci.yml/badge.svg)](https://github.com/dlitun/RecipeComposeApp/actions/workflows/ci.yml)

Учебное Android-приложение с рецептами на **Kotlin** и **Jetpack Compose**. Оно загружает категории и списки рецептов через Retrofit, сохраняет их в Room и показывает локальные данные после первой успешной загрузки.

## Возможности

- Просмотр категорий, списков и карточек рецептов.
- Пересчёт количества ингредиентов при изменении числа порций.
- Сохранение избранного между запусками и просмотр на отдельном экране.
- Отправка ссылки на рецепт и открытие карточки по deep link.

## Как данные доходят до экрана

![Retrofit загружает категории, Room хранит их, ViewModel формирует состояние, Compose показывает сетку.](docs/media/recipe-categories-flow.gif)

[Репозиторий](app/src/main/java/com/example/recipecomposeapp/data/repository/RecipesRepositoryImpl.kt) обновляет данные из API и возвращает поток из Room. [CategoriesViewModel](app/src/main/java/com/example/recipecomposeapp/features/categories/presentation/CategoriesViewModel.kt) преобразует данные в состояние экрана на `StateFlow`. [Экран категорий](app/src/main/java/com/example/recipecomposeapp/features/categories/ui/CategoriesScreen.kt) подписывается на это состояние.

На экране деталей рецепт загружается через API. Идентификаторы избранного хранятся в DataStore. [FavoritesViewModel](app/src/main/java/com/example/recipecomposeapp/features/favorites/presentation/FavoritesViewModel.kt) использует их, чтобы получить сохранённые рецепты из Room.

**Стек проекта** — Kotlin, Jetpack Compose, Navigation Compose, Coroutines, Flow, Hilt, Retrofit, Room, DataStore, Coil.

## Тесты и CI

| Что проверяется | Пример в коде |
| --- | --- |
| Загрузка, состояние и ошибки ViewModel | [RecipesViewModelTest](app/src/test/java/com/example/recipecomposeapp/features/recipes/presentation/RecipesViewModelTest.kt) |
| Обновление данных через сеть и Room | [RecipesRepositoryIntegrationTest](app/src/androidTest/java/com/example/recipecomposeapp/data/repository/RecipesRepositoryIntegrationTest.kt) |
| Отображение категорий в Compose | [CategoriesContentTest](app/src/androidTest/java/com/example/recipecomposeapp/features/categories/ui/CategoriesContentTest.kt) |
| Переход из категории к списку рецептов | [CategoriesE2ETest](app/src/androidTest/java/com/example/recipecomposeapp/e2e/CategoriesE2ETest.kt) |

[GitHub Actions](.github/workflows/ci.yml) запускает unit-тесты, Android Lint и сборку debug APK для pull request в `main` и коммитов в `main`.

## Локальный запуск

1. Клонируй репозиторий, открой проект в Android Studio и выполни Gradle Sync. В CI используется JDK 17. Для сборки нужен Android SDK Platform 36.
2. Запусти конфигурацию `app` на эмуляторе или устройстве с Android 9 (API 28) и новее. Для первой загрузки данных нужен интернет.

### Команды для Windows

```powershell
.\gradlew.bat testDebugUnitTest lintDebug assembleDebug
.\gradlew.bat connectedDebugAndroidTest
```

Для `connectedDebugAndroidTest` подключи эмулятор или устройство.

Автор — [Дмитрий Литун](https://github.com/dlitun).
