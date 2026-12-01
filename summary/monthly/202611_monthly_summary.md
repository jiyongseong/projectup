# Azure 월간 업데이트 요약 - 2026년 11월

## 전반적인 트렌드와 핵심 인사이트

2026년 11월 Azure 업데이트에서는 클라우드 인프라의 확장성·관리성 강화, 보안과 컴플라이언스의 혁신, AI 기반 서비스와 고급 자동화 역량의 미리 보기 확대가 두드러지게 나타났습니다. 특히 정식 지원 기능에서 데이터베이스, 스토리지, 네트워크 및 재해복구 관리가 대폭 발전했고, 미리 보기 영역에서는 개별 서비스 레벨의 자동화·보안 정책, 비용 통제, 중앙화된 정책 관리 등 AI 및 Foundry 기반의 통합 플랫폼 기능이 진일보한 모습입니다.

네트워크 보안 트랜드에서는 Post-Quantum 암호화와 최신 TLS 정책, WAF 및 Application Gateway의 고도화가 계속해서 중요하게 거론되고 있습니다. 그리고 데이터 플랫폼에서도 관리성과 자동화, 멀티클라우드 환경을 위한 네이티브 지원 확대, Immutable 백업 등의 강한 컴플라이언스 요구에 발맞춘 기능이 강조되고 있습니다. AI 및 Foundry 관련 미리 보기 기능은 DevOps, 정책, 비용관리, 중앙화된 툴 관리 등을 통해 더욱 민첩하게 엔터프라이즈 성장 요구에 대응하고 있음을 보여줍니다.

또한, Azure 서비스의 지원 종료 및 사용 중단 소식도 전해졌는데, 이는 최신 운영환경에 맞춰 지속적으로 서비스 구조 개편 및 기술 업데이트가 이뤄지고 있음을 시사합니다. 이번 달 공개된 미리 보기 기능들은 곧 정식 지원으로 전환될 가능성이 높으며, 조직별 맞춤형 클라우드 관리 전략 수립에 큰 영향을 미칠 것입니다.

## 🚀 정식 지원 주요 업데이트

이번 달 정식 지원 카테고리에서는 네트워크, 데이터베이스, 스토리지, 재해복구, IAM 등 핵심 서비스의 기능 확장과 관리 편의성 증대가 두드러집니다.

### [Azure Database for PostgreSQL stable REST API version 2026-10-01](https://azure.microsoft.com/updates?id=579300)
PostgreSQL Flexible Server용 REST API의 새 버전이 정식 지원되었습니다. 유지관리, 불변 백업, CMK, FIPS 구성이 가능하고 프리미엄 SSD v2 및 버전 업그레이드 체크로 자율 튜닝이 강화되었습니다.

### [Azure Front Door TLS key exchange policy with post-quantum support](https://azure.microsoft.com/updates?id=577668)
Azure Front Door에서 TLS 키 교환 정책에 Post-Quantum 암호화 지원이 적용되어 미래형 보안 위협 대응력이 강화되었습니다. 표준, 고급, 커스텀 정책을 선택할 수 있습니다.

### [Azure Site Recovery for Azure Local](https://azure.microsoft.com/updates?id=579111)
Azure Local 환경에 Site Recovery 기능이 정식 지원되어, 온프레미스 VM을 클라우드로 복구/페일오버 할 수 있습니다. 생산 중단 없이 복구 계획 검증과 간편한 페일백이 가능합니다.

### [Azure Site Recovery support for zonal disaster recovery for Ultra disks](https://azure.microsoft.com/updates?id=582171)
Ultra Disk를 사용한 VM을 위한 Zone-to-Zone 재해복구 기능이 제공되어, 미션 크리티컬 워크로드의 가용성과 복구성 보장이 향상되었습니다.

