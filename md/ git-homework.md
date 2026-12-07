## 1. Difference Between Merge Strategies

### What is Merge?

Merge ဆိုတာ branch တစ်ခုမှာ ရေးထားတဲ့ changes တွေကို နောက် branch တစ်ခုထဲ ပေါင်းထည့်တာ ဖြစ်တယ်။

ဥပမာ - `feature/login` မှာ login feature ရေးပြီးရင် `main` ထဲ merge လုပ်နိုင်တယ်။

### 1. Fast-forward Merge

- `main` မှာ feature branch ခွဲပြီးနောက် commit အသစ် မရှိတဲ့အခါ Fast-forward merge လုပ်နိုင်တယ်။
- Git က merge commit အသစ်မလုပ်ဘဲ branch pointer ကို ရှေ့တိုးပေးတယ်။
- Commit history က တစ်ကြောင်းတည်း (linear) ဖြစ်နေတယ်။

```bash
git switch main        # သို့မဟုတ် git checkout main
git merge feature/login
```

**မှတ်ရန်**
- Merge commit မရှိဘူး။
- History ရှင်းတယ်။
- Branch တစ်ခု merge လုပ်ခဲ့တာကို merge commit နဲ့ သီးသန့်မပြထားဘူး။

### 2. No-fast-forward Merge

- Fast-forward လုပ်လို့ရတဲ့အခြေအနေဖြစ်နေရင်တောင် merge commit အသစ်တစ်ခု ဖန်တီးပေးတယ်။
- ဘယ် feature branch ကို merge လုပ်ခဲ့တယ်ဆိုတာ history မှာ မြင်နိုင်တယ်။
- History က branch ခွဲပြီး ပြန်ပေါင်းထားတဲ့ပုံစံ (non-linear) ဖြစ်နိုင်တယ်။

```bash
git switch main        # သို့မဟုတ် git checkout main
git merge --no-ff feature/login
```

**မှတ်ရန်**
- Merge commit ရှိတယ်။
- Feature တစ်ခုချင်းစီရဲ့ merge history ကို မြင်နိုင်တယ်။
- History က Fast-forward ထက် ပိုရှုပ်နိုင်တယ်။

### 3. Squash Merge

- Feature branch ထဲမှာ commit အများကြီးရှိနေရင် အဲဒီ changes တွေကို commit တစ်ခုတည်းအဖြစ် စုစည်းပြီး merge လုပ်တာ။
- Main branch မှာ feature တစ်ခုအတွက် commit တစ်ခုတည်းပဲ မြင်ရမယ်။

```bash
git switch main        # သို့မဟုတ် git checkout main
git merge --squash feature/login
git commit -m "Add login feature"
```

**မှတ်ရန်**
- Feature branch ထဲက commit တစ်ခုချင်းစီကို main history မှာ မမြင်ရဘူး။
- Main history ကို ရှင်းရှင်းလင်းလင်းထားနိုင်တယ်။

### Merge Strategy အတိုချုပ်

| Strategy | History | အဓိကအချက် |
|---|---|---|
| Fast-forward | Linear | Pointer ကို ရှေ့တိုးပေးတယ် |
| No-fast-forward | Non-linear ဖြစ်နိုင် | Merge commit ဖန်တီးတယ် |
| Squash | Main မှာ linear ဖြစ်လေ့ရှိ | Commits အများကြီးကို တစ်ခုတည်းစုတယ် |

---

## 2. Cheat Sheet for Git Branching

### What is Branch?

Branch ဆိုတာ project တစ်ခုမှာ main code ကို မထိခိုက်စေဘဲ ကိုယ်လုပ်မယ့် feature သို့မဟုတ် task ကို သီးခြားလုပ်နိုင်ဖို့ အသုံးပြုတာ။

ဥပမာ -
- `main` – Main code
- `develop` – Development အတွက်
- `feature/login` – Login feature
- `hotfix/bug` – အရေးပေါ် bug ပြင်ရန်

### Basic Branch Commands

```bash
# လက်ရှိ branch ကြည့်ရန်
git branch

# Branch အသစ်ဖန်တီးရန်
git branch feature/login

# Branch အသစ်ဖန်တီးပြီး တစ်ခါတည်းပြောင်းရန်
git switch -c feature/login
# သို့မဟုတ်
git checkout -b feature/login

# Branch ပြောင်းရန်
git switch main
# သို့မဟုတ်
git checkout main

# Branch ဖျက်ရန်
git branch -d feature/login

# Branch ကို အတင်းဖျက်ရန်
git branch -D feature/login

# Remote branches ကြည့်ရန်
git branch -r
```

### 1. Git Flow

