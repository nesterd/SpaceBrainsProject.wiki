# Desktop. Интерфейс Администратора

Ниже представлен внешний вид интерфейса приложения.

## I. Авторизация.

### Вход в приложение.
- Основное окно авторизации

![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/auth/mainLoginForm.png)
- Если пользователь не найден 

![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/auth/wrongLogin.png)
- Если указан неверный пароль 

![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/auth/wrongPassword.png)
- Если пользователь не является Администратором 

![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/auth/userIsNotAdmin.png)
- Если по какой-то причине на один из запросов веб-сервис вернул ответ о некорректной сессии 

![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/auth/invalidSession.png)

### Смена пароля.

- Основная форма (пользователь авторизован)

![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/auth/pswd/pswdChange.png)

- Основная форма (пользователь не авторизован)

![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/auth/pswd/pswdChangeNotAuthorized.png)
- Не указан текущий пароль

![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/auth/pswd/pswdChangeNoOldPswd.png)
- Не указан новый пароль

![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/auth/pswd/pswdChangeNoNewPswd.png)

- Введенные пароли не совпадают (новый пароль и повтор)

![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/auth/pswd/pswdChangeNotMatching.png)

### Восстановление пароля.

![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/auth/restorePassword.png)
## II. Общие формы для основных справочников.

- Меню приложения

![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/auth/menu.png)
- Добавление записи

![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/keywords/keywordsCreate.png)
- Изменение записи

![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/keywords/keywordsEdit.png)
- Удаление записи

![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/keywords/keywordsDelete.png)

## III. Справочники.

### Сайты
![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/sites/sitesMain.png)
### Личности
![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/persons/personsMain.png)
### Ключевые слова
![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/keywords/keywordsMain.png)
### Пользователи (Админстраторы, если авторизованный пользователь SUPER_ADMIN)
- Общий вид справочника

![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/users/users.png)
- Форма добавления

![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/users/add_new_user.png)
- Вывод сообщений об ошибках

![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/users/no_name.png)
![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/users/no_login.png)
![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/users/no_email.png)
![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/users/wrong_email_format.png)
![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/users/no_pswd.png)
- Редактирование существующего пользователя

![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/users/edit_user.png)
### Статистика краулера
![](https://github.com/nesterd/SpaceBrainsProject/blob/master/DesktopAdmin/GUI-docs/crawlerStats/crawler_stats.png)