# Домашнее задание к лекции 4: «Проведение нагрузочного тестирования DB»

## Описание выполненной работы
* Развёрнут локальный стенд WordPress (wordpress:php8.0) и MariaDB (10.5.8) в Docker.
* В базе данных wpdb созданы и протестированы хранимые процедуры **dorepeat_v1(p1)** и **dorepeat_v2(p1, p2)** для генерации комментариев в таблице wp_comments.
* Настроен тест-план Apache JMeter (db_test.jmx) с пулом подключений JDBC (mysql-connector-j-8.4.0.jar) и плагином графиков (jp@gc - Response Times Over Time).

## Результаты нагрузочного тестирования (10 потоков, 10 итераций)
* **Всего запросов:** 200 (100 вызовов dorepeat_v1, 100 вызовов dorepeat_v2)
* **Успешных запросов:** 100% (Error % = 0.00%)
* **Среднее время отклика dorepeat_v1:** 44.39 мс (Min: 26 мс, Max: 173 мс)
* **Среднее время отклика dorepeat_v2:** 42.15 мс (Min: 25 мс, Max: 70 мс)

## Скриншоты и графики

### 1. Проверка выполнения вызовов процедур (View Results Tree)
![View Results Tree](screenshots/1_view_results_tree.png)

### 2. График времени отклика (jp@gc - Response Times Over Time)
![Response Times Over Time](screenshots/2_response_times_over_time.png)

### 3. Сводный HTML-отчёт JMeter (eport_output/index.html)
![HTML Dashboard](screenshots/3_html_dashboard.png)
