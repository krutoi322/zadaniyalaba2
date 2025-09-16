
Вопрос №1. Чем отличаются git commit и git commit --amend? Когда --amend опасен? <br>
	git commit - это команда для обычного коммита, а git commit --amend - создание еще одного коммита, в котором можно изменить последний коммит до --amend (заменение последнего коммита измененным). --amend опасен, когда коммит отправлен другим пользователям или в сеть потому, что его нельзя изменять после этого во избежание конфликтов. <br>

Вопрос №2. Что делает git branch -d и чем отличается от -D? <br>
	git branch -d - удаляет локальную ветку. -d и -D отличаются тем, что -d удаляет ветку только если она слита, а -D удалит ветку без каких-либо проверок. <br>

Вопрос №3. Для чего используют git checkout <branch> и git checkout <commit>? Что такое «detached HEAD»? <br>
	git checkout <branch> используют для перехода к локальной ветке, а git checkout <commit> для перехода к коммиту через его хэш, который можно посмотреть через git log --all. detached HEAD - это когда указатель HEAD указывает напрямую на конкретный коммит и надо это для просмотра старых коммитов. <br>

Вопрос №4. В чём разница между reset --soft, --mixed (по умолчанию) и --hard? <br>
	soft - отменяет коммит и сохраняет изменения в индексе.
	mixed - отменяет коммит снимает с индекса, чтобы коммитить другие файлы.
	hard - удалить всё. <br>

Вопрос №5. Зачем нужен git revert, и чем он принципиально отличается от git reset? <br>
	git revert - создает коммит, который отменяет изменения в выбранном старом коммите. 	
	git reset - удаляет все коммиты. <br>

Вопрос №6. Что делает git merge --no-ff? Когда уместен --squash? <br>
	git merge --no-ff выполняет слияние веток всегда с отдельным коммитом слияния.
	--squash нужен при слиянии коммитов слияемой ветки в 1 общий коммит. <br>

Вопрос №7. Что происходит при git rebase <base>? Как безопасно прервать ребейз? <br>
	git rebase переносит коммиты текущей ветки в конец другой и выравнивает историю для красивого и понятного отображения коммитов и тегов.
	git rebase --abort является самым безопасным способом прервать ребейз + вернет ветку до ребейза. <br>

Вопрос №8. Как перенести 3 конкретных коммита на текущую ветку с помощью cherry-pick? Что дают флаги -n, -x, -e? <br>
	Чтобы перенести 3 конкретных комимта на текущую ветку нужно прописать команду git cherry-pick <хэш 1 коммита> <хэш 2 коммита> <хэш 3 коммита>.
	x - добавляет в сообщение нового коммита ссылку на исходный хэш коммита.
	e - edit. Позволяет изменять сообщения коммита перед созданием.
	n - объединяет несколько cherry-pick перед коммитом. <br>

Вопрос №9. Как отменить конфликтный cherry-pick/merge/rebase? <br>
	git cherry-pick --abort
	git rebase --abort
	git merge --abort <br>

Вопрос №10. Что такое «родитель» для merge-коммита и зачем нужен git revert -m? <br>
	При слиянии 2 веток появляется еще 1 коммит, в котором лежит информация этих 2 веток. git revert -m нужен для отмены этого коммита. <br>


mkdir git-selftest && cd git-selftest <br>
git init <br>
git checkout -b main <br>
printf "Hello\n" > app.txt <br>
git add app.txt <br> 
git commit -m "c1: initial app" <br>
git tag c1 <br>
printf "Hello from main\n" > app.txt <br> 
git commit -am "c2: tweak greeting on main" <br> 
git tag c2 <br> 
git checkout -b feature/menu c1 <br>
printf "Hello from menu\n" > app.txt <br> 
git commit -am "m1: menu greeting" <br>
git tag m1 <br> 
git checkout -b feature/login c2 <br>
printf "login form\n" >> app.txt <br> 
git commit -am "f1: add login block" <br> 
echo "client-side validation" >> app.txt <br>
git commit -am "f2: login validation" <br> 
git tag f2 <br>
git checkout -b feature/promo c1 <br> 
printf "promo banner\n" >> app.txt <br>
git commit -am "p1: add promo banner" <br> 
git tag p1 <br> 
git checkout main <br> 
git log --oneline --graph --decorate --all <br> 


