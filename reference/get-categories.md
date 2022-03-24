---
title: 'Get Categories'
description: ''
updated: '2022-03-13T01:11:48.931Z'
group: 'Categories'
breadcrumb: ['Categories']
author: 'RapidAPI'
---

### get Categories

#### Request

<details>
<summary>Request Headers</summary>

```text
X-RapidAPI-Key:  6176a4b1b7msh79f63eb622dd69cp1284cdjsn762fc4839b13
X-RapidAPI-Host:  rAPIdAPI-graphqlAPI.p.rAPIdAPI.xyz
Content-Type:  application/json; charset=utf-8
Cookie:  jwt_auth=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6Mzc5MTc0NSwibWFzaGFwZUlkIjoiNWY0NGM5YzMwOGNiMDIxMjNhODc3MWMzIiwib3JpZ2luX3NpdGUiOiJwbGF0Zm9ybS1hcGkiLCJpc05ld1VzZXIiOmZhbHNlLCJpc0F1dGhlbnRpY2F0ZWRCeVNTTyI6ZmFsc2UsImVtYWlsIjpudWxsLCJpYXQiOjE2NDcxMDQ2ODQsImV4cCI6MTY3ODY0MDY4NH0.0O6WT0z5x5CWbnDExjdca3UTWhrANZTyR3AnMS-sdyw; connect.sid=s%3AFRLLS9Tl-mDqOnaR4gsW17uQxc24CJHs.Wd2tZlhb9%2BFnZOHwsjcVQsgNJb%2F1NG6P0Ax0E3HiX8I
```

</details>

<details>
<summary>Request URL Parameters</summary>

```text
Empty URL Parameters
```

</details>

<details>
<summary>GraphQL: Variables</summary>

```json
{
  "where": {
    "language": "EN_US"
  },
  "orderBy": {
    "fields": {
      "fieldName": "NAME",
      "by": "DESC"
    }
  },
  "pagination": {
    "first": 3
  }
}
```

</details>

<details>
<summary>GraphQL: Query</summary>

```graphql
query (
  $where: CategoryWhereInput
  $orderBy: CategoryOrderByInput
  $pagination: PaginationInput
) {
  categories(where: $where, orderBy: $orderBy, pagination: $pagination) {
    nodes {
      id
      name
      slugifiedName
      status
      shortDescription
      longDescription
      thumbnail
      pageTitle
      weight
      createdAt
      updatedAt
      deletedAt
    }
    edges {
      node {
        id
      }
      cursor
    }
    pageInfo {
      hasNextPage
      hasPreviousPage
      startCursor
      endCursor
    }
  }
}
```

</details>
