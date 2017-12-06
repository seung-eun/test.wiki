### Git 최초 설정
```
~/.gitconfig 파일: 특정 사용자에게만 적용되는 설정이다.
git config --global 옵션으로 이 파일을 읽고 쓸 수 있다.
```
### 사용자 정보
```
$ git config --global user.name "Poorman"
$ git config --global user.email darkq4@naver.com
```
### 편집기
```
$ git config --global core.editor vim
```

### Diff 도구
```
$ git config --global merge.tool vimdiff

설정 확인
$ git config --list
core.symlinks=false
core.autocrlf=true
core.fscache=true
color.diff=auto
color.status=auto
color.branch=auto
color.interactive=true
pack.packsizelimit=2g
help.format=html
http.sslcainfo=C:/Program Files/Git/mingw32/ssl/certs/ca-bundle.crt
diff.astextplain.textconv=astextplain
rebase.autosquash=true
credential.helper=manager
gui.recentrepo=F:/GIT
user.name=Poorman
user.email=darkq4@naver.com
core.editor=vim
merge.tool=vimdiff
core.repositoryformatversion=0
core.filemode=false
core.bare=false
core.logallrefupdates=true
core.symlinks=false
core.ignorecase=true
```
### 특정 key값 확인
```
$ git config user.name
Poorman
```