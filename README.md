# Bagatheeshwar-A---111924CB01006

## Week 6: Advanced Branching and History

### 1. Merge vs Rebase

Merge keeps both histories and adds a merge commit. Rebase replays commits on top of main, giving a straight line with new commit IDs.

**After merge**

```
*   cad1537 Merge branch 'main' into feature-merge
|\  
| * 0623cc4 Add notes
* | 165d54b Add search box
* | 445fd78 Add login form
|/  
* 23561bf Initial commit
```

**After rebase**

```
* 239a5d4 Add search box
* 6b2e3be Add login form
* 0623cc4 Add notes
* 23561bf Initial commit
```

### 2. Cherry-pick

Only the bug-fix commit was copied from experiment to main.

**experiment branch**

```
* dea4591 More WIP
* 88d9ada Fix crash on startup
* 1f268ba WIP experiment
* 0623cc4 Add notes
* 23561bf Initial commit
```

**main after cherry-pick**

```
* 02d82d3 Fix crash on startup
* 0623cc4 Add notes
* 23561bf Initial commit
```

### 3. Interactive rebase

Used git rebase -i HEAD~4 to reorder commits and squash the small fixes.

**Before**

```
* 0255e0c oops
* df60477 fix typo
* 00bcc5f Add settings page
* 0801b6d Add profile page
* 02d82d3 Fix crash on startup
* 0623cc4 Add notes
* 23561bf Initial commit
```

**After**

```
* 708a290 Add settings page
* c138d1a Add profile page
* 02d82d3 Fix crash on startup
* 0623cc4 Add notes
* 23561bf Initial commit
```
