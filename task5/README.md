# GraphQL Schema - Сервис управления клиентскими данными

## Обзор

GraphQL схема для сервиса `client-info`, разработанная на основе REST API контракта.

## Соответствие REST API

| REST Endpoint | GraphQL Query |
|---------------|---------------|
| `GET /clients/{id}` | `client(id: ID!)` |
| `GET /clients/{id}/documents` | `clientDocuments(clientId: ID!)` или вложенное поле `documents` |
| `GET /clients/{id}/relatives` | `clientRelatives(clientId: ID!)` или вложенное поле `relatives` |

## Типы данных

### Client

Основная сущность клиента с вложенными связями.

**Поля:**
- `id: ID!` - Уникальный идентификатор клиента
- `name: String!` - Полное имя клиента
- `age: Int!` - Возраст клиента
- `documents: [Document!]!` - Список документов клиента
- `relatives: [Relative!]!` - Список родственников клиента

### Document

Документ клиента (паспорт, водительское удостоверение и т.д.).

**Поля:**
- `id: ID!` - Уникальный идентификатор документа
- `type: String!` - Тип документа
- `number: String!` - Номер документа
- `issueDate: String!` - Дата выдачи документа в формате ISO 8601
- `expiryDate: String!` - Дата окончания срока действия документа в формате ISO 8601

### Relative

Информация о родственнике клиента.

**Поля:**
- `id: ID!` - Уникальный идентификатор родственника
- `relationType: String!` - Тип родства
- `name: String!` - Полное имя родственника
- `age: Int!` - Возраст родственника

## Запросы (Query)

### client(id: ID!): Client

Получить информацию о клиенте по ID.

**Примеры:**

Только базовая информация:
```graphql
query {
  client(id: "123") {
    id
    name
    age
  }
}
```

Клиент с документами:
```graphql
query {
  client(id: "123") {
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

Полная информация:
```graphql
query {
  client(id: "123") {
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
      name
      relationType
      age
    }
  }
}
```

### clientDocuments(clientId: ID!): [Document!]!

Получить документы клиента по ID клиента.

**Пример:**
```graphql
query {
  clientDocuments(clientId: "123") {
    type
    number
    expiryDate
  }
}
```

### clientRelatives(clientId: ID!): [Relative!]!

Получить родственников клиента по ID клиента.

**Пример:**
```graphql
query {
  clientRelatives(clientId: "123") {
    name
    relationType
  }
}
```

## Примеры использования

### Сценарий 1: Отображение списка клиентов

Запрос только необходимых полей:
```graphql
query {
  client(id: "123") {
    id
    name
  }
}
```

### Сценарий 2: Проверка документов

Получение клиента и его документов в одном запросе:
```graphql
query {
  client(id: "123") {
    name
    documents {
      type
      expiryDate
    }
  }
}
```

### Сценарий 3: Полная карточка клиента

Получение всей информации о клиенте в одном запросе:
```graphql
query {
  client(id: "123") {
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
      name
      relationType
      age
    }
  }
}
```

### Сценарий 4: Только документы

Если информация о клиенте не нужна:
```graphql
query {
  clientDocuments(clientId: "123") {
    type
    number
  }
}
```
