# 6 levels of CI/CD: the full list

From The Deploy Lab reel "6 levels of CI/CD: from copying files by hand to automatic rollback". Free.

| Level | Name | How you ship | What breaks next | What to try |
|---|---|---|---|---|
| 1 | Manual deploys | Log in over SSH, upload files, restart | Steps get skipped, nobody knows what is running | Write the steps down, then turn them into a script |
| 2 | Deploy script | The same script every time, run from a laptop | Only one person can deploy; it depends on their machine | Run the script from a CI job instead of a laptop |
| 3 | Continuous integration | Every push builds and runs the tests; a red build blocks the merge | Green builds still wait for someone to deploy them | GitHub Actions, GitLab CI or Jenkins, plus branch protection that requires the check |
| 4 | Continuous delivery | Every green build goes to staging by itself; one click (an approval) sends it to production | What runs in the cluster can drift from what is in Git | Environments with required reviewers for production |
| 5 | GitOps | The cluster watches a Git repo and syncs every change; Git is the single source of truth | A bad release still reaches everyone at once | Argo CD or Flux |
| 6 | Progressive delivery | A new release goes to about 1 percent of users first (a canary); if errors go up, it rolls back by itself | Needs good metrics and alerts to judge the canary | Argo Rollouts or Flagger, with an error-rate check |

## The rule at every level

Every change goes through the same path, and you can undo it fast. Move up one level at a time.

## Learn more (official sources only)

- Argo CD: https://argo-cd.readthedocs.io/
- Flux: https://fluxcd.io/
- Argo Rollouts: https://argoproj.github.io/rollouts/
- Flagger: https://flagger.app/

Follow @thedeployailab on Instagram and The Deploy Lab on YouTube for one DevOps idea a day.
