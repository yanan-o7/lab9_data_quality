# lab9_data_quality

## Как запустить
1. Запустите: python data_quality_framework.py
   → Должен создать отчет и графики

2. Запустите: python dashboard.py
   → Откройте http://localhost:5000 - должен быть дашборд

3. Запустите: python notifications.py
   → Должны увидеть уведомления в консоли

4. Запустите: python test_data_quality.py
   → Все тесты должны пройти

## Проверяет
1. Полнота данных (Completeness)

2. Точность данных (Accuracy)

3. Консистентность данных (Consistency)

4. Обнаружение дрифта данных (Data Drift)

## Примеры проблем

Completeness - Пропущенное имя сотрудника

Accuracy - Отрицательная зарплата

Consistency - Несоответствие категории зарплаты

Data Drift - Изменение распределения департаментов

## Для настройки email используется файл config.json
