
Вопрос №1. Чем отличаются git commit и git commit --amend? Когда --amend опасен?
	git commit - это команда для обычного коммита, а git commit --amend - создание еще одного коммита, в котором можно изменить последний коммит до --amend (заменение последнего коммита измененным). --amend опасен, когда коммит отправлен другим пользователям или в сеть потому, что его нельзя изменять после этого во избежание конфликтов.

Вопрос №2. Что делает git branch -d и чем отличается от -D?
	git branch -d - удаляет локальную ветку. -d и -D отличаются тем, что -d удаляет ветку только если она слита, а -D удалит ветку без каких-либо проверок. 

Вопрос №3. Для чего используют git checkout <branch> и git checkout <commit>? Что такое «detached HEAD»?
	git checkout <branch> используют для перехода к локальной ветке, а git checkout <commit> для перехода к коммиту через его хэш, который можно посмотреть через git log --all. detached HEAD - это когда указатель HEAD указывает напрямую на конкретный коммит и надо это для просмотра старых коммитов.

Вопрос №4. В чём разница между reset --soft, --mixed (по умолчанию) и --hard?
	soft - отменяет коммит и сохраняет изменения в индексе.
	mixed - отменяет коммит снимает с индекса, чтобы коммитить другие файлы.
	hard - удалить всё.

Вопрос №5. Зачем нужен git revert, и чем он принципиально отличается от git reset?
	git revert - создает коммит, который отменяет изменения в выбранном старом коммите. 	
	git reset - удаляет все коммиты.

Вопрос №6. Что делает git merge --no-ff? Когда уместен --squash?
	git merge --no-ff выполняет слияние веток всегда с отдельным коммитом слияния.
	--squash нужен при слиянии коммитов слияемой ветки в 1 общий коммит.

Вопрос №7. Что происходит при git rebase <base>? Как безопасно прервать ребейз?
	git rebase переносит коммиты текущей ветки в конец другой и выравнивает историю для красивого и понятного отображения коммитов и тегов.
	git rebase --abort является самым безопасным способом прервать ребейз + вернет ветку до ребейза.

Вопрос №8. Как перенести 3 конкретных коммита на текущую ветку с помощью cherry-pick? Что дают флаги -n, -x, -e?
	Чтобы перенести 3 конкретных комимта на текущую ветку нужно прописать команду git cherry-pick <хэш 1 коммита> <хэш 2 коммита> <хэш 3 коммита>.
	x - добавляет в сообщение нового коммита ссылку на исходный хэш коммита.
	e - edit. Позволяет изменять сообщения коммита перед созданием.
	n - объединяет несколько cherry-pick перед коммитом.

Вопрос №9. Как отменить конфликтный cherry-pick/merge/rebase?
	git cherry-pick --abort
	git rebase --abort
	git merge --abort

Вопрос №10. Что такое «родитель» для merge-коммита и зачем нужен git revert -m?
	При слиянии 2 веток появляется еще 1 коммит, в котором лежит информация этих 2 веток. git revert -m нужен для отмены этого коммита.


mkdir git-selftest && cd git-selftest
git init
git checkout -b main
printf "Hello\n" > app.txt
git add app.txt
git commit -m "c1: initial app"
git tag c1
printf "Hello from main\n" > app.txt
git commit -am "c2: tweak greeting on main"
git tag c2
git checkout -b feature/menu c1
printf "Hello from menu\n" > app.txt
git commit -am "m1: menu greeting"
git tag m1
git checkout -b feature/login c2
printf "login form\n" >> app.txt
git commit -am "f1: add login block"
echo "client-side validation" >> app.txt
git commit -am "f2: login validation"
git tag f2
git checkout -b feature/promo c1
printf "promo banner\n" >> app.txt
git commit -am "p1: add promo banner"
git tag p1
git checkout main
git log --oneline --graph --decorate --all


