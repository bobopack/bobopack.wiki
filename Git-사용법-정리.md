# Git 구조 정리

### <구조>
```
[Local] -(add)- [Stage] -(commit)- [Origin(repo)]

HEAD : 현재 branch가 보고 있는 가장 최신의 commit (최신 commit의 hash 값)
```
### <수정사항 관련>
```
> git diff : 변경점 확인
        옵션) --staged / --cached : staging에 올라가있는 파일에 대한 diff 확인
        +) git diff A B : AtoB의 상태를 나타냄 (git diff origin/master HEAD와 같이 사용 가능)
> git add “file_path” : 경로에 있는 파일 stage로 활성화
> git restore <file_path> : 경로에 있는 파일의 변경점들을 원래 상태로 복구 (git status의 변경점 복구와 무시, 수정내역 전부 사라짐)
> git restore --staged <file> : stage에 올라간 파일을 다시 local로 비활성화
> git commit : 하고 나온 vi에서 제일 첫 줄 - 커밋 메시지, 두 번 엔터 - 서브 메시지
	+) 커밋시 계정 등록 --author=“user_name <user_email>”
        옵션) --amend : 이전에 커밋이 이미 올라가있는데 추가 수정사항을 커밋할 때, 
             amend 옵션을 적용하면 이전 커밋까지 포함하는 커밋 생성 (이전 커밋 무시됨)
> git push origin “branch_name” : origin branch에 변경사항 동기화
        옵션) -u / --set-upstream : local branch를 처음 origin으로 push할 때 origin branch와 연결하여 사용하는 옵션
> git switch “branch_name” : 브랜치 변경
	옵션) -c “branch_name” : 새 브랜치 생성과 변경
        옵션) - : 가장 최근 브랜치로 이동함.
        옵션) -m / --merge <branch> : git checkout conflict 시에, 
                                     현재 branch의 변경사항을 <branch>에 merge하여 conflict를 해결함 (git diff 확인 필요)
```
### <브랜치 관리>
```
> git pull : master에서 local로 변경사항 땡겨오기
	=) git fetch : 원격 브랜치와 동기화 시킴 (다운) 
		>> git diff “branch_name” origin/master 로 확인 가능
	+) git merge "branch_name" : 해당하는 브랜치를 기준으로, 현재 진행하는 브랜치에 변경사항(다른점)을 업데이트 함
		>> git merge origin/master 와 같이 remote git의 master로부터 현재 작업을 진행하고 있는 브랜치에 반영할 수 있음
> git log --graph --oneline : git의 로그를 그래프로 확인
        옵션) -p / --patch : 각 commit의 diff 결과를 보여줌 (-n : 최근 n만큼의 결과)
        옵션) -stat : 각 커밋의 통계 정보를 포함하여 보여줌
> git checkout : 의 기능이 switch / restore로 분화됨.
> git switch -c <branch> <commit> : commit을 지정해주지 않으면 HEAD를 사용함.
	+) <commit>의 HEAD는, HEAD뒤에 붙이는 ^개수에 따라 origin/master HEAD의 전 커밋,
                             ~n와 같이 n의 크기에 따라 origin/master HEAD의 전 커밋을 지칭한다.
```

# 특정 문제상황 해결

