# Azure 월간 업데이트 요약 - 2026년 11월

## 전반적인 트렌드와 핵심 인사이트

2026년 11월의 Azure 업데이트에서는 **클라우드 보안 강화, 데이터 관리 자동화, 멀티클라우드 지원 확대, AI·머신러닝 플랫폼의 발전**이 두드러집니다. 특히, 네트워크와 데이터베이스 분야에서의 정식 지원 기능이 증가하며 기업 고객의 요구에 빠르게 대응하는 모습이 두드러집니다. Hybrid 및 Multicloud 환경에 적합한 기능들이 표준으로 자리잡으며, 네이티브 백업 및 복구로 업무 연속성 지원을 더욱 강화하고 있습니다. 

보안 영역에서는 양자암호 대응, TLS 정책 유연화, WAF 인사이트로 위협 분석 자동화, Application Gateway 및 Firewall의 미리 보기 기능을 통해 차세대 인프라 보안을 효과적으로 준비하는 트렌드가 뚜렷합니다. 데이터 및 스토리지 관리의 자동화, 복구의 유연성, 고급 인사이트 제공 등은 데이터 거버넌스와 운영 효율성을 크게 향상시켰습니다.

AI와 머신러닝 분야에서는 Microsoft Foundry와 같은 새로운 데이터/AI 플랫폼이 확장되고 있으며, 프로젝트 관리, 비용 통제, 중앙화된 정책 관리가 적용되어 조직 전체의 AI 활용도를 높이고 있습니다. Microsoft Foundry 중심으로 정책적 제어, 비용 관리, 인사이트 기반 에이전트 최적화 등 AI 인프라 혁신이 본격화되고 있습니다.

한편, 몇몇 서비스의 지원 종료(deprecation)가 예정되어 있어, 전략적으로 신규 플랫폼으로의 마이그레이션 준비가 필요합니다. 특히 Java 및 IoT 관련 기능의 단계적 축소와 Fluid Relay의 서비스 종료는 기존 사용자에게 영향이 클 것으로 예상되며, 대체 기술로의 전환이 주요 과제로 대두되고 있습니다.

2026년 11월 Azure는 멀티클라우드 환경에서 보안, 데이터 관리, AI 기반 운영 효율화라는 세 축으로 급격히 진화하고 있습니다. 기업들은 이 트렌드를 따라 조직의 클라우드 전략을 재점검하고, 최신 업데이트를 기반으로 클라우드 자산의 생산성과 지속가능성을 극대화할 수 있는 방안을 적극적으로 모색해야 합니다.

---

## 🗄️ 데이터베이스 및 스토리지

데이터 관리 자동화와 보안이 강화되는 업데이트가 다수 포함되었습니다. 백업, 복구, 네트워크 설계, 작업 자동화 등에 중점을 둔 기능들이 정식 지원 및 미리 보기 단계로 출시되어, 다양한 시나리오에 맞춰 신속하게 적용할 수 있습니다.

### [Azure Database for PostgreSQL stable REST API 버전 2026-10-01 정식 지원](https://azure.microsoft.com/updates?id=579300)
확장된 유지관리, 불변 백업, 다중 테넌트 암호화, FIPS 구성, 네트워크 마이그레이션, Premium SSD v2, 대규모 버전 업그레이드 사전 점검 등 자동화와 보안을 극대화하는 기능이 도입되었습니다.

### [Azure Storage Actions: 자동 작업 업데이트, 실행 제어, 대소문자 구분 매칭 지원](https://azure.microsoft.com/updates?id=578628)
스토리지 작업 정의가 자동적용되고, 진행 중인 작업 중단 기능 및 대소문자 구분 연산자가 추가되어 정교한 데이터 운영이 가능해졌습니다.

### [Azure SQL DB: Azure 포털에서 데이터베이스 재시작 지원](https://azure.microsoft.com/updates?id=577992)
별도의 API나 지원팀 문의 없이 포털에서 단일, 하이퍼스케일, 엘라스틱 풀 데이터베이스의 재시작 및 장애 조치를 실행할 수 있게 되어 관리 효율성이 크게 향상되었습니다.