### [Azure Storage Actions adds automatic task updates, execution controls, and case-sensitive matching](https://azure.microsoft.com/updates?id=578628)
Storage 작업 자동 업데이트, 실행 중단, 대소문자 구분 검색 연산자가 추가되어 Blob 및 Data Lake 스토리지의 작업 운영이 더욱 정교해졌습니다.

## 🔮 미리 보기 주요 업데이트

미리 보기 기능은 AI, Foundry, 네트워크, 스토리지, 데이터베이스, 관리 자동화 등에서 획기적인 혁신을 보여줍니다.

### [Advanced capacity insights are now available in Azure Storage Discovery](https://azure.microsoft.com/updates?id=578655)
스토리지 사용량, 접근 패턴, 데이터 연령, 오브젝트 분포 등 상세 인사이트로 스토리지 관리·최적화가 한층 효율적입니다.

### [Azure Developer CLI extension for Azure Document Intelligence and Content Understanding in Foundry Tools](https://azure.microsoft.com/updates?id=581318)
Foundry 환경에서 CLI 확장 기능이 제공되어, 문서 분석 결과를 마크다운·JSON으로 자동 저장·처리할 수 있습니다.

### [Azure Firewall IPv6 now supports application rules](https://azure.microsoft.com/updates?id=579507)
IPv6 환경에서 HTTP/HTTPS 레이어 7 필터링 규칙 지원으로 멀티스택 네트워크 보안 정책 일관성 유지가 가능합니다.

### [Extend immutability for PITR backups for Azure SQL Database and Azure SQL Managed Instance](https://azure.microsoft.com/updates?id=579305)
PITR 백업의 불변성 잠금 기간이 7일에서 최대 35일까지 확장되어 금융 등 규제 산업의 데이터 무결성 관리가 대폭 강화됐습니다.

### [Multi-disk crash-consistent VM restore points for Premium SSD v2 and Ultra Disks on VMs with SCSI disk controller](https://azure.microsoft.com/updates?id=579162)
Premium SSD v2 및 Ultra 디스크 VM의 멀티디스크 크래시 일관성 복구 포인트가 제공되어, 대규모 신속 복구가 가능합니다.

## 🛡️ 네트워크 & 보안

네트워크와 보안 분야에서는 Post-Quantum 지원, WAF 인사이트, Azure Route Server 관리, Application Gateway 정책 등 현행 및 미래 위협에 대비한 다양한 기능이 출시되었습니다.

### [Generally Available: Route maps for Azure Route Server](https://azure.microsoft.com/updates?id=578966)
Route Server의 라우트 맵 기능이 정식 지원되어 네트워크 경로 요약, 제어, 태깅, 경로 우선순위 설정 등이 가능합니다.

### [WAF Insights for Azure Application Gateway](https://azure.microsoft.com/updates?id=579280)
WAF Insights가 대시보드 기반으로 WAF 정책·로그를 통합해 분석할 수 있게 되어 네트워크 보안 대응 및 룰 관리가 용이해졌습니다.

### [JWT validation for Application Gateway for Containers](https://azure.microsoft.com/updates?id=576382)
컨테이너 기반 Application Gateway에서 JWT 중앙 검증이 가능해져 인증·토큰 정책을 클라우드 라우팅과 연계할 수 있습니다.

### [MCP gateway for Application Gateway for Containers](https://azure.microsoft.com/updates?id=576388)
모델 컨텍스트 프로토콜 기반 라우팅 기능이 도입되어, AI·API 중앙 집합 관리 및 인증·웹 방화벽 적용이 쉬워졌습니다.

### [Private ingress for Application Gateway for Containers](https://azure.microsoft.com/updates?id=576393)
Private Link 기반의 Application Gateway 프론트엔드는 내부 서비스의 보안망 확장과 다중 네트워크 연동이 편리하게 되었습니다.

## 🗄️ 데이터 플랫폼 및 스토리지

데이터 관리, 백업, 복구, 스토리지 자동화 등 클라우드 데이터 플랫폼의 핵심 기능들이 정식 지원 또는 미리 보기 형태로 다양하게 도입됐습니다.