touch answers.md
git add answers.md
git status
git restore --staged answers.md
git add .
git commit -m "answers to questions"
git checkout -b feature/header
git branch -m feature/header feat/header
git branch -vv
git add app.txt
git commit -m "h1: add header"
git checkout main
git add app.txt
git commit -m "c3: add footer"
git log --oneline --decorate --graph --all -- app.txt
a3cee31 (HEAD -> main) c3: add footer
| * efca21b (feat/header) h1: add header
|/
| * 738e08f (tag: p1, feature/promo) p1: add promo banner
| | * 1173468 (tag: f2, feature/login) f2: login validation
| | * 3fc1463 f1: add login block
| |/
|/|
* | b570d56 (tag: c2) c2: tweak greeting on main
|/
| * 76caa55 (tag: m1, feature/menu) m1: menu greeting
|/
* f905f24 (tag: c1) c1: initial app
git merge --no-ff feat/header
Auto-merging app.txt
CONFLICT (content): Merge conflict in app.txt
Automatic merge failed; fix conflicts and then commit the result.
git add app.txt
git commit -m "merge: bring header"
git log --oneline --graph --decorate
*   f78dc3b (HEAD -> main) merge: bring header
|\
| * efca21b (feat/header) h1: add header
* | a3cee31 c3: add footer
|/
* 82fc7c1 answers to questions
* b570d56 (tag: c2) c2: tweak greeting on main
* f905f24 (tag: c1) c1: initial app
git revert a3cee31
Auto-merging app.txt
CONFLICT (content): Merge conflict in app.txt
error: could not revert a3cee31... c3: add footer
hint: After resolving the conflicts, mark them with
hint: "git add/rm <pathspec>", then run
hint: "git revert --continue".
hint: You can instead skip this commit with "git revert --skip".
hint: To abort and get back to the state before "git revert",
hint: run "git revert --abort".
hint: Disable this message with "git config set advice.mergeConflict false"
git status
git add .
git commit -m "revert: remove footer"
git revert --skip
git status
git log --oneline --all
f78dc3b (HEAD -> main) merge: bring header
a3cee31 c3: add footer
efca21b (feat/header) h1: add header
82fc7c1 answers to questions
738e08f (tag: p1, feature/promo) p1: add promo banner
1173468 (tag: f2, feature/login) f2: login validation
3fc1463 f1: add login block
76caa55 (tag: m1, feature/menu) m1: menu greeting
b570d56 (tag: c2) c2: tweak greeting on main
f905f24 (tag: c1) c1: initial app
git revert a3cee31
Auto-merging app.txt
CONFLICT (content): Merge conflict in app.txt
error: could not revert a3cee31... c3: add footer
hint: After resolving the conflicts, mark them with
hint: "git add/rm <pathspec>", then run
hint: "git revert --continue".
hint: You can instead skip this commit with "git revert --skip".
hint: To abort and get back to the state before "git revert",
hint: run "git revert --abort".
hint: Disable this message with "git config set advice.mergeConflict false"
git add .
git commit -m "revert: remove footer"
On branch main
You are currently reverting commit a3cee31.
(all conflicts fixed: run "git revert --continue")
(use "git revert --skip" to skip this patch)
(use "git revert --abort" to cancel the revert operation)
git revert --skip
git log
commit f78dc3bb6042c2e3d898b2a56c3dd3e401064743 (HEAD -> main)
Merge: a3cee31 efca21b
Author: Miha Krutoi <SemMisha0808@mail.ru>
Date:   Tue Sep 16 19:25:21 2025 +0300

    merge: bring header

commit a3cee31fd95a56274c06baac8dc1b85e572b11c9
Author: Miha Krutoi <SemMisha0808@mail.ru>
Date:   Tue Sep 16 19:22:52 2025 +0300

    c3: add footer

commit efca21ba357603cd31d3672edf93b86811d644ce (feat/header)
Author: Miha Krutoi <SemMisha0808@mail.ru>
Date:   Tue Sep 16 19:21:36 2025 +0300

    h1: add header
    git revert a3ce
Auto-merging app.txt
CONFLICT (content): Merge conflict in app.txt
error: could not revert a3cee31... c3: add footer
hint: After resolving the conflicts, mark them with
hint: "git add/rm <pathspec>", then run
hint: "git revert --continue".
hint: You can instead skip this commit with "git revert --skip".
hint: To abort and get back to the state before "git revert",
hint: run "git revert --abort".
hint: Disable this message with "git config set advice.mergeConflict false"
git add app.txt
git revert --continue
git log --oneline --graph --decorate --all
* 709e943 (HEAD -> main) revert: remove footer
*   f78dc3b merge: bring header
|\
| * efca21b (feat/header) h1: add header
* | a3cee31 c3: add footer
|/
* 82fc7c1 answers to questions
| * 738e08f (tag: p1, feature/promo) p1: add promo banner
| | * 1173468 (tag: f2, feature/login) f2: login validation
| | * 3fc1463 f1: add login block
| |/
|/|
* | b570d56 (tag: c2) c2: tweak greeting on main
|/
| * 76caa55 (tag: m1, feature/menu) m1: menu greeting
|/
* f905f24 (tag: c1) c1: initial app
git log
commit 709e94395197a4a6a18cb5d19e6632590e158551 (HEAD -> main)
Author: Miha Krutoi <SemMisha0808@mail.ru>
Date:   Tue Sep 16 19:40:38 2025 +0300

    revert: remove footer

    This reverts commit a3cee31fd95a56274c06baac8dc1b85e572b11c9.

