# Калькулятор для Android

Одноэкранный калькулятор на Java. Введите два числа и нажмите кнопку операции. Результат появится под полями, а кнопка очистки подготовит экран к следующему расчёту.

<p>
  <img src="https://github.com/user-attachments/assets/32002f12-df72-46f1-9b32-0951f483de12" width="208" alt="Экран приложения · 1">
  <img src="https://github.com/user-attachments/assets/03a12083-02c8-4f8f-853c-8d953a006173" width="208" alt="Экран приложения · 2">
  <img src="https://github.com/user-attachments/assets/2a943860-0d28-4a33-9e46-ebc575f2fd8a" width="208" alt="Экран приложения · 3">
  <img src="https://github.com/user-attachments/assets/5d5ef8ba-546f-4dea-b91a-c7d845932c80" width="208" alt="Экран приложения · 4">
</p>

## Что можно проверить

| Ввод | Действие | Результат |
| --- | --- | --- |
| 12 и 5 | Деление | 2.4 |
| 12 и 5 | Остаток от деления | 2.0 |
| 12 и 0 | Деление | Сообщение «Деление на ноль недопустимо» |

Также доступны сложение, вычитание и умножение. Если одно из полей пустое, приложение подсказывает, какое число нужно ввести.

## Где находится код

Обработчики кнопок и метод `calculate` находятся в [MainActivity.java](app/src/main/java/com/example/my_calculator/MainActivity.java), расположение элементов — в [activity_main.xml](app/src/main/res/layout/activity_main.xml). Модуль рассчитан на Android 7.0 и выше (API 24), compile SDK 35. В репозитории есть модуль [app](app/) с его зависимостями. Для отдельной сборки его нужно подключить к корневому Android Gradle-проекту.