### [Restart databases in Azure SQL DB via the Azure portal](https://azure.microsoft.com/updates?id=577992)
Azure SQL DB의 재시작/페일오버 기능을 포털에서 직접 수행할 수 있게 되어 운영 효율성과 장애 대응이 향상되었습니다.

### [Geo-Replication on partitioned namespaces for Azure Service Bus Premium](https://azure.microsoft.com/updates?id=579021)
파티션 네임스페이스와 지리적 복제 결합으로 대규모 메시징 인프라의 가용성과 확장성이 극대화되었습니다.

### [Change from virtual network integration to a private endpoint capable network configuration in Azure Database for PostgreSQL flexible server](https://azure.microsoft.com/updates?id=574541)
PostgreSQL 서버 네트워크를 가상 네트워크에서 Private Endpoint로 쉽게 전환, 안전한 데이터 접근 환경을 더 쉽게 구축할 수 있습니다.

### [Azure Storage Actions adds automatic task updates, execution controls, and case-sensitive matching](https://azure.microsoft.com/updates?id=578628)
Blob 및 Data Lake Storage 작업 정의 업데이트, 실행 중단, 대소문자 연산자 도입으로 데이터 운영의 자동화 및 관제 능력이 점점 높아지고 있습니다.

### [Advanced capacity insights are now available in Azure Storage Discovery](https://azure.microsoft.com/updates?id=578655)
스토리지 Discovery 서비스에서 상세 용량 및 사용 패턴 인사이트 제공으로 대규모 데이터 자원 전략 수립이 한층 용이합니다.

## 💡 Microsoft Foundry

Foundry 환경에서는 AI 에이전트 서비스, 중앙집중식 정책 관리, 비용 제어, 개발 CLI 확장 등 엔터프라이즈 AI 플랫폼 구축의 기반이 마련되고 있습니다.

### [Use Azure Storage permissions in Azure AI Search and Foundry IQ](https://azure.microsoft.com/updates?id=581303)
Azure Storage 권한 연동으로 Foundry 검색 엔진이나 AI 에이전트가 사용자별로 맞춤형 결과를 제공할 수 있습니다.

### [Central governance of hosted-agent outbound domains in Foundry Agent Service](https://azure.microsoft.com/updates?id=581328)
Azure Policy로 Hosted Agent의 egress 도메인 제어 가능, 운영자 중심의 중앙 통제 및 정책 적용이 지원됩니다.

### [Cost controls for model and agent spending in Microsoft Foundry](https://azure.microsoft.com/updates?id=581323)
Foundry 프로젝트별 모델 및 에이전트 예산 정책을 설정·차단할 수 있고, Azure Cost Management 이전에 선제적 소비 대응이 가능합니다.

### [Native A2A passthrough for hosted agents in Foundry Agent Service](https://azure.microsoft.com/updates?id=581313)
A2A 에이전트의 프로토콜 변환 없이 네이티브 요청 처리 가능, 에이전트 기반 확장성 및 커스텀화가 향상되었습니다.

### [Optimize agents from insights in Foundry Agent Service](https://azure.microsoft.com/updates?id=581483)
Foundry 포털 또는 개발 툴에서 통찰 기반 에이전트 최적화 기능 제공, 자동화된 성능 개선이 실현됩니다.

## ⚙️ 관리 및 마이그레이션

관리 자동화, 재해 복구, NAS 마이그레이션 등 클라우드 전환과 운영 효율화에 초점을 맞춘 업데이트가 관측됩니다.

### [Enhanced Azure Site Recovery support for VMSS Flex](https://azure.microsoft.com/updates?id=578926)
VMSS Flex 환경에서 Site Recovery 지원이 강화되어, 대규모 확장형 VM의 자동화 재해복구가 원활해집니다.

