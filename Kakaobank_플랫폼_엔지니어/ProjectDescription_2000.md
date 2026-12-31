[1. Zabbix 모니터링 자동화 및 8.0 LTS 재설계] (23.03-현재 / 주 담당)
스택: Zabbix(6.2.9→8.0 LTS), Python(FastAPI), PostgreSQL+TimescaleDB, Grafana
- 배경: 글로벌 19개 Proxy·3,100여 대(47만 Item) 업그레이드·불일치·과다 알람 개선 및 8.0 LTS 재설계
- 실행: CMDB(CI·태그) Python 동기화·Slack Interactive 승인, N/W·OS Master 분리, 해결 알람 회수·일일 정합성 검증, 난수 벤치마크 후 TimescaleDB 도입. 8.0 LTS 클린 재설계(CI 등록, FastAPI 규칙 엔진 분리, 단일 Webhook·dry-run/audit)
- 성과: 운영 표준화, 2년치 12TB→3~4TB(70%) 압축, 알람 기존 60% 수준 감축 및 미등록·불일치 상시 탐지
- 회고: 비-LTS EOS·3,800여 Group 폭증 경험→LTS 기준 수립 및 8.0·전용 핸들러로 해소 중

[2. 폐쇄망 K8s 클러스터·관찰가능성 및 AI 배포 환경] (26.08-현재 / 주 담당, MCP 협업)
스택: K8s(Air-gapped), Cilium(eBPF·Hubble), ArgoCD, Vault·ESO, Coroot(Prometheus·ClickHouse)
- 배경: OS EOS 해소·HA 최적화용 폐쇄망 클러스터 구축 중 비개발 부서 Vibe Coding 배포 요청 수용
- 실행: 내부 레지스트리 기반 관리(ArgoCD·Vault Raft HA)·서비스 분리, Manual Sync·AppProject 격리, ESO·cert-manager TLS 자동화. Cilium LB·L2·Egress GW·자체 VIP Binder DaemonSet으로 CMDB 단일 대표 IP 구현, Coroot(eBPF)·Hubble 구축
- 성과: MCP ImageBase·승인 GitOps로 리드타임 3일→수 시간 단축(8개 운영), VM 대비 자원(RAM 4GB→~100MB, Disk 60GB→~1GB) 절감
- 회고: 초기 안정화 후 공개 중이며 etcd·Vault 백업, auto-unseal, SSO·알람 등 순차 보완 중

[3. FastAPI 인프라 자동화 웹 콘솔] (상시 / 개발 담당)
스택: Python, FastAPI, PostgreSQL
- 배경: 수기 BAU 편차 해소용 VM(22.03-09), 인증서·IIS(24.11-25.03), H/W 상태·재고(23.05-10) 콘솔 개발
- 실행: 절차 로직화로 Proxmox·Azure·VMware VM 표준화, 감사로그·비동기 View 구현. CrossCert·재무 확인 자동화, 비표준 H/W 규칙 DB화
- 성과: VM 생성 5분 내 단축, 연 100건+ 인증서 무누락 관리, H/W 실시간 통계로 증설 지원
- 회고: 플랫폼 확장으로 결합도 증가→인터페이스 분리, 이기종 인증서 통합·스키마 정규화 과제 도출

[4. ELK 운영·업그레이드 및 Prometheus PoC] (ELK 24.03~ 보조 / Prom 26.02~ 주 담당)
스택: ELK(7.17→8.19), File/Winlog/Auditbeat, Prometheus(Agent)
- 배경: ELK 보안·버전 전환 및 수집 정책 관리, Zabbix 한계 보완용 App Metric 검토
- 실행: 테스트 Deprecation·HTTPS 검증 후 운영 3개 클러스터(20대) Rolling Upgrade, ES API Shard·수집량 추적·Beats 반영. Prometheus Agent→Central·dpkg 배포 검증(Nextcloud·BIND·Squid)
- 성과: ELK 20대 최소 영향 전환, 일 600GB·3,000개 인덱스 안정 운영, App 지표 수집 검증
- 회고: 보조 참여로 초기 사이징·ILM은 제한적이나 대용량 운영 포인트 습득. K8s Coroot·Zabbix 8.0 연계 통합 고도화 계획