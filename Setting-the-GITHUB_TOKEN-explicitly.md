## Explicit access token injection

By default this action reads the automatically available `github.token` value from the [github context](https://docs.github.com/en/actions/learn-github-actions/contexts#github-context) as mentioned [here](https://docs.github.com/en/actions/security-guides/automatic-token-authentication).

However if users want to provide their own token they may do so by passing a `GITHUB_TOKEN` environment variable:
```
- uses: mukunku/release-exists-action@v1.0.0
  id: check-release
  with: 
    tag: 'v1'
  env:
    GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```
