## Ansible 
* 앤서블 코어 : 동작에 필요한 최소한의 패키지

## Installation Ansible Core 
* Reference
    [26 GCP와 Ansible을 활용한 쿠버네티스 클러스터 한방에 구성하기 1편](https://zerobig-k8s.tistory.com/30)
    [프로비저닝 자동화를 위한 Ansible AWX, 설치부터 엔터프라이즈 환경 적용까지 - 1](https://engineering.linecorp.com/ko/blog/ansible-awx-for-provisioning-1/)
* CentOS 7 on GCP 

1. yum install ansible
![installed-ansible](./ansible/installed-ansible.png){: width="50%" height="50%" }

2. vi /etc/ansible/hosts
 - [nginx] 추가 
 - ansible nodes ip 추가

3. 내부 통신 key 생성
- ssh-keygen 
-  vi /etc/ssh/sshd_config
    - PermitRootLogin yes
    - PasswordAuthentication yes  => rsa-key 복사가 완료되면 다시 주석해도 됨
- systemctl restart sshd
- ssh-copy-id 10.188.0.4 /5 /6
![ssh-copy-id](./ansible/ssh-copy-id.png)
3. ansible all -m ping 체크 

## 앤서블 구성파일
### 참조파일들
1. /etc/ansible/ansible.cfg : 환경 설정 파일
2. /etc/ansible/hosts : 앤서블이 접속하는 호스트들에 대한 정보

### 앤서블 실행 옵션 값
- -i : (--inventory-file) 적용될 호스트들에 대한 파일 
- -m : (--module-name) 모듈을 선택할 수 있도록
- -k : (--ask-pass) 패스워드를 물어보도록 설정
- -K : (--ask-become-pass) 권리자로 권한 상승
- --lisst-hosts : 적용되는 호스트들을 확인

## 앤서블에서 유용하게 사용할 명령어들
* uptime 확인하기 : ansible all -m shell -a "uptime"
* 디스크 용량 확인하기 : ansible all -m shell -a "df -h"
* 메모리 상태 확인하기 : ansible all -m shell -a "free -h"
* 새로운 유저 만들기 : ansible all -m user -a "name=user password=1234"
* 파일 전송하기 : ansible all -m copy -a "src=./test.txt dest=/tmp/"
* 서비스 설치 : ansible all -m yum -a "name=httpd state=present"

## 앤서블의 동작 원리 살펴보기
* Ansible-Server는 SSH를 통해서 Ansible-Nodes로 파이썬 스크립트를 보냄
  - Ansible이 동작하기 위해서는 SSH통신이 되야하고, 파이썬이 설치되어 있어야한다.
  - 그럼 윈도우는?
   - Ansible의 큰 장점은 agentless, 즉 클라이언트에 아무것도 설치하지 않아도 동작이 가능한 것이 장점인데, 
     ssh와 파이썬을 설치해야 할까? 
     아니다. 윈도우 노드의 경우 winrm 으로 통신하고, 파이썬을 윈도우가 이해하는 언어로 해석해 주도록 한다. 
     - yum install pip : 파이썬 모듈 관리자 설치
     - Pip install pywinrm : pywinrm 을 설치 

## 앤서블의 디버그(debug)와 디버거(debugger)



## 플레이북(PlayBook) 
* 멱등성 보장 

* 에러 메세지 보기 편하게 수정 하는 방법
  - '# change the default callback, you can only have one 'stdout' type  enabled at a time.'
     stdout_callback = debug  => 요기 주석 풀어주고, skippy를 debug로 수정

## 베이그런트(Vagrant)
* 베이그런트를 왜 쓰나요?
  - 쉬운 프로비저닝(Provisioing)
* 프로비저닝(Provisioing)
  - 사용자의 요구에 맞게 시스템 자원을 할당, 배치, 배포해 두었다가 필요 시 시스템을 즉시 사용할 수 있는 상태로 미리 준비해 두는 것

### 베이그런트 기초 명령어
* vagrant init : 프로비저닝을 해주는 예제 스크립트를 생성
* vagrant up : Vagrantfile을 읽어 들여 프로비저닝을 진행
* vagrant halt : 베이그런트에서 다루는 호스트들을 종료
* vagrant destroy : 베이그런트의 호스트들을 삭제
* vagrant ssh : 베이그런트의 호스트에 ssh로 접속
* vagrant provision : 베이그런트의 호스트의 설정 변경을 적용

### 베이그런트 설치 (MacOS M1)
1. brew install hashicorp/tap/hashicorp-vagrant
  ![install vagrant](./ansible/install-vagrant.png)
2. vagrant init 을 실행하면, 실행 위치에 Vagrantfile 이 생성된다
3. ![https://app.vagrantup.com/boxes/search 사이트에서 CentOS 를 확인](./ansible/vagrant-site-search-for-os.png)
    - config.vm.box = "centos/7" 설정
4. vagrant plugin install vagrant-vbguest
5. vagrant up => centOS 이미지 다운부터 설치까지 진행 

### Vagrant with GCP 
1. vagrant plugin install vagrant-google
2. Vagrantfile 작성
  - 참고 
    * https://github.com/mitchellh/vagrant-google 
    * https://www.rubydoc.info/gems/vagrant-google/0.1.4
  - [Vagrant-file](../better-than-yesterday/ansible-project/Vagrantfile)
3. vagrant up --provider=google
  ![installed-gce](./ansible/vagrant-up-install-google-gce.png)
  ![result](./ansible/created-gcp-ansible-server.png)
4. vagrant status 
5. vagrant ssh ansible-server 
  -  ansible all -m ping -k -u root : root 계정으로 ping 테스트 


## 플레이북 제작
* timezone 설정
1. timezone.yml 작성 [timezone.yml](../better-than-yesterday/ansible-project/timezone.yml)
2. ansible-playbook timezone.yml -u root -k

* NFS(Network File System) 생성
1. nfs.ymml 작성 [nfs.yml](../better-than-yesterday/ansible-project/nfs.yml)
2. ansible-playbook nfs.yml -u root -k
3. node01에 접속하여 nfs 경로에서 파일 생성
4. ansible-server 의 nfs 디렉토리에 파일 생성된 것을 확인

* 네트워크 시스템의 시간 동기화 => 
 - NTP or  Chrony(크로니)를 사용하여 동기화 



### Vagrant with Docker 
* https://www.44bits.io/ko/post/vagrant-tutorial#%EB%93%A4%EC%96%B4%EA%B0%80%EB%A9%B0