### [Azure Database for PostgreSQL Flexible Server: 네트워크 구성 변경(프라이빗 엔드포인트 지원)](https://azure.microsoft.com/updates?id=574541)
VNet 통합 서버를 프라이빗 엔드포인트 방식으로 전환 가능, 보안 및 네트워크 설계 유연성이 증가하고 데이터베이스 접근성이 강화되었습니다.

### [Azure SQL Database 및 Managed Instance: PITR 백업 불변성 확장(미리 보기)](https://azure.microsoft.com/updates?id=579305)
PITR 백업의 불변성(default 최대 7일)을 최대 35일까지 잠금할 수 있는 기능 제공, 금융기관 등 높은 보관 기간 요구에 대응합니다.

---

## 🌉 네트워킹 및 보안

보안 정책의 세분화와 네트워크 자동화가 중심입니다. TLS, 암호화, WAF, Firewall, Gateway 등 네트워크 기반 보안이 강화되고, 인증 및 접근 제어 기술이 발전하며, 네이티브 관리가 더 쉬워집니다.

### [Azure Front Door TLS 키 교환 정책에 양자암호 지원 정식 출시](https://azure.microsoft.com/updates?id=577668)
TLS 1.3 기반 하이브리드 양자암호 키 교환 및 맞춤형 정책 설정 가능, 미래형 암호화 위협 대응력이 향상되고 클라이언트 호환성이 확대되었습니다.

### [WAF Insights for Azure Application Gateway 정식 지원](https://azure.microsoft.com/updates?id=579280)
WAF 로그 및 메트릭을 대시보드에서 통합 분석, 위협 탐지, 규칙별 차단내역, 공격 패턴 조사 및 오탐 구분이 대폭 간소화되었습니다.

### [Azure Firewall IPv6 애플리케이션 규칙 지원(미리 보기)](https://azure.microsoft.com/updates?id=579507)
IPv6 및 듀얼스택 환경에서 HTTP/HTTPS L7 필터링 가능, 네이티브 정책 통일성 및 보안 수위 조절이 쉬워졌습니다.

### [Application Gateway for Containers: JWT 검증/프라이빗 인그레스/모델 라우팅 지원(미리 보기)](https://azure.microsoft.com/updates?id=576382)
중앙화된 JWT 인증, 프라이빗 엔드포인트 네트워크 인그레스, MCP 라우팅 등 Kubernetes 네트워크의 보안과 유연성을 크게 개선했습니다.

### [Route maps for Azure Route Server 정식 지원](https://azure.microsoft.com/updates?id=578966)
BGP 네트워크 제어 및 경로 요약, 경로 태그 기능으로 복잡한 네트워크 환경의 라우팅 및 정책 관리가 촘촘하게 가능합니다.

---

## 🛠️ 관리 및 마이그레이션

복구, 마이그레이션, 인벤토리 관리가 강력해지며 업무 지속성과 운영 효율성이 크게 향상됩니다.

### [Azure Site Recovery for Azure Local 정식 지원](https://azure.microsoft.com/updates?id=579111)
Azure Local 환경에서 Windows, Linux VM 복구 가능, 클라우드 기반 재해복구 환경이 확장되고 설정·복구 워크플로우가 대폭 간소화되었습니다.

### [Azure Site Recovery: Ultra 디스크에 대한 Zonal Disaster Recovery 정식 지원](https://azure.microsoft.com/updates?id=582171)
성능 집약적 Ultra 디스크 VM에서 가용 영역간 복구 지원, 중요 업무 연속성 보장을 위한 물리적 재해복구 체계 강화.

### [Azure Site Recovery: VMSS Flex 향상된 복구 지원](https://azure.microsoft.com/updates?id=578926)
VMSS Flexible Orchestration 환경에서 복구, 재보호, 페일백 등 엔드투엔드 워크플로우 개선됨.

