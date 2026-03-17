## GraphQL Schema

```graphql
type Query {
  """
  Получить информацию о клиенте по ID
  """
  client(id: ID!): Client
  
  """
  Получить список документов клиента по ID
  """
  documents(clientId: ID!): [Document]
  
  """
  Получить информацию о родственниках клиента по ID
  """
  relatives(clientId: ID!): [Relative]
}

"""
Информация о клиенте
"""
type Client {
  id: ID!
  name: String!
  age: Int!
  """
  Документы клиента
  """
  documents: [Document]
  """
  Родственники клиента
  """
  relatives: [Relative]
}

"""
Документ клиента
"""
type Document {
  id: ID!
  type: String!
  number: String!
  issueDate: String!
  expiryDate: String!
}

"""
Родственник клиента
"""
type Relative {
  id: ID!
  relationType: String!
  name: String!
  age: Int!
}
```

## Примеры запросов

### Получение основной информации о клиенте:

```graphql
query {
  client(id: "123") {
    id
    name
    age
  }
}
```

### Получение клиента с документами:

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
    }
  }
}
```

### Получение клиента с родственниками:

```graphql
query {
  client(id: "123") {
    id
    name
    age
    relatives {
      id
      relationType
      name
      age
    }
  }
}
```

### Получение всех данных одним запросом:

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
      relationType
      name
      age
    }
  }
}
```

### Отдельные запросы для документов и родственников:

```graphql
query {
  documents(clientId: "123") {
    id
    type
    number
  }
  relatives(clientId: "123") {
    id
    name
    relationType
  }
}
```
