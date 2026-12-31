# Modular Career Catalog (지원 공고별 조합용 경력 모듈 라이브러리)

> 다양한 포지션(Observability, Kubernetes/플랫폼, SRE/DevOps, 시스템 엔지니어링·자동화) 지원 시 필요한 경험만 선택·조합해 바로 활용할 수 있도록 모든 업무·프로젝트·트러블슈팅 경험을 **12개의 독립 모듈(M01~M12)** 로 세분화해 정리한 마스터 카탈로그입니다.  
> 모든 사내 고유 시스템명·IP·도메인·인명은 외부 제출 가능하도록 일반화/추상화되어 있습니다.

---

## 공고 유형별 추천 모듈 조합 매트릭스

| 지원 포지션 유형 | 핵심 필수 모듈 (우선 배치) | 선택 보강 모듈 | 강조 포인트 |
| :--- | :--- | :--- | :--- |
| **Observability / 모니터링 플랫폼** | `M01`, `M02`, `M05`, `M06`, `M07` | `M11`(알람 최적화), `M12` | 대규모 수집 파이프라인(47만 Item·일 600GB), TimescaleDB/ClickHouse 검증, eBPF(Coroot·Hubble), 알람 노이즈 근본 제거 |
| **Kubernetes / Cloud Native 플랫폼** | `M03`, `M04`, `M05` | `M02`, `M08`, `M12` | 폐쇄망(Air-gapped) Hub-and-Spoke, Cilium eBPF & 자체 VIP Binder, ArgoCD GitOps 거버넌스, Vault·ESO, Coroot·Hubble |
| **SRE / DevOps / 인프라 자동화** | `M01`, `M03`, `M08`, `M09`, `M11` | `M06`, `M10`, `M12` | 장애 계기 레거시 해체·현대화, 멀티 하이퍼바이저·인증서·CDN API 자동화, 운영 거버넌스(dry-run·audit), AI 자동화 |
| **시스템 엔지니어 / 클라우드·인프라 운영** | `M01`, `M08`, `M09`, `M10`, `M11` | `M03`, `M06`, `M07` | 4개국 IDC·Azure 하이브리드 운영, VM/H·W/IPMI/인증서/CDN/AWS 자산 관리, 대용량 CDN 트러블슈팅 |
| **AI·MCP 활용 플랫폼/AIOps** | `M03`, `M02`, `M12` | `M10`, `M01` | MCP 기반 비개발자 앱 배포 파이프라인, AI 기반 SPLA 라이선스 자동 산정, Zabbix Web API·MCP 연동 테스트, AI Agent 스키마 매핑 기획 |

---

## M01. 대규모 Zabbix 모니터링 자동화·Master 분리 및 TimescaleDB 최적화
- **태그:** `#Observability` `#Zabbix` `#TimescaleDB` `#CMDB` `#Python` `#Alerting`
- **기간 / 역할:** 2023.03 - 2024.06 (구축 완료 후 현행 운영) / 주 담당(설계·개발·구축)
- **기술 스택:** Zabbix(4.4.7 → 6.2.9), Python, PostgreSQL, TimescaleDB, Grafana, Slack Interactive

### 요약 (이력서·2,000자 지원서용)
4개국 IDC·5개 지역 Azure 글로벌 19개 Proxy, 약 3,100대 Host·47만여 개 Item 규모의 Zabbix 모니터링을 CMDB(CI·계층 태그) 중심 자동화 체계로 재구축했습니다. N/W·OS Master 분리, 난수 벤치마크 기반 TimescaleDB 도입으로 2년치 메트릭을 12TB에서 3~4TB(약 70%)로 압축하고, Slack Interactive 승인·해결 알람 자동 회수·일일 정합성 검증을 구축해 알람 빈도를 기존 60% 수준으로 감축했습니다.

### 상세 내용
1. **배경 및 문제**
   - 글로벌 19개 Proxy, 약 3,100대 Host·47만여 개 Item을 수기 설정으로 운영하며 CMDB와의 불일치, 담당자 의존도, 과다 알람 및 무시되는 반복 알람 문제가 누적됨.
   - 네트워크 장비와 OS 서버가 단일 Master에 혼재되어 ACL 관리 및 수집 부하 최적화가 어려움.
2. **설계 및 실행**
   - **CMDB(SSOT) 기반 동기화 자동화:** 자산 고유 식별자(CI)와 3단계 계층 태그(서비스 > 서버 > 역할)를 기준으로 스케줄링 Python 스크립트가 Host 메타데이터, Agent/SNMP 인터페이스, Hostgroup·Template 바인딩을 자동 계산.
   - **변경 승인 안전장치:** 구성 변경 감지 시 즉시 적용하지 않고 Slack Interactive 서버를 통해 운영자 확인(Confirm) 후 Zabbix API로 반영.
   - **수집 범위 통합:** 사내 라이브 서비스 관리 시스템과 연계해 서버 역할 조합별 Template을 동적 매핑하고, 가상 Host를 활용해 점검 상태·외부 플랫폼 상태·서비스 핵심 지표(동시접속 등)와 가상화·스토리지(VMware·Ceph 등) OS 무관 지표까지 통합 수집.
   - **아키텍처·DB 최적화:** N/W 인프라와 OS 서버 Master를 분리해 ACL 격리·부하를 분산하고, 20개 장비·30초 단위·100개 항목 난수 벤치마크로 쓰기 부하와 축적량을 사전 계산한 뒤 PostgreSQL + TimescaleDB 도입.
   - **알람 라이프사이클 및 정합성 거버넌스:** Slack 알람 포맷을 표준화하고 해결된 장애 알람은 주기적 스크립트로 원 메시지를 자동 회수(Strike 처리). 일일 CMDB-Zabbix Diff(IP 중복·Hostname 불일치·미등록/삭제 대상·Agent 통신 불가) 및 미해소 알람 요약 리포트 자동화. 부서별 Grouping 기반 Grafana 대시보드 제공.
