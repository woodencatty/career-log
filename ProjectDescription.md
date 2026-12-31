### Zabbix 자동화된 모니터링 체계 및 알람 구축 (현행 운영 및 8.0 LTS 차세대 재설계)
  - 기간 : 2023.03 - 현재 (1차 구축 2023.03 - 2024.06 / 8.0 LTS 클린 재설계 진행 중)
  - 역할 : 주 담당자로서 아키텍처 설계, 자동화 개발 및 구축 진행
  - Zabbix(4.4.7 → 6.2.9 → 8.0 LTS 신규 설계), Python(FastAPI), PostgreSQL + TimescaleDB, Grafana

1. 배경 및 프로젝트 목적
- 4개 국가 IDC, 5개 지역 Azure에 분산된 글로벌 19개 Proxy, 약 3,100대 Host·47만여 개 Item 규모의 메트릭 수집 환경 운영
- 기존 Zabbix(4.4.7) 업그레이드와 함께 운영상 비효율 및 신뢰성 저하 요인 개선
    - 수기로 Metric 수집 설정을 진행하며 발생했던 CMDB와의 불일치 및 관리 편차 해소
    - 업무 현행에 맞지 않는 Master 서버 구성 변경 및 지역별 Proxy 서버 재배치
    - 무분별하게 발생하는 알람의 정제, 해결 알람 정리 및 정합성 상시 검증 체계 마련
- 이후 비-LTS(6.2.9) EOS 도래 및 현행 Group 기반 규칙의 구조적 한계를 근본 해소하기 위해 Zabbix 8.0 LTS 클린 신규 구축·재설계 착수

2. 설계 및 실행 과정 
- [1차 구축: CMDB 중심 수집 자동화 및 운영 표준화]
   - 자산 고유 식별자(CI)와 3단계 계층 태그(서비스 > 서버 > 역할)를 보유한 CMDB를 단일 기준(SSOT)으로 삼아 스케줄링 Python 스크립트로 Host 메타데이터, Agent/SNMP 인터페이스, Hostgroup·Template 바인딩 자동화
   - 변경사항 발생 시 Slack Interactive 승인 워크플로우를 거쳐 운영자 확인(Confirm) 후 Zabbix API로 반영하도록 안전장치 구성
   - 사내 라이브 서비스 관리 시스템과 연계해 서버 역할 조합별 Template을 동적 매핑하고, 가상 Host를 활용해 점검 상태·외부 플랫폼 상태·서비스 핵심 지표(동시접속 등)와 가상화·스토리지(VMware, Ceph 등) OS 무관 지표까지 통합 수집
   - 혼용되어 있던 N/W 인프라 Metric과 OS 서버 Metric을 Master 단위로 분리하여 ACL 격리 및 수집 부하 최적화
   - Slack 알람 발송 규칙과 시인성을 통일하고, 해결된 장애 알람은 주기적 스크립트로 원 메시지를 자동 회수(Strike 처리)
   - 일일 정합성 검증 리포트(IP 중복, Hostname 불일치, CMDB-Zabbix 미등록/삭제 대상, Agent 통신 불가 탐지) 및 미해소 알람 요약 발송 자동화
   - 리소스 사용량 최적화를 위해 난수 데이터 벤치마크(20개 장비·30초 단위·100개 항목 수집 부하 및 축적량 계산) 수행 후 PostgreSQL + TimescaleDB 도입
   - 부서별 요청에 맞춘 Grouping 규칙을 적용해 운영팀/개발팀용 Grafana 대시보드 제공
