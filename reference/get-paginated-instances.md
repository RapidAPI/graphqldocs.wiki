---
title: 'Get Paginated Instances'
description: ''
updated: '2022-03-13T01:10:54.285Z'
group: 'API Gateways'
breadcrumb: ['API Gateways', 'Instances']
author: 'RapidAPI'
---

### Get Paginated Instances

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
    "status": "ACTIVE"
  },
  "sorting": {
    "sortingFields": [
      {
        "fieldName": "ID",
        "order": "ASC"
      }
    ]
  },
  "pagination": {}
}
```

</details>

<details>
<summary>GraphQL: Query</summary>

```graphql
query getGwInstances(
  $where: GatewayInstanceWhereInput
  $sorting: GatewayInstanceSortingInput
  $pagination: PaginationArgs
) {
  gatewayInstances(where: $where, order: $sorting, pagination: $pagination) {
    edges {
      node {
        id
        APIGatewayCodeTemplateId
        dns
        type
        ip
        version
        deploymentKey
        serviceStatus
        lastActive
        status
        createdAt
        updatedAt
        template {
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
      cursor
    }
    nodes {
      id
      APIGatewayCodeTemplateId
      dns
      type
      ip
      version
      deploymentKey
      serviceStatus
      lastActive
      status
      createdAt
      updatedAt
      template {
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
    totalCount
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
Status Code: HTTP/1.1 200 OK

Content-Type:  application/json; charset=utf-8
Access-Control-Allow-Origin:  *
Set-Cookie:  jwt_auth=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6Mzc5MTc0NSwibWFzaGFwZUlkIjoiNWY0NGM5YzMwOGNiMDIxMjNhODc3MWMzIiwib3JpZ2luX3NpdGUiOiJwbGF0Zm9ybS1hcGkiLCJpc05ld1VzZXIiOmZhbHNlLCJpc0F1dGhlbnRpY2F0ZWRCeVNTTyI6ZmFsc2UsImVtYWlsIjpudWxsLCJpYXQiOjE2NDcxMDQ2ODQsImV4cCI6MTY3ODY0MDY4NH0.0O6WT0z5x5CWbnDExjdca3UTWhrANZTyR3AnMS-sdyw; Max-Age=31536000; Path=/; Expires=Sun, 12 Mar 2023 17:04:44 GMT; HttpOnly; Secure; SameSite=Strict, connect.sid=s%3AFRLLS9Tl-mDqOnaR4gsW17uQxc24CJHs.Wd2tZlhb9%2BFnZOHwsjcVQsgNJb%2F1NG6P0Ax0E3HiX8I; Path=/; Expires=Sun, 12 Mar 2023 17:04:44 GMT; HttpOnly
Server:  RapidAPI-1.2.8
X-Download-Options:  noopen
X-Correlation-Id:  26792bf6-f99c-44fd-8cf4-897943ab1f6f
X-XSS-Protection:  1; mode=block
X-RapidAPI-Region:  AWS - us-east-1
Date:  Sat, 12 Mar 2022 17:04:44 GMT
Strict-Transport-Security:  max-age=15552000; includeSubDomains
X-RapidAPI-Version:  1.2.8
Content-Length:  48059
Connection:  Close
X-Content-Type-Options:  nosniff
Etag:  W/"bbbb-ZWCgOgIpPsAoHdyZm2LQsgjnuKA"
X-DNS-Prefetch-Control:  off
X-Frame-Options:  SAMEORIGIN

```

</details>

<details>
<summary>Response Body</summary>

```json
{
  "data": {
    "gatewayInstances": {
      "edges": [
        {
          "node": {
            "id": "192",
            "APIGatewayCodeTemplateId": 85,
            "dns": "rAPIdAPI.xyz",
            "type": "rAPIdAPI",
            "ip": null,
            "version": null,
            "deploymentKey": "e1aac09a-3690-46d3-9fd4-d93ad17ced4b",
            "serviceStatus": "Inactive",
            "lastActive": null,
            "status": "ACTIVE",
            "createdAt": "2021-07-22T13:44:04.000Z",
            "updatedAt": "2021-10-10T11:42:44.287Z",
            "template": {
              "id": "85",
              "name": "rAPIdAPI-tenant1",
              "description": "RapidAPI Tenant-1 Gateway",
              "urlPattern": "https://{{API_ID}}.p.{{GW_URL}}{{ PATH }}",
              "status": "ACTIVE",
              "isCanBeDeleted": true,
              "createdAt": "2021-07-22T13:42:22.000Z",
              "updatedAt": "2021-07-22T13:42:24.000Z",
              "templateParams": [
                {
                  "id": "154",
                  "codeTemplateId": 85,
                  "paramName": "X-RapidAPI-Key",
                  "paramValue": "{{x-rAPIdAPI-key}}",
                  "paramDescription": null,
                  "status": "ACTIVE",
                  "createdAt": "2021-07-22T14:19:30.000Z",
                  "updatedAt": "2021-07-22T14:19:32.000Z"
                },
                {
                  "id": "155",
                  "codeTemplateId": 85,
                  "paramName": "X-RapidAPI-Host",
                  "paramValue": "{{API_ID}}.{{TENANT_NAME}}.{{GW_URL}}",
                  "paramDescription": null,
                  "status": "ACTIVE",
                  "createdAt": "2021-07-22T14:20:07.000Z",
                  "updatedAt": "2021-07-22T14:20:07.000Z"
                }
              ]
            }
          },
          "cursor": "WzE5Ml0="
        },
        {
          "node": {
            "id": "194",
            "APIGatewayCodeTemplateId": 86,
            "dns": "daniels.test",
            "type": "rAPIdAPI",
            "ip": null,
            "version": null,
            "deploymentKey": "183ad9c9-c339-4e8f-977d-5ec8bf479156",
            "serviceStatus": "Active",
            "lastActive": null,
            "status": "ACTIVE",
            "createdAt": "2021-07-26T09:04:34.000Z",
            "updatedAt": "2021-10-13T12:09:33.422Z",
            "template": {
              "id": "86",
              "name": "daniels test template",
              "description": "daniels test template",
              "urlPattern": "https://.lol.{{GW_URL}}{{API_ID}}{{ PATH }}",
              "status": "ACTIVE",
              "isCanBeDeleted": true,
              "createdAt": "2021-07-26T09:00:03.000Z",
              "updatedAt": "2021-07-26T09:00:03.000Z",
              "templateParams": [
                {
                  "id": "158",
                  "codeTemplateId": 86,
                  "paramName": "X-RapidAPI-Key",
                  "paramValue": "{{x-rAPIdAPI-key}}",
                  "paramDescription": "aaa",
                  "status": "ACTIVE",
                  "createdAt": "2021-07-26T09:00:03.000Z",
                  "updatedAt": "2021-07-26T09:00:03.000Z"
                },
                {
                  "id": "159",
                  "codeTemplateId": 86,
                  "paramName": "X-RapidAPI-Host",
                  "paramValue": "{{API_ID}}.{{TENANT_NAME}}.{{GW_URL}}",
                  "paramDescription": "sss",
                  "status": "ACTIVE",
                  "createdAt": "2021-07-26T09:00:03.000Z",
                  "updatedAt": "2021-07-26T09:00:03.000Z"
                },
                {
                  "id": "160",
                  "codeTemplateId": 86,
                  "paramName": "sss",
                  "paramValue": "ddd",
                  "paramDescription": "fff",
                  "status": "ACTIVE",
                  "createdAt": "2021-07-26T09:00:03.000Z",
                  "updatedAt": "2021-07-26T09:00:03.000Z"
                }
              ]
            }
          },
          "cursor": "WzE5NF0="
        },
        {
          "node": {
            "id": "197",
            "APIGatewayCodeTemplateId": 87,
            "dns": "rAPIdAPI.xyz",
            "type": "rAPIdAPI",
            "ip": null,
            "version": null,
            "deploymentKey": "e1aac09a-3690-46d3-9fd4-d93ad17ced4b",
            "serviceStatus": "Active",
            "lastActive": null,
            "status": "ACTIVE",
            "createdAt": "2021-07-22T13:44:04.000Z",
            "updatedAt": "2021-07-22T13:44:06.000Z",
            "template": {
              "id": "87",
              "name": "rAPIdAPI-default-template",
              "description": "RapidAPI Gateway Default Code Template",
              "urlPattern": "https://{{API_ID}}.p.rAPIdAPI.xyz{{ PATH }}",
              "status": "ACTIVE",
              "isCanBeDeleted": true,
              "createdAt": "2021-07-26T17:46:45.000Z",
              "updatedAt": "2021-07-26T17:46:45.000Z",
              "templateParams": [
                {
                  "id": "161",
                  "codeTemplateId": 87,
                  "paramName": "X-RapidAPI-Key",
                  "paramValue": "{{x-rAPIdAPI-key}}",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-07-26T17:46:45.000Z",
                  "updatedAt": "2021-07-27T13:30:28.000Z"
                },
                {
                  "id": "162",
                  "codeTemplateId": 87,
                  "paramName": "X-RapidAPI-Host",
                  "paramValue": "{{API_ID}}.{{TENANT_NAME}}.rAPIdAPI.xyz",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-07-26T17:46:45.000Z",
                  "updatedAt": "2021-07-27T13:30:28.000Z"
                }
              ]
            }
          },
          "cursor": "WzE5N10="
        },
        {
          "node": {
            "id": "203",
            "APIGatewayCodeTemplateId": 87,
            "dns": "hazandnsdns",
            "type": "APIgee",
            "ip": null,
            "version": null,
            "deploymentKey": "f3fc40f3-4be4-4c24-9a89-d2acaa902f75",
            "serviceStatus": "Active",
            "lastActive": null,
            "status": "ACTIVE",
            "createdAt": "2021-08-18T10:07:03.552Z",
            "updatedAt": "2021-08-18T10:07:03.552Z",
            "template": {
              "id": "87",
              "name": "rAPIdAPI-default-template",
              "description": "RapidAPI Gateway Default Code Template",
              "urlPattern": "https://{{API_ID}}.p.rAPIdAPI.xyz{{ PATH }}",
              "status": "ACTIVE",
              "isCanBeDeleted": true,
              "createdAt": "2021-07-26T17:46:45.000Z",
              "updatedAt": "2021-07-26T17:46:45.000Z",
              "templateParams": [
                {
                  "id": "161",
                  "codeTemplateId": 87,
                  "paramName": "X-RapidAPI-Key",
                  "paramValue": "{{x-rAPIdAPI-key}}",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-07-26T17:46:45.000Z",
                  "updatedAt": "2021-07-27T13:30:28.000Z"
                },
                {
                  "id": "162",
                  "codeTemplateId": 87,
                  "paramName": "X-RapidAPI-Host",
                  "paramValue": "{{API_ID}}.{{TENANT_NAME}}.rAPIdAPI.xyz",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-07-26T17:46:45.000Z",
                  "updatedAt": "2021-07-27T13:30:28.000Z"
                }
              ]
            }
          },
          "cursor": "WzIwM10="
        },
        {
          "node": {
            "id": "205",
            "APIGatewayCodeTemplateId": 88,
            "dns": "rotem-gateway.free.beeceptor.com",
            "type": "rAPIdAPI",
            "ip": null,
            "version": null,
            "deploymentKey": "414eabb1-a634-430e-a934-9ef05782109e",
            "serviceStatus": "Active",
            "lastActive": null,
            "status": "ACTIVE",
            "createdAt": "2021-10-13T15:30:39.087Z",
            "updatedAt": "2021-10-13T15:30:39.087Z",
            "template": {
              "id": "88",
              "name": "Rotem-DNS",
              "description": "Rotem-testing-DNS",
              "urlPattern": "https://rotem-gateway.free.beeceptor.com/{{API_ID}}/hhh",
              "status": "ACTIVE",
              "isCanBeDeleted": true,
              "createdAt": "2021-10-13T15:30:20.529Z",
              "updatedAt": "2021-12-22T10:04:32.332Z",
              "templateParams": [
                {
                  "id": "171",
                  "codeTemplateId": 88,
                  "paramName": "X-RAPIDAPI-KEY",
                  "paramValue": "{{ X-RAPIDAPI-KEY }}",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-12-22T08:50:18.757Z",
                  "updatedAt": "2021-12-22T10:04:32.302Z"
                },
                {
                  "id": "170",
                  "codeTemplateId": 88,
                  "paramName": "PATH",
                  "paramValue": "{{ PATH }}",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-12-22T08:50:18.757Z",
                  "updatedAt": "2021-12-22T10:04:32.302Z"
                },
                {
                  "id": "169",
                  "codeTemplateId": 88,
                  "paramName": "GW_URL",
                  "paramValue": "{{ GW_URL }}",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-12-22T08:50:18.757Z",
                  "updatedAt": "2021-12-22T10:04:32.303Z"
                },
                {
                  "id": "168",
                  "codeTemplateId": 88,
                  "paramName": "TENANT_NAME",
                  "paramValue": "{{ TENANT_NAME }}",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-12-22T08:50:18.757Z",
                  "updatedAt": "2021-12-22T10:04:32.303Z"
                },
                {
                  "id": "165",
                  "codeTemplateId": 88,
                  "paramName": "API_ID",
                  "paramValue": "{{ API_ID }}",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-12-22T08:39:20.942Z",
                  "updatedAt": "2021-12-22T10:04:32.303Z"
                }
              ]
            }
          },
          "cursor": "WzIwNV0="
        },
        {
          "node": {
            "id": "207",
            "APIGatewayCodeTemplateId": 85,
            "dns": "test.com",
            "type": "rAPIdAPI",
            "ip": null,
            "version": null,
            "deploymentKey": "d3e6806e-102f-437f-9761-ec3c70b9a082",
            "serviceStatus": "Pending",
            "lastActive": null,
            "status": "ACTIVE",
            "createdAt": "2021-11-30T08:29:34.650Z",
            "updatedAt": "2021-11-30T08:29:34.650Z",
            "template": {
              "id": "85",
              "name": "rAPIdAPI-tenant1",
              "description": "RapidAPI Tenant-1 Gateway",
              "urlPattern": "https://{{API_ID}}.p.{{GW_URL}}{{ PATH }}",
              "status": "ACTIVE",
              "isCanBeDeleted": true,
              "createdAt": "2021-07-22T13:42:22.000Z",
              "updatedAt": "2021-07-22T13:42:24.000Z",
              "templateParams": [
                {
                  "id": "154",
                  "codeTemplateId": 85,
                  "paramName": "X-RapidAPI-Key",
                  "paramValue": "{{x-rAPIdAPI-key}}",
                  "paramDescription": null,
                  "status": "ACTIVE",
                  "createdAt": "2021-07-22T14:19:30.000Z",
                  "updatedAt": "2021-07-22T14:19:32.000Z"
                },
                {
                  "id": "155",
                  "codeTemplateId": 85,
                  "paramName": "X-RapidAPI-Host",
                  "paramValue": "{{API_ID}}.{{TENANT_NAME}}.{{GW_URL}}",
                  "paramDescription": null,
                  "status": "ACTIVE",
                  "createdAt": "2021-07-22T14:20:07.000Z",
                  "updatedAt": "2021-07-22T14:20:07.000Z"
                }
              ]
            }
          },
          "cursor": "WzIwN10="
        },
        {
          "node": {
            "id": "208",
            "APIGatewayCodeTemplateId": 87,
            "dns": "hazantestgw",
            "type": "Kong",
            "ip": null,
            "version": null,
            "deploymentKey": "2843dfc7-f3b6-4163-a055-aa33e8869ce5",
            "serviceStatus": "Active",
            "lastActive": null,
            "status": "ACTIVE",
            "createdAt": "2021-12-14T09:40:50.182Z",
            "updatedAt": "2021-12-14T09:40:50.182Z",
            "template": {
              "id": "87",
              "name": "rAPIdAPI-default-template",
              "description": "RapidAPI Gateway Default Code Template",
              "urlPattern": "https://{{API_ID}}.p.rAPIdAPI.xyz{{ PATH }}",
              "status": "ACTIVE",
              "isCanBeDeleted": true,
              "createdAt": "2021-07-26T17:46:45.000Z",
              "updatedAt": "2021-07-26T17:46:45.000Z",
              "templateParams": [
                {
                  "id": "161",
                  "codeTemplateId": 87,
                  "paramName": "X-RapidAPI-Key",
                  "paramValue": "{{x-rAPIdAPI-key}}",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-07-26T17:46:45.000Z",
                  "updatedAt": "2021-07-27T13:30:28.000Z"
                },
                {
                  "id": "162",
                  "codeTemplateId": 87,
                  "paramName": "X-RapidAPI-Host",
                  "paramValue": "{{API_ID}}.{{TENANT_NAME}}.rAPIdAPI.xyz",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-07-26T17:46:45.000Z",
                  "updatedAt": "2021-07-27T13:30:28.000Z"
                }
              ]
            }
          },
          "cursor": "WzIwOF0="
        },
        {
          "node": {
            "id": "209",
            "APIGatewayCodeTemplateId": 85,
            "dns": "hazantest2",
            "type": "rAPIdAPI",
            "ip": null,
            "version": null,
            "deploymentKey": "6902a477-559b-427e-885e-093fced9a280",
            "serviceStatus": "Pending",
            "lastActive": null,
            "status": "ACTIVE",
            "createdAt": "2021-12-14T09:43:33.456Z",
            "updatedAt": "2021-12-14T09:43:33.456Z",
            "template": {
              "id": "85",
              "name": "rAPIdAPI-tenant1",
              "description": "RapidAPI Tenant-1 Gateway",
              "urlPattern": "https://{{API_ID}}.p.{{GW_URL}}{{ PATH }}",
              "status": "ACTIVE",
              "isCanBeDeleted": true,
              "createdAt": "2021-07-22T13:42:22.000Z",
              "updatedAt": "2021-07-22T13:42:24.000Z",
              "templateParams": [
                {
                  "id": "154",
                  "codeTemplateId": 85,
                  "paramName": "X-RapidAPI-Key",
                  "paramValue": "{{x-rAPIdAPI-key}}",
                  "paramDescription": null,
                  "status": "ACTIVE",
                  "createdAt": "2021-07-22T14:19:30.000Z",
                  "updatedAt": "2021-07-22T14:19:32.000Z"
                },
                {
                  "id": "155",
                  "codeTemplateId": 85,
                  "paramName": "X-RapidAPI-Host",
                  "paramValue": "{{API_ID}}.{{TENANT_NAME}}.{{GW_URL}}",
                  "paramDescription": null,
                  "status": "ACTIVE",
                  "createdAt": "2021-07-22T14:20:07.000Z",
                  "updatedAt": "2021-07-22T14:20:07.000Z"
                }
              ]
            }
          },
          "cursor": "WzIwOV0="
        },
        {
          "node": {
            "id": "210",
            "APIGatewayCodeTemplateId": 87,
            "dns": "hazantest3",
            "type": "rAPIdAPI",
            "ip": null,
            "version": null,
            "deploymentKey": "78f9e104-d7f5-4a97-8361-75d5b4d80a56",
            "serviceStatus": "Pending",
            "lastActive": null,
            "status": "ACTIVE",
            "createdAt": "2021-12-14T09:46:21.515Z",
            "updatedAt": "2021-12-14T09:46:21.515Z",
            "template": {
              "id": "87",
              "name": "rAPIdAPI-default-template",
              "description": "RapidAPI Gateway Default Code Template",
              "urlPattern": "https://{{API_ID}}.p.rAPIdAPI.xyz{{ PATH }}",
              "status": "ACTIVE",
              "isCanBeDeleted": true,
              "createdAt": "2021-07-26T17:46:45.000Z",
              "updatedAt": "2021-07-26T17:46:45.000Z",
              "templateParams": [
                {
                  "id": "161",
                  "codeTemplateId": 87,
                  "paramName": "X-RapidAPI-Key",
                  "paramValue": "{{x-rAPIdAPI-key}}",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-07-26T17:46:45.000Z",
                  "updatedAt": "2021-07-27T13:30:28.000Z"
                },
                {
                  "id": "162",
                  "codeTemplateId": 87,
                  "paramName": "X-RapidAPI-Host",
                  "paramValue": "{{API_ID}}.{{TENANT_NAME}}.rAPIdAPI.xyz",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-07-26T17:46:45.000Z",
                  "updatedAt": "2021-07-27T13:30:28.000Z"
                }
              ]
            }
          },
          "cursor": "WzIxMF0="
        },
        {
          "node": {
            "id": "211",
            "APIGatewayCodeTemplateId": 88,
            "dns": "hazantest4",
            "type": "rAPIdAPI",
            "ip": null,
            "version": null,
            "deploymentKey": "a43469e6-ecab-44de-9c99-55c6779a8c12",
            "serviceStatus": "Pending",
            "lastActive": null,
            "status": "ACTIVE",
            "createdAt": "2021-12-14T10:12:41.043Z",
            "updatedAt": "2021-12-14T10:12:41.043Z",
            "template": {
              "id": "88",
              "name": "Rotem-DNS",
              "description": "Rotem-testing-DNS",
              "urlPattern": "https://rotem-gateway.free.beeceptor.com/{{API_ID}}/hhh",
              "status": "ACTIVE",
              "isCanBeDeleted": true,
              "createdAt": "2021-10-13T15:30:20.529Z",
              "updatedAt": "2021-12-22T10:04:32.332Z",
              "templateParams": [
                {
                  "id": "171",
                  "codeTemplateId": 88,
                  "paramName": "X-RAPIDAPI-KEY",
                  "paramValue": "{{ X-RAPIDAPI-KEY }}",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-12-22T08:50:18.757Z",
                  "updatedAt": "2021-12-22T10:04:32.302Z"
                },
                {
                  "id": "170",
                  "codeTemplateId": 88,
                  "paramName": "PATH",
                  "paramValue": "{{ PATH }}",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-12-22T08:50:18.757Z",
                  "updatedAt": "2021-12-22T10:04:32.302Z"
                },
                {
                  "id": "169",
                  "codeTemplateId": 88,
                  "paramName": "GW_URL",
                  "paramValue": "{{ GW_URL }}",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-12-22T08:50:18.757Z",
                  "updatedAt": "2021-12-22T10:04:32.303Z"
                },
                {
                  "id": "168",
                  "codeTemplateId": 88,
                  "paramName": "TENANT_NAME",
                  "paramValue": "{{ TENANT_NAME }}",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-12-22T08:50:18.757Z",
                  "updatedAt": "2021-12-22T10:04:32.303Z"
                },
                {
                  "id": "165",
                  "codeTemplateId": 88,
                  "paramName": "API_ID",
                  "paramValue": "{{ API_ID }}",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-12-22T08:39:20.942Z",
                  "updatedAt": "2021-12-22T10:04:32.303Z"
                }
              ]
            }
          },
          "cursor": "WzIxMV0="
        },
        {
          "node": {
            "id": "216",
            "APIGatewayCodeTemplateId": 86,
            "dns": "hazantest5",
            "type": "rAPIdAPI",
            "ip": null,
            "version": null,
            "deploymentKey": "9a724f6d-3bc3-4450-8a19-807c21fc0dad",
            "serviceStatus": "Pending",
            "lastActive": null,
            "status": "ACTIVE",
            "createdAt": "2021-12-26T10:29:58.022Z",
            "updatedAt": "2021-12-26T10:29:58.022Z",
            "template": {
              "id": "86",
              "name": "daniels test template",
              "description": "daniels test template",
              "urlPattern": "https://.lol.{{GW_URL}}{{API_ID}}{{ PATH }}",
              "status": "ACTIVE",
              "isCanBeDeleted": true,
              "createdAt": "2021-07-26T09:00:03.000Z",
              "updatedAt": "2021-07-26T09:00:03.000Z",
              "templateParams": [
                {
                  "id": "158",
                  "codeTemplateId": 86,
                  "paramName": "X-RapidAPI-Key",
                  "paramValue": "{{x-rAPIdAPI-key}}",
                  "paramDescription": "aaa",
                  "status": "ACTIVE",
                  "createdAt": "2021-07-26T09:00:03.000Z",
                  "updatedAt": "2021-07-26T09:00:03.000Z"
                },
                {
                  "id": "159",
                  "codeTemplateId": 86,
                  "paramName": "X-RapidAPI-Host",
                  "paramValue": "{{API_ID}}.{{TENANT_NAME}}.{{GW_URL}}",
                  "paramDescription": "sss",
                  "status": "ACTIVE",
                  "createdAt": "2021-07-26T09:00:03.000Z",
                  "updatedAt": "2021-07-26T09:00:03.000Z"
                },
                {
                  "id": "160",
                  "codeTemplateId": 86,
                  "paramName": "sss",
                  "paramValue": "ddd",
                  "paramDescription": "fff",
                  "status": "ACTIVE",
                  "createdAt": "2021-07-26T09:00:03.000Z",
                  "updatedAt": "2021-07-26T09:00:03.000Z"
                }
              ]
            }
          },
          "cursor": "WzIxNl0="
        },
        {
          "node": {
            "id": "217",
            "APIGatewayCodeTemplateId": 87,
            "dns": "hazantest6",
            "type": "rAPIdAPI",
            "ip": null,
            "version": null,
            "deploymentKey": "65a71718-5441-4b09-afa9-bc5534412758",
            "serviceStatus": "Pending",
            "lastActive": null,
            "status": "ACTIVE",
            "createdAt": "2021-12-29T14:30:04.797Z",
            "updatedAt": "2021-12-29T14:30:04.797Z",
            "template": {
              "id": "87",
              "name": "rAPIdAPI-default-template",
              "description": "RapidAPI Gateway Default Code Template",
              "urlPattern": "https://{{API_ID}}.p.rAPIdAPI.xyz{{ PATH }}",
              "status": "ACTIVE",
              "isCanBeDeleted": true,
              "createdAt": "2021-07-26T17:46:45.000Z",
              "updatedAt": "2021-07-26T17:46:45.000Z",
              "templateParams": [
                {
                  "id": "161",
                  "codeTemplateId": 87,
                  "paramName": "X-RapidAPI-Key",
                  "paramValue": "{{x-rAPIdAPI-key}}",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-07-26T17:46:45.000Z",
                  "updatedAt": "2021-07-27T13:30:28.000Z"
                },
                {
                  "id": "162",
                  "codeTemplateId": 87,
                  "paramName": "X-RapidAPI-Host",
                  "paramValue": "{{API_ID}}.{{TENANT_NAME}}.rAPIdAPI.xyz",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-07-26T17:46:45.000Z",
                  "updatedAt": "2021-07-27T13:30:28.000Z"
                }
              ]
            }
          },
          "cursor": "WzIxN10="
        },
        {
          "node": {
            "id": "218",
            "APIGatewayCodeTemplateId": 88,
            "dns": "hazantest7",
            "type": "rAPIdAPI",
            "ip": null,
            "version": null,
            "deploymentKey": "58480bdc-ce59-4c6b-b025-d6aa70d8c748",
            "serviceStatus": "Active",
            "lastActive": null,
            "status": "ACTIVE",
            "createdAt": "2022-01-16T16:02:43.512Z",
            "updatedAt": "2022-01-23T12:54:57.084Z",
            "template": {
              "id": "88",
              "name": "Rotem-DNS",
              "description": "Rotem-testing-DNS",
              "urlPattern": "https://rotem-gateway.free.beeceptor.com/{{API_ID}}/hhh",
              "status": "ACTIVE",
              "isCanBeDeleted": true,
              "createdAt": "2021-10-13T15:30:20.529Z",
              "updatedAt": "2021-12-22T10:04:32.332Z",
              "templateParams": [
                {
                  "id": "171",
                  "codeTemplateId": 88,
                  "paramName": "X-RAPIDAPI-KEY",
                  "paramValue": "{{ X-RAPIDAPI-KEY }}",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-12-22T08:50:18.757Z",
                  "updatedAt": "2021-12-22T10:04:32.302Z"
                },
                {
                  "id": "170",
                  "codeTemplateId": 88,
                  "paramName": "PATH",
                  "paramValue": "{{ PATH }}",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-12-22T08:50:18.757Z",
                  "updatedAt": "2021-12-22T10:04:32.302Z"
                },
                {
                  "id": "169",
                  "codeTemplateId": 88,
                  "paramName": "GW_URL",
                  "paramValue": "{{ GW_URL }}",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-12-22T08:50:18.757Z",
                  "updatedAt": "2021-12-22T10:04:32.303Z"
                },
                {
                  "id": "168",
                  "codeTemplateId": 88,
                  "paramName": "TENANT_NAME",
                  "paramValue": "{{ TENANT_NAME }}",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-12-22T08:50:18.757Z",
                  "updatedAt": "2021-12-22T10:04:32.303Z"
                },
                {
                  "id": "165",
                  "codeTemplateId": 88,
                  "paramName": "API_ID",
                  "paramValue": "{{ API_ID }}",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-12-22T08:39:20.942Z",
                  "updatedAt": "2021-12-22T10:04:32.303Z"
                }
              ]
            }
          },
          "cursor": "WzIxOF0="
        },
        {
          "node": {
            "id": "220",
            "APIGatewayCodeTemplateId": 88,
            "dns": "hazantest99",
            "type": "APIgee",
            "ip": null,
            "version": null,
            "deploymentKey": "b98056b2-ee13-491a-9b20-a79030f5cffd",
            "serviceStatus": "Inactive",
            "lastActive": null,
            "status": "ACTIVE",
            "createdAt": "2022-01-18T14:15:28.129Z",
            "updatedAt": "2022-01-18T15:14:01.949Z",
            "template": {
              "id": "88",
              "name": "Rotem-DNS",
              "description": "Rotem-testing-DNS",
              "urlPattern": "https://rotem-gateway.free.beeceptor.com/{{API_ID}}/hhh",
              "status": "ACTIVE",
              "isCanBeDeleted": true,
              "createdAt": "2021-10-13T15:30:20.529Z",
              "updatedAt": "2021-12-22T10:04:32.332Z",
              "templateParams": [
                {
                  "id": "171",
                  "codeTemplateId": 88,
                  "paramName": "X-RAPIDAPI-KEY",
                  "paramValue": "{{ X-RAPIDAPI-KEY }}",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-12-22T08:50:18.757Z",
                  "updatedAt": "2021-12-22T10:04:32.302Z"
                },
                {
                  "id": "170",
                  "codeTemplateId": 88,
                  "paramName": "PATH",
                  "paramValue": "{{ PATH }}",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-12-22T08:50:18.757Z",
                  "updatedAt": "2021-12-22T10:04:32.302Z"
                },
                {
                  "id": "169",
                  "codeTemplateId": 88,
                  "paramName": "GW_URL",
                  "paramValue": "{{ GW_URL }}",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-12-22T08:50:18.757Z",
                  "updatedAt": "2021-12-22T10:04:32.303Z"
                },
                {
                  "id": "168",
                  "codeTemplateId": 88,
                  "paramName": "TENANT_NAME",
                  "paramValue": "{{ TENANT_NAME }}",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-12-22T08:50:18.757Z",
                  "updatedAt": "2021-12-22T10:04:32.303Z"
                },
                {
                  "id": "165",
                  "codeTemplateId": 88,
                  "paramName": "API_ID",
                  "paramValue": "{{ API_ID }}",
                  "paramDescription": "",
                  "status": "ACTIVE",
                  "createdAt": "2021-12-22T08:39:20.942Z",
                  "updatedAt": "2021-12-22T10:04:32.303Z"
                }
              ]
            }
          },
          "cursor": "WzIyMF0="
        },
        {
          "node": {
            "id": "221",
            "APIGatewayCodeTemplateId": 92,
            "dns": "createGwTest111",
            "type": "rAPIdAPI",
            "ip": null,
            "version": null,
            "deploymentKey": "e069935c-5db3-483c-9688-b3ceba545dae",
            "serviceStatus": "Inactive",
            "lastActive": null,
            "status": "ACTIVE",
            "createdAt": "2022-01-23T12:49:42.742Z",
            "updatedAt": "2022-03-09T14:46:16.125Z",
            "template": {
              "id": "92",
              "name": "TemplateWithoutHeaders",
              "description": "TemplateWithoutHeaders",
              "urlPattern": "https://www.flflfldkkgjgk.vom",
              "status": "ACTIVE",
              "isCanBeDeleted": true,
              "createdAt": "2022-01-27T12:42:30.071Z",
              "updatedAt": "2022-02-06T12:43:35.292Z",
              "templateParams": null
            }
          },
          "cursor": "WzIyMV0="
        },
        {
          "node": {
            "id": "237",
            "APIGatewayCodeTemplateId": 92,
            "dns": "string",
            "type": "rAPIdAPI",
            "ip": null,
            "version": null,
            "deploymentKey": "f099bc4f-2e8b-4ced-8a2a-49e231159684",
            "serviceStatus": "Pending",
            "lastActive": null,
            "status": "ACTIVE",
            "createdAt": "2022-03-07T15:08:29.555Z",
            "updatedAt": "2022-03-07T15:08:29.555Z",
            "template": {
              "id": "92",
              "name": "TemplateWithoutHeaders",
              "description": "TemplateWithoutHeaders",
              "urlPattern": "https://www.flflfldkkgjgk.vom",
              "status": "ACTIVE",
              "isCanBeDeleted": true,
              "createdAt": "2022-01-27T12:42:30.071Z",
              "updatedAt": "2022-02-06T12:43:35.292Z",
              "templateParams": null
            }
          },
          "cursor": "WzIzN10="
        },
        {
          "node": {
            "id": "238",
            "APIGatewayCodeTemplateId": 92,
            "dns": "dns-value",
            "type": "rAPIdAPI",
            "ip": null,
            "version": null,
            "deploymentKey": "5d97697f-3499-41d5-a57d-c96b5a6b03ff",
            "serviceStatus": "Pending",
            "lastActive": null,
            "status": "ACTIVE",
            "createdAt": "2022-03-07T15:10:54.077Z",
            "updatedAt": "2022-03-07T15:10:54.077Z",
            "template": {
              "id": "92",
              "name": "TemplateWithoutHeaders",
              "description": "TemplateWithoutHeaders",
              "urlPattern": "https://www.flflfldkkgjgk.vom",
              "status": "ACTIVE",
              "isCanBeDeleted": true,
              "createdAt": "2022-01-27T12:42:30.071Z",
              "updatedAt": "2022-02-06T12:43:35.292Z",
              "templateParams": null
            }
          },
          "cursor": "WzIzOF0="
        },
        {
          "node": {
            "id": "239",
            "APIGatewayCodeTemplateId": 92,
            "dns": "dns-value",
            "type": "rAPIdAPI",
            "ip": null,
            "version": null,
            "deploymentKey": "4658cf7b-ea33-478a-80a3-5dfedc12ff1a",
            "serviceStatus": "Pending",
            "lastActive": null,
            "status": "ACTIVE",
            "createdAt": "2022-03-07T15:13:47.402Z",
            "updatedAt": "2022-03-07T15:13:47.402Z",
            "template": {
              "id": "92",
              "name": "TemplateWithoutHeaders",
              "description": "TemplateWithoutHeaders",
              "urlPattern": "https://www.flflfldkkgjgk.vom",
              "status": "ACTIVE",
              "isCanBeDeleted": true,
              "createdAt": "2022-01-27T12:42:30.071Z",
              "updatedAt": "2022-02-06T12:43:35.292Z",
              "templateParams": null
            }
          },
          "cursor": "WzIzOV0="
        },
        {
          "node": {
            "id": "240",
            "APIGatewayCodeTemplateId": 92,
            "dns": "dns-value",
            "type": "rAPIdAPI",
            "ip": null,
            "version": null,
            "deploymentKey": "6555de27-a66d-45cf-a703-58d49c651c1f",
            "serviceStatus": "Pending",
            "lastActive": null,
            "status": "ACTIVE",
            "createdAt": "2022-03-07T17:07:44.415Z",
            "updatedAt": "2022-03-07T17:07:44.415Z",
            "template": {
              "id": "92",
              "name": "TemplateWithoutHeaders",
              "description": "TemplateWithoutHeaders",
              "urlPattern": "https://www.flflfldkkgjgk.vom",
              "status": "ACTIVE",
              "isCanBeDeleted": true,
              "createdAt": "2022-01-27T12:42:30.071Z",
              "updatedAt": "2022-02-06T12:43:35.292Z",
              "templateParams": null
            }
          },
          "cursor": "WzI0MF0="
        },
        {
          "node": {
            "id": "243",
            "APIGatewayCodeTemplateId": 212,
            "dns": "TestNotRAPId1",
            "type": "Kong",
            "ip": null,
            "version": null,
            "deploymentKey": "d523136a-fe40-4399-86b6-62ea780237b8",
            "serviceStatus": "Inactive",
            "lastActive": null,
            "status": "ACTIVE",
            "createdAt": "2022-03-09T15:09:22.343Z",
            "updatedAt": "2022-03-09T16:10:53.348Z",
            "template": {
              "id": "212",
              "name": "updatedNamehazan1111",
              "description": "updesc",
              "urlPattern": "updatedPat",
              "status": "ACTIVE",
              "isCanBeDeleted": true,
              "createdAt": "2022-03-07T14:54:39.021Z",
              "updatedAt": "2022-03-08T16:10:12.546Z",
              "templateParams": [
                {
                  "id": "276",
                  "codeTemplateId": 212,
                  "paramName": "testttttt",
                  "paramValue": "df",
                  "paramDescription": "fdf",
                  "status": "ACTIVE",
                  "createdAt": "2022-03-07T15:00:27.939Z",
                  "updatedAt": "2022-03-08T14:48:07.112Z"
                },
                {
                  "id": "275",
                  "codeTemplateId": 212,
                  "paramName": "ddd",
                  "paramValue": "vvv",
                  "paramDescription": "dddsa",
                  "status": "ACTIVE",
                  "createdAt": "2022-03-07T14:58:48.689Z",
                  "updatedAt": "2022-03-08T14:48:07.113Z"
                }
              ]
            }
          },
          "cursor": "WzI0M10="
        },
        {
          "node": {
            "id": "244",
            "APIGatewayCodeTemplateId": 233,
            "dns": "TestRAPIdInstance",
            "type": "rAPIdAPI",
            "ip": null,
            "version": null,
            "deploymentKey": "3059509a-b1de-49b1-bc3f-22e0fa7c75fb",
            "serviceStatus": "Inactive",
            "lastActive": null,
            "status": "ACTIVE",
            "createdAt": "2022-03-09T15:09:49.000Z",
            "updatedAt": "2022-03-09T16:12:41.037Z",
            "template": {
              "id": "233",
              "name": "string",
              "description": "string",
              "urlPattern": "string",
              "status": "ACTIVE",
              "isCanBeDeleted": true,
              "createdAt": "2022-03-09T13:58:36.786Z",
              "updatedAt": "2022-03-10T12:07:07.481Z",
              "templateParams": [
                {
                  "id": "296",
                  "codeTemplateId": 233,
                  "paramName": "dd",
                  "paramValue": "dd333444",
                  "paramDescription": "ds",
                  "status": "ACTIVE",
                  "createdAt": "2022-03-09T13:58:36.935Z",
                  "updatedAt": "2022-03-10T12:07:07.472Z"
                }
              ]
            }
          },
          "cursor": "WzI0NF0="
        },
        {
          "node": {
            "id": "249",
            "APIGatewayCodeTemplateId": 92,
            "dns": "string",
            "type": "rAPIdAPI",
            "ip": null,
            "version": null,
            "deploymentKey": "d00b4626-9d1c-4fef-bed9-a659728c31ed",
            "serviceStatus": "Pending",
            "lastActive": null,
            "status": "ACTIVE",
            "createdAt": "2022-03-09T15:36:56.514Z",
            "updatedAt": "2022-03-09T15:36:56.514Z",
            "template": {
              "id": "92",
              "name": "TemplateWithoutHeaders",
              "description": "TemplateWithoutHeaders",
              "urlPattern": "https://www.flflfldkkgjgk.vom",
              "status": "ACTIVE",
              "isCanBeDeleted": true,
              "createdAt": "2022-01-27T12:42:30.071Z",
              "updatedAt": "2022-02-06T12:43:35.292Z",
              "templateParams": null
            }
          },
          "cursor": "WzI0OV0="
        },
        {
          "node": {
            "id": "250",
            "APIGatewayCodeTemplateId": 92,
            "dns": "string",
            "type": "APIgee",
            "ip": null,
            "version": null,
            "deploymentKey": "0a4cef3f-608f-493c-a798-bba8de590ca1",
            "serviceStatus": "Active",
            "lastActive": null,
            "status": "ACTIVE",
            "createdAt": "2022-03-09T15:37:31.691Z",
            "updatedAt": "2022-03-09T15:37:31.691Z",
            "template": {
              "id": "92",
              "name": "TemplateWithoutHeaders",
              "description": "TemplateWithoutHeaders",
              "urlPattern": "https://www.flflfldkkgjgk.vom",
              "status": "ACTIVE",
              "isCanBeDeleted": true,
              "createdAt": "2022-01-27T12:42:30.071Z",
              "updatedAt": "2022-02-06T12:43:35.292Z",
              "templateParams": null
            }
          },
          "cursor": "WzI1MF0="
        },
        {
          "node": {
            "id": "253",
            "APIGatewayCodeTemplateId": 92,
            "dns": "updated-dns-value",
            "type": "APIgee",
            "ip": null,
            "version": null,
            "deploymentKey": "4618128c-5810-4575-823d-826b9abaa434",
            "serviceStatus": "Active",
            "lastActive": null,
            "status": "ACTIVE",
            "createdAt": "2022-03-09T15:48:16.108Z",
            "updatedAt": "2022-03-10T15:15:46.009Z",
            "template": {
              "id": "92",
              "name": "TemplateWithoutHeaders",
              "description": "TemplateWithoutHeaders",
              "urlPattern": "https://www.flflfldkkgjgk.vom",
              "status": "ACTIVE",
              "isCanBeDeleted": true,
              "createdAt": "2022-01-27T12:42:30.071Z",
              "updatedAt": "2022-02-06T12:43:35.292Z",
              "templateParams": null
            }
          },
          "cursor": "WzI1M10="
        }
      ],
      "nodes": [
        {
          "id": "192",
          "APIGatewayCodeTemplateId": 85,
          "dns": "rAPIdAPI.xyz",
          "type": "rAPIdAPI",
          "ip": null,
          "version": null,
          "deploymentKey": "e1aac09a-3690-46d3-9fd4-d93ad17ced4b",
          "serviceStatus": "Inactive",
          "lastActive": null,
          "status": "ACTIVE",
          "createdAt": "2021-07-22T13:44:04.000Z",
          "updatedAt": "2021-10-10T11:42:44.287Z",
          "template": {
            "id": "85",
            "name": "rAPIdAPI-tenant1",
            "description": "RapidAPI Tenant-1 Gateway",
            "urlPattern": "https://{{API_ID}}.p.{{GW_URL}}{{ PATH }}",
            "status": "ACTIVE",
            "isCanBeDeleted": true,
            "createdAt": "2021-07-22T13:42:22.000Z",
            "updatedAt": "2021-07-22T13:42:24.000Z",
            "templateParams": [
              {
                "id": "154",
                "codeTemplateId": 85,
                "paramName": "X-RapidAPI-Key",
                "paramValue": "{{x-rAPIdAPI-key}}",
                "paramDescription": null,
                "status": "ACTIVE",
                "createdAt": "2021-07-22T14:19:30.000Z",
                "updatedAt": "2021-07-22T14:19:32.000Z"
              },
              {
                "id": "155",
                "codeTemplateId": 85,
                "paramName": "X-RapidAPI-Host",
                "paramValue": "{{API_ID}}.{{TENANT_NAME}}.{{GW_URL}}",
                "paramDescription": null,
                "status": "ACTIVE",
                "createdAt": "2021-07-22T14:20:07.000Z",
                "updatedAt": "2021-07-22T14:20:07.000Z"
              }
            ]
          }
        },
        {
          "id": "194",
          "APIGatewayCodeTemplateId": 86,
          "dns": "daniels.test",
          "type": "rAPIdAPI",
          "ip": null,
          "version": null,
          "deploymentKey": "183ad9c9-c339-4e8f-977d-5ec8bf479156",
          "serviceStatus": "Active",
          "lastActive": null,
          "status": "ACTIVE",
          "createdAt": "2021-07-26T09:04:34.000Z",
          "updatedAt": "2021-10-13T12:09:33.422Z",
          "template": {
            "id": "86",
            "name": "daniels test template",
            "description": "daniels test template",
            "urlPattern": "https://.lol.{{GW_URL}}{{API_ID}}{{ PATH }}",
            "status": "ACTIVE",
            "isCanBeDeleted": true,
            "createdAt": "2021-07-26T09:00:03.000Z",
            "updatedAt": "2021-07-26T09:00:03.000Z",
            "templateParams": [
              {
                "id": "158",
                "codeTemplateId": 86,
                "paramName": "X-RapidAPI-Key",
                "paramValue": "{{x-rAPIdAPI-key}}",
                "paramDescription": "aaa",
                "status": "ACTIVE",
                "createdAt": "2021-07-26T09:00:03.000Z",
                "updatedAt": "2021-07-26T09:00:03.000Z"
              },
              {
                "id": "159",
                "codeTemplateId": 86,
                "paramName": "X-RapidAPI-Host",
                "paramValue": "{{API_ID}}.{{TENANT_NAME}}.{{GW_URL}}",
                "paramDescription": "sss",
                "status": "ACTIVE",
                "createdAt": "2021-07-26T09:00:03.000Z",
                "updatedAt": "2021-07-26T09:00:03.000Z"
              },
              {
                "id": "160",
                "codeTemplateId": 86,
                "paramName": "sss",
                "paramValue": "ddd",
                "paramDescription": "fff",
                "status": "ACTIVE",
                "createdAt": "2021-07-26T09:00:03.000Z",
                "updatedAt": "2021-07-26T09:00:03.000Z"
              }
            ]
          }
        },
        {
          "id": "197",
          "APIGatewayCodeTemplateId": 87,
          "dns": "rAPIdAPI.xyz",
          "type": "rAPIdAPI",
          "ip": null,
          "version": null,
          "deploymentKey": "e1aac09a-3690-46d3-9fd4-d93ad17ced4b",
          "serviceStatus": "Active",
          "lastActive": null,
          "status": "ACTIVE",
          "createdAt": "2021-07-22T13:44:04.000Z",
          "updatedAt": "2021-07-22T13:44:06.000Z",
          "template": {
            "id": "87",
            "name": "rAPIdAPI-default-template",
            "description": "RapidAPI Gateway Default Code Template",
            "urlPattern": "https://{{API_ID}}.p.rAPIdAPI.xyz{{ PATH }}",
            "status": "ACTIVE",
            "isCanBeDeleted": true,
            "createdAt": "2021-07-26T17:46:45.000Z",
            "updatedAt": "2021-07-26T17:46:45.000Z",
            "templateParams": [
              {
                "id": "161",
                "codeTemplateId": 87,
                "paramName": "X-RapidAPI-Key",
                "paramValue": "{{x-rAPIdAPI-key}}",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-07-26T17:46:45.000Z",
                "updatedAt": "2021-07-27T13:30:28.000Z"
              },
              {
                "id": "162",
                "codeTemplateId": 87,
                "paramName": "X-RapidAPI-Host",
                "paramValue": "{{API_ID}}.{{TENANT_NAME}}.rAPIdAPI.xyz",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-07-26T17:46:45.000Z",
                "updatedAt": "2021-07-27T13:30:28.000Z"
              }
            ]
          }
        },
        {
          "id": "203",
          "APIGatewayCodeTemplateId": 87,
          "dns": "hazandnsdns",
          "type": "APIgee",
          "ip": null,
          "version": null,
          "deploymentKey": "f3fc40f3-4be4-4c24-9a89-d2acaa902f75",
          "serviceStatus": "Active",
          "lastActive": null,
          "status": "ACTIVE",
          "createdAt": "2021-08-18T10:07:03.552Z",
          "updatedAt": "2021-08-18T10:07:03.552Z",
          "template": {
            "id": "87",
            "name": "rAPIdAPI-default-template",
            "description": "RapidAPI Gateway Default Code Template",
            "urlPattern": "https://{{API_ID}}.p.rAPIdAPI.xyz{{ PATH }}",
            "status": "ACTIVE",
            "isCanBeDeleted": true,
            "createdAt": "2021-07-26T17:46:45.000Z",
            "updatedAt": "2021-07-26T17:46:45.000Z",
            "templateParams": [
              {
                "id": "161",
                "codeTemplateId": 87,
                "paramName": "X-RapidAPI-Key",
                "paramValue": "{{x-rAPIdAPI-key}}",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-07-26T17:46:45.000Z",
                "updatedAt": "2021-07-27T13:30:28.000Z"
              },
              {
                "id": "162",
                "codeTemplateId": 87,
                "paramName": "X-RapidAPI-Host",
                "paramValue": "{{API_ID}}.{{TENANT_NAME}}.rAPIdAPI.xyz",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-07-26T17:46:45.000Z",
                "updatedAt": "2021-07-27T13:30:28.000Z"
              }
            ]
          }
        },
        {
          "id": "205",
          "APIGatewayCodeTemplateId": 88,
          "dns": "rotem-gateway.free.beeceptor.com",
          "type": "rAPIdAPI",
          "ip": null,
          "version": null,
          "deploymentKey": "414eabb1-a634-430e-a934-9ef05782109e",
          "serviceStatus": "Active",
          "lastActive": null,
          "status": "ACTIVE",
          "createdAt": "2021-10-13T15:30:39.087Z",
          "updatedAt": "2021-10-13T15:30:39.087Z",
          "template": {
            "id": "88",
            "name": "Rotem-DNS",
            "description": "Rotem-testing-DNS",
            "urlPattern": "https://rotem-gateway.free.beeceptor.com/{{API_ID}}/hhh",
            "status": "ACTIVE",
            "isCanBeDeleted": true,
            "createdAt": "2021-10-13T15:30:20.529Z",
            "updatedAt": "2021-12-22T10:04:32.332Z",
            "templateParams": [
              {
                "id": "171",
                "codeTemplateId": 88,
                "paramName": "X-RAPIDAPI-KEY",
                "paramValue": "{{ X-RAPIDAPI-KEY }}",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-12-22T08:50:18.757Z",
                "updatedAt": "2021-12-22T10:04:32.302Z"
              },
              {
                "id": "170",
                "codeTemplateId": 88,
                "paramName": "PATH",
                "paramValue": "{{ PATH }}",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-12-22T08:50:18.757Z",
                "updatedAt": "2021-12-22T10:04:32.302Z"
              },
              {
                "id": "169",
                "codeTemplateId": 88,
                "paramName": "GW_URL",
                "paramValue": "{{ GW_URL }}",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-12-22T08:50:18.757Z",
                "updatedAt": "2021-12-22T10:04:32.303Z"
              },
              {
                "id": "168",
                "codeTemplateId": 88,
                "paramName": "TENANT_NAME",
                "paramValue": "{{ TENANT_NAME }}",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-12-22T08:50:18.757Z",
                "updatedAt": "2021-12-22T10:04:32.303Z"
              },
              {
                "id": "165",
                "codeTemplateId": 88,
                "paramName": "API_ID",
                "paramValue": "{{ API_ID }}",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-12-22T08:39:20.942Z",
                "updatedAt": "2021-12-22T10:04:32.303Z"
              }
            ]
          }
        },
        {
          "id": "207",
          "APIGatewayCodeTemplateId": 85,
          "dns": "test.com",
          "type": "rAPIdAPI",
          "ip": null,
          "version": null,
          "deploymentKey": "d3e6806e-102f-437f-9761-ec3c70b9a082",
          "serviceStatus": "Pending",
          "lastActive": null,
          "status": "ACTIVE",
          "createdAt": "2021-11-30T08:29:34.650Z",
          "updatedAt": "2021-11-30T08:29:34.650Z",
          "template": {
            "id": "85",
            "name": "rAPIdAPI-tenant1",
            "description": "RapidAPI Tenant-1 Gateway",
            "urlPattern": "https://{{API_ID}}.p.{{GW_URL}}{{ PATH }}",
            "status": "ACTIVE",
            "isCanBeDeleted": true,
            "createdAt": "2021-07-22T13:42:22.000Z",
            "updatedAt": "2021-07-22T13:42:24.000Z",
            "templateParams": [
              {
                "id": "154",
                "codeTemplateId": 85,
                "paramName": "X-RapidAPI-Key",
                "paramValue": "{{x-rAPIdAPI-key}}",
                "paramDescription": null,
                "status": "ACTIVE",
                "createdAt": "2021-07-22T14:19:30.000Z",
                "updatedAt": "2021-07-22T14:19:32.000Z"
              },
              {
                "id": "155",
                "codeTemplateId": 85,
                "paramName": "X-RapidAPI-Host",
                "paramValue": "{{API_ID}}.{{TENANT_NAME}}.{{GW_URL}}",
                "paramDescription": null,
                "status": "ACTIVE",
                "createdAt": "2021-07-22T14:20:07.000Z",
                "updatedAt": "2021-07-22T14:20:07.000Z"
              }
            ]
          }
        },
        {
          "id": "208",
          "APIGatewayCodeTemplateId": 87,
          "dns": "hazantestgw",
          "type": "Kong",
          "ip": null,
          "version": null,
          "deploymentKey": "2843dfc7-f3b6-4163-a055-aa33e8869ce5",
          "serviceStatus": "Active",
          "lastActive": null,
          "status": "ACTIVE",
          "createdAt": "2021-12-14T09:40:50.182Z",
          "updatedAt": "2021-12-14T09:40:50.182Z",
          "template": {
            "id": "87",
            "name": "rAPIdAPI-default-template",
            "description": "RapidAPI Gateway Default Code Template",
            "urlPattern": "https://{{API_ID}}.p.rAPIdAPI.xyz{{ PATH }}",
            "status": "ACTIVE",
            "isCanBeDeleted": true,
            "createdAt": "2021-07-26T17:46:45.000Z",
            "updatedAt": "2021-07-26T17:46:45.000Z",
            "templateParams": [
              {
                "id": "161",
                "codeTemplateId": 87,
                "paramName": "X-RapidAPI-Key",
                "paramValue": "{{x-rAPIdAPI-key}}",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-07-26T17:46:45.000Z",
                "updatedAt": "2021-07-27T13:30:28.000Z"
              },
              {
                "id": "162",
                "codeTemplateId": 87,
                "paramName": "X-RapidAPI-Host",
                "paramValue": "{{API_ID}}.{{TENANT_NAME}}.rAPIdAPI.xyz",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-07-26T17:46:45.000Z",
                "updatedAt": "2021-07-27T13:30:28.000Z"
              }
            ]
          }
        },
        {
          "id": "209",
          "APIGatewayCodeTemplateId": 85,
          "dns": "hazantest2",
          "type": "rAPIdAPI",
          "ip": null,
          "version": null,
          "deploymentKey": "6902a477-559b-427e-885e-093fced9a280",
          "serviceStatus": "Pending",
          "lastActive": null,
          "status": "ACTIVE",
          "createdAt": "2021-12-14T09:43:33.456Z",
          "updatedAt": "2021-12-14T09:43:33.456Z",
          "template": {
            "id": "85",
            "name": "rAPIdAPI-tenant1",
            "description": "RapidAPI Tenant-1 Gateway",
            "urlPattern": "https://{{API_ID}}.p.{{GW_URL}}{{ PATH }}",
            "status": "ACTIVE",
            "isCanBeDeleted": true,
            "createdAt": "2021-07-22T13:42:22.000Z",
            "updatedAt": "2021-07-22T13:42:24.000Z",
            "templateParams": [
              {
                "id": "154",
                "codeTemplateId": 85,
                "paramName": "X-RapidAPI-Key",
                "paramValue": "{{x-rAPIdAPI-key}}",
                "paramDescription": null,
                "status": "ACTIVE",
                "createdAt": "2021-07-22T14:19:30.000Z",
                "updatedAt": "2021-07-22T14:19:32.000Z"
              },
              {
                "id": "155",
                "codeTemplateId": 85,
                "paramName": "X-RapidAPI-Host",
                "paramValue": "{{API_ID}}.{{TENANT_NAME}}.{{GW_URL}}",
                "paramDescription": null,
                "status": "ACTIVE",
                "createdAt": "2021-07-22T14:20:07.000Z",
                "updatedAt": "2021-07-22T14:20:07.000Z"
              }
            ]
          }
        },
        {
          "id": "210",
          "APIGatewayCodeTemplateId": 87,
          "dns": "hazantest3",
          "type": "rAPIdAPI",
          "ip": null,
          "version": null,
          "deploymentKey": "78f9e104-d7f5-4a97-8361-75d5b4d80a56",
          "serviceStatus": "Pending",
          "lastActive": null,
          "status": "ACTIVE",
          "createdAt": "2021-12-14T09:46:21.515Z",
          "updatedAt": "2021-12-14T09:46:21.515Z",
          "template": {
            "id": "87",
            "name": "rAPIdAPI-default-template",
            "description": "RapidAPI Gateway Default Code Template",
            "urlPattern": "https://{{API_ID}}.p.rAPIdAPI.xyz{{ PATH }}",
            "status": "ACTIVE",
            "isCanBeDeleted": true,
            "createdAt": "2021-07-26T17:46:45.000Z",
            "updatedAt": "2021-07-26T17:46:45.000Z",
            "templateParams": [
              {
                "id": "161",
                "codeTemplateId": 87,
                "paramName": "X-RapidAPI-Key",
                "paramValue": "{{x-rAPIdAPI-key}}",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-07-26T17:46:45.000Z",
                "updatedAt": "2021-07-27T13:30:28.000Z"
              },
              {
                "id": "162",
                "codeTemplateId": 87,
                "paramName": "X-RapidAPI-Host",
                "paramValue": "{{API_ID}}.{{TENANT_NAME}}.rAPIdAPI.xyz",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-07-26T17:46:45.000Z",
                "updatedAt": "2021-07-27T13:30:28.000Z"
              }
            ]
          }
        },
        {
          "id": "211",
          "APIGatewayCodeTemplateId": 88,
          "dns": "hazantest4",
          "type": "rAPIdAPI",
          "ip": null,
          "version": null,
          "deploymentKey": "a43469e6-ecab-44de-9c99-55c6779a8c12",
          "serviceStatus": "Pending",
          "lastActive": null,
          "status": "ACTIVE",
          "createdAt": "2021-12-14T10:12:41.043Z",
          "updatedAt": "2021-12-14T10:12:41.043Z",
          "template": {
            "id": "88",
            "name": "Rotem-DNS",
            "description": "Rotem-testing-DNS",
            "urlPattern": "https://rotem-gateway.free.beeceptor.com/{{API_ID}}/hhh",
            "status": "ACTIVE",
            "isCanBeDeleted": true,
            "createdAt": "2021-10-13T15:30:20.529Z",
            "updatedAt": "2021-12-22T10:04:32.332Z",
            "templateParams": [
              {
                "id": "171",
                "codeTemplateId": 88,
                "paramName": "X-RAPIDAPI-KEY",
                "paramValue": "{{ X-RAPIDAPI-KEY }}",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-12-22T08:50:18.757Z",
                "updatedAt": "2021-12-22T10:04:32.302Z"
              },
              {
                "id": "170",
                "codeTemplateId": 88,
                "paramName": "PATH",
                "paramValue": "{{ PATH }}",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-12-22T08:50:18.757Z",
                "updatedAt": "2021-12-22T10:04:32.302Z"
              },
              {
                "id": "169",
                "codeTemplateId": 88,
                "paramName": "GW_URL",
                "paramValue": "{{ GW_URL }}",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-12-22T08:50:18.757Z",
                "updatedAt": "2021-12-22T10:04:32.303Z"
              },
              {
                "id": "168",
                "codeTemplateId": 88,
                "paramName": "TENANT_NAME",
                "paramValue": "{{ TENANT_NAME }}",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-12-22T08:50:18.757Z",
                "updatedAt": "2021-12-22T10:04:32.303Z"
              },
              {
                "id": "165",
                "codeTemplateId": 88,
                "paramName": "API_ID",
                "paramValue": "{{ API_ID }}",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-12-22T08:39:20.942Z",
                "updatedAt": "2021-12-22T10:04:32.303Z"
              }
            ]
          }
        },
        {
          "id": "216",
          "APIGatewayCodeTemplateId": 86,
          "dns": "hazantest5",
          "type": "rAPIdAPI",
          "ip": null,
          "version": null,
          "deploymentKey": "9a724f6d-3bc3-4450-8a19-807c21fc0dad",
          "serviceStatus": "Pending",
          "lastActive": null,
          "status": "ACTIVE",
          "createdAt": "2021-12-26T10:29:58.022Z",
          "updatedAt": "2021-12-26T10:29:58.022Z",
          "template": {
            "id": "86",
            "name": "daniels test template",
            "description": "daniels test template",
            "urlPattern": "https://.lol.{{GW_URL}}{{API_ID}}{{ PATH }}",
            "status": "ACTIVE",
            "isCanBeDeleted": true,
            "createdAt": "2021-07-26T09:00:03.000Z",
            "updatedAt": "2021-07-26T09:00:03.000Z",
            "templateParams": [
              {
                "id": "158",
                "codeTemplateId": 86,
                "paramName": "X-RapidAPI-Key",
                "paramValue": "{{x-rAPIdAPI-key}}",
                "paramDescription": "aaa",
                "status": "ACTIVE",
                "createdAt": "2021-07-26T09:00:03.000Z",
                "updatedAt": "2021-07-26T09:00:03.000Z"
              },
              {
                "id": "159",
                "codeTemplateId": 86,
                "paramName": "X-RapidAPI-Host",
                "paramValue": "{{API_ID}}.{{TENANT_NAME}}.{{GW_URL}}",
                "paramDescription": "sss",
                "status": "ACTIVE",
                "createdAt": "2021-07-26T09:00:03.000Z",
                "updatedAt": "2021-07-26T09:00:03.000Z"
              },
              {
                "id": "160",
                "codeTemplateId": 86,
                "paramName": "sss",
                "paramValue": "ddd",
                "paramDescription": "fff",
                "status": "ACTIVE",
                "createdAt": "2021-07-26T09:00:03.000Z",
                "updatedAt": "2021-07-26T09:00:03.000Z"
              }
            ]
          }
        },
        {
          "id": "217",
          "APIGatewayCodeTemplateId": 87,
          "dns": "hazantest6",
          "type": "rAPIdAPI",
          "ip": null,
          "version": null,
          "deploymentKey": "65a71718-5441-4b09-afa9-bc5534412758",
          "serviceStatus": "Pending",
          "lastActive": null,
          "status": "ACTIVE",
          "createdAt": "2021-12-29T14:30:04.797Z",
          "updatedAt": "2021-12-29T14:30:04.797Z",
          "template": {
            "id": "87",
            "name": "rAPIdAPI-default-template",
            "description": "RapidAPI Gateway Default Code Template",
            "urlPattern": "https://{{API_ID}}.p.rAPIdAPI.xyz{{ PATH }}",
            "status": "ACTIVE",
            "isCanBeDeleted": true,
            "createdAt": "2021-07-26T17:46:45.000Z",
            "updatedAt": "2021-07-26T17:46:45.000Z",
            "templateParams": [
              {
                "id": "161",
                "codeTemplateId": 87,
                "paramName": "X-RapidAPI-Key",
                "paramValue": "{{x-rAPIdAPI-key}}",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-07-26T17:46:45.000Z",
                "updatedAt": "2021-07-27T13:30:28.000Z"
              },
              {
                "id": "162",
                "codeTemplateId": 87,
                "paramName": "X-RapidAPI-Host",
                "paramValue": "{{API_ID}}.{{TENANT_NAME}}.rAPIdAPI.xyz",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-07-26T17:46:45.000Z",
                "updatedAt": "2021-07-27T13:30:28.000Z"
              }
            ]
          }
        },
        {
          "id": "218",
          "APIGatewayCodeTemplateId": 88,
          "dns": "hazantest7",
          "type": "rAPIdAPI",
          "ip": null,
          "version": null,
          "deploymentKey": "58480bdc-ce59-4c6b-b025-d6aa70d8c748",
          "serviceStatus": "Active",
          "lastActive": null,
          "status": "ACTIVE",
          "createdAt": "2022-01-16T16:02:43.512Z",
          "updatedAt": "2022-01-23T12:54:57.084Z",
          "template": {
            "id": "88",
            "name": "Rotem-DNS",
            "description": "Rotem-testing-DNS",
            "urlPattern": "https://rotem-gateway.free.beeceptor.com/{{API_ID}}/hhh",
            "status": "ACTIVE",
            "isCanBeDeleted": true,
            "createdAt": "2021-10-13T15:30:20.529Z",
            "updatedAt": "2021-12-22T10:04:32.332Z",
            "templateParams": [
              {
                "id": "171",
                "codeTemplateId": 88,
                "paramName": "X-RAPIDAPI-KEY",
                "paramValue": "{{ X-RAPIDAPI-KEY }}",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-12-22T08:50:18.757Z",
                "updatedAt": "2021-12-22T10:04:32.302Z"
              },
              {
                "id": "170",
                "codeTemplateId": 88,
                "paramName": "PATH",
                "paramValue": "{{ PATH }}",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-12-22T08:50:18.757Z",
                "updatedAt": "2021-12-22T10:04:32.302Z"
              },
              {
                "id": "169",
                "codeTemplateId": 88,
                "paramName": "GW_URL",
                "paramValue": "{{ GW_URL }}",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-12-22T08:50:18.757Z",
                "updatedAt": "2021-12-22T10:04:32.303Z"
              },
              {
                "id": "168",
                "codeTemplateId": 88,
                "paramName": "TENANT_NAME",
                "paramValue": "{{ TENANT_NAME }}",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-12-22T08:50:18.757Z",
                "updatedAt": "2021-12-22T10:04:32.303Z"
              },
              {
                "id": "165",
                "codeTemplateId": 88,
                "paramName": "API_ID",
                "paramValue": "{{ API_ID }}",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-12-22T08:39:20.942Z",
                "updatedAt": "2021-12-22T10:04:32.303Z"
              }
            ]
          }
        },
        {
          "id": "220",
          "APIGatewayCodeTemplateId": 88,
          "dns": "hazantest99",
          "type": "APIgee",
          "ip": null,
          "version": null,
          "deploymentKey": "b98056b2-ee13-491a-9b20-a79030f5cffd",
          "serviceStatus": "Inactive",
          "lastActive": null,
          "status": "ACTIVE",
          "createdAt": "2022-01-18T14:15:28.129Z",
          "updatedAt": "2022-01-18T15:14:01.949Z",
          "template": {
            "id": "88",
            "name": "Rotem-DNS",
            "description": "Rotem-testing-DNS",
            "urlPattern": "https://rotem-gateway.free.beeceptor.com/{{API_ID}}/hhh",
            "status": "ACTIVE",
            "isCanBeDeleted": true,
            "createdAt": "2021-10-13T15:30:20.529Z",
            "updatedAt": "2021-12-22T10:04:32.332Z",
            "templateParams": [
              {
                "id": "171",
                "codeTemplateId": 88,
                "paramName": "X-RAPIDAPI-KEY",
                "paramValue": "{{ X-RAPIDAPI-KEY }}",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-12-22T08:50:18.757Z",
                "updatedAt": "2021-12-22T10:04:32.302Z"
              },
              {
                "id": "170",
                "codeTemplateId": 88,
                "paramName": "PATH",
                "paramValue": "{{ PATH }}",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-12-22T08:50:18.757Z",
                "updatedAt": "2021-12-22T10:04:32.302Z"
              },
              {
                "id": "169",
                "codeTemplateId": 88,
                "paramName": "GW_URL",
                "paramValue": "{{ GW_URL }}",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-12-22T08:50:18.757Z",
                "updatedAt": "2021-12-22T10:04:32.303Z"
              },
              {
                "id": "168",
                "codeTemplateId": 88,
                "paramName": "TENANT_NAME",
                "paramValue": "{{ TENANT_NAME }}",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-12-22T08:50:18.757Z",
                "updatedAt": "2021-12-22T10:04:32.303Z"
              },
              {
                "id": "165",
                "codeTemplateId": 88,
                "paramName": "API_ID",
                "paramValue": "{{ API_ID }}",
                "paramDescription": "",
                "status": "ACTIVE",
                "createdAt": "2021-12-22T08:39:20.942Z",
                "updatedAt": "2021-12-22T10:04:32.303Z"
              }
            ]
          }
        },
        {
          "id": "221",
          "APIGatewayCodeTemplateId": 92,
          "dns": "createGwTest111",
          "type": "rAPIdAPI",
          "ip": null,
          "version": null,
          "deploymentKey": "e069935c-5db3-483c-9688-b3ceba545dae",
          "serviceStatus": "Inactive",
          "lastActive": null,
          "status": "ACTIVE",
          "createdAt": "2022-01-23T12:49:42.742Z",
          "updatedAt": "2022-03-09T14:46:16.125Z",
          "template": {
            "id": "92",
            "name": "TemplateWithoutHeaders",
            "description": "TemplateWithoutHeaders",
            "urlPattern": "https://www.flflfldkkgjgk.vom",
            "status": "ACTIVE",
            "isCanBeDeleted": true,
            "createdAt": "2022-01-27T12:42:30.071Z",
            "updatedAt": "2022-02-06T12:43:35.292Z",
            "templateParams": null
          }
        },
        {
          "id": "237",
          "APIGatewayCodeTemplateId": 92,
          "dns": "string",
          "type": "rAPIdAPI",
          "ip": null,
          "version": null,
          "deploymentKey": "f099bc4f-2e8b-4ced-8a2a-49e231159684",
          "serviceStatus": "Pending",
          "lastActive": null,
          "status": "ACTIVE",
          "createdAt": "2022-03-07T15:08:29.555Z",
          "updatedAt": "2022-03-07T15:08:29.555Z",
          "template": {
            "id": "92",
            "name": "TemplateWithoutHeaders",
            "description": "TemplateWithoutHeaders",
            "urlPattern": "https://www.flflfldkkgjgk.vom",
            "status": "ACTIVE",
            "isCanBeDeleted": true,
            "createdAt": "2022-01-27T12:42:30.071Z",
            "updatedAt": "2022-02-06T12:43:35.292Z",
            "templateParams": null
          }
        },
        {
          "id": "238",
          "APIGatewayCodeTemplateId": 92,
          "dns": "dns-value",
          "type": "rAPIdAPI",
          "ip": null,
          "version": null,
          "deploymentKey": "5d97697f-3499-41d5-a57d-c96b5a6b03ff",
          "serviceStatus": "Pending",
          "lastActive": null,
          "status": "ACTIVE",
          "createdAt": "2022-03-07T15:10:54.077Z",
          "updatedAt": "2022-03-07T15:10:54.077Z",
          "template": {
            "id": "92",
            "name": "TemplateWithoutHeaders",
            "description": "TemplateWithoutHeaders",
            "urlPattern": "https://www.flflfldkkgjgk.vom",
            "status": "ACTIVE",
            "isCanBeDeleted": true,
            "createdAt": "2022-01-27T12:42:30.071Z",
            "updatedAt": "2022-02-06T12:43:35.292Z",
            "templateParams": null
          }
        },
        {
          "id": "239",
          "APIGatewayCodeTemplateId": 92,
          "dns": "dns-value",
          "type": "rAPIdAPI",
          "ip": null,
          "version": null,
          "deploymentKey": "4658cf7b-ea33-478a-80a3-5dfedc12ff1a",
          "serviceStatus": "Pending",
          "lastActive": null,
          "status": "ACTIVE",
          "createdAt": "2022-03-07T15:13:47.402Z",
          "updatedAt": "2022-03-07T15:13:47.402Z",
          "template": {
            "id": "92",
            "name": "TemplateWithoutHeaders",
            "description": "TemplateWithoutHeaders",
            "urlPattern": "https://www.flflfldkkgjgk.vom",
            "status": "ACTIVE",
            "isCanBeDeleted": true,
            "createdAt": "2022-01-27T12:42:30.071Z",
            "updatedAt": "2022-02-06T12:43:35.292Z",
            "templateParams": null
          }
        },
        {
          "id": "240",
          "APIGatewayCodeTemplateId": 92,
          "dns": "dns-value",
          "type": "rAPIdAPI",
          "ip": null,
          "version": null,
          "deploymentKey": "6555de27-a66d-45cf-a703-58d49c651c1f",
          "serviceStatus": "Pending",
          "lastActive": null,
          "status": "ACTIVE",
          "createdAt": "2022-03-07T17:07:44.415Z",
          "updatedAt": "2022-03-07T17:07:44.415Z",
          "template": {
            "id": "92",
            "name": "TemplateWithoutHeaders",
            "description": "TemplateWithoutHeaders",
            "urlPattern": "https://www.flflfldkkgjgk.vom",
            "status": "ACTIVE",
            "isCanBeDeleted": true,
            "createdAt": "2022-01-27T12:42:30.071Z",
            "updatedAt": "2022-02-06T12:43:35.292Z",
            "templateParams": null
          }
        },
        {
          "id": "243",
          "APIGatewayCodeTemplateId": 212,
          "dns": "TestNotRAPId1",
          "type": "Kong",
          "ip": null,
          "version": null,
          "deploymentKey": "d523136a-fe40-4399-86b6-62ea780237b8",
          "serviceStatus": "Inactive",
          "lastActive": null,
          "status": "ACTIVE",
          "createdAt": "2022-03-09T15:09:22.343Z",
          "updatedAt": "2022-03-09T16:10:53.348Z",
          "template": {
            "id": "212",
            "name": "updatedNamehazan1111",
            "description": "updesc",
            "urlPattern": "updatedPat",
            "status": "ACTIVE",
            "isCanBeDeleted": true,
            "createdAt": "2022-03-07T14:54:39.021Z",
            "updatedAt": "2022-03-08T16:10:12.546Z",
            "templateParams": [
              {
                "id": "276",
                "codeTemplateId": 212,
                "paramName": "testttttt",
                "paramValue": "df",
                "paramDescription": "fdf",
                "status": "ACTIVE",
                "createdAt": "2022-03-07T15:00:27.939Z",
                "updatedAt": "2022-03-08T14:48:07.112Z"
              },
              {
                "id": "275",
                "codeTemplateId": 212,
                "paramName": "ddd",
                "paramValue": "vvv",
                "paramDescription": "dddsa",
                "status": "ACTIVE",
                "createdAt": "2022-03-07T14:58:48.689Z",
                "updatedAt": "2022-03-08T14:48:07.113Z"
              }
            ]
          }
        },
        {
          "id": "244",
          "APIGatewayCodeTemplateId": 233,
          "dns": "TestRAPIdInstance",
          "type": "rAPIdAPI",
          "ip": null,
          "version": null,
          "deploymentKey": "3059509a-b1de-49b1-bc3f-22e0fa7c75fb",
          "serviceStatus": "Inactive",
          "lastActive": null,
          "status": "ACTIVE",
          "createdAt": "2022-03-09T15:09:49.000Z",
          "updatedAt": "2022-03-09T16:12:41.037Z",
          "template": {
            "id": "233",
            "name": "string",
            "description": "string",
            "urlPattern": "string",
            "status": "ACTIVE",
            "isCanBeDeleted": true,
            "createdAt": "2022-03-09T13:58:36.786Z",
            "updatedAt": "2022-03-10T12:07:07.481Z",
            "templateParams": [
              {
                "id": "296",
                "codeTemplateId": 233,
                "paramName": "dd",
                "paramValue": "dd333444",
                "paramDescription": "ds",
                "status": "ACTIVE",
                "createdAt": "2022-03-09T13:58:36.935Z",
                "updatedAt": "2022-03-10T12:07:07.472Z"
              }
            ]
          }
        },
        {
          "id": "249",
          "APIGatewayCodeTemplateId": 92,
          "dns": "string",
          "type": "rAPIdAPI",
          "ip": null,
          "version": null,
          "deploymentKey": "d00b4626-9d1c-4fef-bed9-a659728c31ed",
          "serviceStatus": "Pending",
          "lastActive": null,
          "status": "ACTIVE",
          "createdAt": "2022-03-09T15:36:56.514Z",
          "updatedAt": "2022-03-09T15:36:56.514Z",
          "template": {
            "id": "92",
            "name": "TemplateWithoutHeaders",
            "description": "TemplateWithoutHeaders",
            "urlPattern": "https://www.flflfldkkgjgk.vom",
            "status": "ACTIVE",
            "isCanBeDeleted": true,
            "createdAt": "2022-01-27T12:42:30.071Z",
            "updatedAt": "2022-02-06T12:43:35.292Z",
            "templateParams": null
          }
        },
        {
          "id": "250",
          "APIGatewayCodeTemplateId": 92,
          "dns": "string",
          "type": "APIgee",
          "ip": null,
          "version": null,
          "deploymentKey": "0a4cef3f-608f-493c-a798-bba8de590ca1",
          "serviceStatus": "Active",
          "lastActive": null,
          "status": "ACTIVE",
          "createdAt": "2022-03-09T15:37:31.691Z",
          "updatedAt": "2022-03-09T15:37:31.691Z",
          "template": {
            "id": "92",
            "name": "TemplateWithoutHeaders",
            "description": "TemplateWithoutHeaders",
            "urlPattern": "https://www.flflfldkkgjgk.vom",
            "status": "ACTIVE",
            "isCanBeDeleted": true,
            "createdAt": "2022-01-27T12:42:30.071Z",
            "updatedAt": "2022-02-06T12:43:35.292Z",
            "templateParams": null
          }
        },
        {
          "id": "253",
          "APIGatewayCodeTemplateId": 92,
          "dns": "updated-dns-value",
          "type": "APIgee",
          "ip": null,
          "version": null,
          "deploymentKey": "4618128c-5810-4575-823d-826b9abaa434",
          "serviceStatus": "Active",
          "lastActive": null,
          "status": "ACTIVE",
          "createdAt": "2022-03-09T15:48:16.108Z",
          "updatedAt": "2022-03-10T15:15:46.009Z",
          "template": {
            "id": "92",
            "name": "TemplateWithoutHeaders",
            "description": "TemplateWithoutHeaders",
            "urlPattern": "https://www.flflfldkkgjgk.vom",
            "status": "ACTIVE",
            "isCanBeDeleted": true,
            "createdAt": "2022-01-27T12:42:30.071Z",
            "updatedAt": "2022-02-06T12:43:35.292Z",
            "templateParams": null
          }
        }
      ],
      "totalCount": 24,
      "pageInfo": {
        "hasNextPage": false,
        "hasPreviousPage": false,
        "startCursor": "WzE5Ml0=",
        "endCursor": "WzI1M10="
      }
    }
  }
}
```

</details>