3. **성과**
   - 2년치 메트릭 스토리지 **12TB → 3~4TB(약 70% 압축)** 달성.
   - 알람 빈도 **기존의 60% 수준으로 감축** 및 해결 알람 자동 회수로 채널 시인성·대응률 개선.
   - 특정 담당자 의존 관리를 CMDB 기준 표준 운영 체계로 전환하고, 3,100여 대 규모의 등록 누락·Agent 장애를 일일 자동 탐지.
4. **회고**
   - 비-LTS(6.2.9) 채택으로 OS보다 빠른 EOS를 경험하며 OS·미들웨어 LTS 주기 사전 검증 기준을 수립.
   - 별도 Web 콘솔 없이 Zabbix 자체 Hostgroup/TemplateGroup 매칭 로직에 의존한 결과 자동 생성 Hostgroup이 3,800여 개로 폭증(실활용 ~300개)하는 구조적 한계를 도출 → `M02` 차세대 재설계로 직결.

---

## M02. Zabbix 8.0 LTS 차세대 클린 재설계 및 전용 FastAPI 규칙 엔진
- **태그:** `#Observability` `#Zabbix8` `#FastAPI` `#TimescaleDB` `#ClickHouse` `#Architecture` `#MCP`
- **기간 / 역할:** 2026 - 현재 (설계·PoC·구축 진행 중) / 주 담당(아키텍처 설계·프로토타이핑, 팀 동료와 구조 최적화 협업)
- **기술 스택:** Zabbix 8.0 LTS(Agent2), Python(FastAPI), PostgreSQL, TimescaleDB, ClickHouse, MCP

### 요약 (이력서·2,000자 지원서용)
비-LTS EOS 및 Hostgroup 폭증(3,800여 개)·채널별 Trigger Action 조합 폭발 문제를 근본 해소하기 위해 Zabbix 8.0 LTS 클린 재설계에 착수했습니다. TimescaleDB·ClickHouse 테스트 환경을 각각 구축해 비교 검증하고, `Host name = CI` 일원화, Zabbix DB와 격리된 전용 FastAPI 규칙 엔진(바인딩·라우팅·상태 제어 분리), 단일 Webhook 출구·dry-run/audit 및 Web API·MCP 연동 테스트를 진행 중입니다.

### 상세 내용
1. **배경 및 문제**
   - 6.2.9 비-LTS EOS 도래와 함께 현행 구조의 3대 부채(Hostgroup 3,800여 개 폭증, 채널별 MediaType·Trigger Action 조합 폭발, Hostname 기반 Autoregistration 충돌·IP 스왑 누락)를 단순 업그레이드로는 해소할 수 없었음.
2. **설계 및 실행**
   - **시계열 백엔드 비교 검증:** Zabbix 8.0 LTS 릴리즈 직후 **TimescaleDB와 ClickHouse 기반 테스트 환경을 각각 구축**해 수집·압축·운영 적합성을 검증.
   - **대안 검토 및 아키텍처 확정:** Discovery·Regex·Template tag 바인딩·TemplateGroup 네이밍·다단계 Profile Template·CMDB Push 사전 생성 등 여러 대안을 검토·기각(Template tag의 Problem 상속 및 중복 Key 제약 등 Zabbix 내부 제약 검증)하고 팀 동료와의 아키텍처 리뷰를 거쳐 클린 신규 구축안 확정.
   - **식별자·등록 일원화:** `Host name = CI`, `Visible name = CMDB 호스트명`으로 식별자를 고정하고, Autoregistration 단일 진입 경로 및 미등록 자산용 결정적 임시 CI 부여 체계 설계.
   - **전용 FastAPI + PostgreSQL 규칙 엔진 분리:** Hostgroup 자동 생성을 폐지하고 그룹 소속·Template 바인딩(`bind`)·알람 라우팅(`route`)·상태 제어(`state`)를 독립 규칙으로 분리. OS별 Item Template ← Trigger Template 1단계 상속과 매크로 접두어 규약 표준화.
   - **단일 알람 출구 및 안전성 거버넌스:** Trigger Action 1개 → 전용 Webhook Handler(즉시 응답 후 비동기 큐, eventid 중복 제거, Host↔Channel 라우팅, 복구 시 원 메시지 Strike 및 스레드 댓글)로 통합. 외부 점검 API 연동 시 Host 전체가 아닌 해당 Trigger만 선별 비활성화·복구. 모든 API 변경에 `dry-run`·감사 로그(`audit`)·API 메서드 allowlist 적용, DB/계정을 Zabbix와 완전 격리.
   - **API 공식화 및 MCP 연동 테스트:** Web API 기반 Host-Template 자동 매칭과 MCP 연동 테스트를 병행 수행.
3. **성과**
   - 6.2.9에서 누적된 구조적 한계와 Zabbix 8.0 내부 제약(신규 Role 기반 API 차단, 매크로 우선순위, Unlink 이력 동작 등)을 사전 검증 완료하고 명확한 차세대 아키텍처 기준선 확립.
   - TimescaleDB·ClickHouse 이중 PoC 및 Web API/MCP 연동 테스트로 확장 가능한 운영 자동화 기반 확보.
