---
title: 'Get All Roles'
description: ''
updated: '2022-03-13T01:07:17.220Z'
group: 'Roles'
breadcrumb: ['Roles']
author: 'RapidAPI'
---

### Get All Roles

by roleLevels

Note: Current example is querying roles by single role in an array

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
    "roleLevels": "USER_ENVIRONMENT"
  }
}
```

</details>

<details>
<summary>GraphQL: Query</summary>

```graphql
query ($where: RoleWhereInput!) {
  roles(where: $where) {
    pageInfo {
      startCursor
    }
    nodes {
      name
    }
    edges {
      node {
        name
      }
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
Status Code: HTTP/1.1 200 OK

Content-Type:  application/json; charset=utf-8
Access-Control-Allow-Origin:  *
Set-Cookie:  jwt_auth=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6Mzc5MTc0NSwibWFzaGFwZUlkIjoiNWY0NGM5YzMwOGNiMDIxMjNhODc3MWMzIiwib3JpZ2luX3NpdGUiOiJwbGF0Zm9ybS1hcGkiLCJpc05ld1VzZXIiOmZhbHNlLCJpc0F1dGhlbnRpY2F0ZWRCeVNTTyI6ZmFsc2UsImVtYWlsIjpudWxsLCJpYXQiOjE2NDYyMzQyNDksImV4cCI6MTY3Nzc3MDI0OX0.Pj92OwvZsmGeuu-l34K9FQ8G1kATBMB0Aw_p5GsAf3U; Max-Age=31536000; Path=/; Expires=Thu, 02 Mar 2023 15:17:29 GMT; HttpOnly; Secure; SameSite=Strict
Server:  RapidAPI-1.2.8
X-Download-Options:  noopen
X-Correlation-Id:  c2add382-6512-4736-92f6-30861cd84fb1
X-XSS-Protection:  1; mode=block
X-RapidAPI-Region:  AWS - us-east-1
Date:  Wed, 02 Mar 2022 15:17:30 GMT
Strict-Transport-Security:  max-age=15552000; includeSubDomains
X-RapidAPI-Version:  1.2.8
Content-Length:  538
Connection:  Close
X-Content-Type-Options:  nosniff
Etag:  W/"21a-4mYq8l/DEKZYkKt9GerCjlRw4tc"
X-DNS-Prefetch-Control:  off
X-Frame-Options:  SAMEORIGIN

```

</details>

<details>
<summary>Response Body</summary>

```json
{
  "data": {
    "roles": {
      "pageInfo": {
        "startCursor": "WzJd"
      },
      "nodes": [
        {
          "name": "Environment Admin"
        },
        {
          "name": "View only"
        },
        {
          "name": "User"
        },
        {
          "name": "PDhidden"
        },
        {
          "name": "Testingarole"
        },
        {
          "name": "Org creator"
        },
        {
          "name": "Dummyrole"
        },
        {
          "name": "Admin"
        },
        {
          "name": "ReadOnly"
        }
      ],
      "edges": [
        {
          "node": {
            "name": "Environment Admin"
          }
        },
        {
          "node": {
            "name": "View only"
          }
        },
        {
          "node": {
            "name": "User"
          }
        },
        {
          "node": {
            "name": "PDhidden"
          }
        },
        {
          "node": {
            "name": "Testingarole"
          }
        },
        {
          "node": {
            "name": "Org creator"
          }
        },
        {
          "node": {
            "name": "Dummyrole"
          }
        },
        {
          "node": {
            "name": "Admin"
          }
        },
        {
          "node": {
            "name": "ReadOnly"
          }
        }
      ]
    }
  }
}
```

</details>
