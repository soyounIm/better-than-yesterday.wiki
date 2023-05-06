# AWS Budget
# Cost Explorer

# AWS 글로벌 인프라
    Regions > Availability Zones(가용 영역) > Data Centers > Pops(엣지 네트워크)

## 용어
  - Region : 
    - 데이터 센터를 클러스터링 하는 물리적 위치 (서울리전, 홍콩리전 등)
    - 1개 AWS 리전 = 2개이상의 가용영역으로 구성
  - Availability Zone(AZ)
    - 하나 이상의 개별 데이터 센터
    - 가용영역끼리는 물리적으로 떨어져 있고 고속 네트워크로 연결됨
    - 고가용성 설계 = 다중 AZ, 2개이상의 가용영역에 시스템 배치 
  - Edge Location
    - 콘텐츠(데이터)를 캐싱하여 사용자에게 더 짧은 지연 시간으로 콘텐츠를 전송
    - Edge Location과 AWS Region, AZ 끼리는 고속 네트워크로 연결되어 있음
---------

# IAM
## User
## Group
## Role 
## Policy 
## IAM 정책 JSON 문서 구조
```json
  {
    "Statement":[{
      "Effect": "Statement에 대한 Access 또는 Deny",
      "Action": "권한에 대한 작업 목록",
      "Resource": "권한이 적용되는 리소스",
      "Condition": { 
        "정책이 적용되는 세부 조건": {
          "key":"value"
        }
      }
    }
    ]
  }
```
## IAM - 권한 경계(Permission Boundary)
- IAM 사용자 또는 역할에 최대 권한을 제한 하는 기능

## IAM - 역할
- AWS 리소스에서 사용하는 자격증명
- 특정 AWS 서비스가 다른 AWS 서비스에 액세스하여 작업을 수행할 때 필요한 권한
- 정책을 연결하여 IAM 역할에 작업 수행에 필요한 권한을 부여
- 신뢰 정책(Trust Policy)을 사용하여 다른 AWS 계정에 역할을 위임할 수 있음

## IAM 보안 도구(IAM Security Tools)
1. IAM 자격증명 보고서(Credentials Report)
  - 계정의 모든 사용자와 암호,액세스 키, MFA 디바이스 등의 자격증명 상태에 대한 보고서를 다운로드
2. IAM 액세스 관리자 (Access Advisor)
  - 사용자 또는 역할이 허용된 서비스에 마지막 액세스하려고 시도한 시간을 표시
  - 필요이상으로 부여된 권한을 재정의 하는데 참고 가능

## IAM Policy Simualator
- https://policysim.aws.amazon.com/home/index.jsp?#


## aws cli
- aws configure --profile [사용자]