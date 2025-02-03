# 🚀 Github to Azure DevOps Repo Migration

---

## Before Migrating Repo
- [ ] Ensure all PRs on GitHub repo are merged/closed
- [ ] Create a target repository in Azure DevOps

---

## Migration Steps

### 1. Clone the Existing Repository
```sh
git clone -- mirror https://github.com/bcbst/target-repo.git.
```
### 2. Open Local copy of Repo

```sh
cd target-repo.git
```

### 3. Copy source Repo to target repo in ado
```sh 
git push --mirror https://BCBST-EIT@dev.azure.com/Containers_Automation/_git/Containers_Automation/target-repo