The branching model of this repo is based on the standard `feature` and `hotfix` branches, however we've a couple of branches which doesn't follow this model (and don't need to), let's explain the details:

## Next (develop)
Next is something similar to develop branch, so why is named as next? Next commits/PRs are auto-deployed on [https://next.social-chan.com](https://next.social-chan.com).

**Important: Nobody can push to this branch, only internal PRs are accepted (feature/hotfix branches).**

## Master (production)
This is always the default branch on almost all the Git-based repos, in our case, this is the default branch for auto-deploy on production ([https://social-chan.com](https://social-chan.com)).

**Important: Same as next branch, but here nobody can merge PRs, only internal PRs from next branch are accepted.**

## Feature (feature/hello-world)
Based on the feature previously planned on [Projects](https://github.com/Social-chan/design/projects) and only those tasks/issues are accepted as feature branches (take in mind, always use proper names like feature/follow-groups).

## Hotfix (hotfix/server-burning)
All the hotfixes which can be applied directly into master or next (this is always an "in case of fire").