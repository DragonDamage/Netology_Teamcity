# Netology_Teamcity


## Подготовка к выполнению
1-4. В Yandex Cloud создал новые инстансы на основе образов jetbrains/teamcity-server и jetbrains/teamcity-agent, выполнил первоначальную настройку, авторизовал агент:

<img width="1233" height="283" alt="image" src="https://github.com/user-attachments/assets/273c589e-fa42-42b9-b0da-538d18e73da6" />

<img width="886" height="373" alt="image" src="https://github.com/user-attachments/assets/728dddaf-fdf3-4ddf-80cb-62f2863dd2f0" />

5. fork репозитория: https://github.com/DragonDamage/example-teamcity

6. Создал VM для Nexus и запустил playbook:

<img width="1279" height="403" alt="image" src="https://github.com/user-attachments/assets/934c70df-af08-4641-9ab5-3cd8281d2939" />


## Основная часть

1. Новый проект на основе fork

<img width="757" height="195" alt="image" src="https://github.com/user-attachments/assets/9b89e842-da23-4f42-8f0f-5b9e5c81cf5f" />
<img width="750" height="148" alt="image" src="https://github.com/user-attachments/assets/fc670f0e-9ce7-4c38-a815-23c198bad01c" />

2. Выполнил autodetect конфигурации, тип проекта определил как Maven

<img width="665" height="209" alt="image" src="https://github.com/user-attachments/assets/4fdea7ca-fff9-4abf-bdc3-c3ccfc5ab9cc" />

3. Запустил сборку, выполнена успешно

<img width="1131" height="450" alt="image" src="https://github.com/user-attachments/assets/21ac48d3-66b9-4ace-9b5e-0acedc569784" />

4. Поменял условия сборки: если сборка по ветке `master`, то должен происходить `mvn clean deploy`, иначе `mvn clean test`

<img width="1575" height="529" alt="image" src="https://github.com/user-attachments/assets/d44fcbcf-d67f-4fab-ac6f-a02c972cb27d" />

5. Загрузил `settings.xml` в набор конфигураций maven в teamcity, предварительно записав туда креды для подключения к Nexus

<img width="1576" height="297" alt="image" src="https://github.com/user-attachments/assets/f17b2d34-9715-42e1-8607-9138515b6ea8" />

6. В `pom.xml` репозитория изменил начальную версию и адрес nexus, запушил изменения

7. Запустил сборку, завершилась успешно и артефакт появился в Nexus

<img width="591" height="410" alt="image" src="https://github.com/user-attachments/assets/db998078-259e-4180-8807-1ccd992287e6" />

8. Мигрировал `build configuration` в репозиторий

<img width="1269" height="815" alt="image" src="https://github.com/user-attachments/assets/3e96078d-53fd-4be2-b7d0-3988e45d0b4a" />

9. Создал отдельную ветку `feature/add_reply` в репозитории

10. Добавил новый метод для класса Welcomer с репликой, содержащей слово `hunter`

<img width="644" height="372" alt="image" src="https://github.com/user-attachments/assets/25e05343-3bf7-4899-a7b5-4abed8368f2e" />

11. Добавил тест для нового метода на поиск слова `hunter` в новой реплике

<img width="547" height="60" alt="image" src="https://github.com/user-attachments/assets/6c60245f-eace-4c8a-8e0f-419f075bf302" />

12. Сделал push всех изменений в новую ветку репозитория

13. Сборка запустилась, тесты прошли успешно

<img width="999" height="427" alt="image" src="https://github.com/user-attachments/assets/2de68115-4d2f-414e-9eb7-1f4d2d21a1ef" />

14. Внес изменения из произвольной ветки `feature/add_reply` в `master` через `Merge`

15. Был собранный артефакт в сборке по ветке `master`, поэтому сборка не прошла

Внёс изменение версии артефакта в `pom.xml`

16. Конфигурация настроена на сборку jar

17. Сборка завершилась успешно, артефакты собраны и опубликованы

<img width="1301" height="354" alt="image" src="https://github.com/user-attachments/assets/1acad2ec-b01d-44e2-beff-d03c41824d15" />

<img width="591" height="382" alt="image" src="https://github.com/user-attachments/assets/ab7dc86f-5dd4-4613-a0a7-d0f0a3b3ef73" />

18. Проверил, что конфигурация в репозитории содержит все настройки конфигурации из teamcity

<img width="1298" height="391" alt="image" src="https://github.com/user-attachments/assets/85f09b7a-6cd9-43f7-b3f5-f9ef44f32dc5" />


19. Ссылка на репозиторий: https://github.com/DragonDamage/example-teamcity
































