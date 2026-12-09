# Publish API spec to SelfDocHub

A GitHub Action that publishes an API specification from your CI to a [SelfDocHub](https://selfdochub.com) portal. Every run adds a new version of the service, and the portal builds a change log between versions.

Supported documents: OpenAPI (Swagger), AsyncAPI, OpenRPC, Arazzo and GraphQL (SDL file or introspection result). JSON and YAML are accepted. The format is detected from the document itself.

SelfDocHub is a self-hosted portal for API documentation. Try the [demo](https://demo.selfdochub.com/) or read the [documentation](https://selfdochub.com/documentation).

## Usage

```yaml
name: Publish API docs
on:
  push:
    branches: [main]

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: SelfDocHub/publish-action@v1
        with:
          url: https://docs.example.com
          service: billing-api
          file: openapi.yaml
          token: ${{ secrets.DOCS_UPLOAD_TOKEN }}
```

Create the service in the portal first and copy its upload token into the repository secret `DOCS_UPLOAD_TOKEN` (Settings, Secrets and variables, Actions). Never put the token into the workflow file.

### Publish a branch

Pass `branch` to publish the version to a documentation branch. A version becomes the current one only when its branch matches the main branch of the service, so branch builds never change what everyone else sees.

```yaml
      - uses: SelfDocHub/publish-action@v1
        with:
          url: https://docs.example.com
          service: billing-api
          file: openapi.yaml
          token: ${{ secrets.DOCS_UPLOAD_TOKEN }}
          branch: ${{ github.head_ref || github.ref_name }}
```

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `url` | yes | | Base URL of your SelfDocHub portal |
| `service` | yes | | Slug of the service |
| `token` | yes | | Upload token of the service |
| `file` | yes | | Path to the specification file |
| `branch` | no | `main` | Documentation branch |

## How it works

The action sends the file as it is to `POST {url}/api/v1/services/{service}/spec?branch={branch}` with the `Authorization: Bearer` header. The step fails if the portal rejects the document, for example when it is invalid or when its format differs from the one the service was created with. The response body is printed in the log.

It needs `bash` and `curl`, which are available on GitHub-hosted Linux and macOS runners.

## License

[MIT](LICENSE)
