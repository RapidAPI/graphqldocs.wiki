---
title: 'Update Spotlight'
description: ''
updated: '2022-03-13T01:06:49.697Z'
group: 'Spotlights'
breadcrumb: ['Spotlights']
author: 'philip-FgE5m6oxT'
---

### Update Spotlight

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
  "id": 1292,
  "APIId": "API_d265b573-00bc-4104-83cf-0688a98e7a84",
  "title": "Sample Title"
}
```

</details>

<details>
<summary>GraphQL: Mutation</summary>

```graphql
mutation UpdateSpotlight(
  $id: ID!
  $APIId: ID!
  $description: String
  $published: Boolean
  $spotlightURL: String
  $title: String
  $spotlightType: SpotlightType
  $spotlightWeight: Int
  $file: Upload
) {
  updateSpotlight(
    spotlight: {
      id: $id
      APIId: $APIId
      description: $description
      published: $published
      spotlightURL: $spotlightURL
      title: $title
      type: $spotlightType
      weight: $spotlightWeight
      file: $file
    }
  ) {
    id
  }
}
```

</details>
