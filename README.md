# Teste-reposit-rio    
Projeto pequeno com finalidade de entender o funcionamento inicial de versionamento em git/github
--
#Passo a passo:

AzureAD+LUIZVINICIUSCASSABON@SLE212046 MINGW64 ~
## $ cd documents

AzureAD+LUIZVINICIUSCASSABON@SLE212046 MINGW64 ~/documents
##$ git clone https://github.com/LuizVCM/Teste-reposit-rio.git
Cloning into 'Teste-reposit-rio'...
remote: Enumerating objects: 4, done.
remote: Counting objects: 100% (4/4), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 4 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Receiving objects: 100% (4/4), done.

AzureAD+LUIZVINICIUSCASSABON@SLE212046 MINGW64 ~/documents
## $ cd Teste-reposit-rio

AzureAD+LUIZVINICIUSCASSABON@SLE212046 MINGW64 ~/documents/Teste-reposit-rio (main)
## $ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

AzureAD+LUIZVINICIUSCASSABON@SLE212046 MINGW64 ~/documents/Teste-reposit-rio (main)
## $ git status
On branch main
Your branch is up to date with 'origin/main'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        new-arquive.txt

nothing added to commit but untracked files present (use "git add" to track)

AzureAD+LUIZVINICIUSCASSABON@SLE212046 MINGW64 ~/documents/Teste-reposit-rio (main)
## $ git add .

AzureAD+LUIZVINICIUSCASSABON@SLE212046 MINGW64 ~/documents/Teste-reposit-rio (main)
## $ git status
On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   new-arquive.txt


AzureAD+LUIZVINICIUSCASSABON@SLE212046 MINGW64 ~/documents/Teste-reposit-rio (main)
## $ git commit -m "Criado arquivo new-arquive"
[main 9f81097] Criado arquivo new-arquive
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 new-arquive.txt

AzureAD+LUIZVINICIUSCASSABON@SLE212046 MINGW64 ~/documents/Teste-reposit-rio (main)
## $ git log
commit 9f81097fd2b0ef4d13f329de7a66a03cb6c5d69a (HEAD -> main)
Author: LuizVCM <luizvcmluizvcm@gmail.com>
Date:   Wed Feb 18 14:18:09 2026 -0300

    Criado arquivo new-arquive

commit ccf5fa859d4e01a32bef94b336c6f69c4ec81c0f (origin/main, origin/HEAD)
Author: LuizVCM <luizvcmluizvcm@gmail.com>
Date:   Wed Feb 18 13:54:08 2026 -0300

    Initial commit

AzureAD+LUIZVINICIUSCASSABON@SLE212046 MINGW64 ~/documents/Teste-reposit-rio (main)
## $ git push origin main
info: please complete authentication in your browser...
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 12 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 326 bytes | 326.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/LuizVCM/Teste-reposit-rio.git
   ccf5fa8..9f81097  main -> main

AzureAD+LUIZVINICIUSCASSABON@SLE212046 MINGW64 ~/documents/Teste-reposit-rio (main)
$
AzureAD+LUIZVINICIUSCASSABON@SLE212046 MINGW64 ~/documents/Teste-reposit-rio (main)
## $ git branch
* main

AzureAD+LUIZVINICIUSCASSABON@SLE212046 MINGW64 ~/documents/Teste-reposit-rio (main)
## $ git branch "branch-teste"

AzureAD+LUIZVINICIUSCASSABON@SLE212046 MINGW64 ~/documents/Teste-reposit-rio (main)
## $ git branch
  branch-teste
* main
AzureAD+LUIZVINICIUSCASSABON@SLE212046 MINGW64 ~/documents/Teste-reposit-rio (main)
## $ git checkout branch-teste
Switched to branch 'branch-teste'
AzureAD+LUIZVINICIUSCASSABON@SLE212046 MINGW64 ~/documents/Teste-reposit-rio (branch-teste)
$
AzureAD+LUIZVINICIUSCASSABON@SLE212046 MINGW64 ~/documents/Teste-reposit-rio (branch-teste)
## $ git add .

AzureAD+LUIZVINICIUSCASSABON@SLE212046 MINGW64 ~/documents/Teste-reposit-rio (branch-teste)
## $ git commit -m "Atualizada com sucesso!"
[branch-teste ae3f36e] Atualizada com sucesso!
 1 file changed, 1 insertion(+)

AzureAD+LUIZVINICIUSCASSABON@SLE212046 MINGW64 ~/documents/Teste-reposit-rio (branch-teste)
## $ git push origin branch-teste
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 12 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 275 bytes | 275.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
remote:
remote: Create a pull request for 'branch-teste' on GitHub by visiting:
remote:      https://github.com/LuizVCM/Teste-reposit-rio/pull/new/branch-teste
remote:
To https://github.com/LuizVCM/Teste-reposit-rio.git
 * [new branch]      branch-teste -> branch-teste




