<div align="center">

# lidclosed

**A homelab that runs with the lid closed.**

Old laptops, one rack-less shelf, everything reproducible from git.

</div>

---

### What lives here

| | |
|---|---|
| 🧱 **lab** | Bare metal to a ready host: autoinstall, Ansible, Docker Compose apps |
| 🔁 **GitOps** | Push deploys to staging, a tag deploys to production, a revert rolls back |
| 🧪 **staging first** | Everything is tried on a spare ThinkPad before the real box sees it |

### Principles

- **Git is the source of truth.** No hand edits on hosts.
- **Preview before apply.** `--check --diff`, then the real run.
- **Secrets never touch the repo.**
- **Small diffs, honest PRs.** Every change says how bad it is if it's wrong.

<sub>Repositories go public here as they're ready.</sub>