### [Azure Migrate: 온프레미스 NAS 디스커버리 및 평가(미리 보기)](https://azure.microsoft.com/updates?id=577975)
Dell PowerScale, NetApp ONTAP 등 NAS 클러스터를 직접 평가, 보관 효율성과 비용 기반 비즈니스 케이스 자동화.

### [Multi-disk crash-consistent VM restore points(미리 보기)](https://azure.microsoft.com/updates?id=579162)
SCSI 컨트롤러의 Premium SSD v2/Ultra 디스크 VM에서 에이전트리스 충돌 일관적 복구 포인트 제공, 빠른 복구를 위한 Instant Access 지원.

---

## 🤖 AI 및 머신러닝

AI 인프라 자동화, 최적화, 정책 및 비용 관리 강화가 지속적으로 이루어지고 있습니다. Microsoft Foundry 기반에서 팀 단위 제어와 효율적 AI 통합이 현실화되고 있습니다.

### [Foundry IQ 및 Azure AI Search: Azure Storage 권한 연동 지원 정식 출시](https://azure.microsoft.com/updates?id=581303)
ADLS 및 Blob Storage 권한으로 검색 결과 제어, 보안·접근 정책 유연화로 AI·검색 응용의 실무 적용성이 강화됨.

### [Microsoft Foundry: 모델 및 에이전트 비용 통제 기능 도입(미리 보기)](https://azure.microsoft.com/updates?id=581323)
사용량 한도 설정, 초과 알림, 자동 요청 차단 등 비용 및 리소스 관리를 실시간으로 강력하게 지원함.

### [Foundry Agent Service: 중앙 Egress 관리 정책 적용(미리 보기)](https://azure.microsoft.com/updates?id=581328)
Azure Policy로 호스팅 에이전트의 외부 접근 도메인 중앙 제어, 보안 및 준수 정책 관리가 조직 전체에 일괄 적용됩니다.

### [Foundry Agent Service: A2A 네이티브 패스스루 지원(미리 보기)](https://azure.microsoft.com/updates?id=581313)
Agent2Agent 프로토콜의 직접 전달로 기존 에이전트 활용성 및 통합성이 크게 증대됩니다.

### [Foundry Agent Service: 인사이트 기반 에이전트 최적화(미리 보기)](https://azure.microsoft.com/updates?id=581483)
프롬프트 기반 AI 에이전트의 인사이트 자동 반영 및 Tool 최적화, 생산성 및 품질 향상 목표로 자동화 혁신 실현됩니다.

---

## 🏗️ Microsoft Foundry

AI 플랫폼의 중앙 정책화, 비용 관리, 문서 인식 확장, 개발 도구 지원 등 Foundry의 실무 적용성이 본격적으로 강화되고 있습니다.

### [Azure AI Search 및 Foundry IQ: Azure Storage 권한 연동 지원](https://azure.microsoft.com/updates?id=581303)
Azure Storage 및 ADLS 권한에 기반한 검색 결과 제어 가능, 보안 및 접근 편의성이 더해진 지능형 검색 구현.

### [Azure Developer CLI Extension: Document Intelligence & Content Understanding(미리 보기)](https://azure.microsoft.com/updates?id=581318)
Foundry Tools와 연동, 문서 분석 데이터를 빠르게 확보하고 코드, 프로젝트, SDK 설치 없이도 분석 처리.

### [Foundry Agent Service: 중앙 호스팅 에이전트 egress 정책(미리 보기)](https://azure.microsoft.com/updates?id=581328)
Azure Policy로 호스팅 에이전트의 외부 도메인 관리, 정책 준수·보안·통합의 중앙화 실현.

### [Model 및 Agent 비용 관리(미리 보기)](https://azure.microsoft.com/updates?id=581323)
프로젝트별 지출, 토큰 예산, 사용량 한도 설정·알림 기능 확대, Foundry 자원 비용 투명성 및 통제 강화.

### [Foundry Agent Service: A2A 네이티브 패스스루 기능(미리 보기)](https://azure.microsoft.com/updates?id=581313)
Agent2Agent 프로토콜의 직접 전달로 기존 워크플로우 손쉽게 클라우드로 옮김, 통합 및 확장성 증가.

