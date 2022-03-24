---
title: 'Transactions'
description: ''
updated: '2022-03-13T01:20:13.339Z'
group: 'Transactions'
breadcrumb: ['Transactions']
author: 'philip-FgE5m6oxT'
---

### Transactions

#### Request

<details>
<summary>Request Headers</summary>

```text
X-RapidAPI-Key:  c33b0aabaemsh10ce5107819f74dp108360jsn31a944d85b38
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
  "pagination": {
    "first": 50
  },
  "where": {
    "APIIds": [],
    "userId": "3791745",
    "withCharges": false,
    "queryFilters": {
      "filters": [
        {
          "columnName": "paidout",
          "operand": "$in",
          "value": [true, 1, 1]
        }
      ]
    }
  }
}
```

</details>

<details>
<summary>GraphQL: Query</summary>

```graphql
query transactions(
  $pagination: PaginationInput
  $where: TransactionsWhereInput
) {
  transactions(pagination: $pagination, where: $where) {
    nodes {
      id
      totalAmount
      additionalAmount
      refunded
      paid
      payoutAmount
      periodStart
      periodEnd
      invoiceLink
      refundDate
      refundedAmount
      mashapeId
      status
      createdAt
      userId
      APIId
      paidout
      chargeId
      disputed
      stripeId
    }
  }
}
```

</details>
