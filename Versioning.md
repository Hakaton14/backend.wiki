# UPDATE 0.1.2 (2023.10.25)
- изменена ER диаграмма (нотация по Мартину будет доработана позже)
- добавлено приложение Vacancy и модели к ним

![Database ER diagram (crow's foot)](https://github.com/Hakaton14/backend/assets/36377190/ced78d04-05d8-4807-8d1a-9372364347f1)

# UPDATE 0.1.1 (2023.10.24)
- создан ph1 скрипт по автоматической пересборке контейнера
- проект покрыт тестами pytest
- небольшие корректировки документации и аннотирования кода

# UPDATE 0.1.0 (2023.10.23)
- создана структура проекта
- спроектирована база данных
- реализованы Django модели баз данных для приложения user (City, Grade, HrFavorited, HrWatched, SkillCategory, Skill, User, UserStudentsFake)
- создан docker compose файл для сборки проекта (backend, postgresql, nginx)
- создан dockerfile для сборки backend
- реализована документация на базе drf_spectacular
- созданы эндпоинты для регистрации, изменения личных данных, получения и обновления JWT токенов
- создан sh скрипт по автоматической развертке сервера
- создана manage.py команда по автоимпорту названий городов (City)

![database_v1](https://github.com/Hakaton14/backend/assets/36377190/b323f69c-83ab-46ec-89ba-d28ed54d259e)