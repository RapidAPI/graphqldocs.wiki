---
title: 'Update Category'
description: ''
updated: '2022-03-13T01:11:54.938Z'
group: 'Categories'
breadcrumb: ['Categories']
author: 'RapidAPI'
---

### update Category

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
  "category": {
    "id": "category_4bf01af8-79c4-4903-82cc-62e99440ffd0",
    "weight": 3,
    "information": [
      {
        "language": "EN_US",
        "name": "en-daniel-test",
        "shortDescription": "upd",
        "longDescription": "upd"
      },
      {
        "language": "FR_FR",
        "name": "en-daniel-test-fr",
        "shortDescription": "upd-fr",
        "longDescription": "update-fr"
      }
    ]
  }
}
```

</details>

<details>
<summary>GraphQL: Mutation</summary>

```graphql
mutation updateCategory($category: CategoryUpdateInput!) {
  updateCategory(category: $category) {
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
}
```

</details>
