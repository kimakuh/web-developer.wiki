AWS 코드커밋은 git 저장소이다. 우리나라 리전에 서비스가 없어서 아쉽긴 하지만 5명의 활성 사용자에게 월 1만건 50기가 이내의 저장소를 무료로 제공해 준다. 개인 용도로 사용한다면 거의 무료인 셈이다!



## 계정 설정하기 

먼저 IAM 서비스를 이용해 사용자를 만든다. 그리고  해당 사용자에게 '**AWSCodeCommitFullAccess** ' 정책을 부여한다. 일반적으로 PowerUser 또는 Admin 유저의 경우 이미 권한을 가지고 있다.  

잘 모르겠다면 http://pyrasis.com/book/TheArtOfAmazonWebServices/Chapter16/  를 참조하자.



## git 설치 

당연한 이야기지만 로컬 PC에 git이 설치되어 있어야 한다. 자세한 설명은 통과 

혹시 안 쓰신다면 SourceTree 도 한 번 사용해 보자. 강추



## ssh key 설정

터미널을 열고 아래 명령 입력한다. 이후 경로명을 입력해야 하는데  `/home/ubuntu/.ssh/codecommit_rsa` 처럼 입력하고 나머지는 공란으로 입력하지 않는다. 절대경로로 전체를 타이핑해야 하는 듯 하다. 그리고 `/home/ubuntu/` 부분은 각자의 `$HOME`경로로 바꾸어서 입력한다.

```
$ ssh-keygen
```

정상적으로 되었으면 아래 명령으로 표시되는 내용을 클립보드에 복사한다. 

```
$ cat ~/.ssh/codecommit_rsa.pub
# 맥이라면 아래 명령만으로 클립 보드에 복사까지 완료
$ cat ~/.ssh/codecommit_rsa.pub | pbcopy 
```

IAM 콘솔에서 Users - 사용자 아이디를 클릭한후 `Upload SSH pubnlic key`를 눌러 클립보드 내용을 붙여 넣는다. 

화면에서 생성된 SSH Key ID 값을 복사한다.

![](http://docs.aws.amazon.com/codecommit/latest/userguide/images/codecommit-ssh-key-id-iam.png)



로컬 pc에서 `$HOME/.ssh/config`파일을 생성하고 아래 내용을 붙여 넣는다.  **User 의 아이디는 해당 값으로 바꿔 넣어야 한다!**

```
Host git-codecommit.*.amazonaws.com
  User APKAEIBAERJR2EXAMPLE
  IdentityFile ~/.ssh/codecommit_rsa
```



생성된 파일의 권한을 다음과 같이 변경하고 정상 접속 여부를 테스트한다. 

```
chmod 600 ~/.ssh/config
```

아래와 유사한 메시지가 나오면 접속 테스트 OK

```
$ ssh git-codecommit.us-east-2.amazonaws.com
The authenticity of host 'git-codecommit.us-east-2.amazonaws.com (52.95.18.113)' can't be established.
RSA key fingerprint is SHA256:3lBlW2g5xn/NA2Ck6dyeJIrQOWvn7n8UEs56fG6ZIzQ.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added 'git-codecommit.us-east-2.amazonaws.com,52.95.18.113' (RSA) to the list of known hosts.
You have successfully authenticated over SSH. You can use Git to interact with AWS CodeCommit. Interactive shells are not supported.Connection to git-codecommit.us-east-2.amazonaws.com closed by remote host.
Connection to git-codecommit.us-east-2.amazonaws.com closed.
```



## 코드커밋 저장소 생성

AWS에서 codecommit 서비스 선택 - 지원되는 리전 선택 (내 경우는 N.virginia 선택함)

`Create repository`로 저장소 생성 

저장소 생성 후에는 Dashboard - 저장소 이름 - url -ssh 선택 및 복사 

이후 터미널에서 일반적인 저장소를 사용하는 것처럼 사용하면 된다. 

```
$ git clone 저장소주소 
# 이후 add, commit, push 등을 테스트
```

## 소감

처음 설정은 복잡하지만 한 번 세팅하면 간단하므로 오케이. 
무료라서 더욱 좋다. 

## 기타 

이 문서는 리눅스 / 맥 기준이므로 윈도우는 아래 문서를 참고한다. 

http://docs.aws.amazon.com/codecommit/latest/userguide/setting-up-ssh-windows.html

## 참고링크

https://aws.amazon.com/ko/codecommit/pricing/

http://docs.aws.amazon.com/codecommit/latest/userguide/setting-up-ssh-unixes.html



