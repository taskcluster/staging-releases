audience: developers
level: silent
---
The platforms Taskcluster ships are now listed once, in `.platforms.yml`. The release tooling reads it, `yarn generate` writes the goreleaser targets and the generic-worker support tiers page from it, and `yarn test:meta` checks that the Go build scripts match it.
