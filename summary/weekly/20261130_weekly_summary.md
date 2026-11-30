# Azure 주간 업데이트 요약 - 2026년 11월 30일

## 🛠️ 인프라 및 관리
이번 주 Azure 인프라 및 관리 부문에서는 Ultra 디스크를 사용하는 VM의 지역 내 장애 복구 기능이 정식 지원되며, 미션 크리티컬 워크로드의 복구 전략이 크게 강화되었습니다. Azure Site Recovery는 영역 내 장애 발생 시 Ultra 디스크를 사용하는 VM을 다른 가용성 영역으로 자동 복구할 수 있게 되었으며, 장애 복구를 위한 리플리케이션 및 자동화 전략이 한층 진화해 금융, 의료, 제조 등 고가용성 환경에 필수적인 기술로 자리잡았습니다. 뿐만 아니라 운영 효율성과 포괄적인 재해 대응력을 높이기 위한 다양한 관리 기능이 업데이트되었습니다. 이번 개선을 통해 기업 고객은 모듈별로 복제 및 복구 자동화 기반을 쉽게 구축할 수 있으며, Azure는 앞으로도 인프라 운영 효율성 제고와 계층적 장애 대응 전략 강화를 위한 지속 업데이트를 예고하고 있습니다.

### [Azure Site Recovery Ultra 디스크 영역 장애 복구 정식 지원](https://azure.microsoft.com/updates?id=582171)
이제 Azure Site Recovery에서 Ultra 디스크를 사용하는 VM의 영역 간 장애 복구가 가능합니다. 고성능 워크로드도 신속히 동일 지역 내 다른 영역으로 복원할 수 있어 복구 지연 리스크를 최소화할 수 있습니다.

---

## 🤖 Microsoft Foundry
Microsoft Foundry 부문에서는 AI 에이전트 관리 및 비용 제어, 보안 정책 강화를 위한 여러 미리 보기 기능이 공개되었습니다. Agent Service와 Foundry Toolkit에 프로젝트 및 모델, 에이전트별 예산 설정, 경고 및 요청 차단, 중앙 정책 기반 외부 도메인 통제, 엔드포인트 게이트웨이 라우팅, 접근 제어 등이 추가됐습니다. 개발자는 Agent2Agent 프로토콜 지원, 최적화 자동화, 워크플로우 개선 등 생산성과 효율성을 크게 높일 수 있게 되었습니다. 조직의 비용 제어, 실시간 알림, 게이트웨이 기반 관리 등의 혁신적 기능은 Foundry 플랫폼이 기업용 AI 서비스 구축과 운영 자동화를 하나의 플랫폼에서 실현 가능케 하는 기반을 조성합니다. 앞으로 기획~실행~관리가 완전 통합된 Foundry가 조직의 AI 혁신을 이끄는 핵심 역할을 담당할 것입니다.

### [Microsoft Foundry 리소스별 비용 제어 미리 보기](https://azure.microsoft.com/updates?id=581323)
Foundry 내에서 각 프로젝트, 모델 배포, 에이전트 별로 예산 또는 토큰 사용량을 정하고 Threshold 도달 시 Event Grid 알림 또는 요청 차단 기능을 활용할 수 있습니다.

### [Foundry Agent Service 중앙 정책 적용 미리 보기](https://azure.microsoft.com/updates?id=581328)
Azure Policy를 활용해 호스티드 에이전트의 외부 도메인 접근을 중앙에서 통제할 수 있는 정책이 도입 되어, 런타임 시 모든 외부 요청 관리가 가능합니다.

### [Microsoft Foundry Agent Service 게이트웨이 기반 MCP 툴 트래픽 관리 미리 보기](https://azure.microsoft.com/updates?id=581498)
조직이 직접 관리하는 AI 게이트웨이나 API Management 엔드포인트로 MCP 트래픽을 라우팅하여, 접근 제어와 로그 중앙화, 정책 기반 MCP 툴 관리가 가능해졌습니다.

---

## 🔍 검색 및 저장소 권한
Azure AI Search와 Foundry IQ에서는 Azure Storage 권한 기반 문서 접근 제어가 정식 지원되었습니다. 별도 보안 필터 없이 ADLS Gen2와 Blob Storage의 ACL 및 RBAC 정책을 자동 적용하여 검색 결과나 AI 에이전트가 콘텐츠를 사용자 권한에 맞게 제공합니다. 대기업 환경에서 분산 데이터 거버넌스, 인덱서별 권한 세분화, 개인정보 및 민감 정보 보호 강화가 이루어졌으며, Role 기반 접근 및 권한 기반 인덱싱이 가능해졌습니다. 향후 Role과 문서별 접근 정책 일원화로 AI 기반 정보 관리와 업무 자동화의 효율성이 크게 향상될 전망입니다.

