## 202401 개선 사항 🚀

- [X] 테스트시에는 H2 Database 사용
- [X] ReadMe 작성
- [X] step 실행 오류정보 로깅

## 202402 개선 사항 🚀

- [X] 아파트 전월세 모든 데이터 호출
- [X] api 호출 시 파라미터의 특성을 고려한 파티셔닝 사용
- [X] 아키텍처 구조 개선 - 배치 관련 클래스 패키지 분리

## 202403 개선 사항 🚀

- [X] 멱등성 구현 - 50개의 step 실패시 job 종료
- [X] 재실행 방지 기능 확인

## 202404 개선 사항 🚀

- [X] 종류별 부동산 데이터 호출 - 아파트 매매, 아파트 전월세, 단독다가구 전월세, 연립다세대 전월세, 오피스텔 전월세
- [X] 재시도 로직 추가
- [X] Amazon Web Service에 배포
  - [X] RDS 생성 및 EC2와 local에 연결
  - [X] Ec2 생성 및 프로젝트 빌드
  - [X] 약 2800만 건의 데이터 호출 완료

## 202405 개선 사항 🚀

- [X] 부동산 데이터 테이블 최적화 (인덱스, 컬럼 사이즈, 유형, 디폴트, NOT NULL, PK 고려)
  - [X] '부동산 종류' 컬럼으로 인덱스 생성
  - [X] 컬럼 데이터 타입, 사이즈 조정
  - [X] 무결성을 위한 DEFAULT, NOT NULL 추가
  - [X] PK BIGINT -> INT로 변경
  - [X] 3NF 정규화 실시 (Transitive Dependency 제거)

## 202406 개선 사항 🚀

- [X] 최적화 테이블로 마이그레이션
  - [X] flyway 도입
  - [X] 컬럼 이름 변경 완료
  - [X] 데이터 타입 변경
  - [X] default, not null 제약조건 추가
  - [X] 테이블 정규화 완료

## 202407 개선 사항 🚀

- [X] 마이그레이션 어플리케이션 적용
  - [X] 3차 정규화 적용 (일대일 매핑)
    - [X] RealEstate, Sale(또는 Rent) 엔티티를 동시에 처리하는 ItemProcessor 구현
    - [X] RealEstate, Sale(또는 Rent) 엔티티를 동시에 저장하는 ItemWriter 구현
  - [X] DB 스키마와 Entity 일치화 작업
    - [X] 불일치 타입 수정
    - [X] 제약조건 추가
    - [X] 매핑 테스트
- [X] API 구축 ([Hogang-yes](https://github.com/dsadara/Hogang-yes))
  - [X] RealEstate, Sale, Rent 테이블과 ORM 매핑
  - [X] 부동산 검색, 부동산 상세 검색, 매매 정보 검색, 전월세 정보 검색 구현
  - [X] Swagger API 명세서 구현

## 202407 개선할 사항 🚀

- [X] CI(Continuos Integration) 구축
  - [X] 배포 스크립트 작성
  - [X] Travis CI로 자동 빌드 기능 구현
  - [X] Aws S3에 빌드 파일 저장 구현
- [X] CD(Continous Deployment) 구축
  - [X] Aws CodeDeploy로 배포 자동화 구현
