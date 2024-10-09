# Wiki Navigator!

## 도전 과제!
### [[1. 요구 사항 분석 |01. Requirement Analysis]]

### [[2. 아키텍처와 디자인 |02. Architecture, Desgin]]
#### Domain-Application 
- [x] 첫 시작! 'Layered Architecture 첫 도입' [[go!|02_001. Layered Architecture 첫 도입]]
- [x] 첫 설계를 잊고 다시! '객체지향 design 계획' [[go!|02_002. 객체지향 design 계획]]
- [x] 조합의 수를 줄이자! '객체지향 design ‐ Mediator' [[go!|02_003. 객체지향 design ‐ Mediator]]
- [x] 로직 처리 간단히! '객체지향 design ‐ State' [[go!|02_004. 객체지향 design ‐ State]]
- [x] 복잡한 통신을 추상화한 '객체지향 design ‐ Facade' [[go!|02_005. 객체지향 design ‐ Facade]]
- [x] DI, IoC 등을 위한 'Spring 프레임워크 도입' [[go!|02_006. Spring 프레임워크 도입]]
- [x] '페이지'라는 새로운 역할 도입! '프레젠테이션 계층 design 계획' [[go!|02_007. 프레젠테이션 계층 design 계획]]
- [x] 동적 화면 변경을 위한 '프레젠테이션 계층 design ‐ 전략' [[go!|02_008. 프레젠테이션 계층 design ‐ 전략]]
- [x] 역할과 알고리즘을 명확히 한 '프레젠테이션 계층 design ‐ 템플릿 메서드' [[go!|02_009. 프레젠테이션 계층 design ‐ 템플릿 메서드]]
- [x] 순환 참조를 끊기 위한 '프레젠테이션 계층 design ‐ 이벤트' [[go!|02_010. 프레젠테이션 계층 design ‐ 이벤트]]
- [x] 확장에 따른 'Modular Architecture 도입' [[go!|02_011. Modular Architecture 도입]] (24.09)

#### Domain-Log (24.09.23. 중단)
- [ ] Producer, Consumer, Blocking Queue로 로그 처리
- [ ] 생산자, 소비자 쓰레드 수 조절
- [ ] 로그 처리에 backpressure 적용
- [ ] 분산 트레이싱 처리 
- [ ] 로그 처리 모듈 분리

#### Domain-Resource (24.09.23. 중단)
- [x] RSocket으로 전송받은 CPU 데이터 DTO 디코딩 [[go!|02_013. RSocket으로 전송받은 CPU 데이터 DTO 디코딩]] (24.09.20. ~ 24.09.21.)
- [ ] 경고 알림 구축 
- [ ] 리소스 모니터링 모듈 분리

#### Domain-Test (24.09.23. 중단)
- [x] 홈 화면에서 부하테스트 요청하는 페이지 작성 [[go!|02_012. 홈 화면에서 부하테스트 요청하는 페이지 작성]] (24.09.08.)
- [x] Smart UI를 계층별로 분리 [[go!|02_014. Smart UI를 계층별로 분리]] (24.09.22.)
- [ ] HTTP 요청 메서드 별로 분리
- [ ] 부하테스트 비동기 병렬 프로그래밍 개선
- [ ] 분리된 로그 처리 모듈로 로그 결과 수집
- [ ] 분리된 리소스 모니터링 모듈로 리소스 통계 수집
- [ ] 빌더 패턴으로 결과 보고서 객체 생성
- [ ] txt, html 결과 보고서 작성
- [ ] 클라이언트로 결과 보고서 조회
- [ ] 스크립트 파일로 부하테스트 시나리오 진행

### [[3. 병렬 프로그래밍 |03. Pararrel Programming]]

### [[4. 애플리케이션 사용 |04. Application]]

### [[5. 로그 모니터링 |05. Log]]

### [[6. 시스템 리소스 모니터링 |06. System Resource]]

### [[7. 부하 테스트 |07. Load Test]]

### [[8. 성능 측정 |08. Measure Performance]]

개인 기억에 의존하여 작성하다보니 일부 내용이 잘못 작성되었을 수 있습니다.