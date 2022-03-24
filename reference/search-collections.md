---
title: 'Search Collections'
description: ''
updated: '2022-03-13T01:06:14.088Z'
group: 'Search Collections'
breadcrumb: ['Search Collections']
author: 'RapidAPI'
---

### Search Collections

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
  "term": "sport"
}
```

</details>

<details>
<summary>GraphQL: Query</summary>

```graphql
query searchCollections($term: String!) {
  searchCollections(where: { term: $term }) {
    nodes {
      id
      title
      slugifiedKey
      weight
      thumbnail
      shortDescription
      type: __typename
      __typename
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
Set-Cookie:  jwt_auth=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6Mzc5MTc0NSwibWFzaGFwZUlkIjoiNWY0NGM5YzMwOGNiMDIxMjNhODc3MWMzIiwib3JpZ2luX3NpdGUiOiJwbGF0Zm9ybS1hcGkiLCJpc05ld1VzZXIiOmZhbHNlLCJpc0F1dGhlbnRpY2F0ZWRCeVNTTyI6ZmFsc2UsImVtYWlsIjpudWxsLCJpYXQiOjE2NDYzOTcyNzcsImV4cCI6MTY3NzkzMzI3N30.DGdhVlUsrZNwU2BOYWDuoBztfN_FamOfJhHwTbK8_NI; Max-Age=31536000; Path=/; Expires=Sat, 04 Mar 2023 12:34:37 GMT; HttpOnly; Secure; SameSite=Strict, connect.sid=s%3AFRLLS9Tl-mDqOnaR4gsW17uQxc24CJHs.Wd2tZlhb9%2BFnZOHwsjcVQsgNJb%2F1NG6P0Ax0E3HiX8I; Path=/; Expires=Sat, 04 Mar 2023 12:34:37 GMT; HttpOnly
Server:  RapidAPI-1.2.8
X-Download-Options:  noopen
X-Correlation-Id:  fa695eb2-49d2-430e-be12-550c4f5102ef
X-XSS-Protection:  1; mode=block
X-RapidAPI-Region:  AWS - us-east-1
Date:  Fri, 04 Mar 2022 12:34:37 GMT
Strict-Transport-Security:  max-age=15552000; includeSubDomains
X-RapidAPI-Version:  1.2.8
Content-Length:  7990
Connection:  Close
X-Content-Type-Options:  nosniff
Etag:  W/"1f36-ojivOtxTtvYhrqaVUOn0KwLyahA"
X-DNS-Prefetch-Control:  off
X-Frame-Options:  SAMEORIGIN

```

</details>

<details>
<summary>Response Body</summary>

```json
{
  "data": {
    "searchCollections": {
      "nodes": [
        {
          "id": "collection_fb6b54d9-9f2f-4604-8f23-e17a286e7063",
          "title": "Sports Odds and Sports Betting APIs",
          "slugifiedKey": "sports-odds-betting-APIs",
          "weight": 80,
          "thumbnail": "collections/ddb49ea3-c67c-4197-a316-1a0b69e3e480.jpg",
          "shortDescription": "Lists of Sports Betting/Gambling APIs to get Sports Odds for various leagues.",
          "type": "SearchCollection",
          "__typename": "SearchCollection"
        },
        {
          "id": "collection_9e21dbad-d526-4e16-9d26-5714a8da9dec",
          "title": "Best Sports APIs",
          "slugifiedKey": "best-sports-APIs",
          "weight": 72,
          "thumbnail": "collections/4946dc0c-bc22-4e11-bf5b-b631b81f6c19.jpg",
          "shortDescription": "Top Sports APIs to get information on everything sports.",
          "type": "SearchCollection",
          "__typename": "SearchCollection"
        },
        {
          "id": "collection_269d28f9-9abc-42fb-b3aa-514d567953f4",
          "title": "Sports Data APIs for Developers",
          "slugifiedKey": "sports-data-API",
          "weight": 145,
          "thumbnail": "collections/c4997a4d-da61-437b-a0f8-baae0819a465.jpg",
          "shortDescription": "Check out the top APIs that provide sports data, from football to cricket.",
          "type": "SearchCollection",
          "__typename": "SearchCollection"
        },
        {
          "id": "collection_c9043399-b481-434a-a150-a94e0de79752",
          "title": "Top Gambling APIs",
          "slugifiedKey": "gambling-API",
          "weight": 55,
          "thumbnail": "collections/89104bf6-b6a1-4595-9028-a98ca3c67d82.jpg",
          "shortDescription": "List of Gambling APIs such as sports betting, poker, and more! ",
          "type": "SearchCollection",
          "__typename": "SearchCollection"
        },
        {
          "id": "collection_c1b98d49-3338-40dc-9cce-773d6def9088",
          "title": "ESPN API Alternative",
          "slugifiedKey": "espn-API-alternative",
          "weight": 59,
          "thumbnail": "collections/6556699a-fa38-40d3-bf13-82c66953049c.jpg",
          "shortDescription": "Check out this list of ESPN API alternatives to enrich sports data into your app or site.",
          "type": "SearchCollection",
          "__typename": "SearchCollection"
        },
        {
          "id": "collection_acbb90be-3dc2-4f30-8a25-22c832366b45",
          "title": "Top Cricket APIs",
          "slugifiedKey": "cricket-API",
          "weight": 66,
          "thumbnail": "collections/8de7f2a6-2d7b-4f34-86cd-837177463078.jpg",
          "shortDescription": "List of Cricket Sports & Scores APIs.",
          "type": "SearchCollection",
          "__typename": "SearchCollection"
        },
        {
          "id": "collection_9069585a-4a4c-4173-92d6-e2cc00bf83fb",
          "title": "Top Football (Soccer) APIs",
          "slugifiedKey": "football-soccer-APIs",
          "weight": 93,
          "thumbnail": "collections/c41e9019-9421-4f63-bfb6-1f8bc3d91d83.net/dxp9ekyn4ith/40Kd0NsdwkS2GaKKS2qasG/6eaa11cc6daf3f57e3910ec820eeedce/photo-1517466787929-bc90951d0974",
          "shortDescription": "List of the Best Football (Soccer) APIs on RapidAPI",
          "type": "SearchCollection",
          "__typename": "SearchCollection"
        },
        {
          "id": "collection_6a8a041a-5f7c-4860-a496-f0da51327977",
          "title": "Spotlight co",
          "slugifiedKey": "Spotlight col",
          "weight": 107,
          "thumbnail": null,
          "shortDescription": "Testing the spotlight feature",
          "type": "SearchCollection",
          "__typename": "SearchCollection"
        },
        {
          "id": "collection_656d5ef4-8730-4dd4-82a2-528f0380e3dc",
          "title": "SpotlightCollection",
          "slugifiedKey": "SpotlightCollection",
          "weight": 109,
          "thumbnail": null,
          "shortDescription": "SpotlightCollection",
          "type": "SearchCollection",
          "__typename": "SearchCollection"
        },
        {
          "id": "collection_0a19b719-62ec-4e0f-98c5-f108573581b8",
          "title": "Roey - Spotlight Integration tests",
          "slugifiedKey": "spotlight_tests",
          "weight": 153,
          "thumbnail": null,
          "shortDescription": null,
          "type": "SearchCollection",
          "__typename": "SearchCollection"
        },
        {
          "id": "collection_03903d68-d844-4e06-9ef9-f707beb5ea2b",
          "title": "spottesrk",
          "slugifiedKey": "spottesrk",
          "weight": 35,
          "thumbnail": null,
          "shortDescription": null,
          "type": "SearchCollection",
          "__typename": "SearchCollection"
        },
        {
          "id": "collection_d88d4a7f-1c5a-456e-83f6-35e5100ce3e7",
          "title": "Marketplace collection ",
          "slugifiedKey": "marketplace-collection",
          "weight": 22,
          "thumbnail": null,
          "shortDescription": "Some short description",
          "type": "SearchCollection",
          "__typename": "SearchCollection"
        },
        {
          "id": "collection_991225f4-2200-4d02-a008-7da8fdb4e034",
          "title": "Best Music and Audio APIs",
          "slugifiedKey": "music-APIs",
          "weight": 90,
          "thumbnail": "collections/cdd96d51-56ff-4e55-9de8-7c50c092c5a0.jpg",
          "shortDescription": "Take a look at some of the top free music APIs available like Spotify, iTunes, musiXmatch, SoundCloud & more!",
          "type": "SearchCollection",
          "__typename": "SearchCollection"
        },
        {
          "id": "collection_3a697910-4b17-4f00-857c-fce87c9b909a",
          "title": "rozman-collection",
          "slugifiedKey": "rozman-collection",
          "weight": 2,
          "thumbnail": "collections/7dd77f89-0b5a-48dc-beca-00f692c302a8.jpg",
          "shortDescription": "rozman short description",
          "type": "SearchCollection",
          "__typename": "SearchCollection"
        },
        {
          "id": "collection_1a6a195e-91ae-48e4-a0e7-aea1c943e39a",
          "title": "Greg's collection",
          "slugifiedKey": "gregs-collection",
          "weight": 10,
          "thumbnail": null,
          "shortDescription": "short desc",
          "type": "SearchCollection",
          "__typename": "SearchCollection"
        },
        {
          "id": "collection_f4338de8-9504-4de8-b8fd-73b434b6f4d0",
          "title": "Best Notes APIs",
          "slugifiedKey": "best-notes-APIs",
          "weight": 39,
          "thumbnail": "collections/48957bfa-dc1d-4e6c-a65c-d1797d67bb46.jpg",
          "shortDescription": "Take a look at the top Notes APIs that help you make to-do lists, take notes, and more!",
          "type": "SearchCollection",
          "__typename": "SearchCollection"
        },
        {
          "id": "collection_dba318b6-e789-4c2f-9f31-a8afab7fcd2a",
          "title": "List of Free APIs for Developers",
          "slugifiedKey": "list-of-free-APIs",
          "weight": 48,
          "thumbnail": "collections/b772ac60-ef82-4e77-825e-f14414d4a572.jpg",
          "shortDescription": "Check out this list of Free APIs available on RapidAPI! These are some of the best free APIs of 2019.",
          "type": "SearchCollection",
          "__typename": "SearchCollection"
        },
        {
          "id": "collection_c3cb3bcb-eca5-4975-b6c1-ea9b5ee9ac51",
          "title": "Indispensable Infrastructure APIs",
          "slugifiedKey": "top-infrastructure-APIs",
          "weight": 57,
          "thumbnail": "collections/baf75900-750e-46c3-9847-9ea0a71e62d1.jpg",
          "shortDescription": "Speed up your application development with these top infrastructure APIs.",
          "type": "SearchCollection",
          "__typename": "SearchCollection"
        },
        {
          "id": "collection_a844d0ce-210d-459e-be59-ead823ceb688",
          "title": "e collection",
          "slugifiedKey": "e collection",
          "weight": 38,
          "thumbnail": "collections/37c76b72-92ac-461e-9a4f-063447dce677.jpg",
          "shortDescription": "Humblebrag kitsch taiyaki gluten-free, affogato flannel schlitz. Polaroid food truck tbh enamel pin",
          "type": "SearchCollection",
          "__typename": "SearchCollection"
        },
        {
          "id": "collection_9ebbc6b8-73da-438f-8496-85026b0ecbd8",
          "title": "SMS APIs",
          "slugifiedKey": "sms-APIs",
          "weight": 70,
          "thumbnail": "collections/a973687f-0588-4ca5-b4b4-9da0d32072c8.jpg",
          "shortDescription": "SMS APIs provide an easy and time-efficient way for developers to implement messaging in their applications. ",
          "type": "SearchCollection",
          "__typename": "SearchCollection"
        },
        {
          "id": "collection_8cbf6aab-12d1-43c3-8991-4aad104fa8fb",
          "title": "Song Lyrics APIs",
          "slugifiedKey": "lyrics-APIs",
          "weight": 74,
          "thumbnail": "collections/59505f38-60a2-4664-8921-07b84c12c7a6.jpg",
          "shortDescription": "Use the APIs in this collection to search and analyze song lyrics!",
          "type": "SearchCollection",
          "__typename": "SearchCollection"
        },
        {
          "id": "collection_88a727d1-bf26-4649-9d55-6292b532927a",
          "title": "Best APIs for Hackathons, Useful APIs",
          "slugifiedKey": "hackathon-APIs",
          "weight": 97,
          "thumbnail": "collections/65813298-135e-4d19-8588-10c6522e2df4.jpg",
          "shortDescription": "List of APIs that are useful for Hackathons!",
          "type": "SearchCollection",
          "__typename": "SearchCollection"
        },
        {
          "id": "collection_580c56c4-e1b5-46ef-a8a8-b01d523f5145",
          "title": "Top TV APIs",
          "slugifiedKey": "tv-API",
          "weight": 119,
          "thumbnail": "collections/76f9dae7-69d7-443c-b39f-ecc5ea4d70d1.jpg",
          "shortDescription": "List of available TV Show & TV Database APIs that provide data on TV shows and episode guides.",
          "type": "SearchCollection",
          "__typename": "SearchCollection"
        },
        {
          "id": "collection_3738dfd8-af2b-4245-87da-394da6d5dcb4",
          "title": "Zloadr API Collection",
          "slugifiedKey": "zloadr-API-collection",
          "weight": 134,
          "thumbnail": "collections/3868e9c2-813b-437c-9709-70b8b4487d76.png",
          "shortDescription": "Zloadr is the crypto industry's due diligence platform.",
          "type": "SearchCollection",
          "__typename": "SearchCollection"
        }
      ]
    }
  }
}
```

</details>