touch answers.md <br> 
git add answers.md <br> 
git status <br>
git restore --staged answers.md <br> 
git add . <br>
git commit -m "answers to questions" <br>
git checkout -b feature/header <br>
git branch -m feature/header feat/header <br>
git branch -vv <br>
git add app.txt <br>
git commit -m "h1: add header" <br>
git checkout main <br>
git add app.txt <br>
git commit -m "c3: add footer" <br>
git log --oneline --decorate --graph --all -- app.txt <br>
a3cee31 (HEAD -> main) c3: add footer <br>
| * efca21b (feat/header) h1: add header <br>
|/ <br>
| * 738e08f (tag: p1, feature/promo) p1: add promo banner <br>
| | * 1173468 (tag: f2, feature/login) f2: login validation <br>
| | * 3fc1463 f1: add login block <br>
| |/ <br>
|/| <br>
* | b570d56 (tag: c2) c2: tweak greeting on main <br>
|/ <br>
| * 76caa55 (tag: m1, feature/menu) m1: menu greeting <br>
|/ <br>
* f905f24 (tag: c1) c1: initial app <br>
git merge --no-ff feat/header <br>
Auto-merging app.txt <br>
CONFLICT (content): Merge conflict in app.txt <br>
Automatic merge failed; fix conflicts and then commit the result. <br>
git add app.txt <br>
git commit -m "merge: bring header" <br>
git log --oneline --graph --decorate <br>
*   f78dc3b (HEAD -> main) merge: bring header <br>
|\ <br>
| * efca21b (feat/header) h1: add header <br>
* | a3cee31 c3: add footer <br>
|/ <br>
* 82fc7c1 answers to questions <br>
* b570d56 (tag: c2) c2: tweak greeting on main <br>
* f905f24 (tag: c1) c1: initial app <br>
git revert a3cee31 <br> 
Auto-merging app.txt <br> 
CONFLICT (content): Merge conflict in app.txt <br> 
error: could not revert a3cee31... c3: add footer <br> 
hint: After resolving the conflicts, mark them with <br> 
hint: "git add/rm <pathspec>", then run <br> 
hint: "git revert --continue". <br> 
hint: You can instead skip this commit with "git revert --skip". <br> 
hint: To abort and get back to the state before "git revert", <br>
hint: run "git revert --abort". <br> 
hint: Disable this message with "git config set advice.mergeConflict false" <br>
git status <br>
git add . <br>
git commit -m "revert: remove footer" <br>
git revert --skip <br>
git status <br>
git log --oneline --all <br> 
f78dc3b (HEAD -> main) merge: bring header <br>
a3cee31 c3: add footer <br> 
efca21b (feat/header) h1: add header <br>
82fc7c1 answers to questions <br>
738e08f (tag: p1, feature/promo) p1: add promo banner <br>
1173468 (tag: f2, feature/login) f2: login validation <br>
3fc1463 f1: add login block <br>
76caa55 (tag: m1, feature/menu) m1: menu greeting <br>
b570d56 (tag: c2) c2: tweak greeting on main <br>
f905f24 (tag: c1) c1: initial app <br>
git revert a3cee31 <br>
Auto-merging app.txt <br>
CONFLICT (content): Merge conflict in app.txt <br>
error: could not revert a3cee31... c3: add footer <br> 
hint: After resolving the conflicts, mark them with <br>
hint: "git add/rm <pathspec>", then run <br>
hint: "git revert --continue". <br>
hint: You can instead skip this commit with "git revert --skip". <br>
hint: To abort and get back to the state before "git revert", <br>
hint: run "git revert --abort". <br>
hint: Disable this message with "git config set advice.mergeConflict false" <br>
git add . <br>
git commit -m "revert: remove footer" <br>
On branch main <br>
You are currently reverting commit a3cee31. <br>
(all conflicts fixed: run "git revert --continue") <br>
(use "git revert --skip" to skip this patch) <br>
(use "git revert --abort" to cancel the revert operation) <br>
git revert --skip <br>
git log <br>
commit f78dc3bb6042c2e3d898b2a56c3dd3e401064743 (HEAD -> main) <br>
Merge: a3cee31 efca21b <br>
Author: Miha Krutoi <SemMisha0808@mail.ru> <br>
Date:   Tue Sep 16 19:25:21 2025 +0300 <br>
 <br>
    merge: bring header <br>
<br>
commit a3cee31fd95a56274c06baac8dc1b85e572b11c9 <br> 
Author: Miha Krutoi <SemMisha0808@mail.ru> <br> 
Date:   Tue Sep 16 19:22:52 2025 +0300 <br>
<br> 
    c3: add footer <br> 
