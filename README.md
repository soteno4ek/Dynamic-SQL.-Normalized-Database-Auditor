# Задание 10. Динамический SQL. Ревизор нормализованной базы данных

## Поставленная задача

Разработать хранимую процедуру, которая по имени схемы PostgreSQL автоматически составляет отчёт о структуре и заполненности всех её таблиц

Использовать собственную предметную область и все таблицы, полученные при нормализации в задании 3, включая справочники и таблицы-связки

## Структура БД

Таблицы предметной области размещены в схеме `edu`:
- `teachers`
- `subjects`
- `teacher_subjects`
- `students`
- `lessons`
- `subscriptions`
- `payments`
- `registrations`

Служебные таблицы аудита размещены в схеме `audit`:
- `audit_runs`
- `audit_columns`

<img width="810" height="829" alt="image" src="https://github.com/user-attachments/assets/c146900d-5b18-428c-820d-29ad447bc76a" />

<img width="922" height="807" alt="image" src="https://github.com/user-attachments/assets/a89d0d97-6aa0-491b-8bfb-4334aebe934a" />

<img width="760" height="800" alt="image" src="https://github.com/user-attachments/assets/a5b47365-18f9-4c88-ba43-98358b37b8d6" />

## Служебные таблицы

`audit_runs` хранит каждый запуск: `run_id`, `schema_name`, `table_filter`, `run_time`

`audit_columns` хранит снимок по каждому столбцу: тип, допустимость NULL, количество строк, количество NULL, количество различных значений без учёта NULL

<img width="763" height="479" alt="image" src="https://github.com/user-attachments/assets/3fcf8d7d-0931-4101-b2d0-f166ee30a614" />

## Процедура аудита

`audit.run_audit(p_schema text, p_table text DEFAULT NULL)` получает имя схемы и опционально имя одной таблицы

Для каждой таблицы считается общее число строк через динамический `EXECUTE`

Для каждого столбца через динамический `EXECUTE` считается число NULL и число различных значений без учёта NULL

Пустые таблицы тоже попадают в отчёт, для них все счётчики равны нулю

<img width="698" height="828" alt="image" src="https://github.com/user-attachments/assets/3ed4e2d1-3e98-4f04-950e-45e3291d0349" />

<img width="829" height="717" alt="image" src="https://github.com/user-attachments/assets/ff54fb2a-0815-494e-b863-9fe1e6076405" />

## Функции отчёта

`audit.report(p_run_id, p_table, p_all_columns)` выводит сравнение выбранного запуска с предыдущим запуском по той же схеме

`audit.report_latest(p_schema, p_table, p_all_columns)` берёт последний запуск по схеме

Столбцы отчёта:
- `current_*` - значения текущего запуска
- `previous_*` - значения предыдущего запуска
- `last_*` - последнее известное состояние поля, используется при `p_all_columns = true` для удалённых полей
- `in_current`, `in_previous` - было ли поле в текущем и предыдущем запуске

При удалении поля `current_*` = NULL, при добавлении `previous_*` = NULL, что соответствует требованию показывать все столбцы обоих запусков

<img width="660" height="833" alt="image" src="https://github.com/user-attachments/assets/f592c8b7-712f-4a65-bfe2-80f5b6db9004" />

<img width="731" height="829" alt="image" src="https://github.com/user-attachments/assets/e0e93161-c443-4a0e-80b7-e2300e853228" />

<img width="629" height="822" alt="image" src="https://github.com/user-attachments/assets/bb1fdeef-b68a-45f5-9a0b-5fdaab97c1fc" />

<img width="698" height="827" alt="image" src="https://github.com/user-attachments/assets/14dbf49e-17b7-4dd8-bf9d-235dfd63c6fd" />

<img width="403" height="289" alt="image" src="https://github.com/user-attachments/assets/5af036de-5b3c-48ee-b005-d0ee3620d9bf" />

## Тестирование

### Первый запуск аудита

