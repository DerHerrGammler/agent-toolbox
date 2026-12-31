# Package-specific checks

Match all updated packages, including every package in a grouped update:

- `nx`, `@nx/*` → [Nx migrations](package-checks-nx.md).
- Angular and NestJS toolchain packages → check for bundled migrations and package updates using their upstream migration guidance; report applicable work or an information gap.