### [Azure Storage 권한 기반 AI Search/Foundry IQ 정식 지원](https://azure.microsoft.com/updates?id=581303)
Azure AI Search와 Foundry IQ에서 Azure Storage 권한을 활용한 동적 접근 제어 및 검색 결과 자동 조정이 가능합니다. ADLS Gen2와 Blob Storage의 ACL, RBAC 정책이 지원됩니다.

### [Foundry 도구용 Azure Developer CLI 확장 미리 보기](https://azure.microsoft.com/updates?id=581318)
Azure Developer CLI로 Document Intelligence와 Content Understanding 결과를 Markdown 또는 JSON 포맷으로 저장할 수 있어 Python, SDK 없이도 간편하게 분석을 진행할 수 있습니다.

### [Foundry Agent Service 네이티브 A2A 패스스루 미리 보기](https://azure.microsoft.com/updates?id=581313)
Agent2Agent 프로토콜을 별도의 변환 없이 호스티드 에이전트 컨테이너에 직접 연결, 인증 및 엔드포인트 관리 기능을 제공합니다.

---

## ⚙️ DevOps 및 에이전트 자동화
DevOps와 에이전트 자동화 분야에서는 Foundry Agent Service의 추적 기반 자동 최적화, Visual Studio Code 및 Azure Developer CLI 연동, 자동화된 후보 평가 기능 등이 도입되었습니다. 실시간 프로세스 분석과 구성 개선, 워크플로우 최적화 지원 등으로 개발자의 생산성이 향상되었으며, DevOps 파이프라인과의 직접 연계 및 테스트 환경 제공으로 AI 기반 자동화와 엔드포인트 관리, 에이전트 운영 최적화까지 한층 강화되었습니다. 앞으로 Azure DevOps와 Foundry의 통합은 빅데이터 엔드포인트 관리와 개발자 작업 흐름, 자동화 중심 AI 운영의 혁신을 선도할 것입니다.

### [Foundry Agent Service 인사이트 기반 에이전트 최적화 미리 보기](https://azure.microsoft.com/updates?id=581483)
Foundry 포털에서 추적 데이터 기반 자동 후보 생성 및 평가, 구성 개선 워크플로우를 Visual Studio Code와 Azure Developer CLI 연계해 지원합니다.

### [Foundry Agent Service 중앙 정책 적용 미리 보기](https://azure.microsoft.com/updates?id=581328)
Azure Policy로 외부 연결을 중앙 통제함으로써 DevOps 파이프라인 내 규제 준수와 보안 자동화가 가능해졌습니다.

### [Foundry Agent Service 네이티브 A2A 패스스루 미리 보기](https://azure.microsoft.com/updates?id=581313)
Agent2Agent 프로토콜 메시지를 별도의 변환 없이 직접 처리, DevOps 자동화와 개발자 작업 흐름의 복잡성을 줄이고 효율을 높입니다.

---

## ⏳ 지원 종료 및 사용 중단
이번 주에는 Azure Functions에서 Java 8, 11, 17 버전 지원 종료 일정이 공식 발표되었습니다. 해당 버전은 2027년 9월 1일 이후 더 이상 보안 패치와 고객 지원을 받을 수 없고, 기존 앱 호스팅은 가능하지만 보안 취약점 리스크와 최신 기능 미지원 문제가 생길 수 있습니다. 따라서 Java 25로의 업그레이드가 반드시 필요하며, 마이그레이션 계획을 조속히 수립해야 합니다. 지원 종료 일정은 장기적으로 신규 기술 전환과 클라우드 시장 대응의 계기가 될 것이며, 최신 Java 버전 도입을 통해 성능/안정성 향상, 리스크 최소화 등 장점을 적극적으로 활용해야 할 시점입니다.

### [Azure Functions Java 8/11/17 지원 종료: 2027년 9월 1일](https://azure.microsoft.com/updates?id=568586)
Java 8, 11, 17의 Azure Functions 지원이 2027년 9월 1일 종료됩니다. 보안 취약점 대비와 최신 기능 사용을 위해 Java 25로 신속히 업그레이드가 필요합니다.