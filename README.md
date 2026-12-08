# Formdata

[![Package Version](https://img.shields.io/hexpm/v/formdata?style=for-the-badge&color=75618E)](https://hex.pm/packages/formdata)
[![Hex Docs](https://img.shields.io/website?url=https%3A%2F%2Fformdata.hexdocs.pm%2F&style=for-the-badge&label=hex&up_message=docs&up_color=FF891F&down_message=not%20found&down_color=lightgrey)](https://formdata.hexdocs.pm/)
[![Tests](https://img.shields.io/github/actions/workflow/status/whiplash-server/formdata/test.yml?branch=main&style=for-the-badge&label=tests)](https://github.com/whiplash-server/formdata/actions/workflows/test.yml)

Streamed `multipart/form-data` uploads for Pooka services. Text fields
are gathered in memory and files written to disk as they arrive, under
limits on size, parts, files and a shared disk budget. Each request gets a
private directory, and files the handler does not keep are deleted, even
if the handler crashes. With Whiplash, `formdata.handler` serves upload
routes.

## Installation

```sh
pooka add formdata
```

## Usage

```pooka
module main

import formdata
import pooka/bit_array
import pooka/http
import pooka/int

main() {
  let assert Ok(receiver) = formdata.receiver("build/uploads", formdata.defaults())
  let body =
    "--b\r\nContent-Disposition: form-data; name=\"title\"\r\n\r\nOwls\r\n"
    + "--b\r\nContent-Disposition: form-data; name=\"cover\"; filename=\"owl.png\"\r\n"
    + "Content-Type: image/png\r\n\r\nPNG...\r\n--b--\r\n"
  let assert Ok(request) = http.post("http://127.0.0.1:8000/books")
  let request = request.with_header("content-type", "multipart/form-data; boundary=b")
  let response = formdata.receive_bytes(receiver, request, bit_array.from_string(body), fn(_, form) {
    let assert Some(title) = formdata.field(form, "title")
    let assert Some(cover) = formdata.file(form, "cover")
    http.text(200, title + ", " + int.to_string(cover.size) + " bytes")
  })
  assert response.text() == Ok("Owls, 6 bytes")
}
```

## Licence

Licensed under the [Apache License, Version 2.0](LICENSE).
