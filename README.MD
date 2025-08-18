# 📘 Reference: Uploading Only `SQL/` Folder to GitHub

### 1. What Happened

1. You initialized Git at `C:\Projects` (so it tracked everything, including `Power Bi/`).
2. You committed files from inside `SQL/`, but Git still included other folders.
3. Added the GitHub remote.
4. Pushed → errors (`main` not found, remote “Initial commit”, large files >100MB).
5. Checked root with:

   ```bash
   git rev-parse --show-toplevel
   ```

   → Showed `C:\Projects` (wrong root).
6. Solution: re-init Git **inside** `C:\Projects\SQL`.

---

### 2. Clean Setup (SQL folder only)

```bash
cd C:\Projects
rmdir /s /q .git       # remove wrong git root (or delete manually)

cd C:\Projects\SQL
git init
git branch -M main
git remote add origin https://github.com/Soumyajitofficial/Atliq-SQL-Analytics-Case-Study.git

git add .
git commit -m "Initial commit (SQL folder only)"
git push -u origin main --force-with-lease
```

---

### 3. If Remote Already Has Commits

* To **replace remote** (e.g., just an “Initial commit”):

  ```bash
  git push --force-with-lease -u origin main
  ```
* To **merge with remote**:

  ```bash
  git pull --rebase --allow-unrelated-histories origin main
  # resolve any conflicts
  git push -u origin main
  ```

---

### 4. Handling Large Files (>100MB)

* **Keep them in Git (via LFS):**

  ```bash
  git lfs install
  git lfs track "*.sql"
  git add .gitattributes
  git commit -m "Track SQL with LFS"
  git lfs migrate import --include="*.sql"
  git push --force-with-lease
  ```
* **Exclude them completely:**

  ```bash
  echo "*.sql" >> .gitignore
  git add .gitignore
  git commit -m "Ignore large SQL dumps"
  git filter-repo --strip-blobs-bigger-than 100M
  git push --force-with-lease
  ```

---

### 5. Verification Checklist

* Check repo root:

  ```bash
  git rev-parse --show-toplevel
  ```

  → Should return `C:\Projects\SQL`.

* Check remote:

  ```bash
  git remote -v
  ```

* Check branch tracking:

  ```bash
  git branch -vv
  ```

---

⚡ **Rule of thumb:**
Always make sure `.git/` is where you want your project’s **root folder** to be.

---
