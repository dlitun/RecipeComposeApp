# RecipeComposeApp

[![Android CI](https://github.com/dlitun/RecipeComposeApp/actions/workflows/ci.yml/badge.svg)](https://github.com/dlitun/RecipeComposeApp/actions/workflows/ci.yml)

**RecipeComposeApp** — учебное Android-приложение с кулинарными рецептами, полностью разработанное на **Kotlin** с использованием **Jetpack Compose**.  
Проект создан для изучения современной Android-разработки, декларативного интерфейса, навигации, управления состоянием и разделения приложения на слои.

---

## 🎬 Демонстрация

<table>
  <tr>
    <th>Каталог рецептов</th>
    <th>Рецепт и избранное</th>
  </tr>
  <tr>
    <td><img src="docs/media/demo-catalog.png" width="260" alt="Главный экран с сеткой из шести категорий блюд в две колонки"></td>
    <td><img src="docs/media/demo-recipe.gif" width="260" alt="Пересчёт ингредиентов классического гамбургера с трёх порций на шесть и добавление рецепта в избранное"></td>
  </tr>
</table>

---

## 📱 Основные возможности

- Просмотр категорий блюд
- Отображение категорий в виде сетки
- Просмотр списка рецептов выбранной категории
- Детальный экран рецепта
- Отображение изображения и названия блюда
- Просмотр списка ингредиентов
- Пошаговая инструкция приготовления
- Пересчёт количества ингредиентов для выбранного числа порций
- Добавление рецепта в избранное
- Отдельный экран избранных рецептов
- Возможность поделиться ссылкой на рецепт
- Открытие рецепта с помощью Deep Link
- Состояния загрузки и отсутствия данных

Списки категорий и рецептов загружаются через Retrofit и кэшируются в Room.

---

## 🧩 Основные экраны

### Категории

Главный экран приложения со списком категорий блюд. Например:

- бургеры;
- десерты;
- пицца;
- рыба;
- супы;
- салаты.

Категории отображаются в виде сетки с изображением, названием и кратким описанием.

### Рецепты

После выбора категории открывается список доступных рецептов с изображениями и названиями.

### Детальный экран рецепта

На детальном экране отображаются:

- изображение и название блюда;
- список ингредиентов;
- количество порций;
- слайдер для изменения количества порций;
- автоматический пересчёт ингредиентов;
- пошаговая инструкция приготовления;
- кнопка добавления в избранное;
- кнопка для отправки ссылки на рецепт.

### Избранное

В приложении создан отдельный экран для избранных рецептов.

Идентификаторы избранных рецептов сохраняются в DataStore между запусками. Экран избранного получает рецепты из локального кэша Room по этим идентификаторам.

---

## 🧠 Структура проекта

Проект разделён на несколько основных частей:

- **`data`** — DTO-модели, база Room и репозиторий;
- **`features`** — экраны, ViewModel и модели состояния по функциям;
- **`core`** — сетевой API, общие компоненты интерфейса и вспомогательные функции;
- **`app/di`** — подключение зависимостей через Hilt.

Для преобразования данных используются отдельные модели:

- `CategoryDto` → `CategoryUiModel`;
- `RecipeDto` → `RecipeUiModel`;
- `IngredientDto` → `IngredientUiModel`.

---

## Как данные доходят до экрана

![Retrofit загружает категории, Room хранит их, ViewModel формирует состояние, Compose показывает сетку.](docs/media/recipe-categories-flow.gif)

[Репозиторий](app/src/main/java/com/example/recipecomposeapp/data/repository/RecipesRepositoryImpl.kt) обновляет данные из API и возвращает поток из Room. [CategoriesViewModel](app/src/main/java/com/example/recipecomposeapp/features/categories/presentation/CategoriesViewModel.kt) преобразует данные в состояние экрана на `StateFlow`. [Экран категорий](app/src/main/java/com/example/recipecomposeapp/features/categories/ui/CategoriesScreen.kt) подписывается на это состояние.

На экране деталей рецепт загружается через API. Идентификаторы избранного хранятся в DataStore. [FavoritesViewModel](app/src/main/java/com/example/recipecomposeapp/features/favorites/presentation/FavoritesViewModel.kt) использует их, чтобы получить сохранённые рецепты из Room.

---

## 🎯 Цели проекта

- Закрепить знания языка Kotlin
- Освоить разработку интерфейсов с Jetpack Compose
- Научиться работать с состоянием в Compose
- Изучить `remember` и `rememberSaveable`
- Освоить навигацию между экранами
- Научиться создавать списки и сетки
- Освоить работу с DTO и UI-моделями
- Научиться использовать Repository Pattern
- Реализовать передачу параметров между экранами
- Освоить обработку Deep Link
- Освоить работу с реальным API и локальным хранилищем

---

## 🛠 Используемые технологии

- Kotlin
- Android SDK
- Jetpack Compose
- Material Design 3
- Navigation Compose
- Coil
- LazyColumn
- LazyVerticalGrid
- Kotlin Coroutines, Flow, StateFlow
- Retrofit, Room, DataStore
- Hilt
- Parcelable
- Deep Link
- Repository Pattern
- DTO и UI-модели
- Gradle Kotlin DSL
- Git / GitHub

---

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

---

## 👨‍💻 Автор

Dmitry Litun  
Android Developer  
GitHub: https://github.com/dlitun
