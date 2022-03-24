---
title: 'Get Tutorials'
description: ''
updated: '2022-03-13T01:06:37.244Z'
group: 'Tutorials'
breadcrumb: ['Tutorials']
author: 'RapidAPI'
---

### Get Tutorials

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
  "APIId": "API_d265b573-00bc-4104-83cf-0688a98e7a84",
  "versionId": "API Version_de9842d6-4d7e-4222-b3dc-de5eb4ffe5b8"
}
```

</details>

<details>
<summary>GraphQL: Query</summary>

```graphql
query tutorials($APIId: ID!, $versionId: ID!) {
  tutorials(where: { APIId: $APIId, API Version: $versionId }) {
    nodes {
      id
      slugifiedName
      published
      title
      content
      thumbnailURL
      publishedDate
      readTime
    }
  }
}
```

</details>