4. **회고 및 고도화 방향**
   - 8.0 출시 전 기존 자동화 로직 최적화를 선행 완료하지 못한 우선순위 관리의 아쉬움을 반성하며, 향후 공식 API 모듈 기반의 시각적 웹 규칙 관리 콘솔로 완성도를 높일 예정.

---

## M03. 폐쇄망(Air-gapped) Kubernetes Hub-and-Spoke 클러스터 & GitOps 배포 플랫폼
- **태그:** `#Kubernetes` `#AirGapped` `#ArgoCD` `#GitOps` `#AI-MCP` `#PlatformEngineering`
- **기간 / 역할:** 2026.08 - 현재 / 주 담당(클러스터·GitOps 설계·구축, MCP 연동은 타 팀 협업)
- **기술 스택:** Kubernetes, containerd, kube-vip, ArgoCD(App-of-Apps·ApplicationSet), Private OCI Registry, GitLab

### 요약 (이력서·2,000자 지원서용)
반복되는 OS EOS 해소와 비개발 부서 AI(Vibe Coding) 앱 배포 지원을 위해 외부 인터넷이 차단된 폐쇄망 환경에서 관리(3노드 HA)·서비스(3노드) 분리형 K8s 클러스터를 구축했습니다. 사내 프라이빗 OCI 레지스트리와 ArgoCD ApplicationSet·Manual Sync·AppProject RBAC 격리를 적용해 배포 리드타임을 최대 3일에서 수 시간 내로 단축(8개 서비스 운영)하고, VM 대비 기본 자원(RAM 4GB→~100MB, Disk 60GB→~1GB)을 절감했습니다.

### 상세 내용
1. **배경 및 문제**
   - 반복되는 OS EOS 대응 피로감 해소 및 팀 내 시스템 HA·리소스 최적화를 위해 온프레미스 K8s 도입을 추진하던 중, 비개발 부서의 AI(Vibe Coding) 앱을 안전하고 빠르게 배포·서비스할 수 있는 환경(개발 모드 지원 파이프라인 포함) 구축이 긴급 요청됨.
2. **설계 및 실행**
   - **폐쇄망 Hub-and-Spoke 분리:** 인터넷 차단 환경에서 사내 프라이빗 OCI/컨테이너 레지스트리만으로 전체 이미지·Helm Chart를 조달. 관리 클러스터(3노드 HA, kube-vip API VIP)에 ArgoCD·Vault를 집약하고, 고사양 서비스 클러스터(3노드)는 원격 배포만 수신하도록 분리.
   - **선언적 GitOps 거버넌스:** ArgoCD App-of-Apps와 ApplicationSet(git-dir·list generator)으로 2개 클러스터의 약 30개 Application을 통합 관리. 폐쇄망 변경 안전성을 위해 **Manual Sync(수동 승인), No-Prune, ServerSideApply** 원칙 적용.
   - **저장소·권한 격리 및 셀프서비스 온보딩:** 플랫폼 인프라 저장소(Helm multi-source + manifests)와 사용자 앱 저장소(Plain YAML 5개 플레이스홀더 표준 템플릿)를 분리하고, **ArgoCD AppProject RBAC**으로 사용자 앱 배포 범위를 전용 Namespace 및 허용 리소스로 엄격 제한.
   - **MCP 협업 배포 파이프라인:** 사용자가 MCP를 통해 보안 기준이 내재화된 통일 ImageBase 위에서 작업하고, 설정 분리 설계로 이미지 재빌드 없이 변경 요구사항에 대응할 수 있도록 반자동화 워크플로우 구성.
3. **성과**
   - 신규 서비스 제공 리드타임 **최대 3일 → 수 시간 내 단축** (현재 8개 서비스 운영 중).
   - VM(OS Base) 대비 기본 리소스 대폭 절감(**메모리 4GB → ~100MB, 디스크 60GB → ~1GB**) 및 공통 보안조치 자동 반영.
   - 조직 내 첫 폐쇄망 K8s 프로덕션 플랫폼을 단기간 내 안정 오픈.
4. **회고 및 고도화 방향**
   - 긴급 오픈 우선으로 초기 장애 대응 표준이 부족했고, 변경 작업 시 운영 경험치 보완 필요성을 체감. 핵심 배포·네트워크 이슈를 보완해 사내 공개 운영 중이며, etcd 백업·노드 커널 정합성·관리 UI SSO 인증 등 운영 성숙도 과제를 순차 보완 중.

---

## M04. Cilium eBPF 네트워킹 및 기존 CMDB 호환 단일 대표 VIP 아키텍처
- **태그:** `#Kubernetes` `#Cilium` `#eBPF` `#Networking` `#CMDB` `#DaemonSet`
- **기간 / 역할:** 2026.08 - 현재 / 주 담당(네트워크 아키텍처 설계 및 VIP 바인더 구현)
- **기술 스택:** Cilium(eBPF), LB-IPAM, L2 Announcement, Egress Gateway, Embedded Envoy Ingress, VLAN, DaemonSet

### 요약 (이력서·2,000자 지원서용)
동적 Pod 구조를 수용하지 못하는 기존 VM/물리서버 중심 CMDB 및 사내 네트워크 정책과 호환되도록 Cilium(Native Routing·kube-proxy replacement·LB-IPAM·L2 Announcement·Egress Gateway·dedicated Ingress)으로 서비스당 Ingress/Egress 단일 대표 VIP를 구현했습니다. 관리/앱 VLAN을 분리하고 L2 리더 노드에만 VIP를 동적 바인딩하는 자체 DaemonSet(ConfigMap 무재시작 반영)을 구축했습니다.