- [차세대 고도화: Zabbix 8.0 LTS 클린 재설계 및 전용 규칙 엔진 설계 진행 중]
   - 6.2.9 → 8.0 LTS(Agent2) 마이그레이션 대신 구조적 부채를 제거하는 클린 신규 구축 전략 채택
   - Hostname 기반 Autoregistration 충돌·IP 스왑 누락 이슈를 해소하기 위해 `Host name = CI`, `Visible name = CMDB 호스트명`으로 식별자 일원화(미등록 장비는 결정적 임시 CI 부여, Autoregistration 단일 진입 경로 확립)
   - Zabbix와 DB·계정을 격리한 전용 FastAPI + PostgreSQL 핸들러(규칙 엔진·Web UI) 설계: Hostgroup 자동 생성을 폐지하고 그룹 소속·Template 바인딩(`bind`)·알람 라우팅(`route`)·상태 제어(`state`) 규칙을 완전 분리
   - OS별 Item Template ← Trigger Template 1단계 상속 구조 및 매크로 접두어 규약으로 표준화하여 중복 Key 및 Template tag의 Problem 상속 이슈 회피
   - 채널별 Trigger Action 난립을 제거하고 단일 Webhook 출구(Trigger Action 1개 → Handler 비동기 큐, eventid 중복 제거, Host↔Channel 라우팅, 복구 시 원 메시지 회수 및 스레드 댓글)로 통합
   - 외부 점검 API 연동 시 Host 전체 비활성화 대신 해당 서비스의 Trigger만 선별 비활성화·복구하도록 설계하고, 모든 Zabbix 변경 작업에 dry-run·감사 로그(audit)·API 메서드 allowlist 적용

3. 성과
- 일부 담당자에 의존하던 Zabbix 관리를 CMDB 기반 자동화 및 승인 체계로 일반화하여 팀 내 누구나 대응 가능하도록 표준화
- Master 분리 및 시계열 DB(TimescaleDB) 도입으로 스토리지 리소스 대폭 최적화
   - Metric Data 2년치 기준 기존 12TB에서 3~4TB 수준으로 약 70% 압축
- 알람 빈도를 기존의 60% 수준으로 감축하고, 해결 알람 자동 회수 및 반복성 알람 통합으로 실제 대응 가능한 알람 체계와 장기 인사이트 확보
- 일일 정합성 검증 자동화로 3,100여 대 규모 환경의 등록 누락·불일치·Agent 장애를 선제 탐지하는 운영 거버넌스 확립

4. 회고 
- 비-LTS 버전(6.2.9) 업그레이드로 인해 OS보다 빠른 EOS를 겪으며 최신 OS 확장 제약을 경험 → 버전 선정 시 기반 OS와 미들웨어의 LTS 지원 주기를 함께 검증하는 사전 기준 수립 및 8.0 LTS 전환 착수
- 1차 구축 시 별도 Web 콘솔 없이 Zabbix 자체 Hostgroup/TemplateGroup 매칭 로직에 의존한 결과, 자동 생성된 Hostgroup이 3,800여 개로 폭증(실제 활용 약 300개)하고 채널별 Trigger Action 조합 폭발 및 예외 규칙 대응 한계가 발생
   - 과거 회고에서 도출한 한계와 기각 대안(Template tag 바인딩, TemplateGroup 네이밍 규칙, 다단계 Profile Template, CMDB 사전 Push 등)을 체계적으로 검증하여, 현재 전용 FastAPI 규칙 엔진과 8.0 LTS 기반의 선언적·분리형 아키텍처로 구조적 해결을 진행 중

---

### 폐쇄망 Kubernetes 클러스터 구축 및 AI(Vibe Coding) 기반 커스텀 이미지 배포/서비스 환경 구축
  - 기간 : 2026.08 - 현재 
  - 역할 : 주 담당자로서 클러스터·네트워크·GitOps·관찰가능성 아키텍처 설계 및 구축 진행 (MCP 연동 환경은 타 팀 협업)
  - Kubernetes(Air-gapped), Cilium(eBPF·Hubble), ArgoCD, Vault + External Secrets Operator, cert-manager, Coroot(eBPF·Prometheus·ClickHouse)

1. 배경 및 프로젝트 목적
- 반복되는 OS EOS에 대한 운영 피로감 해소 및 팀 내 시스템의 HA·리소스 최적화를 위해 폐쇄망(Air-gapped) 온프레미스 Kubernetes 클러스터 구축
- 구축 도중 비개발 부서의 AI(Vibe Coding) 기반 앱을 안전하고 빠르게 배포·서비스할 수 있는 플랫폼 구축이 긴급 요청되어 목적에 추가 수용