commit f78dc3bb6042c2e3d898b2a56c3dd3e401064743
Merge: a3cee31 efca21b
Author: Miha Krutoi <SemMisha0808@mail.ru>
Date:   Tue Sep 16 19:25:21 2025 +0300

    merge: bring header

commit a3cee31fd95a56274c06baac8dc1b85e572b11c9
Author: Miha Krutoi <SemMisha0808@mail.ru>
Date:   Tue Sep 16 19:22:52 2025 +0300
git reset --hard HEAD~1
git reflog 
f78dc3b (HEAD -> main) HEAD@{0}: reset: moving to HEAD~1
709e943 HEAD@{1}: commit: revert: remove footer
f78dc3b (HEAD -> main) HEAD@{2}: reset: moving to f78dc3bb6042c2e3d898b2a56c3dd3e401064743
f78dc3b (HEAD -> main) HEAD@{3}: reset: moving to f78dc3bb6042c2e3d898b2a56c3dd3e401064743
f78dc3b (HEAD -> main) HEAD@{4}: commit (merge): merge: bring header
a3cee31 HEAD@{5}: commit: c3: add footer
82fc7c1 HEAD@{6}: checkout: moving from feat/header to main
efca21b (feat/header) HEAD@{7}: commit: h1: add header
82fc7c1 HEAD@{8}: Branch: renamed refs/heads/feature/header to refs/heads/feat/header
82fc7c1 HEAD@{10}: checkout: moving from main to feature/header
82fc7c1 HEAD@{11}: commit: answers to questions
b570d56 (tag: c2) HEAD@{12}: checkout: moving from feature/promo to main
738e08f (tag: p1, feature/promo) HEAD@{13}: commit: p1: add promo banner
f905f24 (tag: c1) HEAD@{14}: checkout: moving from feature/login to feature/promo
1173468 (tag: f2, feature/login) HEAD@{15}: commit: f2: login validation
3fc1463 HEAD@{16}: commit: f1: add login block
b570d56 (tag: c2) HEAD@{17}: checkout: moving from feature/menu to feature/login
76caa55 (tag: m1, feature/menu) HEAD@{18}: commit: m1: menu greeting
git reflog -10
f78dc3b (HEAD -> main) HEAD@{0}: reset: moving to HEAD~1
709e943 HEAD@{1}: commit: revert: remove footer
f78dc3b (HEAD -> main) HEAD@{2}: reset: moving to f78dc3bb6042c2e3d898b2a56c3dd3e401064743
f78dc3b (HEAD -> main) HEAD@{3}: reset: moving to f78dc3bb6042c2e3d898b2a56c3dd3e401064743
f78dc3b (HEAD -> main) HEAD@{4}: commit (merge): merge: bring header
a3cee31 HEAD@{5}: commit: c3: add footer
82fc7c1 HEAD@{6}: checkout: moving from feat/header to main
efca21b (feat/header) HEAD@{7}: commit: h1: add header
82fc7c1 HEAD@{8}: Branch: renamed refs/heads/feature/header to refs/heads/feat/header
82fc7c1 HEAD@{10}: checkout: moving from main to feature/header
git log
commit f78dc3bb6042c2e3d898b2a56c3dd3e401064743 (HEAD -> main)
Merge: a3cee31 efca21b
Author: Miha Krutoi <SemMisha0808@mail.ru>
Date:   Tue Sep 16 19:25:21 2025 +0300

    merge: bring header

commit a3cee31fd95a56274c06baac8dc1b85e572b11c9
Author: Miha Krutoi <SemMisha0808@mail.ru>
Date:   Tue Sep 16 19:22:52 2025 +0300

    c3: add footer

commit efca21ba357603cd31d3672edf93b86811d644ce (feat/header)
Author: Miha Krutoi <SemMisha0808@mail.ru>
Date:   Tue Sep 16 19:21:36 2025 +0300

    h1: add header
git reset --hard 709e943
git branch
  feat/header
  feature/login
  feature/menu
  feature/promo
* main
git merge feature/menu
Auto-merging app.txt
CONFLICT (content): Merge conflict in app.txt
Automatic merge failed; fix conflicts and then commit the result.
git add .
git commit -m "merge: accept menu greeting"
cat app.txt
git checkout feature/promo
 git branch
  feat/header
  feature/login
  feature/menu
* feature/promo
  main
git checkout feature/login
git log
commit 1173468c3dd52011d979c477912c2275e4dfb8b2 (HEAD -> feature/login, tag: f2)
Author: Miha Krutoi <SemMisha0808@mail.ru>
Date:   Tue Sep 16 19:12:00 2025 +0300

    f2: login validation

commit 3fc1463fa0ee1c0b6e970bc6b5bc4da96dcd777b
Author: Miha Krutoi <SemMisha0808@mail.ru>
Date:   Tue Sep 16 19:11:51 2025 +0300

    f1: add login block