### <머지 컨플릭 해결>
```
(1) git pull --rebase origin master : origin master를 기준으로 branch의 분기 시작점을 업데이트해준다 (merge commit을 만들지 않고 merge함)
	+) 충돌이 발생할 경우, git add / rm으로 수정해준 다음, git rebase --continue를 적용한다 
(2) git push -f / --force origin : origin branch에 rebase한 local branch 저장사항을 force-push한다
	옵션) --force-with-lease origin : force시 충돌이 나는 경우에 대해서 push하지 않는다
        +) force push는 정말 위험하므로 혼자 해결하고 있는 branch일 경우에만 사용
```
### <커밋 리셋>
```
> 이미 커밋한 내용을 취소하고 싶을 때 (로컬 마스터에서 커밋을 올렸을 경우)
  (1) git reset <commit hash> : 해당 commit을 비활성화시킴 (옵션 필수)
	옵션) --staged: commit을 취소하지만, stage의 상태는 저장하지 못하고 unstaged로 옮김
        옵션) --soft: commit을 취소하고 stage의 상태 또한 유지함

> HEAD : master 기준의 가장 마지막 merge commit
	+) HEAD~2 / HEAD^^ : master 기준 2개만큼 전의 merge commit
```
### <커밋 리버트>
```
> 머지 커밋 리버트
  (1) git log --oneline --graph : 를 이용해 취소하고자 하는 merge 변경사항의 commit hash 값을 가져옴.
	+) git show <commit hash> : 로 해당 merge commit을 구성하는 두 커밋의 상세정보 확인
  (2) git revert -m 1 <commit hash> --no-edit : 해당 merge commit의 전체 branch 변경사항을 되돌림. 
	옵션) 1: master merge / 2: branch (2는 충돌이 일어나 적용 안 됨)
        옵션) --no-edit : commit msg 추가 수정하지 않음
  (3) git show : 로 변경사항 확인 (바로 commit에 올라가 있어 push origin 하면 됨)

> 부분 커밋 리버트
  (1) git log --oneline --graph : 를 이용해 취소하고자 하는 변경사항의 commit hash 값을 가져옴.
  (2) git revert <commit hash> --no-edit : 해당 commit의 변경사항을 되돌림.
  (3) git show : 로 변경사항 확인 (바로 commit에 올라가 있어 push origin 하면 됨)

> (리셋과 동일!) HEAD : master 기준의 가장 마지막 merge commit
	+) HEAD~2 / HEAD^^ : master 기준 2개만큼 전의 merge commit
```
### <변경사항 중간 저장>
```
> git stash : 현재 branch의 변경사항 저장
> git stash list : 저장한 stash 목록들 확인
> git stash apply <stash name> : 저장했던 stash 내용을 불러온다
	옵션) --index : index 옵션을 추가해주어야 staged 상태도 불러올 수 있음
> git stash drop <stash name> : 저장했던 stash 내용을 지움
> git stash pop = apply + drop
> git stash show -p | git apply -R : 가장 최근의 git stash 되돌리기
```

# 추가 이용 부분

### <서브>
```
> git show : 현재 commit 사항 diff와 함께 모두 출력
> git rm --cached “file_path” : local의 파일은 그대로 두고, stage의 파일을 삭제
	+) 깃에서 받은 파일의 파일명을 변경 : 새로 변경한 파일의 이름을 add한 후 stage에서 removed 처리되어 있는 기존 이름의 파일을 지워, 
                                      파일명만 바뀐 채로 커밋할 수 있음
        +) --cached 옵션을 제외하면 local / stage 모두 삭제됨
> git mv <file_from> <file_to> : file의 이름 변경
```
### <리모트>
```
> git remote -v : 리모트 저장소 확인 (url 포함)
> git remote show <단축 이름> : 리모트 저장소에 있는 branch들을 모두 보여줌 (단축이름=origin)
> git remote add <단축 이름> <url> : 리모트 저장소를 단축 이름과 함께 추가
	+) git remote rename <이전 이름> <바꾸는 이름> : 리모트 저장소의 단축 이름을 수정
	+) git remote remove <단축 이름> : 추가한 리모트 저장소를 삭제함
> git fetch <단축 이름> : 리모트에 추가된 단축 이름을 기준으로, 리모트 저장소에서 데이터를 가져올 수 있음 (default=origin)

```

***

### <참고 자료>
- 책 : pro git
- 링크 : [git을 공부하자](https://gist.github.com/timetobye/79b6c0bf3ecb9c6383a3f9c941510f9b#%ED%8C%8C%EC%9D%BC-%EC%83%81%ED%83%9C%EB%A5%BC-unstage%EB%A1%9C-%EB%B3%80%EA%B2%BD%ED%95%98%EA%B8%B0)
- 링크 : [git checkout](https://blog.outsider.ne.kr/1505)
- 링크 : [git conflict](https://velog.io/@ha0kim/GIT-conflict-%EC%8B%9C-%ED%95%B4%EA%B2%B0%ED%95%98%EB%8A%94-%EB%B0%A9%EB%B2%95)