<br>
commit efca21ba357603cd31d3672edf93b86811d644ce (feat/header) <br>
Author: Miha Krutoi <SemMisha0808@mail.ru> <br>
Date:   Tue Sep 16 19:21:36 2025 +0300 <br>
<br>
    h1: add header <br>
    git revert a3ce <br>
Auto-merging app.txt <br>
CONFLICT (content): Merge conflict in app.txt <br>
error: could not revert a3cee31... c3: add footer <br>
hint: After resolving the conflicts, mark them with <br>
hint: "git add/rm <pathspec>", then run <br>
hint: "git revert --continue". <br>
hint: You can instead skip this commit with "git revert --skip". <br> 
hint: To abort and get back to the state before "git revert", <br>
hint: run "git revert --abort". <br> 
hint: Disable this message with "git config set advice.mergeConflict false" <br>
git add app.txt <br>
git revert --continue <br>
git log --oneline --graph --decorate --all <br>
* 709e943 (HEAD -> main) revert: remove footer <br>
*   f78dc3b merge: bring header <br>
|\ <br>
| * efca21b (feat/header) h1: add header <br>
* | a3cee31 c3: add footer <br>
|/ <br>
* 82fc7c1 answers to questions <br>
| * 738e08f (tag: p1, feature/promo) p1: add promo banner <br>
| | * 1173468 (tag: f2, feature/login) f2: login validation <br>
| | * 3fc1463 f1: add login block <br>
| |/ <br>
|/| <br>
* | b570d56 (tag: c2) c2: tweak greeting on main <br>
|/ <br>
| * 76caa55 (tag: m1, feature/menu) m1: menu greeting <br>
|/ <br>
* f905f24 (tag: c1) c1: initial app <br>
git log <br>
commit 709e94395197a4a6a18cb5d19e6632590e158551 (HEAD -> main) <br>
Author: Miha Krutoi <SemMisha0808@mail.ru> <br>
Date:   Tue Sep 16 19:40:38 2025 +0300 <br>
 
    revert: remove footer <br>

    This reverts commit a3cee31fd95a56274c06baac8dc1b85e572b11c9. <br>

commit f78dc3bb6042c2e3d898b2a56c3dd3e401064743 <br>
Merge: a3cee31 efca21b <br>
Author: Miha Krutoi <SemMisha0808@mail.ru> <br>
Date:   Tue Sep 16 19:25:21 2025 +0300 <br>

    merge: bring header <br>

commit a3cee31fd95a56274c06baac8dc1b85e572b11c9 <br>
Author: Miha Krutoi <SemMisha0808@mail.ru> <br>
Date:   Tue Sep 16 19:22:52 2025 +0300 <br>
git reset --hard HEAD~1 <br>
git reflog  <br>
f78dc3b (HEAD -> main) HEAD@{0}: reset: moving to HEAD~1 <br>
709e943 HEAD@{1}: commit: revert: remove footer <br>
f78dc3b (HEAD -> main) HEAD@{2}: reset: moving to f78dc3bb6042c2e3d898b2a56c3dd3e401064743 <br>
f78dc3b (HEAD -> main) HEAD@{3}: reset: moving to f78dc3bb6042c2e3d898b2a56c3dd3e401064743 <br>
f78dc3b (HEAD -> main) HEAD@{4}: commit (merge): merge: bring header <br>
a3cee31 HEAD@{5}: commit: c3: add footer <br>
82fc7c1 HEAD@{6}: checkout: moving from feat/header to main <br> 
efca21b (feat/header) HEAD@{7}: commit: h1: add header <br>
82fc7c1 HEAD@{8}: Branch: renamed refs/heads/feature/header to refs/heads/feat/header <br>
82fc7c1 HEAD@{10}: checkout: moving from main to feature/header <br>
82fc7c1 HEAD@{11}: commit: answers to questions <br>
b570d56 (tag: c2) HEAD@{12}: checkout: moving from feature/promo to main <br>
738e08f (tag: p1, feature/promo) HEAD@{13}: commit: p1: add promo banner <br>
f905f24 (tag: c1) HEAD@{14}: checkout: moving from feature/login to feature/promo <br>
1173468 (tag: f2, feature/login) HEAD@{15}: commit: f2: login validation <br>
3fc1463 HEAD@{16}: commit: f1: add login block <br>
b570d56 (tag: c2) HEAD@{17}: checkout: moving from feature/menu to feature/login <br>
76caa55 (tag: m1, feature/menu) HEAD@{18}: commit: m1: menu greeting <br>
git reflog -10 <br>
f78dc3b (HEAD -> main) HEAD@{0}: reset: moving to HEAD~1 <br>
709e943 HEAD@{1}: commit: revert: remove footer <br>
f78dc3b (HEAD -> main) HEAD@{2}: reset: moving to f78dc3bb6042c2e3d898b2a56c3dd3e401064743 <br>
f78dc3b (HEAD -> main) HEAD@{3}: reset: moving to f78dc3bb6042c2e3d898b2a56c3dd3e401064743 <br>
f78dc3b (HEAD -> main) HEAD@{4}: commit (merge): merge: bring header <br>
a3cee31 HEAD@{5}: commit: c3: add footer <br>
82fc7c1 HEAD@{6}: checkout: moving from feat/header to main <br>
efca21b (feat/header) HEAD@{7}: commit: h1: add header <br>
82fc7c1 HEAD@{8}: Branch: renamed refs/heads/feature/header to refs/heads/feat/header <br>
82fc7c1 HEAD@{10}: checkout: moving from main to feature/header <br>
git log <br>
commit f78dc3bb6042c2e3d898b2a56c3dd3e401064743 (HEAD -> main) <br>
Merge: a3cee31 efca21b <br>
Author: Miha Krutoi <SemMisha0808@mail.ru> <br>
Date:   Tue Sep 16 19:25:21 2025 +0300 <br>

    merge: bring header <br>

