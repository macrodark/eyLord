# Deployment

![Build and release identity](architecture/diagrams/16-build-and-release.svg)

- Runtime: one edge function on Cloudflare, with a relational database and private object storage bound to it, and two mail workers reached through service bindings.
- The build is single-tenant: the tenant id and its database binding are compiled into the bundle.
- Build id: SHA-256 over the package sources, cut to 12 hex characters. The public health endpoint reports it.
- This documentation describes build `958a72a7dea0`.