Git Flow မှာ branch အမျိုးအစား အများကြီးခွဲပြီး development နဲ့ release ကို စီမံတယ်။

အသုံးပြုတဲ့ branches -

- `main` – Production code
- `develop` – Development changes တွေ ပေါင်းတဲ့နေရာ
- `feature/*` – Feature အသစ်ရေးတဲ့ branch
- `release/*` – Release မလုပ်ခင် ပြင်ဆင်တဲ့ branch
- `hotfix/*` – Production မှာဖြစ်တဲ့ bug ကို အမြန်ပြင်တဲ့ branch

**Flow**

1. `develop` ကနေ feature branch ခွဲတယ်။
2. Feature ရေးပြီး commit လုပ်တယ်။
3. Feature branch ကို `develop` ထဲ merge လုပ်တယ်။
4. Release လုပ်ဖို့ `release` branch ခွဲတယ်။
5. Release အဆင်သင့်ဖြစ်ရင် `main` ထဲ merge လုပ်ပြီး Git tag တပ်တယ်။
6. Production မှာ bug ဖြစ်ရင် `hotfix` branch နဲ့ ပြင်တယ်။

### 2. Trunk-Based Flow

- Main branch ကို အဓိကထားပြီး development လုပ်တယ်။
- Feature branch သုံးရင်လည်း အချိန်တိုတိုပဲ ထားတယ်။
- Changes တွေကို main/trunk ထဲ မကြာခဏ ပြန်ပေါင်းတယ်။
- Long-lived branch တွေ မထားတာကြောင့် merge conflict ဖြစ်နိုင်ခြေ လျော့နိုင်တယ်။

### 3. GitHub Flow

GitHub Flow မှာ `main` branch ကို အခြေခံပြီး feature branch နဲ့ Pull Request (PR) အသုံးပြုတယ်။

**Flow**

1. `main` ကနေ feature branch ခွဲတယ်။
2. Feature ရေးပြီး commit လုပ်တယ်။
3. Remote repository ကို push လုပ်တယ်။
4. GitHub မှာ Pull Request ဖွင့်တယ်။
5. Code review လုပ်ပြီး approve ဖြစ်ရင် `main` ထဲ merge လုပ်တယ်။

```bash
git switch main                  # သို့မဟုတ် git checkout main
git pull origin main
git switch -c feature/login      # သို့မဟုတ် git checkout -b feature/login

git add .
git commit -m "Add login feature"
git push -u origin feature/login
```

### 4. GitLab Flow

GitLab Flow မှာလည်း feature branch နဲ့ Merge Request ကို အသုံးပြုတယ်။ Project ရဲ့ deployment ပုံစံအလိုက် environment တွေကို ခွဲထားနိုင်တယ်။

ဥပမာ -
- Dev
- UAT
- Production

Feature ကို develop လုပ်ပြီး review/test လုပ်ကာ သတ်မှတ်ထားတဲ့ environment တွေကို ဖြန့်ချိတယ်။

### Branching Flow အတိုချုပ်

| Flow | မှတ်ရန် |
|---|---|
| Git Flow | `main`, `develop`, `feature`, `release`, `hotfix` |
| Trunk-Based | Main/trunk ကို အခြေခံပြီး မကြာခဏ merge လုပ်တယ် |
| GitHub Flow | Feature branch + Pull Request |
| GitLab Flow | Feature branch + Merge Request + Environment flow |

---

## 3. Cheat Sheet for Time Travel

Git မှာ Time Travel ဆိုတာ အရင် commit တွေကို ပြန်ကြည့်တာ၊ အရင်အခြေအနေကို ပြန်သွားတာ၊ မှားသွားတဲ့ changes တွေကို ပြန်ပြင်တာတွေ လုပ်နိုင်တာကို ဆိုလိုတယ်။

### 1. `git log`

Commit history ကြည့်ရန်။

```bash
git log
git log --oneline
git log --oneline --graph --all
```

### 2. `git checkout` / `git switch`

အခြား branch ကို ပြောင်းနိုင်တယ်။ Commit တစ်ခုကိုလည်း ယာယီသွားကြည့်နိုင်တယ်။ (`git switch` ကို branch ပြောင်းရန် သီးသန့်အသုံးပြုပြီး `git checkout` ကိုတော့ branch ပြောင်းတာအပြင် commit နဲ့ file တွေကို ပြန်ယူရာမှာပါ အသုံးပြုနိုင်တယ်)

