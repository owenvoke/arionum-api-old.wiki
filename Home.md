## Introduction

The Arionum API project is a custom API endpoint for the Arionum blockchain.

- [Main Arionum site](https://arionum.com)
- [Block explorer](https://arionum.info)
- [Arionum GitHub](https://github.com/arionum)

## API URL

There is a live instance of the API available. The API should always be accessed over SSL.

> https://aro-api.pxgamer.xyz

## Verbs

The API uses restful verbs.

Verb     | Description
:------- | :-----------------------------------------------------------
`GET`    | Select one or more items. Success returns `200` status code.
`POST`   | Create a new item. Success returns `201` status code.
`PUT`    | Update an item. Success returns `200` status code.
`DELETE` | Delete an item. Success returns `200` or `204` status code.

## Required Headers

You'll need to send some headers when making API calls to identify your application, set the version and set the content type to JSON.

Header         | Value
:------------- | :-----------------
`Content-Type` | `application/json`

## Pagination

Some methods are paginated. Methods with 📄 Pagination will load 1 page of 15 items by default.

In these cases, append a query string like `?page={page}` to the URL to influence the results.