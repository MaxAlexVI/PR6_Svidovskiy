# Практичеcкое занятие 6. Использование ORM (GORM). Модели, миграции и связи между таблицами.
# Свидовский М.А ЭФМО-01-25  
## Зачем ORM и чем помог GORM
ORM позволяет удобно взаимодействовать с таблицами БД (PostgreSQL, MySQL, SQLite), ускоряет процесс разработки (касается шаблонного SQL).
ORM (GORM) позволяет из кода "терминов структур и методов" создавать SQL-запросы. 
GORM является самым быстрым ORM для GO, поэтому его выбор обоснован. 
GORM позволяет в нашем коде упростить написание SQL запросов + позволяет автоматически создавать таблицы (AutoMigrate) + позволяет реализовывать связи 1:1, 1:N, M:N 


## Создание пользователя

<img width="1493" height="654" alt="image" src="https://github.com/user-attachments/assets/ed0b91a1-b40d-404f-8af7-3f5e47c3503f" />

## Создание заметки
<img width="1504" height="885" alt="image" src="https://github.com/user-attachments/assets/1d475d2a-0dc4-45a0-9d1d-9c6c1a4fb4c6" />

## Получение заметки (с автором и тегами)

<img width="1496" height="809" alt="image" src="https://github.com/user-attachments/assets/23de0b3b-9aaa-4c12-bffc-636fb05cfc29" />