```bash
# Branch ပြောင်းရန်
git switch main
# သို့မဟုတ်
git checkout main

# Branch အသစ်ဖန်တီးပြီး တစ်ခါတည်းပြောင်းရန်
git switch -c feature/login
# သို့မဟုတ်
git checkout -b feature/login

# Commit တစ်ခုကို ယာယီသွားကြည့်ရန် (Detached HEAD)
git switch --detach <commit-hash>
# သို့မဟုတ်
git checkout <commit-hash>
```

Commit ကို တိုက်ရိုက်သွားကြည့်တဲ့အခါ Detached HEAD ဖြစ်တယ်။ အလုပ်ဆက်လုပ်ပြီး သိမ်းထားချင်ရင် branch အသစ်ဖန်တီးပါ။

```bash
git switch -c recovery-branch
# သို့မဟုတ်
git checkout -b recovery-branch
```

File ထဲက commit မလုပ်ရသေးတဲ့ changes တွေကို `git checkout` နဲ့လည်း ပြန်ဖယ်နိုင်တယ် (modern Git မှာတော့ `git restore` ကို အသုံးများတယ်) -

```bash
# Working directory ထဲက file changes ပြန်ဖယ်ရန်
git checkout -- <file-name>

# Commit အဟောင်းတစ်ခုထဲက file version ကို ပြန်ယူရန်
git checkout <commit-hash> -- <file-name>
```

### 3. `git restore`

File ထဲမှာ commit မလုပ်ရသေးတဲ့ changes တွေကို ပြန်ဖယ်ချင်တဲ့အခါ သုံးတယ်။

```bash
git restore <file-name>
```

Staging ထဲရောက်နေတဲ့ file ကို staging ကနေ ပြန်ထုတ်ချင်ရင် -

```bash
git restore --staged <file-name>
```

### 4. `git reset`

Commit history ကို နောက် commit တစ်ခုဆီ ပြန်ရွှေ့ချင်တဲ့အခါ သုံးတယ်။

**Soft Reset**

```bash
git reset --soft HEAD~1
```

- နောက်ဆုံး commit ကို history ကနေ ပြန်ဖယ်တယ်။
- Changes တွေ staging area ထဲမှာ ဆက်ရှိတယ်။

**Mixed Reset**

```bash
git reset --mixed HEAD~1
```

- နောက်ဆုံး commit ကို history ကနေ ပြန်ဖယ်တယ်။
- Changes တွေ staging area မှာ မရှိတော့ဘဲ working directory ထဲမှာ ဆက်ရှိတယ်။

**Hard Reset**

```bash
git reset --hard HEAD~1
```

- နောက်ဆုံး commit ကို ပြန်ဖယ်တယ်။
- Staging နဲ့ working directory ကိုပါ ပြန်ပြင်တယ်။
- သိမ်းမထားတဲ့ changes တွေ ပျောက်နိုင်တယ်။

| Reset | Staging | Working Directory |
|---|---|---|
| `--soft` | Changes ဆက်ရှိ | Changes ဆက်ရှိ |
| `--mixed` | Changes မရှိတော့ | Changes ဆက်ရှိ |
| `--hard` | ပြန်သတ်မှတ် | ပြန်သတ်မှတ် |

### 5. `git revert`

Commit တစ်ခုကို history ကနေ ဖျက်ပစ်တာမဟုတ်ဘဲ အဲဒီ commit ရဲ့ changes ကို ပြန်ပယ်ဖျက်တဲ့ commit အသစ်တစ်ခု ဖန်တီးတာ။

```bash
git revert <commit-hash>
```

Shared branch တွေမှာ commit တစ်ခုကို ပြန်ပယ်ဖျက်ချင်တဲ့အခါ အသုံးဝင်တယ်။

### 6. `git reflog`

HEAD အရင်က ဘယ် commit တွေကို ရောက်ခဲ့လဲဆိုတာ ပြန်ကြည့်နိုင်တယ်။

ဥပမာ - `git reset --hard` မှားလုပ်မိပြီး အရင် commit ကို ပြန်ရှာချင်တဲ့အခါ အသုံးဝင်တယ်။

```bash
git reflog
```

တွေ့တဲ့ commit ကနေ branch အသစ်လုပ်ပြီး ပြန်ယူနိုင်တယ်။

```bash
git switch -c recovery <commit-hash>
# သို့မဟုတ်
git checkout -b recovery <commit-hash>
```

### Time Travel အတိုချုပ်

