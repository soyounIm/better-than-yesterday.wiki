## Apache Airflow 
* 에어비앤비에서 개발한 워크플로우 스케줄링, 모니터링 플랫폼
* 구성 요소들
  - 웹 서버 : 웹 대시보드 UI
  - 스케줄러 : 워크플로우가 언제 실행되는지 관리
  - Metastore : 메타데이터 관리
  - Executor : 태스크가 어떻게 실행되는지 정의
  - Worker : 태스크를 실행하는 프로세스

## 용어들
* workflow : 의존성으로 연결된 task들의 집합 => DAG(Directed Acyclic Graph)
* operator : task를 정의하는데 사용
  - Action Operators : 실제 연산을 수행
  - Transfer Operators : 데이터를 옮기는 역할
  - Sensor Operators : 태스크를 실행 트리거를 기다림
* task : operator를 실행시키면 task가 된다 (= operator instance)

## Airflow 설치 on GCP
1. install-python3.yml 작성 [install-python3.yml](../better-than-yesterday/ansible-project/install-python3-centos.yml)
2. install-airflow.yml 작성 [iinstall-airflow.yml](../better-than-yesterday/ansible-project/install-airflow-centos.yml)
3. gcp 인스턴스 방화벽 설정 (TCP:8080)
4. airflow webserver -p 8080
5. airflow Web UI 계정 생성
  - 'airflow users create --role Admin --username admin --email admin --firstname admin --lastname admin --password admin'
6. 


