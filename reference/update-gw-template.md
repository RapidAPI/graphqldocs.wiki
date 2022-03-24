---
title: 'Update GW Template'
description: ''
updated: '2022-03-13T01:11:16.955Z'
group: 'API Gateways'
breadcrumb: ['API Gateways', 'Templates']
author: 'philip-FgE5m6oxT'
---

### Update GW Template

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
  "update": {
    "id": 233,
    "name": "updatedName",
    "description": "updatedDesc",
    "urlPattern": "updatedPattern",
    "headers": [
      {
        "id": 296,
        "paramName": "updatedName",
        "paramValue": "updatedValue",
        "paramDescription": "updatedDescription"
      }
    ]
  }
}
```

</details>

<details>
<summary>GraphQL: Mutation</summary>

```graphql
mutation updateGatewayTemplate($update: GatewayTemplateUpdateInput!) {
  updateGatewayTemplate(updateDto: $update) {
    id
    name
    description
    urlPattern
    status
    isCanBeDeleted
    createdAt
    updatedAt
    templateParams {
      id
      codeTemplateId
      paramName
      paramValue
      paramDescription
      status
      createdAt
      updatedAt
    }
  }
}
```

</details>
