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

## 플레이북 동적으로 구성하기
* FACT(s) : 미리 정의된 인자 값들
  - 제공되는 인자 값 확인 :  `ansible <인자 값을 확인하고자 하는 노드> -m setup`
  - `gather_facts : no` 설정이 바로 facts 수집 여부 설정. default 는 yes 
* FACT(s) 사용법
  - When(조건절) 
    - 예시 => `when : ansible_distribution == 'Ubuntu'`
  - Include_tasks : 특정 tasks에 대한 설정이 있는 yml 파일을 읽어서 작업을 수행한다.
  - If : when 대신 if 문을 사용하여, 조금 더 간략하게 코드 구성을 할 수 있다.

* handler(핸들러) : 작업 전달자
  - 멱등성에 따라 변경사항이 발생한 경우 핸들러가 동작 

* var(변수)
  - 변수의 우선순위가 있다. 
    - 예시: group vars > host vars > play vars 

* template(템플릿)
  - 기본적인 문법
    - {%...%} : 제어가 들어가는 라인
    - {{...}} : 표현식(문)이 들어가는 구문
    - {#...#} : 주석 표시

* Role(롤)
  - 구조
    - handlers : 핸들러가 담기는 디렉터리
    - defaults : 디폴트 인자가 들어가는 디렉터리
    - vars : 인자가 정의되는 디렉터리
    - files : 배포될 파일들이 위치하는 디렉터리
    - templates : 배포에 사용될 템플릿들이 들어가는 디렉터리
    - meta : 다른 롤과 의존성이 있는 경우에 해당 롤을 명시
    - tasks : 지금까지 진행했던 기본 태스크를 넣는 공간
  - https://galaxy.ansible.com/home 를 통해 만들어진 Role을 설치하여 사용할 수 있다. 

* Vault(볼트)
 - `ansible-vault encrypt`를 사용하면 AES256과 같은 알고리즘으로 암호화
 - `ansible xxx.yml --ask-vault-pass` 로 암호화시 사용한 vault 비번을 입력받게 하여 암호화한 값을 사용할 수 있다. 
 - `ansible-vault dencrypt` 를 사용하여 복호화를 할 수 있다.
 - vault-passwd를 파일로 저장하여 관리 할때 
  1. 암호화 키 제작 : ansible-vault create /home/vagrant/.ansible/vault_key
  2. 복잡한 키로 만든 금고
    - ansible-vault encrypt ./group_vars/nodes --vault-password-file ~/.ansible/vault_key
    - ansible-vault encrypt nginx_install_w_template.yml --vault-password-file ~/.ansible/vault_key
  3. 암호화 키를 이용해서 실행
    - ansible nginx_install_w_template.yml --vault-password-file ~/.ansible/vault_key
 - -vvv 옵션으로 노출되는 정보를 방지하는 방법
  - no_log 옵션
    - yml 파일에서 `no_log: yes` 옵션 추가 
    - 아직 일부 정보는 표시되고 있는 것 참고하기.

* 성능 튜닝하기
- Pipelining(파이프라이닝) : 데이터 처리 단계의 출력이 다음 단계의 입력으로 이어지는 구조
  - 앤서블의 파이프라이닝 : 한번의 명령으로 여러 단게의 작업을 수행하는 것
  ```yml
    vars:
      ansible_ssh_pipeling: yes
  ```
- Fork(s) : 운영체제에서 System call(fork)을 통해 하나의 프로세스에서 자식 프로세스로 분기를 의미함.
  - ansible의 forks : 기본값은 5로, 한번에 처리할 수 있는 양 => 세션 생성 갯수라고 봐도 되는건가??? 세션?? 
  - ansible의 Serial : 총 노드 갯수 중에 한번에 몇 개를 실행할 겻인가에 대한 개념

- Async
  ```yml
    async: 100
    poll: 0  # 진행이 가능한지 체크하는 주기, 0=체크안함(fire and forgot, 정상적으로 진행되었는지 파악하지 않음..)
  ```
- Strategy free
  - Poll 주기로 가지고 Tasks의 전체 상태를 체크하고 시작하는 것이 아니라, 작업이 끝나면 바로 다음 작업을 시작함
  ```yml
    strategy: free
  ```

- Blocks : Tasks를 가능한 최소한의 개수로 묶어서 요청하는 것
  - `with_flattened` 와 같은 옵션을 사용하여 하나하나 패키시 설치 설정에서, 블록단위의 패키지 설치 설정이 가능

- Cache
  - fact_caching
    - jsonfile : JSON formatted files
    - memcached : Use memcached DB for cache
    - memory : RAM backed, non persistent
    - mongodb : Use MongoDB for caching
    - pickle : Pickle formatted files
    - redis : Use Redis DB for cache
    - yaml : YAML formatted files
  - fact_cache_timeout 기본값은 1day