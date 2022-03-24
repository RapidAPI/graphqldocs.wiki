---
title: 'Get transformations'
description: ''
updated: '2022-03-13T01:09:52.091Z'
group: 'Transformation'
breadcrumb: ['Transformation']
author: 'RapidAPI'
---

### get transformations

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
    "API VersionId": "API Version_1e2baf24-80a5-4172-8755-3898c791e3a8",
    "": ""
  },
  "orderBy": {
    "fields": {
      "fieldName": "CREATED_AT",
      "by": "DESC"
    }
  },
  "pagination": {}
}
```

</details>

<details>
<summary>GraphQL: Query</summary>

```graphql
query transformations(
  $where: TransformationWhereInput
  $orderBy: TransformationOrderByInput
  $pagination: PaginationInput
) {
  transformations(where: $where, orderBy: $orderBy, pagination: $pagination) {
    nodes {
      id
      API
      VersionId
      action
      transformationType
      condition
      from
      target
      targetPath
      targetMethod
      value
      valueType
      plans
      endpoints
      createdAt
      updatedAt
      deletedAt
      status
    }
    edges {
      node {
        id
        API
        VersionId
        action
        transformationType
        condition
        from
        target
        targetPath
        targetMethod
        value
        valueType
        plans
        endpoints
        createdAt
        updatedAt
        deletedAt
        status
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

#### Response

<details>
<summary>Response Headers</summary>

```text
Request URL: https://rAPIdAPI-graphqlAPI.p.rAPIdAPI.xyz/
Status Code:

```

</details>