### 상세 내용
1. **배경 및 문제**
   - 기존 사내 CMDB와 방화벽/ACL 체계가 VM·물리서버 단위 고정 IP를 전제로 설계되어 있어, 수시로 생성·소멸하는 Pod IP를 그대로 수용할 수 없었음.
2. **설계 및 실행**
   - **Cilium eBPF 풀스택 구성:** Native Routing, kube-proxy replacement, eBPF masquerade 기반으로 고성능 데이터플레인을 구성하고, Embedded Envoy Ingress의 `dedicated` 모드로 서비스당 전용 인바운드 VIP 할당.
   - **Ingress/Egress IP 단일화:** Cilium LoadBalancer + L2 Announcement(인바운드)와 Cilium Egress Gateway SNAT(아웃바운드)를 동일 대표 VIP로 일치시켜, 외부 네트워크 및 기존 CMDB에서는 K8s 서비스가 하나의 일반 VM처럼 대표 IP 1개로만 인지·관리되도록 설계(하위 Pod는 CMDB 비관리 경계 확립).
   - **VLAN 분리 및 자체 VIP Binder DaemonSet 구현:** 관리/플랫폼 도구용 VLAN과 사용자 앱 전용 VLAN을 분리하고, kube-vip API VIP를 보유한 L2 리더 노드의 VLAN 인터페이스에만 서비스 VIP를 바인딩·리더 라벨을 동기화하는 자체 DaemonSet을 구현. ConfigMap을 주기 감시해 재기동 없이 신규 서비스 VIP를 동적 반영(허용 IP 대역 검증·오류 무시 안전장치 포함).
3. **성과**
   - 기존 사내 CMDB·방화벽·네트워크 운영 체계를 전면 개편하지 않고도 Kubernetes 서비스를 자연스럽게 통합 수용.
   - 신규 앱 온보딩 시 ConfigMap 기반 무재시작 VIP 할당으로 네트워크 변경 리스크 최소화.
4. **회고**
   - VIP 제거 시 자동 언바인딩 미지원 및 Cilium 설정 변경 시 에이전트 재기동 특성 등 운영 시 주의 포인트를 문서화해 안전 변경 기준을 정립.

---

## M05. Kubernetes 시크릿/TLS 자동화(Vault·ESO) 및 eBPF 관찰가능성(Coroot·Hubble) 구축
- **태그:** `#Kubernetes` `#Observability` `#eBPF` `#Coroot` `#Hubble` `#Vault` `#ESO` `#cert-manager` `#Security`
- **기간 / 역할:** 2026.08 - 현재 / 주 담당(시크릿·TLS·관찰가능성·스토리지 아키텍처 설계 및 구축)
- **기술 스택:** HashiCorp Vault(Raft HA), External Secrets Operator(ESO), cert-manager, Coroot(Operator·eBPF·Prometheus·ClickHouse), Cilium Hubble, Headlamp, local-path, NFS CSI

### 요약 (이력서·2,000자 지원서용)
폐쇄망 K8s 양 클러스터에 Vault Raft HA(3노드)·ESO·cert-manager 기반의 TLS/시크릿 자동 배포 체계와 무권한(no-RBAC) Python auto-unseal 헬퍼를 설계했습니다. 또한 폐쇄망 이미지 전수 매핑을 통해 eBPF 기반 관찰가능성 플랫폼 Coroot(Prometheus·ClickHouse HA)과 Cilium Hubble(mTLS L3/L4/L7 플로우)을 구축해 클러스터 전반의 메트릭·네트워크 가시성을 확보했습니다.

### 상세 내용
1. **배경 및 문제**
   - 관리·서비스 분리 클러스터 환경에서 공인 와일드카드 TLS 인증서와 내부 mTLS 인증서를 수동 관리하면 만료 장애 및 보안 리스크가 크며, 폐쇄망 클러스터 내부의 컨테이너·네트워크 이상을 한눈에 파악할 관찰가능성 체계가 필수적이었음.
2. **설계 및 실행**
   - **시크릿·TLS 자동화 파이프라인:** 관리 클러스터에 Vault HA(Raft 3노드, Shamir 3/5, Retain PV)와 cert-manager(자체 Root CA, 내부 mTLS) 구축. External Secrets Operator(ESO)와 클러스터별 최소 권한(read-only) Vault AppRole을 연동해 공인 와일드카드 TLS 인증서를 양 클러스터에 자동 배포·1시간 주기 동기화.
   - **경량 무권한 Auto-Unseal 헬퍼 설계:** Vault Pod 재기동 시 Sealed 상태 복구를 위해 Kubernetes API 권한(RBAC)이 전혀 없는 Python 표준 라이브러리 기반 auto-unseal 헬퍼를 설계하고 모의 검증 완료(수동 unseal fallback 유지).
   - **폐쇄망 eBPF 관찰가능성 구축:** 인터넷 차단 환경에서 Coroot Operator의 모든 하위 컴포넌트 이미지(eBPF node-agent, cluster-agent, Prometheus, ClickHouse + Keeper 3노드 HA, kube-state-metrics)를 내부 레지스트리에 전수 매핑해 양 클러스터에 구축·안정 운영.
   - **네트워크·클러스터 가시성 확보:** Cilium Hubble(Relay + UI, cert-manager mTLS)로 L3/L4/L7 서비스 간 트래픽 플로우를 시각화하고, Headlamp 대시보드로 양 클러스터 리소스 상태를 통합 점검.
   - **이중 스토리지 정책:** 노드 고정형 `local-path`(Delete/Retain 정책 분리)와 사내 NAS 연동 `NFS CSI`를 워크로드 특성에 따라 병행 운용.
