### 원격 저장소를 추가
```
$ git remote add <name> <url>
$ git remote add origin
```
### 저장소를 푸시
```
$ git push <repository> <refspec>...
실행 옵션에서 한번 -u를 지정하면, 이후에는 그 브랜치명 지정을 생략할 수 있습니다.
```

```
$ git push -u origin master
Counting objects: 3, done.
Writing objects: 100% (3/3), 236 bytes | 0 bytes/s, done.
Total 3 (delta 0), reused 0 (delta 0)
To https://poorman.backlogtool.com/git/POORMAN/poorman.git
 * [new branch]      master -> master
Branch master set up to track remote branch master from origin.
```