2. 설계 및 실행 과정 
- [폐쇄망 Hub-and-Spoke 클러스터 분리 및 GitOps 거버넌스]
  - 외부 인터넷이 차단된 폐쇄망 환경에서 사내 프라이빗 OCI/컨테이너 레지스트리 기반으로 관리 클러스터(3노드 HA, kube-vip)와 고사양 서비스 클러스터(3노드)를 분리 구축해 운영 안정성과 확장성 확보
  - 관리 클러스터에 ArgoCD와 Vault를 집약하고, App-of-Apps 및 ApplicationSet(git-dir·list generator)으로 두 클러스터를 선언적으로 통합 관리
  - 폐쇄망 변경 안전성을 위해 ArgoCD는 수동 승인 배포(Manual Sync, No-Prune, ServerSideApply) 원칙을 적용하고, 플랫폼 인프라 저장소(Helm multi-source)와 사용자 앱 배포 저장소(표준 YAML 템플릿)를 분리
  - ArgoCD AppProject RBAC으로 사용자 앱의 배포 범위를 전용 Namespace 및 허용 리소스(Deployment·Service·Ingress·Cilium 네트워크 정책)로 엄격 격리
- [Cilium eBPF 네트워킹 및 기존 CMDB 호환 단일 VIP 설계]
  - VM/물리서버 중심의 기존 CMDB가 동적 Pod 구조를 수용하지 못하는 제약을 해결하기 위해 Cilium(Native Routing, kube-proxy replacement, eBPF Masquerade, LB-IPAM, L2 Announcement, Egress Gateway, Embedded Envoy Ingress) 도입
  - 서비스당 전용 VIP를 할당(`dedicated` Ingress)하고 Ingress/Egress IP를 단일화하여 사내 네트워크와 CMDB에서는 K8s 서비스가 하나의 VM처럼 대표 IP 1개로 인지·관리되도록 설계
  - 관리/도구용 VLAN과 사용자 앱 전용 VLAN을 분리하고, L2 Announcement 리더 노드에만 VLAN VIP를 동적 바인딩·라벨 동기화하는 자체 DaemonSet(VIP Binder)을 구현해 ConfigMap 수정만으로 무재시작 VIP 확장이 가능하도록 구성
- [시크릿·TLS 자동화 및 스토리지 구성]
  - 관리 클러스터에 Vault HA(Raft 3노드, Shamir 3/5)와 cert-manager(자체 Root CA, 내부 mTLS) 구축
  - External Secrets Operator(ESO)와 클러스터별 최소 권한(read-only) Vault AppRole을 연동해 공인 와일드카드 TLS 인증서를 양 클러스터에 자동 배포·주기 갱신
  - Vault 재기동 시 Sealed 상태 복구를 위한 경량 무권한(no-RBAC) Python auto-unseal 헬퍼를 설계·모의 검증하고, 스토리지는 워크로드 특성에 따라 `local-path`(Retain 정책 분리)와 사내 NAS 기반 `NFS CSI` 병행 운용
- [클러스터 관찰가능성(Observability) 스택 구축]
  - 폐쇄망 환경에서 전체 이미지를 내부 매핑하여 관리·서비스 양 클러스터에 eBPF 기반 관찰가능성 플랫폼 Coroot(Operator, eBPF node-agent, cluster-agent, Prometheus, ClickHouse + Keeper HA, kube-state-metrics) 구축
  - Cilium Hubble(Relay·UI, cert-manager mTLS)로 L3/L4/L7 네트워크 플로우 가시성을 확보하고, Headlamp 클러스터 운영 대시보드 제공

3. 성과
- 난립하던 신규 서버·앱 배포 요청에 대해 표준 템플릿과 승인 기반 GitOps 파이프라인으로 반자동화 대응하여 운영 피로도 대폭 감소
   - 사용자는 MCP를 통해 통일된 ImageBase 위에서 작업하고, 승인 기반 GitOps 워크플로우로 배포·서비스까지 진행
   - VM 제공 시 최대 3일 소요되던 리드타임을 수 시간 내로 단축 (현재 8개 서비스 운영 중)
   - 변경 요구사항에 대해 이미지 재빌드 없이 설정 변경만으로 대응 가능하도록 분리 설계