### [On-prem NAS share discovery and assessment are now available using Azure Migrate](https://azure.microsoft.com/updates?id=577975)
Dell 및 NetApp NAS클러스터의 자동화 인벤토리와 마이그레이션 평가로 온프레미스 스토리지 전환 계획 수립이 손쉬워졌습니다.

### [Azure Site Recovery support for zonal disaster recovery for Ultra disks](https://azure.microsoft.com/updates?id=582171)
Zone-to-Zone DR 기능으로 Ultra 디스크 기반 VM에 강력한 복구성 제공, 고객의 미션 크리티컬 워크로드 보호가 용이해졌습니다.

### [Azure Site Recovery for Azure Local](https://azure.microsoft.com/updates?id=579111)
Azure Local 환경에서도 Site Recovery 정식 지원으로 온프레미스와 클라우드 하이브리드 운영에 최적화가 실현됐습니다.

### [Azure Storage Actions adds automatic task updates, execution controls, and case-sensitive matching](https://azure.microsoft.com/updates?id=578628)
자동 작업 업데이트, 실행 중지, 대소문자 연산자 적용으로 데이터 작업 관리 및 사고 복구가 더 효율적으로 운영됩니다.

## ☠️ 지원 종료 및 사용 중단 안내

서비스 구조 혁신과 최신 기술 대응을 위한 지원 종료 및 사용 중단 소식이 담겼습니다.

### [Retirement: Azure Fluid Relay](https://azure.microsoft.com/updates?id=570498)
Azure Fluid Relay 서비스가 2027년 2월 2일자로 지원 종료 예정입니다. Fluid Framework의 셀프 호스팅 솔루션으로 전환이 필요합니다.

### [Retirement: OT security in Microsoft Defender for IoT](https://azure.microsoft.com/updates?id=576255)
2029년까지 OT 보안 컴포넌트가 단계적으로 사용 중단되며, Armis·Dragos·Forescout 등 제3자 솔루션으로의 전환 계획 수립이 요구됩니다.

### [Retirement: Support for Java 8, 11 and 17 in Azure Functions ends on September 1, 2027](https://azure.microsoft.com/updates?id=568586)
Azure Functions에서 Java 8·11·17 지원이 2027년 9월 1일부로 종료되며, 보안 취약점을 해결하기 위해 최신 Java 25로 업그레이드 필요성이 높아졌습니다.

### [Generally Available: Route maps for Azure Route Server](https://azure.microsoft.com/updates?id=578966)
라우트 맵 정식 지원이 기존 라우팅 솔루션 혁신을 촉진합니다.

### [Geo-Replication on partitioned namespaces for Azure Service Bus Premium](https://azure.microsoft.com/updates?id=579021)
서비스버스 메시징 인프라 구조 혁신과 병행, 기존 시스템의 전환 요구가 높아지고 있습니다.

## 총평 및 다음 달 전망

이번 달 Azure 업데이트는 확장성과 자동화, 보안, 컴플라이언스, AI 플랫폼의 신속한 진화가 두드러졌습니다. 네트워크·데이터·스토리지·마이그레이션의 진보가 기업 실무 환경에 직접적인 효익을 제시하며, 미리 보기 기능은 향후 정식 지원 이전까지 조직별 맞춤 전략 수립에 많은 시사점을 제공합니다. 지원 종료 및 사용 중단 안내는 최신 기술 트렌드와 운영환경의 변화에 민첩하게 대응할 필요성을 강조합니다.

다음 달에는 AI 기반 자동화·비용 통제·정책 관리 기능의 정식 지원 확대, 전환 마이그레이션 솔루션의 고도화, 컴플라이언스 및 보안 영역에서 포스트-퀀텀과 중앙화된 정책 관리의 실질적인 적용 사례가 더욱 풍부하게 공개될 것으로 기대됩니다. Azure 플랫폼을 활용하는 조직은 지속적인 기술 변화에 따른 리소스 전환·정책 개선·프로세스 혁신에 적극적으로 임해야 할 시점입니다.