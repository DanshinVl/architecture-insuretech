# Task5. Проектирование GraphQL API

## Цель

REST API `client-info` предоставляет отдельные ресурсы:

- `GET /clients/{id}` — информация о клиенте;
- `GET /clients/{id}/documents` — документы клиента;
- `GET /clients/{id}/relatives` — родственники клиента.

В сценариях продажи и обслуживания потребителю часто нужны разные комбинации этих данных. GraphQL позволяет запросить их одним обращением и выбрать только нужные поля.

## Схема

Основной артефакт задания — `client-info.graphql`.

Сущности:

- `Client` — клиент: `id`, `name`, `age`;
- `Document` — документ: `id`, `type`, `number`, `issueDate`, `expiryDate`;
- `Relative` — родственник: `id`, `relationType`, `name`, `age`.

Запросы:

- `client(id: ID!): Client` — покрывает `GET /clients/{id}` и позволяет вложенно получить документы и родственников;
- `clientDocuments(clientId: ID!): [Document!]!` — покрывает `GET /clients/{id}/documents`;
- `clientRelatives(clientId: ID!): [Relative!]!` — покрывает `GET /clients/{id}/relatives`.

## Примеры запросов

Получить только имя и возраст клиента:

```graphql
query ClientBaseInfo($id: ID!) {
  client(id: $id) {
    id
    name
    age
  }
}
```

Получить клиента с документами, без родственников:

```graphql
query ClientWithDocuments($id: ID!) {
  client(id: $id) {
    id
    name
    documents {
      type
      number
      expiryDate
    }
  }
}
```

Получить все данные, которые раньше потребовали бы три REST-запроса:

```graphql
query ClientFullCard($id: ID!) {
  client(id: $id) {
    id
    name
    age
    documents {
      id
      type
      number
      issueDate
      expiryDate
    }
    relatives {
      id
      relationType
      name
      age
    }
  }
}
```

## Как GraphQL помогает

GraphQL убирает необходимость выполнять несколько REST-запросов для одной карточки клиента. Веб-приложение и `core-app` могут получать ровно тот набор полей, который нужен конкретному экрану или бизнес-сценарию. Это снижает RPS на `client-info`, уменьшает объем лишних данных в ответах и упрощает развитие API без добавления большого числа специализированных REST-эндпоинтов.
