---
layout: post
title: '윈도우 시스템에서 SSH Key로 커밋 서명 설정'
date: '2026-12-18'
category: [system]
---

## 도입

윈도우 시스템에서 Kleopatra, Gpg4win을 사용해 커밋을 서명하다보면 런타임 환경에 따라서 gpg 데몬의 startup이 늦어지는 현상을 겪게 된다. 커밋 생성 과정에서 커밋을 서명해두도록 하면, gpg 데몬의 실패는 커밋 생성이 오랫동안 지연되거나 실패하는 결과로 이어진다. 대개는 설정을 조정하거나 환경을 점검하여 완화할 수 있다.  

하지만 문제가 발생할 때마다 상황을 파악하고, 프로세스를 재시작하고, 환경 설정을 고치는 것은 결코 기분 좋은 경험은 아니다.  

## SSH Key 서명

이에 대한 해결책으로, gpg 데몬과 gpg 키 대신 ssh를 사용하는 것이 있다.  

SSH 클라이언트는 윈도우 추가 기능으로 포함되어있고, 대개 기본적으로 활성화되어있다. 아래의 명령으로 활성 상태인지 확인할 수 있다:

```powershell
Get-WindowsCapability -Online | Where-Object Name -like 'OpenSSH.Client*'
```

```
Name  : OpenSSH.Client~~~~0.0.1.0
State : Installed
```

만약 설치되어있지 않다면, 윈도우 설정의 '선택적 기능' 항목에서 OpenSSH 클라이언트를 활성화하거나 관리자 권한으로 파워쉘에서 다음의 명령어를 실행한다.   

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Client
```

<br />

`ssh-keygen` 명령으로 SSH 키를 생성한다. 

```
PS C:\Users\ShapeLayer\.ssh\keys> ssh-keygen
Generating public/private ed25519 key pair.
Enter file in which to save the key (C:\Users\ShapeLayer/.ssh/id_ed25519): ./gitsign
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in ./gitsign
Your public key has been saved in ./gitsign.pub
The key fingerprint is:
SHA256:Ut404iJzFl8+iEvTStbdwr6agbjNDFa8WJpSlCBXLdI shapelayer@DESKTOP-HNITR8G
The key's randomart image is:
+--[ED25519 256]--+
|. oo..           |
| o..E..          |
|   .o.. o +      |
|   . . X X o     |
|    + # S B .    |
|   . / O . o     |
|  . B = . .      |
|   o *   o .     |
|    . + o..      |
+----[SHA256]-----+
```

(대개의 SSH 로직이 그러하듯이, SSH 키는 파일 시스템의 지정된 경로에서 불러오므로 경로를 처음에 잘 잡아두는 것이 덜 귀찮을 수 있다.)  

이렇게 생성한 키를 SSH 클라이언트에 추가하고 확인한다.

```powershell
ssh-add $env:USERPROFILE\.ssh\keys\gitsign
# ssh-add (private key 경로)
```

```powershell
ssh-add -L
```

```
PS C:\Users\ShapeLayer\.ssh\keys> ssh-add -L
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIF0Zbslz1+zIjz/aeuiohL/IReJ6FusOjRtYs2pGMpbw shapelayer@DESKTOP-HNITR8G
```

Git에서는 다음과 같이 설정한다:

```
# git config --global user.signingkey (퍼블릭 키)
git config --global user.signingkey (Get-Content $env:USERPROFILE\.ssh\keys/gitsign.pub)

git config --global gpg.format ssh
git config --global gpg.ssh.program (Get-Command ssh-keygen.exe).Source
git config --global core.sshCommand (Get-Command ssh.exe).Source

git config --global commit.gpgsign true
git config --global tag.gpgsign true
```

이제 깃 리포지토리 서비스 제공자에게 SSH Key의 퍼블릭 키를 등록한다.  

## 마무리

![](/static/posts/2026-12-18-signing-commit-using-ssh-key/gpg.png)  
_GPG 키로 서명_

![](/static/posts/2026-12-18-signing-commit-using-ssh-key/ssh.png)  
_SSH 키로 서명_

이후의 커밋에서 SSH 키로 서명한 것을 확인할 수 있다.  