3. **성과**
   - 공인 와일드카드 TLS 갱신 시 Vault KV 버전 갱신만으로 양 클러스터 Ingress Secret이 자동 동기화되는 중앙화 구조 확립.
   - 폐쇄망 온프레미스 환경에서 eBPF 기반 메트릭·프로파일링(Coroot)과 네트워크 플로우(Hubble) 관찰가능성 표준 스택 확보.
4. **회고 및 고도화 방향**
   - auto-unseal 헬퍼의 실환경 적용, Vault Raft 스냅샷 및 키 오프라인 보관 절차화, 대시보드/Hubble UI SSO 인증 연동, 클러스터 알람(Alerting) 파이프라인 연결, DB 워크로드용 영속 스토리지 옵션(NFS `soft` 개선) 정비를 차기 과제로 추진 중.

---

## M06. ELK Stack 8.19 업그레이드·ElastAlert 장애조치 및 대용량 로그 파이프라인 운영
- **태그:** `#Observability` `#ELK` `#Elasticsearch` `#Beats` `#ElastAlert` `#LogPipeline`
- **기간 / 역할:** 2024.03 - 현재 / 보조 담당(메이저 업그레이드 수행, 수집 정책·장애 조치·대시보드 운영)
- **기술 스택:** Elasticsearch·Logstash·Kibana(7.17 → 8.19), Filebeat, Winlogbeat, Auditbeat, ElastAlert

### 요약 (이력서·2,000자 지원서용)
일 평균 600GB, 3,000개 인덱스 규모의 ELK Stack 운영 3개 클러스터(총 20대)를 테스트 사전 검증(Deprecation·HTTPS 전환)을 거쳐 7.17에서 8.19로 Rolling Upgrade 완료했습니다. Elasticsearch API 기반 Shard·Document 수집량 주기 추적, ElastAlert 장애 조치, Filebeat/Winlogbeat/Auditbeat 수집 개선 및 대시보드 구성을 수행했습니다.

### 상세 내용
1. **배경 및 문제**
   - 구버전 ELK Stack(7.17)의 보안 대응 및 유지보수를 위한 메이저 업그레이드가 필요했으며, 신규 로그 수집 요청 증가와 ElastAlert 운영 이슈에 안정적으로 대응해야 했음.
2. **설계 및 실행**
   - **사전 검증 및 Rolling Upgrade:** 테스트 환경을 사전 구축해 Deprecation 항목과 HTTPS 전환 영향도를 검증한 뒤, 운영 3개 클러스터(총 20대)를 순차 Rolling Upgrade 수행.
   - **적재 상태 추적 및 장애 조치:** Elasticsearch API로 Index별 Shard 수와 Document 수집량을 주기적으로 모니터링해 적재 이상 여부를 선제 확인하고, ElastAlert 장애 발생 시 원인 파악 및 복구 조치 수행.
   - **수집 정책 개선 및 시각화:** 신규 로그 수집 요청 시 유관 부서와 보관 Policy·수집 방식을 협의해 Filebeat·Winlogbeat·Auditbeat 수집 구성을 개선하고 운영 대시보드 작성.
3. **성과**
   - 운영 ELK 3개 클러스터(20대)를 서비스 영향 최소화 상태에서 **8.19 버전으로 전환 완료**.
   - **일 평균 600GB, 3,000개 인덱스** 규모의 대용량 로그 파이프라인 안정 운영 및 신규 수집·알람 요구 적시 대응.
4. **회고 및 고도화 방향**
   - 보조 담당 참여로 초기 클러스터 사이징·ILM 설계 경험은 제한적이었으나, 메이저 Rolling Upgrade·Shard 추적·ElastAlert 장애 조치를 통해 대용량 로그 파이프라인의 핵심 운영 포인트를 체득. 향후 Winlogbeat 수집 데이터를 활용한 통신 Flow Map 시각화 등 데이터 활용 고도화를 구상 중.

---

## M07. Prometheus(Agent·remote_write) Application Metric 표준화 및 노후 서버 통합 회수
- **태그:** `#Observability` `#Prometheus` `#remote_write` `#dpkg` `#ApplicationMetrics`
- **기간 / 역할:** 2026.02 - 현재 / 주 담당(아키텍처 PoC, 패키징 표준화, 수집 통합)
- **기술 스택:** Prometheus(Agent Mode, remote_write), dpkg, Grafana

### 요약 (이력서·2,000자 지원서용)
OS 중심 Zabbix의 사각지대인 Application Metric 수집을 위해 Prometheus Agent(`remote_write`) → Central 구조와 `dpkg` 패키징 표준 배포 체계를 구축해 Squid·BIND·Nextcloud·사내 통합 메신저 메트릭을 수집했습니다. 이 과정에서 Sentry 및 노후 Prometheus 수집을 통합해 구 서버를 회수했으며, 팀 리뷰를 통해 운영 효율성 한계를 객관적으로 재평가하고 향후 K8s 관찰가능성 스택과의 통합 방향을 수립했습니다.

### 상세 내용
1. **배경 및 문제**
   - OS·인프라 중심의 Zabbix만으로는 미들웨어·애플리케이션 내부 지표(캐시 히트율, DNS 질의, 메신저 상태 등)를 파악하기 어려웠으며, 산발적으로 존재하던 구 모니터링 수집 서버의 통합 정리가 필요했음.
