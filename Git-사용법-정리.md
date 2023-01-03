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
> git add “file_path” : 경로에 있는 파일 stage로 활성화
> git restore <file_path> : 경로에 있는 파일의 변경점들을 원래 상태로 복구 (git status의 변경점 복구와 무시, 수정내역 전부 사라짐)
> git restore --staged <file> : stage에 올라간 파일을 다시 local로 비활성화
> git commit : 하고 나온 vi에서 제일 첫 줄 - 커밋 메시지, 두 번 엔터 - 서브 메시지
	+) 커밋시 계정 등록 --author=“user_name <user_email>”
        옵션) --amend : 이전에 커밋이 이미 올라가있는데 추가 수정사항을 커밋할 때, 
             amend 옵션을 적용하면 이전 커밋까지 포함하는 커밋 생성 (이전 커밋 무시됨)
> git push origin “branch_name” : origin branch에 변경사항 동기화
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
> git log --graph --online : git의 로그를 그래프로 확인
        옵션) -p / --patch : 각 commit의 diff 결과를 보여줌 (-n : 최근 n만큼의 결과)
        옵션) -stat : 각 커밋의 통계 정보를 포함하여 보여줌
> git checkout : 의 기능이 switch / restore로 분화됨.
> git switch -c <branch> <commit> : commit을 지정해주지 않으면 HEAD를 사용함.
	+) <commit>의 HEAD는, HEAD뒤에 붙이는 ^개수에 따라 origin/master HEAD의 전 커밋,
                             ~n와 같이 n의 크기에 따라 origin/master HEAD의 전 커밋을 지칭한다.
```
### <머지 컨플릭 해결>
```
> git pull --rebase origin master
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
### <서브>
```
> git rm --cached “file_path” : local의 파일은 그대로 두고, stage의 파일을 삭제
	+) 깃에서 받은 파일의 파일명을 변경 : 새로 변경한 파일의 이름을 add한 후 stage에서 removed 처리되어 있는 기존 이름의 파일을 지워, 
                                      파일명만 바뀐 채로 커밋할 수 있음
        +) --cached 옵션을 제외하면 local / stage 모두 삭제됨
> git mv <file_from> <file_to> : file의 이름 변경
```
### <리모트>
```
> git remote -v : 리모트 저장소 확인 (url 포함)
> git remote add <단축 이름> <url> : 리모트 저장소를 단축 이름과 함께 추가
	+) git remote rename <이전 이름> <바꾸는 이름> : 리모트 저장소의 단축 이름을 수정
	+) git remote remove <단축 이름> : 추가한 리모트 저장소를 삭제함
> git fetch <단축 이름> : 리모트에 추가된 단축 이름을 기준으로, 리모트 저장소에서 데이터를 가져올 수 있음

```

***

### <참고 자료>
- 책 : pro git
- 링크 : [git을 공부하자](https://gist.github.com/timetobye/79b6c0bf3ecb9c6383a3f9c941510f9b#%ED%8C%8C%EC%9D%BC-%EC%83%81%ED%83%9C%EB%A5%BC-unstage%EB%A1%9C-%EB%B3%80%EA%B2%BD%ED%95%98%EA%B8%B0)
- 링크 : [git checkout](https://blog.outsider.ne.kr/1505)
- 링크 : [git conflict](https://velog.io/@ha0kim/GIT-conflict-%EC%8B%9C-%ED%95%B4%EA%B2%B0%ED%95%98%EB%8A%94-%EB%B0%A9%EB%B2%95)