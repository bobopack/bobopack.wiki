# Git 구조 정리

### <구조>
```
[Local] -(add)- [Stage] -(commit)- [Origin(repo)]
```
### <브랜치 관련>
```
> git diff : 변경점 확인
> git log --graph --online : git의 로그를 그래프로 확인
> git add “file_path” : 경로에 있는 파일 stage로 활성화
> git commit : 하고 나온 vi에서 제일 첫 줄 - 커밋 메시지, 두 번 엔터 - 서브 메시지
	+) 커밋시 계정 등록 --author=“user_name <user_email>”
> git push origin “branch_name” : origin branch에 변경사항 동기화
> git checkout “branch_name” : 브랜치 변경
	옵션) -b “branch_name” : 새 브랜치 생성과 변경
	+) git checkout -- "file_path" : 경로에 있는 파일의 변경점들을 원래 상태로 복구 (git status의 변경점 복구와 무시)
```
### <동기화>
```
> git pull = master에서 local로 변경사항 땡겨오기
	=) git fetch : 원격 브랜치와 동기화 시킴 (다운) 
		>> git diff “branch_name” origin/master 로 확인 가능
	+) git merge "branch_name" : 해당하는 브랜치를 기준으로, 현재 진행하는 브랜치에 변경사항(다른점)을 업데이트 함
		>> git merge origin/master 와 같이 remote git의 master로부터 현재 작업을 진행하고 있는 브랜치에 반영할 수 있음
```
### <서브>
```
> git rm --cached “file_path” : local의 파일은 그대로 두고, stage의 파일을 삭제
	+) 깃에서 받은 파일의 파일명을 변경 : 새로 변경한 파일의 이름을 add한 후 stage에서 removed 처리되어 있는 기존 이름의 파일을 지워, 파일명만 바뀐 채로 커밋할 수 있음
```
### <참고 자료>
```
책 : pro git
```