2. **설계 및 실행**
   - **저부하 수집 구조 및 표준 패키징:** 대상 서버 리소스 부담을 최소화하기 위해 Prometheus Agent Mode(`remote_write`) → Central Prometheus 구조를 설계하고, 설정 편차를 없애기 위해 `dpkg` 패키지 형태로 표준 배포 체계 구축.
   - **주요 서비스 적용 및 서버 통합:** Squid, BIND, Nextcloud, 사내 통합 메신저까지 Application Metric 수집을 확장하고, 기존 Sentry 및 노후 Prometheus 수집 대상을 신규 체계로 통합해 구 서버 자원 회수.
3. **성과**
   - `dpkg` 기반 표준 배포 구조로 4개 핵심 서비스의 Application 레벨 메트릭 수집 검증 완료.
   - 구 Prometheus 및 Sentry 수집 파이프라인 통합으로 **노후 모니터링 서버 회수(인프라 자원 절감)**.
4. **회고**
   - 팀 동료의 아키텍처 피드백을 수용해 재검토한 결과, VM 환경에서의 Prometheus 단독 확장은 기존 Zabbix와의 이중 운영 부담 및 운영 비효율을 초래함을 객관적으로 인지.
   - 설계 초기 단계에서 운영 효율성을 더 엄격히 검증하지 못한 아쉬움을 교훈 삼아, 시범 수집 중인 서비스는 안정 유지하되 향후 K8s eBPF 관찰가능성(Coroot·Prometheus) 및 Zabbix 8.0 LTS와 연계한 통합 구조로 재편할 계획.

---

## M08. 멀티 하이퍼바이저 VM 프로비저닝·운영 웹 콘솔 구축 및 고도화
- **태그:** `#Automation` `#FastAPI` `#Virtualization` `#Proxmox` `#VMware` `#Azure` `#HyperV` `#PostgreSQL`
- **기간 / 역할:** 2022.03 - 현재 (초기 구축 22.03~22.09, 기능 확장 상시) / 개발 담당(설계·개발·고도화)
- **기술 스택:** Python, FastAPI, PostgreSQL, Proxmox, VMware, Azure, Hyper-V

### 요약 (이력서·2,000자 지원서용)
Proxmox·VMware·Azure·Hyper-V 환경의 수기 VM 생성·관리 편차를 없애기 위해 FastAPI·PostgreSQL 기반 통합 웹 콘솔을 개발해 시간 단위 작업을 5분 내로 단축했습니다. 감사로그·비동기 상태 확인 View를 구현했으며, 이후 VLAN 제한, 프라이빗 클라우드 대시보드·VM 검색, OS 업그레이드 계획 지원용 Hyper-V VM 현황 시각화 기능까지 지속 고도화했습니다.

### 상세 내용
1. **배경 및 문제**
   - 멀티 하이퍼바이저·클라우드 환경에서 수기 VM 프로비저닝과 후속 조치(네트워크, 보안, 자산 등록 등)에 시간 단위 공수가 들고 담당자별 작업 편차가 발생함.
   - 대규모 OS 업그레이드 진행 시 하이퍼바이저별 VM 현황을 한눈에 파악해 계획을 세우기 어려웠음.
2. **설계 및 실행**
   - **업무 절차 코드화 및 거버넌스:** VM 생성 및 필수 후속 조치를 단계별 로직으로 분해·표준화하고, PostgreSQL에 모든 작업의 감사로그를 기록하며 비동기 작업 진행 상황을 지속 추적할 수 있는 전용 View 제공.
   - **운영 기능 지속 고도화:** 운영 요청에 맞춰 VLAN 할당 제한(네트워크 오설정 방지), 프라이빗 클라우드 대시보드, 가상화 호스트·VM 통합 검색 기능을 추가.
   - **OS 업그레이드 계획 지원 시각화:** 전사 Windows/Linux OS 업그레이드 수행 중 Hyper-V VM 현황을 시각적으로 정리하는 기능을 추가해 단계적 작업 계획 수립을 지원.
3. **성과**
   - 시간 단위 소요되던 VM 프로비저닝을 **5분 내로 단축**하고 담당자 간 조치 편차 제거.
   - 멀티 하이퍼바이저 자산 검색·VLAN 통제·Hyper-V 시각화 기능으로 일상 운영 및 대규모 OS 업그레이드 효율 향상.
4. **회고**
   - 초기 Proxmox 단일 기준 설계에 VMware·Azure·Hyper-V가 순차 추가되며 코드 중복과 결합도가 증가 → 플랫폼별 공통 인터페이스 분리 리팩토링 과제 도출.
   - OS 업그레이드 작업이 환경 변수로 인해 다소 산발적으로 진행된 점을 되돌아보며, 향후 사전 시각화 데이터를 기반으로 체계적 단계 계획을 선행하는 운영 표준 보완 필요.

---

## M09. SSL/TLS 인증서 구매·발급·갱신 자동화 플랫폼 및 100일 단축 대응
- **태그:** `#Automation` `#Security-Cert` `#FastAPI` `#CrossCert` `#IIS` `#PostgreSQL`
- **기간 / 역할:** 2024.11 - 2025.03 (구축 후 지속 고도화) / 개발 주 담당(웹/인프라 유관 팀 협업)
- **기술 스택:** Python, FastAPI, PostgreSQL, CrossCert Gateway API, IIS

### 요약 (이력서·2,000자 지원서용)
연 100건 이상 발생하는 SSL/TLS 인증서 구매·승인·발급·IIS 갱신 절차를 FastAPI·PostgreSQL 기반 웹 콘솔과 CrossCert API 연동으로 자동화해 행정 공수를 줄이고 만료 누락을 방지했습니다. 2027년 3월 공인 인증서 최대 유효기간 100일 단축에 대비해 웹팀 의존 없이 서버 자율로 구매·배포·갱신을 완결하는 완전자동화 체인을 기획·추진 중입니다.

