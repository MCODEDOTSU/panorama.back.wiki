# API: Пользователи

Для всех запросов, не отмеченных как **NOAUTH**, необходимо добавить в заголовок **Authorization**:

    "Bearer {TOKEN}"

**TOKEN** получается на этапе аутентификации в системе

## Получить список всех пользователей контрагента

**METHOD**: GET

**NAME**: api/user/**CONTRACTOR_ID**

**QUERY PARAMETERS:**

* email * [Адрес электронной почты]
* post [Должность]
* photo [Пусть к изображению]
* role * [Роль]
* password * [Пароль]
* contractor_id * [ИД контрагента]
* person_id [ИД физического лица]

**RESPONSES**:

    {
        name: string,
        email: string,
        post: string | null,
        photo: string | null,
        contractor_id: integer,
        updated_at: datetime | null,
        created_at: datetime | null,
        id: integer
    }