commit b570d56ce73e37c882ea0b91dab2fadd5d64f964 (tag: c2)
Author: Miha Krutoi <SemMisha0808@mail.ru>
Date:   Tue Sep 16 19:11:07 2025 +0300

    c2: tweak greeting on main
    git show f2
commit 1173468c3dd52011d979c477912c2275e4dfb8b2 (HEAD -> feature/login, tag: f2)
Author: Miha Krutoi <SemMisha0808@mail.ru>
Date:   Tue Sep 16 19:12:00 2025 +0300

    f2: login validation

diff --git a/app.txt b/app.txt
index e9996a5..e22032d 100644
--- a/app.txt
+++ b/app.txt
@@ -1,2 +1,3 @@
 Hello from main
 login form
+client-side validation
git show f2~1
commit 3fc1463fa0ee1c0b6e970bc6b5bc4da96dcd777b
Author: Miha Krutoi <SemMisha0808@mail.ru>
Date:   Tue Sep 16 19:11:51 2025 +0300

    f1: add login block

diff --git a/app.txt b/app.txt
index 5a46685..e9996a5 100644
--- a/app.txt
+++ b/app.txt
@@ -1 +1,2 @@
 Hello from main
+login form
git checkout feature/promo
git cherry-pick 3fc1 1173
Auto-merging app.txt
CONFLICT (content): Merge conflict in app.txt
error: could not apply 3fc1463... f1: add login block
hint: After resolving the conflicts, mark them with
hint: "git add/rm <pathspec>", then run
hint: "git cherry-pick --continue".
hint: You can instead skip this commit with "git cherry-pick --skip".
hint: To abort and get back to the state before "git cherry-pick",
hint: run "git cherry-pick --abort".
hint: Disable this message with "git config set advice.mergeConflict false"
git cherry-pick --abort
git cherry-pick -x 3fc1 1173
Auto-merging app.txt
CONFLICT (content): Merge conflict in app.txt
error: could not apply 3fc1463... f1: add login block
hint: After resolving the conflicts, mark them with
hint: "git add/rm <pathspec>", then run
hint: "git cherry-pick --continue".
hint: You can instead skip this commit with "git cherry-pick --skip".
hint: To abort and get back to the state before "git cherry-pick",
hint: run "git cherry-pick --abort".
hint: Disable this message with "git config set advice.mergeConflict false"
git add .
git commit -m "cherry-pick"
git log --oneline --decorate --graph feature/promo
* c8fd3dc (HEAD -> feature/promo) cherry-pick
* 738e08f (tag: p1) p1: add promo banner
* f905f24 (tag: c1) c1: initial app
 git cherry-pick --continue
Auto-merging app.txt
[feature/promo aebfbf2] f2: login validation
 Date: Tue Sep 16 19:12:00 2025 +0300
 1 file changed, 1 insertion(+)
 git log --oneline feature/promo
aebfbf2 (HEAD -> feature/promo) f2: login validation
c8fd3dc cherry-pick
738e08f (tag: p1) p1: add promo banner
f905f24 (tag: c1) c1: initial app
git rebase -i HEAD~3
git log feature/promo
git commit --amend
git log
git log --oneline --decorate feature/promo
git checkout feature/login
git checkout main
git log
git checkout feature/login
git rebase --onto main c2 feature/login 
Auto-merging app.txt
CONFLICT (content): Merge conflict in app.txt
error: could not apply 3fc1463... f1: add login block
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
hint: You can instead skip this commit: run "git rebase --skip".
hint: To abort and get back to the state before "git rebase", run "git rebase --abort".
hint: Disable this message with "git config set advice.mergeConflict false"
Could not apply 3fc1463... # f1: add login block
git rebase --continue
git add .
git rebase --continue
git log --oneline --graph --decorate --all
git checkout main
git add .
git commit -m "fix: urgent patch"
git status
git add .
git commit -m "fix: urgent patch"
git log
git checkout feature/promo
git cherry-pick 110c
Auto-merging app.txt
CONFLICT (content): Merge conflict in app.txt
error: could not apply 110ce7d... fix: urgent patch
hint: After resolving the conflicts, mark them with
hint: "git add/rm <pathspec>", then run
hint: "git cherry-pick --continue".
hint: You can instead skip this commit with "git cherry-pick --skip".
hint: To abort and get back to the state before "git cherry-pick",
hint: run "git cherry-pick --abort".
hint: Disable this message with "git config set advice.mergeConflict false"
git add .
git cherry-pick --continue
git checkout main
git log main
git checkout feature/promo
git log
git checkout main
git checkout main
git log
git revert 110c
git log --oneline --graph --decorate --all