### 상세 내용
1. **배경 및 문제**
   - 연간 100건이 넘는 인증서 구매·결재·발급·적용 과정이 수기 문서와 메일/메신저 커뮤니케이션에 의존해 행정 비용이 크고 갱신 누락 위험이 상존함.
   - 2027년 3월 15일부터 공인 TLS 인증서 최대 유효기간이 100일로 단축됨에 따라 기존 수기·반수동 갱신 체계로는 운영 한계가 명확함.
2. **설계 및 실행**
   - **발급·행정 워크플로우 자동화:** CrossCert Gateway API를 연동해 인증서 구매·도메인 인증·발급 전 과정을 자동화하고, 재무 담당 부서 및 직책자 확인 절차를 시스템 내 자동화해 승인 투명성 확보.
   - **갱신 적용 및 만료 DB화:** 유관 팀(웹팀·인프라 인증서 담당)과 협업해 IIS 서버 인증서 자동 갱신 기능을 구현하고, 전사 인증서 이력·만료일을 PostgreSQL에 DB화해 누락 방지.
3. **성과**
   - **연 100건+** 규모의 인증서 구매·발급·갱신 행정 절차 간소화 및 만료 누락 원천 방지.
   - 부서 간 승인·진행 현황을 단일 DB·웹 콘솔로 투명하게 가시화.
4. **회고 및 고도화 방향**
   - 적용 대상 서버/장비 유형이 다양해 현재 IIS 중심 자동화를 이기종 서버·장비까지 통합하는 추가 개발이 필요.
   - 2027년 100일 유효기간 단축에 선제 대응해, 타 팀 수동 개입 없이 서버 자체적으로 구매·배포·갱신까지 완결하는 End-to-End 무인 자동화 체인 구축을 추진 중.

---

## M10. 물리 H/W 서버 상태·IPMI 원격제어·부품 재고관리 시스템 구축 및 리팩토링
- **태그:** `#Automation` `#Hardware` `#IPMI` `#FastAPI` `#PostgreSQL` `#Refactoring`
- **기간 / 역할:** 2023.05 - 현재 (1차 구축 23.05~23.10 / 2세대 교체·IPMI 통합 2026) / 개발 담당
- **기술 스택:** Python, FastAPI, PostgreSQL, IPMI

### 요약 (이력서·2,000자 지원서용)
제조사·모델별 출력 규격이 상이한 물리 H/W 서버 상태와 수기 관리되던 부품 재고를 별도 표준화 규칙으로 DB화해 실시간 재고·증설 계획 지원 웹 콘솔을 개발했습니다. 2026년에는 2세대 시스템으로 교체하며 IPMI Interactive 제어 기능을 개선·통합했고, 복잡한 파싱 결합도를 해소하기 위해 Key 중심 자료구조 및 AI Agent 기반 Key Mapping 차세대 리팩토링을 기획 중입니다.

### 상세 내용
1. **배경 및 문제**
   - 다양한 벤더·모델의 물리 서버 상태 출력 규격이 비표준이라 일괄 수집이 어려웠고, 부품 재고 현황이 수기로 관리되어 물리 서버 증설·교체 계획 수립 시 정확한 통계 확보가 어려웠음.
2. **설계 및 실행**
   - **비표준 수집 규칙 설계 및 DB화:** 장비별 출력 차이를 흡수하는 별도 표준화 규칙과 자동 규칙 생성 로직을 설계해 서버 상태·부품 정보를 PostgreSQL에 적재하고 실시간 통계 웹 콘솔 제공.
   - **2세대 교체 및 IPMI 통합(2026):** 구버전 시스템을 2세대 플랫폼으로 교체하면서, 기존 레거시 서버에 엮여 있던 IPMI Interactive 원격 제어 기능을 개선해 함께 이관·통합.
3. **성과**
   - 수기 작성되던 H/W 자산·부품 재고를 실시간 DB화해 통일된 통계 산출 및 물리 서버 증설 계획에 정확한 근거 데이터 제공.
   - 분산되어 있던 H/W 관리와 IPMI 제어를 단일 2세대 콘솔로 통합하고 레거시 의존성 분리 완료.
4. **회고 및 고도화 방향**
   - 다양한 장비 리턴 포맷 처리와 반복적 Key 생성 로직으로 코드 복잡도·서버 부하가 증가해 페이스리프트 중 병목을 경험.
   - 팀 동료와의 논의를 통해 **Key 중심 자료구조로의 스키마 정규화** 및 **AI Agent 기반 Key Mapping** 을 결합한 차세대 수집 엔진 전환을 기획 중.

---

## M11. 레거시 장애 기반 아키텍처 현대화 및 CDN·CMDB·BAU 운영 최적화
- **태그:** `#Troubleshooting` `#LegacyModernization` `#CDN` `#Akamai` `#CMDB` `#FastAPI` `#SRE`
- **기간 / 역할:** 2025 - 2026 / 주 담당(장애 복구·재설계, 트러블슈팅, 타 팀 협업 개선)
- **기술 스택:** FastAPI, PostgreSQL, Linux(Grub), Akamai(Edge Diagnostics·LFO), AWS, CMDB, Slack Interactive

### 요약 (이력서·2,000자 지원서용)
레거시 통합 서버의 Grub 부팅 장애를 단순 복구하지 않고 Slack Interactive 전용 FastAPI 서버로 재설계해 이원화 웹서버·Redis·IPMI 결합도를 해소했습니다. 또한 CDN Purge 코드 리메이크 및 긴급 패치 파이프라인용 API 토큰 제공, Akamai Edge Diagnostics로 대용량 다운로드 실패 원인(LFO 설정 차이) 규명, DB AG용 CMDB 보조 IP 칼럼 신설 협업으로 스팸성 불일치 알람을 근본 제거했습니다.