- VM(OS Base) 제공 대비 기본 소모 리소스 부담 대폭 절감 및 보안조치 자동화
   - 기본 메모리 4GB → ~100MB, 기본 디스크 60GB → ~1GB 수준으로 절감하고 공통 보안 기준을 베이스 이미지·정책에 내재화
- 폐쇄망 온프레미스 환경에서 GitOps·시크릿 자동화·eBPF 기반 메트릭/네트워크 관찰가능성(Coroot·Hubble)까지 일관된 클라우드 네이티브 표준 스택 확보

4. 회고 
- 긴급 오픈 일정에 맞춰 서비스 개시를 우선시하다 보니 초기 장애 유형별 대응 표준이 부족해 원인 파악 및 복구 리드타임이 길어지는 문제를 경험
   - 핵심 배포·네트워크 안정화 이슈를 보완해 사내 일반 사용자 대상 공개 서비스로 전환 완료했으나, 운영 성숙도를 높이기 위한 고도화 과제(etcd·Vault Raft 스냅샷 백업, auto-unseal 실환경 적용 및 키 오프라인 보관 절차화, 관리 UI·Hubble SSO 인증 연동, 클러스터 알람 연동, 노드 커널 정합성 및 DB용 영속 스토리지 정책 정비)를 식별해 순차 보완 중
- 조직 내 첫 Kubernetes 도입 단계로서 기존 VM 중심 운영·자산 관리 체계와의 연동 표준을 지속 고도화 중

---


### Python FastAPI를 통한 인프라 운영 자동화 플랫폼(웹 콘솔) 구축
  - 상시
  - 역할 : 개발 담당으로서 설계 및 개발
  - Python FastAPI, PostgreSQL

1. 배경 및 프로젝트 목적
- Proxmox, Azure, VMware 상의 VM생성 및 관리 웹콘솔 개발(2022.03 ~ 2022.09)
- 인증서 발급 및 IIS 서버 인증서 갱신 시스템, 웹 콘솔 개발 (2024.11 ~ 2025.03)
- H/W 서버 상태관리, 부품 재고관리 시스템, 웹 콘솔 개발 (2023.05 ~ 2023.10)

2. 설계 및 실행 과정 
- 핵심 요구내용에 대해 업무 순서를 분해하여 절차화하고, 이를 로직으로 구성하여 개발진행
   - VM 작업 및 관리에 있어 필요한 표준을 정하고, 작업에 대한 감사로그를 남겨 사건 발생 시 확인할 수 있도록 하고, 비동기 작업 후에도 지속적으로 확인할 수 있도록 View 제공
- 인증서 발급의 경우 CrossCert Gateway에 요청하여 자동화된 과정을 통해 인증서 구매와 인증, 발급을 진행할 수 있도록 자동화. 또한 재무 담당 부서 및 직책자 확인을 자동화하여 복잡한 절차 없이 투명하게 진행되도록 설계
- H/W 서버상태의 경우 전 서버 표준화가 불가하여 표준화 규칙을 별도 설계하여 개발진행, 자동화된 로직에 따라 규칙을 생성하고 이를 DB화함.

3. 성과
- 시간 단위로 소요되던 작업 시간을 5분내에 생성할 수 있도록 단축하고, 진행 인원에 따라 다르게 조치되었던 내용을 획일화하여 표준화
- VM 작업 시 필요한 조치 사항을 코드로 작성하여 통일된 작업을 하도록 하고, 필요한 후속 조치에 대해 자동으로 진행될 수 있도록 구성
- 연 100건이 넘는 인증서 구매/발급/갱신 과정에서 발생하는 행정 절차를 간소화하고, 누락하지 않도록 DB화하여 관리
- 수기로 작성되던 사항을 DB화하여 통일된 항목으로 통계를 낼 수 있도록 정리, 실시간으로 부품 관리를 진행할 수 있도록 하여 물리서버 구성 계획에 적확한 정보를 제공

