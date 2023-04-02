# [1. Преимущества Django](https://habr.com/ru/post/473042/)

* Полноценный фреймворк всё-в-одном (есть много инструментов и ресурсов, доступных с "коробки"; в базовом приложении уже есть админ-панель, обработка пользователей, Django-ORM для БД)
* Обширное комьюнити (YouTube,  DropBox, Instagram)
* Шикарная документация
* Широкая востребованность Django
* Легкость настройки и установки

# [2. История Django](https://zavod-it.ru/blog/useful/history-of-django-framework/)

Создан в 2003г Адрианом Головатым и Саймоном Уллисоном, опубликован в 2005г. под лицензией BSD.

Текущая версия Django 2.2 вышла 07.2019 и будет поддерживаться до 08.2022

Нужно стараться **максимально не дублировать код и в целом придерживаться принципов Python**:

**`$ python`**

**`>>> import  this`**

> _****The Zen of Python, by Tim Peters****_

> _****Beautiful is better than ugly.****_

> _****Explicit is better than implicit.****_

> _****Simple is better than complex.****_

> _****Complex is better than complicated.****_

> _****Flat is better than nested.****_

> _****Sparse is better than dense.****_

> _****Readability counts.****_

> _****Special cases aren't special enough to break the rules.****_

> _****Although practicality beats purity.****_

> _****Errors should never pass silently.****_

> _****Unless explicitly silenced.****_

> _****In the face of ambiguity, refuse the temptation to guess.****_

> _****There should be one-- and preferably only one --obvious way to do it.****_

> _****Although that way may not be obvious at first unless you're Dutch.****_

> _****Now is better than never.****_

> _****Although never is often better than *right* now.****_

> _****If the implementation is hard to explain, it's a bad idea.****_

> _****If the implementation is easy to explain, it may be a good idea.****_

> _****Namespaces are one honking great idea -- let's do more of those!****_

# [ 3. Что такое MVC](https://ru.hexlet.io/blog/posts/chto-takoe-mvc-rasskazyvaem-prostymi-slovami)

**MVC** - Model-View-Controller - паттерн программирования

**User (uses) -> Controllers (manipulates) -> Model (updates) -> View (sees) -> User**

> Model - реагирует  на команды от контроллера

> View - представление для пользователя

> Controller - управляет данными

![MVC](https://hsto.org/storage2/3c9/08c/28b/3c908c28b274e91c7043e3047465288c.png)
[Django MTV](https://towardsdatascience.com/working-structure-of-django-mtv-architecture-a741c8c64082) – Django реализация MVC паттерна Model-Template-Controller


**Model <- данные:  сохраняет, фильтрует, обновляет... -> Model**

**View <- представление: то, что видит пользователь -> Template**

**Controller <- взаимодействие: обрабатывает -> View**

Пример: пользователь вводит юзернэйм и пароль -> данные отправляются контроллеру -> контроллер решает, что их нужно обновить -> отправляет запрос в Model ->  Model записывает -> отправляет обновление во View -> View отправляет пользователю
![MTV](data:image/png;base64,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)
# 4. Подготовка окружения и установка Django

Чтобы проект был изолированным от других Django-проектов, нужно использовать виртуальное окружение:

Для установки виртуального окружения запустить команду **`pip install virtualenv`**

Для создания виртуального окружения запустить в нужной папке **`virtualenv ENV`**

После активации все настройки действуют только в окружении

Активировать созданное виртуальное окружение: для этого **вызвать скрипт `activate`** из папки Scripts для виндовс или из папки bin на unix

Для установки Django нужно запустить команду **`pip install Django`**

Для проверки версии `pip list`

Django project (проект) – это набор настроек и приложений для конкретного веб-сайта


***

> 1. Установка Python с официального сайта

> https://www.python.org/downloads/

> 2. Создание виртуального окружения и его активация

>  pip install virtualenv

>  virtualenv ENV

> (Windows) ENV\Scripts\activate

> (unix) ENV\bin\activate

> 3. Установка Django: pip install Django

***






# 5. Пример создания проекта

Django app (приложение) – это веб-приложение, которое делает что-то конкретное. Один Django-проект может содержать много Django-приложений. Одно Django-приложение может быть в разных Django-проектах.

Для создания нового Django-проекта необходимо выполнить команду в консоли:

**`django-admin startproject <имя проекта>`**

_Django-проект состоит из основных управляемых файлов: manage.py, urls.py (все линки и урлы), settings.py, wsgi.py (для теплая приложения)_

**ЗАПУСК ТЕСТОВОГО СЕРВЕРА:**

**`python manage.py runserver`**

Параметры запуска python manage.py runserver [IP][PORT]. По умолчанию 0:8000

**http://127.0.0.1:8000/** - ссылка в браузере на главную страницу приложения по умолчанию. **http://localhost:8000/** - работает аналогично

**Для создания нового Django-приложения** необходимо выполнить команду в консоли:

`**python manage.py startapp <имя приложения>**`

_Django-приложение состоит из основных управляемых файлов: models.py (структура БД в виде классов), views.py (обрабатывает все запросы и отправляет ответы), urls.py_

Для подключения модуля необходимо в файле настроек Django-проекта (settings.py) в массиве INSTALLED_APPS добавить название Django- приложения.

**Один проект может содержать много приложений. Одно приложение может быть в разных проектах**

# 6. manage.py

* Работает также как django-admin, но при этом также:
* Добавляет создаваемые проекты в sys.path
* Настраивает переменную окружения DJANGO_SETTINGS_MODULE для использования settings.py файла приложения

Для того, чтобы запустить приложение, нужно выполнить команду: `python manage.py runserver`

Для вывода простейшей HTML-страницы нужно изменить файлы urls.py в папках Django-проекта и приложения, а также файл Django-views.py в папке приложения

Запуск тестового сервера

`python manage.py runserver`

Параметры запуска:

python manage.py runserver [IP]:[PORT] python manage.py runserver 0:8000

0 – это сокращение для 0.0.0.0

# 7. Создание Django приложения

`python manage.py startapp lesson1`

**Редактирование lesson1/views.py**

`from django.http import HttpResponse`

`def index(request):`

`return HttpResponse("Hello, world!")`

**Создание lesson1/urls.py**

`from django.urls import path from . import views`

`urlpatterns = [`

`path('', views.index, name='index'),`

`]`

**Редактирование djangoLearning/urls.py**

`from django.contrib import admin from django.urls import include, path`

`urlpatterns = [`

`path(‘lesson_1/', include(‘lesson_1.urls')), path('admin/', admin.site.urls),`

`]`

**Открыть ссылку http://localhost:8000/lesson_1/**