---

## 🔗 통합, 서비스 버스, 개발자 환경

고가용성과 통합 서비스의 효율적 운영이 더 강력해졌습니다. 실시간 메시지 처리 확대 및 개발 환경 변화에 대응하는 서비스 종료 공지가 포함되어 있습니다.

### [Azure Service Bus Premium: 파티셔닝 네임스페이스 Geo-Replication 정식 지원](https://azure.microsoft.com/updates?id=579021)
파티셔닝 네임스페이스와 Geo-Replication 결합으로 뛰어난 메시지 처리량과 고가용성 실현.

### [Azure Fluid Relay 서비스 지원 종료 공지](https://azure.microsoft.com/updates?id=570498)
2027년 2월 서비스 종료, 오픈소스 Fluid Framework로의 마이그레이션 필요.

### [Java 8, 11, 17 지원 종료(2027년 9월 Azure Functions)](https://azure.microsoft.com/updates?id=568586)
향후 최신 Java(25)로 업그레이드 필요, 보안과 운영 이슈 사전 대응 필수.

### [Microsoft Defender for IoT: OT 보안 기능 사용 중단 공지](https://azure.microsoft.com/updates?id=576255)
2029년 10월 OT 보안의 공식 종료 예정, 대체 솔루션 선정 및 전환 계획 수립 요구.

### [Application Gateway for Containers: MCP Gateway 지원(미리 보기)](https://azure.microsoft.com/updates?id=576388)
모델 컨텍스트 프로토콜(MCP) 라우팅으로 중앙화된 인증·모니터링 및 여러 MCP 서버 집합 관리 가능.

---

## ☁️ Hybrid & Multicloud

복구, 보안, 네트워크, 관리의 유연성과 안정성이 멀티클라우드 환경에서 크게 강화되고 있습니다.

### [Azure Site Recovery for Azure Local 정식 지원](https://azure.microsoft.com/updates?id=579111)
Azure Local 환경에서 VM 복구 가능, 멀티클라우드 재해복구 시나리오 확대.

### [Azure Database for PostgreSQL: 프라이빗 엔드포인트 네트워크 구성 변경 정식 지원](https://azure.microsoft.com/updates?id=574541)
멀티테넌트, 보안 강화에 필수적인 네트워크 옵션 제공.

### [Azure SQL DB: 포털 재시작 및 장애 조치 정식 지원](https://azure.microsoft.com/updates?id=577992)
민첩한 장애 대응 환경 구축, 운영 효율성 증가.

### [Azure SQL Database 및 Managed Instance: PITR 백업 불변성 확장(미리 보기)](https://azure.microsoft.com/updates?id=579305)
장기간 데이터 보존 및 컴플라이언스 강화, 대형 금융 및 공공기관에 적합.

### [Azure Site Recovery: Ultra 디스크 Zonal DR 정식 지원](https://azure.microsoft.com/updates?id=582171)
멀티존 재해복구로 업무 연속성 극대화.

---

## 📒 총평 및 다음 달 전망

2026년 11월 Azure는 멀티클라우드 기반 고도화, 네트워크·보안 정책의 강화, AI 플랫폼의 중앙화 및 비용 관리 혁신, 그리고 데이터·스토리지 관리의 자동화가 중점적으로 이루어졌습니다. 기업들은 업데이트에 맞춰 인프라와 서비스를 재설계하여, 실무 효율성과 보안 수준을 비약적으로 끌어올릴 수 있습니다.

다음 달에는 AI 통합 서비스와 Foundry 플랫폼, 보안 자동화, 클라우드 네이티브 개발 환경, 그리고 마이그레이션 자동화 기능의 추가 업데이트가 예상됩니다. 기존 서비스의 지원 종료 일정에도 적극적인 대처가 요구되며, Azure의 최신 기능을 활용한 비즈니스 연속성 및 혁신 전략 수립이 더 필수적이 될 전망입니다.