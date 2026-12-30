# Development workflow

Use a branch per reviewed, coherent task after the initial documentation commit.
1. Read task/requirements and discuss acceptance criteria.
2. Create a branch such as feat/bootstrap-health (maintainer approval for Git changes).
3. Implement small changes; tests and documentation belong with the feature.
4. Run formatting, vet, tests and race checks when applicable. Review `git diff` and `git status` for accidental secrets.
5. Propose a conventional commit such as `feat(gateway): add health endpoint`; maintainer approves staging, commit and push.
6. Open a pull request when appropriate; include what changed, why, testing results, limitations and screenshots only when applicable.

No branch protection or CI is configured yet. Contribution licensing is unresolved; external contributions should wait until a license is selected. Use synthetic examples only.
