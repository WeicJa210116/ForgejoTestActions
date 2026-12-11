# Forgejo Test Action

this is a repo for testing forgejo actions and pulling them from an online repo

Overlay URLs can be regular Git clone URLs. To use a directory from a GitHub
repository, append its repository-relative path and `@<branch>`, for example:

```text
https://github.com/WeicJa210116/ForgejoTestActions/overlays/testOverlay@overlays
```

The grading action loads repository configuration from
`$ATHENE_BASE_URL/api/autograding/config/$GITHUB_REPOSITORY_ID` using an OIDC
token. The action defaults `ATHENE_BASE_URL` to
`https://athene-forgejo.gametec-live.com/`; override it with the
`athene-base-url` action input when needed. Forgejo must provide
`ACTIONS_ID_TOKEN_REQUEST_URL`, `ACTIONS_ID_TOKEN_REQUEST_TOKEN`, and a
repository ID (`GITHUB_REPOSITORY_ID` or `FORGEJO_REPOSITORY_ID`).
