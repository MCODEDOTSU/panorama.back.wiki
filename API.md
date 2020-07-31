# API

## Аутентификация

*Аутентификация пользователя в системе [NOAUTH]*

**METHOD**: POST

**NAME**: api/login

**QUERY PARAMETERS**:

- email [Адрес электронной почты] *
- password [Пароль] *

**RESPONSES**:
`{`
`access_token: string,`
`token_type: string,`
`expires_at: datetime,`
`role: string`
`}`