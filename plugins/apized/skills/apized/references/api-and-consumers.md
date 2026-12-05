# Apized Api And Consumers

## REST Query Features

Generated endpoints support response field selection through `?fields=`. The generated LIST route additionally supports `page`, `pageSize`, `search`, and `sort`; those collection-query parameters are not generated for GET, CREATE, UPDATE, or DELETE.

| Feature | Syntax | Example |
|---|---|---|
| Field filtering | `?fields=f1,f2` | `?fields=name` |
| Model drilling | `?fields=f1,rel.f2` | `?fields=name,employees.name` |
| Partial update | `PUT /{id}` + partial request body | `PUT /products/{id}` with `{ "name": "New name" }` |
| Search | `?search=field<op>value` | `?search=name=Org%20A` |
| Nested search | `?search=rel.field<op>value` | `?search=employee.name~=Sen` |
| Pagination | `?page=1&pageSize=50` | page is 1-based; default pageSize is 50, capped by `maxPageSize` on `@Apized` |
| Sorting | `?sort=field>,other<` | `>` = ASC, `<` = DESC; comma-separated; default ASC if no suffix |

**PostgreSQL metadata search safety:** The [2.0.6 Micronaut source](https://github.com/apized/apized/blob/2.0.6/micronaut/micronaut-core/src/main/java/org/apized/micronaut/server/mvc/RepositoryHelper.java) concatenates the metadata search value into SQL in `postgresMetadataQuery`, rather than binding it as a parameter. Treat untrusted metadata search as potentially SQL-injectable; inspect the actual resolved artifact and query path, and preserve existing restrictions until a safe parameterized implementation and adversarial tests are verified. Do not infer that ordinary search is safe merely because this specific issue concerns metadata.

Search operators for `?search=`: `=` (eq), `!=` (ne), `~=` (like/contains), `>` (gt), `>=` (gte), `<` (lt), `<=` (lte), `<>` (in — e.g. `status<>ACTIVE,PENDING`), `<!>` (nin — e.g. `status<!>DRAFT,CANCELLED`). Multiple search terms are comma-separated.

Model drilling and response field selection apply to generated responses, including GET and PUT. For updates, the JSON body—not `?fields=`—determines the fields considered changed.

LIST responses return a `Page<T>`:

```json
{
  "content": [...],
  "page": 1,
  "pageSize": 50,
  "totalPages": 5,
  "total": 98
}
```

## Linked Models

Before adding a controller for relationship reads or writes, use the generated model endpoints:

- **Fetch dynamically:** request linked fields with model drilling, for example `GET /orders/{id}?fields=id,customer.name,items.product.name`. Apized resolves the requested relationship path and returns it inline; federated links are fetched from the owning service when requested as nested fields.
- **Mutate through the root model:** send `PUT /{id}` with relationship fields in the JSON body. Apized derives touched fields from the body, reconciles applicable associations, and can recursively create/update touched nested non-federated models. `?fields=` controls the serialized response shape; it does not select body fields for mutation. Generated CRUD also applies validation, root-model permission checks, audit/events, optimistic locking, and behaviors.
- **Choose the aggregate boundary deliberately:** use the linked model's generated endpoint when it is the clearer independent resource operation, when the root relationship is not part of the requested mutation shape, or when cascading the aggregate update is not intended. Do not promise arbitrary cross-aggregate mutation.
- **Federation is read-only from this API:** model drilling can enrich a federated field on a read, but local generated relationship mutation does not forward updates to the remote service. Mutate federated resources through their owning service/API.

Create a custom controller only when the operation cannot be expressed as generated CRUD, model drilling, or a service/repository extension.

## Frontend Consumers

When building a frontend against an Apized backend, consume the generated API before requesting a bespoke endpoint:

- **Lists and detail:** use generated `GET` endpoints with `page`, `pageSize`, `search`, `sort`, and `fields`; render list data from `Page.content` and use `total`, `totalPages`, and `page` for pagination.
- **Read shape:** request only the fields a screen needs and drill into relationships in the same request (for example, `?fields=id,name,customer.name`) to avoid client-side fan-out. With a `fields` selection, omitted fields were not requested; without one, generated model responses include their normal serializable fields, subject to access annotations.
- **Mutations:** use generated `POST`, `PUT`, and `DELETE` for enabled operations. For a partial update, send only the changed properties in the body; use `?fields=` only when a restricted or drilled response is needed. Include the model `version` returned by the API when protecting against conflicting edits; surface validation and authorization failures rather than assuming the UI is the authority.
- **Relationships:** include a normal, non-federated relationship in the root `PUT` body to reconcile links and, where supported by the mapping, create or update nested related models. Use the related model endpoint when it is an independent domain operation or should not cascade from the root. Mutate federated resources through their owning API. Do not add a backend-for-frontend route solely to expand or mutate a normal Apized relationship.
- **Access:** send the authenticated bearer token (or configured cookie), treat unauthorized/forbidden responses as authoritative, and hide or disable controls only as a UX optimization—not as the access-control boundary.

Agree a custom endpoint only for a real domain operation that generated CRUD, model drilling, search/sort, and extensions cannot express.

## Search & Sorting (programmatic)

```java
List<SearchTerm> search = List.of(
  SearchTerm.builder().field("name").op(SearchOperation.like).value("phone").build(),
  SearchTerm.builder().field("price").op(SearchOperation.gte).value(10.0).build()
);
List<SortTerm> sort = List.of(
  SortTerm.builder().field("name").direction(SortDirection.ASC).build()
);
Page<Product> results = service.list(1, 50, search, sort);
```

Search operators: `eq`, `ne`, `like`, `gt`, `gte`, `lt`, `lte`, `in`, `nin`