commit a3cee31fd95a56274c06baac8dc1b85e572b11c9 <br>
Author: Miha Krutoi <SemMisha0808@mail.ru> <br>
Date:   Tue Sep 16 19:22:52 2025 +0300 <br>

    c3: add footer <br>

commit efca21ba357603cd31d3672edf93b86811d644ce (feat/header) <br>
Author: Miha Krutoi <SemMisha0808@mail.ru> <br>
Date:   Tue Sep 16 19:21:36 2025 +0300 <br>

    h1: add header <br> 
git reset --hard 709e943 <br> 
git branch <br>
  feat/header <br>
  feature/login <br>
  feature/menu <br>
  feature/promo <br>
* main <br>
git merge feature/menu <br>
Auto-merging app.txt <br>
CONFLICT (content): Merge conflict in app.txt <br>
Automatic merge failed; fix conflicts and then commit the result. <br>
git add . <br>
git commit -m "merge: accept menu greeting" <br>
cat app.txt <br>
git checkout feature/promo <br>
 git branch <br>
  feat/header <br>
  feature/login <br>
  feature/menu <br> 
* feature/promo <br>
  main <br> 
git checkout feature/login <br>
git log <br>
commit 1173468c3dd52011d979c477912c2275e4dfb8b2 (HEAD -> feature/login, tag: f2) <br>
Author: Miha Krutoi <SemMisha0808@mail.ru> <br>
Date:   Tue Sep 16 19:12:00 2025 +0300 <br>

    f2: login validation <br>

commit 3fc1463fa0ee1c0b6e970bc6b5bc4da96dcd777b <br>
Author: Miha Krutoi <SemMisha0808@mail.ru> <br>
Date:   Tue Sep 16 19:11:51 2025 +0300 <br>

    f1: add login block <br>

commit b570d56ce73e37c882ea0b91dab2fadd5d64f964 (tag: c2) <br>
Author: Miha Krutoi <SemMisha0808@mail.ru> <br>
Date:   Tue Sep 16 19:11:07 2025 +0300 <br>

    c2: tweak greeting on main <br>
    git show f2 <br>
commit 1173468c3dd52011d979c477912c2275e4dfb8b2 (HEAD -> feature/login, tag: f2) <br>
Author: Miha Krutoi <SemMisha0808@mail.ru> <br>
Date:   Tue Sep 16 19:12:00 2025 +0300 <br>

    f2: login validation <br>

diff --git a/app.txt b/app.txt <br>
index e9996a5..e22032d 100644 <br>
--- a/app.txt <br> 
+++ b/app.txt <br>
@@ -1,2 +1,3 @@ <br>
 Hello from main <br>
 login form <br>
+client-side validation <br>
git show f2~1 <br>
commit 3fc1463fa0ee1c0b6e970bc6b5bc4da96dcd777b <br>
Author: Miha Krutoi <SemMisha0808@mail.ru> <br>
Date:   Tue Sep 16 19:11:51 2025 +0300 <br>

    f1: add login block <br>

