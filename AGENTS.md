# py_corrector_docker

## Rules
- Follow the unified dev workflow inherited from `langlink-tech/.github` and `langlink-tech/plunet-governance`.
- Keep secrets out of git; use Infisical as the env truth and `.env.example` for placeholders only.
- Run local checks/tests before opening a PR via `gh-pr-open`.
- Pin all external GitHub Actions to 40-char commit SHAs with `# vX.Y.Z` comments.
