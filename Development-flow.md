
## Tests

```bash
art migrate:fresh --seed --env testing
php artisan optimize:clear
php artisan queue:restart

php artisan migrate:fresh --seed --env testing && art optimize:clear && art queue:restart

php artisan test --filter Feature.*.test_index*
```
Use `--coverage` option to detect the execution time:
```bash
php artisan --coverage 
```

* Avoid setUp(), initialize local variables in test functions instead.
* Move the reusable code into separate functions
* for assertJsonStructure() data use separate function e.g. private function getRequiredUnitResourceFields()
* use @dataProvider https://blog.martinhujer.cz/how-to-use-data-providers-in-phpunit/ 
* use traits in tests


## git

### Links

https://git-scm.com/docs/git-rebase 
<br>
https://www.atlassian.com/git/tutorials/rewriting-history/git-rebase 

### Task flow

* Fork from Github/GitLab => original
* add remote … => upstream

Початок роботи над таскою

```git
git fetch upstream
git checkout -b fix/RM-1000_my_branch_name upstream/dev
```

Кінець роботи над таскою

```git
git commit -m "RM-1000 Fix some bug"
git push -u origin HEAD
# Here will be link to open MR in terminal
# Open MR with fix from link in terminal
git push
# or 
git push -f
```


### Commit message

Write comments according to 7 rules:
https://cbea.ms/git-commit/#seven-rules

### Merge

Merge conflicts
https://www.simplilearn.com/tutorials/git-tutorial/merge-conflicts-in-git


### Rebase 

https://medium.com/singlestone/a-git-workflow-using-rebase-1b1210de83e5

```git
git rebase --interactive %parent_branch%
git rebase --continue

git push origin %your_branch%
# or, if there is MR already
git push --force origin %your_branch%
```


Перед ребейзом завжди роби бекап локально, тому що можна втратити код 

```git
git checkout -b backup/%your_branch%
```

затягуй собі останню версію dev: 

```git
git checkout dev git pull upstream dev
```

повертайся на гілку МР: 

```git
git checkout RM-task-123
```

Робиш ребейз: 

```git
git rebase --interactive dev
```

```git
git checkout -b backup/%mr_branch_name%
git checkout release/v1.4.0
git pull upstream release/v1.4.0
git checkout %mr_branch_name%
git rebase --interactive release/v1.4.0
git push origin %mr_branch_name%:%mr_branch_name%
```

#### Rebase in other branch
You need to cherry-pick your commits from one branch to another.

Create a new branch from the target branch.
cherry-pick your commits from your task-1 branch
if you already has opened MR in order to prevent closing this MR
1. reset --hard your task-1  branch from your new branch
2. push force changes

Example 1:
```git
git checkout upstream/dev
git pull upstream dev
git checkout -b new
git cherry-pick task-1
git checkout task-1
git reset --hard new
git push origin task-1 --force
```

Example 2:
```git
git checkout fix/RM-5025-update-unit-updated_at-field
git branch backup/RM-5025
git fetch upstream
git reset --hard upstream/release/v1.4.0
git cherry-pick backup/RM-5025
git push -f
```