### 상세 내용
1. **레거시 서버 부팅 장애를 계기로 한 아키텍처 해체·현대화**
   - **문제:** 레거시 통합 운영 서버에 Grub 오류로 부팅 불가 장애 발생. 해당 서버는 두 종류의 웹서버가 혼재되고 Redis·IPMI 등 여러 기능이 강하게 얽혀 있었음.
   - **실행:** 단순 부팅 복구 대신 실제 잔여 핵심 기능이 Slack Interactive뿐임을 분석해 **FastAPI 기반 단일 전용 서버로 전면 재구축**. 이원화된 웹서버를 하나로 통합하고, 불필요한 Redis 의존성을 RDB로 대체했으며, `M10`으로 이관 완료된 IPMI 레거시 로직을 제거.
   - **성과:** 장애 대응을 넘어 장기간 누적된 레거시 결합도와 운영 포인트(이원화 웹서버·Redis)를 한 번에 제거.
2. **CDN Purge 리메이크·파이프라인 API화 및 Akamai 대용량 장애 트러블슈팅**
   - **실행:** 사내 CDN Purge 시스템 코드를 리메이크하고 Purge 규칙 오류를 수정. 정적 콘텐츠 긴급 패치 시 타 부서 배포 파이프라인에서 직접 CDN Purge를 호출할 수 있도록 **API 토큰 발급·연동 체계** 제공.
   - **트러블슈팅:** Akamai 대용량 파일 다운로드 실패 이슈를 **Edge Diagnostics** 로 분석해 **LFO(Large File Optimization) 설정 차이**가 근본 원인임을 규명·해결. 추가로 AWS 자산 관리 범위까지 업무 확장.
3. **CMDB 스키마 개선 협업을 통한 스팸성 불일치 알람 근본 제거**
   - **문제:** DB 가용성 그룹(AG) 서버의 클러스터 IP를 기입할 전용 필드가 없어 VIP·D-NAT 필드에 혼재 입력되면서 CMDB 불일치 알람 채널에 스팸성 오탐이 지속 발생.
   - **실행:** CMDB 담당 팀과 협업해 기존 자산 정책과 충돌하지 않는 **전용 보조 IP 칼럼 신설**을 반영하고, 오기입 항목 정제 및 LB VIP 일괄 정비 수행.
   - **성과:** 단순 알람 필터링(땜질)이 아닌 데이터 모델 정비를 통해 스팸성 CMDB 불일치 알람을 근본 제거.
4. **기타 BAU 자동화**
   - 도메인 등록, Windows 패치/업데이트 관리 포털 등 반복 수작업을 웹 콘솔로 자동화해 팀 운영 공수 절감.

---

## M12. AI·MCP 기반 인프라 운영 자동화 및 엔지니어링 생산성 혁신
- **태그:** `#AI-MCP` `#Automation` `#Productivity` `#Prototyping` `#Governance`
- **기간 / 역할:** 2026 - 현재 / 주도적 도입·실무 적용
- **기술 스택:** AI Coding Agents, MCP(Model Context Protocol), Python

### 요약 (이력서·2,000자 지원서용)
AI와 MCP를 실무 인프라 운영에 적극 접목해, 수기 육안 집계하던 SPLA 라이선스 수량 산정을 자동화하는 계산기를 구축하고 대규모 코드베이스 트러블슈팅 매핑·신규 아키텍처 빠른 프로토타이핑을 가속화했습니다. 또한 MCP 기반 데이터 분석 및 Zabbix 8.0 API 연동 테스트를 수행하며 안전한 AI 활용 거버넌스 기준을 모색 중입니다.

### 상세 내용
1. **배경 및 문제**
   - SPLA 라이선스 수량 집계 같은 정교한 수작업 BAU가 반복되고, 오랜 기간 누적된 대규모 자동화 코드베이스의 문서화 부족으로 트러블슈팅 리드타임이 길어지는 문제가 있었음.
2. **설계 및 실행**
   - **BAU 수작업 자동화:** AI를 활용해 **SPLA 라이선스 수량 자동 계산기**를 개발, 담당자가 육안으로 서버별 사양·수량을 대조하던 집계 업무를 자동화.
   - **코드베이스 매핑 및 빠른 프로토타이핑:** 거대해진 레거시/자동화 코드베이스의 구조를 AI로 매핑해 문서화 공백을 보완하고 트러블슈팅 속도를 향상. 신규 프로젝트(폐쇄망 K8s, Zabbix 8.0 설계 등)의 아이디어 구체화·문서화·PoC 프로토타이핑에 적극 활용.
   - **MCP 기반 데이터 분석·연동 실험:** MCP를 활용한 운영 데이터 분석으로 문제 원인 도출을 가속화하고, Zabbix 8.0 Web API·MCP 연동 테스트를 진행 중.
3. **성과**
   - 육안 추적하던 라이선스 수량 산정 업무 대폭 간소화 및 인적 오류 감소.
   - 코드베이스 가시성 확보와 빠른 프로토타이핑으로 신규 인프라 구축·개선 사이클 단축.
4. **회고 및 고도화 방향**
   - AI 활용이 관리 소홀로 이어지지 않도록 **올바른 가이드 기준과 안전장치(dry-run·audit·권한 격리) 위에서 AI를 쓰는 시스템** 구축을 지향. 향후 H/W Key Mapping AI Agent 및 Winlogbeat 기반 Flow Map 자동 분석 등으로 확장 계획.
