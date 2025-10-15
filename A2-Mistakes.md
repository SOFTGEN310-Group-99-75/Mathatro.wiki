## Mistake #1: Pull Request Merged Without Rebasing Recent Changes

**Issue:** PR #65 (feat(auth): add unit tests for authentication) was merged without rebasing changes from two PRs (#68 and #66) that had been merged to main after PR #65 was created. This violated the workflow requirement to rebase often and update with the most recent code from the main repository before merging.

**Context:** PR #65 was created to add unit tests for the authentication functionality introduced in PR #62 (commit a796923). The intended merge sequence was for PR #65 to follow immediately after PR #62. However, the actual sequence was:
1. PR #62 merged (authentication feature - commit a796923)
2. PR #68 merged (UI modernization)
3. PR #66 merged (card functionality)  
4. PR #65 merged (authentication tests - commit f45c0cc) **without rebasing**

**Resolution:** The mistake was identified after the PR had been merged. A post-merge review confirmed no actual conflicts or integration issues existed between the authentication tests and the changes from PRs #68 and #66. However, this was a clear deviation from the prescribed workflow which requires rebasing before merging.

**Preventive Action:** 
- Team members were reminded to always check the commit history on main before finalising any PR
- Added a checklist item to our PR review process: "Has this branch been rebased with the latest main?"
- Reinforced that even if a PR is waiting for a dependency to merge, it must still be rebased if other PRs are merged in between