Выполнен `CALL audit.run_audit('edu')` и выведен отчёт `audit.report_latest('edu', NULL, true)`

В отчёте все 8 таблиц схемы `edu`, включая пустые `payments` и `registrations` с нулевыми счётчиками

<img width="453" height="89" alt="image" src="https://github.com/user-attachments/assets/c2a82a36-b826-404d-8177-c474fbd8c679" />

<img width="1561" height="769" alt="image" src="https://github.com/user-attachments/assets/5c14b0f3-75eb-4dc8-99d8-50f0a0113492" />

<img width="1559" height="355" alt="image" src="https://github.com/user-attachments/assets/71426f99-f1cb-4786-9da7-1cc00a45e004" />

<img width="1618" height="769" alt="image" src="https://github.com/user-attachments/assets/e4f2afd7-c452-4c49-b4d4-9d6e6388d989" />

<img width="1621" height="348" alt="image" src="https://github.com/user-attachments/assets/2ce8ce34-6793-431f-b6b8-2c0f79b09ad6" />

<img width="241" height="767" alt="image" src="https://github.com/user-attachments/assets/9064b3ef-a694-411b-80c9-e7ae6ddf9562" />

<img width="242" height="351" alt="image" src="https://github.com/user-attachments/assets/e805878f-6d47-4569-89d6-f96da6fab400" />

### Сравнение с предыдущим запуском

Добавлено поле `note` и удалено поле `address` в `edu.teachers`, затем выполнен повторный запуск

В отчёте по `teachers`:
- `note` добавлено, `previous_*` = NULL
- `address` удалено, `current_*` = NULL, `previous_*` и `last_*` заполнены

<img width="488" height="142" alt="image" src="https://github.com/user-attachments/assets/786160bc-0b03-4a0c-9fbb-aece2e8be1fe" />

<img width="1508" height="188" alt="image" src="https://github.com/user-attachments/assets/62ee351b-ec59-4a46-a6d0-16390b6dea9a" />

<img width="1613" height="193" alt="image" src="https://github.com/user-attachments/assets/339f9405-749d-450f-81d8-318fb2dab46c" />

<img width="240" height="193" alt="image" src="https://github.com/user-attachments/assets/4eb5a660-5841-432e-897b-d75ac6215993" />

### Настройка по одной таблице

Выполнен `CALL audit.run_audit('edu', 'teacher_subjects')` и отчёт `audit.report_latest('edu', 'teacher_subjects', true)`

В отчёте только таблица `teacher_subjects`

<img width="563" height="87" alt="image" src="https://github.com/user-attachments/assets/23e52e8c-c3fa-47bd-8e9d-e3fa302bb327" />

<img width="1513" height="112" alt="image" src="https://github.com/user-attachments/assets/6ed4bae8-a3bb-4948-9e7f-398fc0e6c1a5" />

<img width="1579" height="111" alt="image" src="https://github.com/user-attachments/assets/7eab8720-f46f-41ce-a402-e11fa47436ca" />

<img width="241" height="117" alt="image" src="https://github.com/user-attachments/assets/cf704161-2598-4929-8c56-ff930a62ed8d" />

### Показ всех существовавших полей

Отчёт `audit.report_latest('edu', 'teachers', true)` показывает удалённое поле `address` с последним состоянием в `last_*`

<img width="477" height="48" alt="image" src="https://github.com/user-attachments/assets/dc00f7a3-be28-43b8-a675-d8018591de40" />

<img width="1499" height="190" alt="image" src="https://github.com/user-attachments/assets/e61f1523-5ac8-4bcb-bcf3-7822cff014b0" />

<img width="1611" height="188" alt="image" src="https://github.com/user-attachments/assets/eb6639da-10c1-4e9d-b269-f68a8e38a17e" />

<img width="240" height="188" alt="image" src="https://github.com/user-attachments/assets/0bab805b-7be1-4bc1-9e4c-84623ea1d788" />
