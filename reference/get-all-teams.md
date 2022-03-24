---
title: 'Get All Teams'
description: ''
updated: '2022-03-13T01:09:37.850Z'
group: 'Teams'
breadcrumb: ['Teams']
author: 'RapidAPI'
---

### Get All Teams

By 'orgId' or by 'slugifiedName'

Note: Current example is searching by orgId that exists only on Staging and using specific RAPID_KEY_HEADER

#### Request

<details>
<summary>Request Headers</summary>

```text
X-RapidAPI-Key:  4bc81dca6cmsh41f2427fad10771p1b0f97jsn93b8b6406109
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
    "orgId": 3799828
  }
}
```

</details>

<details>
<summary>GraphQL: Query</summary>

```graphql
query ($where: TeamWhereInput!) {
  teams(where: $where) {
    name
    slugifiedName
    id
  }
}
```

</details>
