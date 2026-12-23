# Solo governance rehearsal

This public lab contains synthetic inputs only. It has no deployment target,
registry publishing step, cloud role, privileged token or service connection.
The owner is the only trusted writer. Leave the Team rehearsal in its own
repository with the independent approval requirement intact.

## What to check

Use a pull request targeting an up-to-date main branch and create a merge
commit. The Solo profile requires no reviewer. Require both GitHub Actions
checks, restrict branch deletion and force pushes, and leave bypass empty.
Check the active ruleset on GitHub separately from these files.

- `delivery template-integrity` checks GitHub's proposed merge or the actual
  main push using the [pinned upstream checker](https://github.com/SterlingAureum/startup-devops-baseline/tree/70eae6313dfaa9a137a0a2c0b0f251054b7c8992/scripts/delivery).
  New template IDs and changes to protected controls are outside this lab.
- `delivery quality-gates` requires explicit success for the exact event SHA.
  It also validates the synthetic service. Its only fields are the name
  `solo-demo` and an integer replica count from 1 to 3.

A change from 1 to 2 replicas should pass without approval. A count of 0
should fail only the aggregate. A new template with no record should fail
both checks. Close rejected proposals without merging. Recheck the pushed
tree and the actual push jobs before recording success.

## Scope

The first PR seeds the verifier against a README-only baseline. Start measuring
governance after setup. Workflow source binding identifies the reporting app.
The maintainer still controls workflow definitions and repository settings.
These tests cover normal merges under unchanged rules. They cannot establish
independent approval or protect against a compromised administrator.