4. 회고 
- 초기 Proxmox 단일 기준으로 설계한 구조에 VMware, Azure, Hyper-V가 순차 추가되며 코드 중복과 결합도가 증가함 → 플랫폼별 공통 인터페이스 분리 리팩토링 필요
- 인증서의 경우 실제 대상인 장비의 종류가 다양하여 하나로 통일할 수 있도록 추가 개발이 필요
- 장비별 수집 데이터 스키마가 완전히 정규화되지 않았고, 반복적인 Key 생성 로직으로 서버 부하가 증가하여 데이터 구조 정리 및 리팩토링 진행 필요

---

### ELK Stack 운영·업그레이드 및 Prometheus 도입 PoC
- 기간 : ELK 2024.03 - 현재 / Prometheus 2026.02 - 현재
- 역할 : ELK 보조 담당자로서 업그레이드 및 운영 지원 / Prometheus 주 담당자로서 PoC 진행
- ELK Stack(7.17 -> 8.19), Filebeat, Winlogbeat, Auditbeat, Prometheus(Agent Mode)

1. 배경 및 프로젝트 목적
- 기존 운영 중인 ELK Stack(7.17)의 보안 대응 및 버전 유지보수를 위해 메이저 업그레이드 진행
  - 지속 증가하는 신규 로그 수집 요청에 맞춰 수집 정책 정리 및 적재 상태 추적 필요
- Zabbix(OS/인프라 중심)로 수집하기 어려운 Application Metric을 보완하기 위해 Prometheus 도입 검토

2. 설계 및 실행 과정
- ELK Stack 7.17 -> 8.19 메이저 버전 업그레이드 및 운영 지원
  - 테스트 환경에서 사전 구축을 통해 Deprecation 항목 점검 및 HTTPS 전환 검증 진행
  - 운영 3개 클러스터(총 20대) 대상 Rolling Upgrade 전환 작업 수행
  - Elasticsearch API로 Index별 Shard 수와 Document 수집량을 주기적으로 추적하여 적재 이상 여부 확인
  - 신규 수집 요청 시 유관 담당자와 수집 방식·보관 Policy 협의 후 Filebeat, Winlogbeat, Auditbeat 설정 반영
- Prometheus 기반 Application Metric 수집 PoC
  - 수집 대상 서버의 리소스 부담을 줄이기 위해 Prometheus Agent -> Central Prometheus 구조로 구성
  - 수집 설정 표준화를 위해 dpkg 패키징 형태로 일관된 배포가 가능하도록 설계
  - Nextcloud, BIND, Squid 서비스에 우선 적용하여 Application Metric 수집 테스트 진행

3. 성과
- 사전 검증을 바탕으로 운영 ELK 3개 클러스터(20대)를 서비스 영향 최소화 상태에서 8.19 버전으로 전환 완료
- 일 평균 600GB, 3,000개 인덱스 규모의 로그 수집 환경을 안정적으로 유지하며 신규 수집 요청 대응
- dpkg 기반 Prometheus 수집 표준 배포 구조를 검증하고, 기존 Zabbix에서 확인이 어려웠던 Application 레벨 지표 수집 가능성 확인

4. 회고
- ELK 초기 설계자가 아닌 보조 담당자로 참여해 아키텍처 사이징 및 ILM 설계 경험은 제한적이었으나, 메이저 Rolling Upgrade와 Shard·수집량 추적을 수행하며 대용량 로그 파이프라인의 운영 포인트를 파악함
- Prometheus는 수집 구조와 배포 표준화는 검증했으나, 기존 Zabbix와의 이중 운영 부담 및 사내 적용 기준 미정으로 일부 서비스 테스트 단계에 머무름
  - 향후 K8s 환경에 구축한 eBPF 관찰가능성 스택(Coroot·Prometheus·Hubble) 및 Zabbix 8.0 LTS 재설계와 연계해 VM·컨테이너 통합 모니터링 체계로 고도화할 계획