| Command | အသုံးပြုပုံ |
|---|---|
| `git log` | Commit history ကြည့်ရန် |
| `git checkout <branch>` / `git switch <branch>` | Branch ပြောင်းရန် |
| `git checkout <hash>` / `git switch --detach <hash>` | Commit အဟောင်းကို ယာယီကြည့်ရန် |
| `git checkout -- <file>` | File changes ပြန်ဖယ်ရန် (`git checkout` ဖြင့်) |
| `git checkout <hash> -- <file>` | Commit အဟောင်းမှ file ကို ပြန်ယူရန် |
| `git restore <file>` | File changes ပြန်ဖယ်ရန် |
| `git restore --staged <file>` | Staging မှ ပြန်ထုတ်ရန် |
| `git reset --soft` | Commit ပြန်ဖယ်၊ changes ကို staging ထဲထားရန် |
| `git reset --mixed` | Commit ပြန်ဖယ်၊ changes ကို working directory ထဲထားရန် |
| `git reset --hard` | Commit နဲ့ local changes ကို ပြန်သတ်မှတ်ရန် |
| `git revert` | Commit changes ကို ပြန်ပယ်ဖျက်ရန် |
| `git reflog` | အရင် HEAD အခြေအနေတွေ ပြန်ရှာရန် |

---

## 4. Cheat Sheet for Rebase vs Merge

### Merge

Merge ဆိုတာ branch နှစ်ခုရဲ့ changes တွေကို ပေါင်းတာ။

```bash
git switch main        # သို့မဟုတ် git checkout main
git merge feature/login
```

- မူလ commits တွေကို မပြောင်းဘူး။
- `--no-ff` သုံးရင် merge commit အသစ်ရှိမယ်။
- Branch history ကို ထိန်းထားနိုင်တယ်။

### Rebase

Rebase ဆိုတာ ကိုယ့် branch ရဲ့ commits တွေကို base အသစ်တစ်ခုပေါ် ပြန်တင်တာ။

ဥပမာ - `main` မှာ commit အသစ်တွေ ရှိလာလို့ ကိုယ့် feature branch ကို latest main ပေါ် update လုပ်ချင်တဲ့အခါ။

```bash
git switch feature/login    # သို့မဟုတ် git checkout feature/login
git rebase main
```

- Commit တွေကို base အသစ်ပေါ် ပြန်တင်တယ်။
- History ကို linear ဖြစ်အောင် လုပ်နိုင်တယ်။
- Rebase လုပ်ထားတဲ့ commits တွေရဲ့ hash ပြောင်းနိုင်တယ်။

### Rebase vs Merge

| Merge | Rebase |
|---|---|
| Branch histories ကို ပေါင်းတယ် | Commits တွေကို base အသစ်ပေါ် ပြန်တင်တယ် |
| မူလ commits တွေကို မပြောင်းဘူး | Commit hash ပြောင်းနိုင်တယ် |
| Merge commit ရှိနိုင်တယ် | ပုံမှန်အားဖြင့် merge commit မရှိဘူး |
| History က non-linear ဖြစ်နိုင်တယ် | History ကို linear ဖြစ်အောင် လုပ်နိုင်တယ် |
| Shared branch တွေအတွက် သင့်တော်တယ် | ကိုယ့် feature branch ကို update လုပ်ဖို့ သင့်တော်တယ် |

### ဘယ်အချိန် Merge သုံးမလဲ?

- Team နဲ့ shared လုပ်ထားတဲ့ branch တွေကို ပေါင်းတဲ့အခါ။
- မူလ commit history ကို ထိန်းထားချင်တဲ့အခါ။
- Branch တစ်ခု merge လုပ်ခဲ့တဲ့ history ကို မြင်ချင်တဲ့အခါ။

### ဘယ်အချိန် Rebase သုံးမလဲ?

- ကိုယ့် feature branch ကို latest main နဲ့ update လုပ်ချင်တဲ့အခါ။
- Commit history ကို linear ဖြစ်စေချင်တဲ့အခါ။
- ကိုယ်ပိုင် branch မှာ history ကို ပြန်စီချင်တဲ့အခါ။

### Rebase လုပ်ပုံ

```bash
# Main ကို update လုပ်ပါ
git switch main             # သို့မဟုတ် git checkout main
git pull origin main

# Feature branch ကို ပြောင်းပါ
git switch feature/login    # သို့မဟုတ် git checkout feature/login

# Main ပေါ်မှာ rebase လုပ်ပါ
git rebase main
```

Conflict ဖြစ်ရင် file ကို ပြင်ပြီး -

```bash
git add <file-name>
git rebase --continue
```

Rebase ကို ရပ်ပြီး မူလအခြေအနေပြန်သွားချင်ရင် -

```bash
git rebase --abort
```

**သတိထားရန်:** အခြားသူတွေ အသုံးပြုနေတဲ့ shared branch ကို မညှိနှိုင်းဘဲ rebase မလုပ်သင့်ဘူး။ Rebase က commit history ကို ပြောင်းလဲနိုင်တယ်။

---

