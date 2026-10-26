# Repository map

| Path                                                                                                       | Purpose                                                                       |
| ---------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| [spec/](https://github.com/misaon/nylzo/tree/main/spec)                                                                                        | Normative protocol and shared test vectors                                    |
| [internal/core](https://github.com/misaon/nylzo/tree/main/internal/core), [web/core](https://github.com/misaon/nylzo/tree/main/web/core)                                           | Go and TypeScript protocol implementations                                    |
| [internal/pepper](https://github.com/misaon/nylzo/tree/main/internal/pepper)                                                                   | Purpose-separated server keys and pepper rotation                             |
| [internal/store](https://github.com/misaon/nylzo/tree/main/internal/store)                                                                     | SQLite and file-storage adapters and shared storage tests                     |
| [internal/server](https://github.com/misaon/nylzo/tree/main/internal/server)                                                                   | HTTP endpoints, limits, proof of work, headers, cleanup, and embedded client  |
| [cmd/nylzo](https://github.com/misaon/nylzo/tree/main/cmd/nylzo), [internal/cli](https://github.com/misaon/nylzo/tree/main/internal/cli), [internal/client](https://github.com/misaon/nylzo/tree/main/internal/client) | CLI, server commands, and HTTP client                                         |
| [web/app](https://github.com/misaon/nylzo/tree/main/web/app)                                                                                   | Svelte web client with English and Czech interfaces                           |
| [web/e2e](https://github.com/misaon/nylzo/tree/main/web/e2e)                                                                                   | Playwright tests, including CLI/browser interoperability                      |
| [skills/nylzo](https://github.com/misaon/nylzo/tree/main/skills/nylzo)                                                                         | Agent Skills instructions for using the CLI                                   |
| [deploy/compose](https://github.com/misaon/nylzo/tree/main/deploy/compose)                                                                     | Self-hosting example with Caddy and Docker secrets                            |
| [assets/brand](https://github.com/misaon/nylzo/tree/main/assets/brand)                                                                         | Official light/dark logos and brand colors                                    |
| [.github/](https://github.com/misaon/nylzo/tree/main/.github), [.goreleaser.yaml](https://github.com/misaon/nylzo/blob/main/.goreleaser.yaml)                                      | CI, community forms, dependency updates, and release configuration            |
| [docs/](https://github.com/misaon/nylzo/tree/main/docs)                                                                                                | Reviewed documentation sources, operations, governance, designs, and research |

Start with [Development](https://github.com/misaon/nylzo/wiki/Development) to run the project or [Contributing](https://github.com/misaon/nylzo/wiki/Contributing) to submit a change. Earlier research and design documents may be in Czech; current user and contributor guides are in English.

---

[Edit this page through a pull request](https://github.com/misaon/nylzo/blob/main/docs/wiki/Repository-map.md).
