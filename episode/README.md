# GraphQL Character Queries

This project contains GraphQL queries to fetch specific character details by ID from the [Rick and Morty GraphQL API](https://rickandmortyapi.com/graphql).

## Files

Each query retrieves:

- `id`
- `name`
- `status`
- `species`
- `type`
- `gender`

### Example

```graphql
query {
  character(id: 1) {
    id
    name
    status
    species
    type
    gender
  }
}
```
