# Releasing

Personal copies update from the latest release of this repository.

Versions are `vMAJOR.MINOR.PATCH` ([Semantic Versioning](https://semver.org)):

| Part | Use it when | Example |
|---|---|---|
| MAJOR | A copy needs manual action: incompatible data format, new required secret or setting, removed design | `v1.4.2` -> `v2.0.0` |
| MINOR | A new feature that existing kits work with unchanged | `v1.4.2` -> `v1.5.0` |
| PATCH | Bug fixes, dependency updates, chores, docs | `v1.4.2` -> `v1.4.3` |

To ship an update, push to `main`, then run **Actions -> Release -> Run workflow** and pick the part, or run:

```
gh workflow run release.yml -f bump=patch
```

Do not create, move or delete version tags by hand.

After a successful update, a copy gets the same version tag. Copies do not run pull request checks, releases or Dependabot updates.
