# p6m7g8-actions/p6-action-lint

- [p6m7g8-actions/p6-action-lint](#p6m7g8-actionsp6-action-lint)
  - [Inputs](#inputs)
  - [Usage](#usage)

Composite action that runs actionlint on the GitHub Actions workflows of the calling repository.

## Inputs

| Input | Description | Required | Default |
| ----- | ----------- | -------- | ------- |
| `gh_token` | GitHub Token | yes | |
| `actionlint` | Runs actionlint on workflows | no | `true` |

## Usage

```yml
      - name: Lint Actions
        uses: p6m7g8-actions/p6-action-lint@main
        with:
          gh_token: ${{ secrets.GITHUB_TOKEN }}
```