diff --git a/app.txt b/app.txt <br>
index 5a46685..e9996a5 100644 <br>
--- a/app.txt <br>
+++ b/app.txt <br>
@@ -1 +1,2 @@ <br>
 Hello from main <br>
+login form <br>
git checkout feature/promo <br>
git cherry-pick 3fc1 1173 <br>
Auto-merging app.txt <br>
CONFLICT (content): Merge conflict in app.txt <br>
error: could not apply 3fc1463... f1: add login block <br>
hint: After resolving the conflicts, mark them with <br>
hint: "git add/rm <pathspec>", then run <br>
hint: "git cherry-pick --continue". <br>
hint: You can instead skip this commit with "git cherry-pick --skip". <br>
hint: To abort and get back to the state before "git cherry-pick", <br>
hint: run "git cherry-pick --abort". <br>
hint: Disable this message with "git config set advice.mergeConflict false" <br>
git cherry-pick --abort <br>
git cherry-pick -x 3fc1 1173 <br>
Auto-merging app.txt <br> 
CONFLICT (content): Merge conflict in app.txt <br>
error: could not apply 3fc1463... f1: add login block <br>
hint: After resolving the conflicts, mark them with <br>
hint: "git add/rm <pathspec>", then run <br>
hint: "git cherry-pick --continue". <br>
hint: You can instead skip this commit with "git cherry-pick --skip". <br>
hint: To abort and get back to the state before "git cherry-pick", <br>
hint: run "git cherry-pick --abort". <br>
hint: Disable this message with "git config set advice.mergeConflict false" <br>
git add . <br>
git commit -m "cherry-pick" <br>
git log --oneline --decorate --graph feature/promo <br>
* c8fd3dc (HEAD -> feature/promo) cherry-pick <br>
* 738e08f (tag: p1) p1: add promo banner <br>
* f905f24 (tag: c1) c1: initial app <br>
 git cherry-pick --continue <br>
Auto-merging app.txt <br>
[feature/promo aebfbf2] f2: login validation <br>
 Date: Tue Sep 16 19:12:00 2025 +0300 <br>
 1 file changed, 1 insertion(+) <br>
 git log --oneline feature/promo <br>
aebfbf2 (HEAD -> feature/promo) f2: login validation <br>
c8fd3dc cherry-pick <br>
738e08f (tag: p1) p1: add promo banner <br>
f905f24 (tag: c1) c1: initial app <br>
git rebase -i HEAD~3 <br>
git log feature/promo <br>
git commit --amend <br>
git log <br>
git log --oneline --decorate feature/promo <br>
git checkout feature/login <br>
git checkout main <br>
git log <br> 
git checkout feature/login <br>
git rebase --onto main c2 feature/login <br>
Auto-merging app.txt <br>
CONFLICT (content): Merge conflict in app.txt <br>
error: could not apply 3fc1463... f1: add login block <br> 
hint: Resolve all conflicts manually, mark them as resolved with <br>
hint: "git add/rm <conflicted_files>", then run "git rebase --continue". <br>
hint: You can instead skip this commit: run "git rebase --skip". <br>
hint: To abort and get back to the state before "git rebase", run "git rebase --abort". <br>
hint: Disable this message with "git config set advice.mergeConflict false" <br>
Could not apply 3fc1463... # f1: add login block <br>
git rebase --continue <br>
git add . <br>
git rebase --continue <br>
git log --oneline --graph --decorate --all <br>
git checkout main <br> 
git add . <br>
git commit -m "fix: urgent patch" <br>
git status <br> 
git add . <br>
git commit -m "fix: urgent patch" <br>
git log <br>
git checkout feature/promo <br>
git cherry-pick 110c <br> 
Auto-merging app.txt <br>
CONFLICT (content): Merge conflict in app.txt <br>
error: could not apply 110ce7d... fix: urgent patch <br>
hint: After resolving the conflicts, mark them with <br>
hint: "git add/rm <pathspec>", then run <br>
hint: "git cherry-pick --continue". <br>
hint: You can instead skip this commit with "git cherry-pick --skip". <br>
hint: To abort and get back to the state before "git cherry-pick", <br>
hint: run "git cherry-pick --abort". <br> 
hint: Disable this message with "git config set advice.mergeConflict false" <br>
git add . <br>
git cherry-pick --continue <br>
git checkout main <br>
git log main <br>
git checkout feature/promo <br>
git log <br> 
git checkout main <br>
git checkout main <br>
git log <br>
git revert 110c <br>
git log --oneline --graph --decorate --all <br>