---
title: 'Update transformations'
description: ''
updated: '2022-03-13T01:09:58.442Z'
group: 'Transformation'
breadcrumb: ['Transformation']
author: 'philip-FgE5m6oxT'
---

### update transformations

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
  "transformations": [
    {
      " id": "ID!",
      "API VersionId": "ID",
      "transformationType": "TransformationType!",
      "condition": "TransformationConditionType",
      "targetPath": "String",
      "targetMethod": "TransformationMethodType",
      "from": "String",
      "target": "String",
      "value": "String",
      "valueType": "TransformationValueType",
      "plans": "[ID!]!",
      "endpoints": "[ID!]!"
    }
  ]
}
```

</details>

<details>
<summary>GraphQL: Mutation</summary>

```graphql
mutation updateTransformations(
  $transformations: [TransformationUpdateInput!]!
) {
  updateTransformations(transformations: $transformations) {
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
}
```

</details>
