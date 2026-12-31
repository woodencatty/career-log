[1. Zabbix 모니터링 자동화 및 8.0 LTS 재설계] (23.03-현재 / 주 담당)
스택: Zabbix(6.2.9→8.0), Python(FastAPI), TimescaleDB, ClickHouse, Grafana
- 배경: 글로벌 19개 Proxy·3,100여 대(47만 Item) 업그레이드·알람 정제 및 8.0 LTS 재설계
- 실행: CMDB(CI·태그) 동기화·Slack 승인, N/W·OS Master 분리, 알람 회수·일일 Diff, DB AG 보조 IP 신설로 스팸 제거. TimescaleDB 도입 및 8.0 재설계(Timescale·ClickHouse 비교, CI 등록, FastAPI 규칙 엔진·단일 Webhook·MCP 테스트)
- 성과: 운영 표준화, 2년치 12TB→3~4TB(70%) 압축, 알람 기존 60% 수준 감축·CMDB 스팸 제거
- 회고: 비-LTS EOS·3,800여 Group 폭증 경험→LTS 기준 수립 및 8.0·전용 핸들러로 해소 중

[2. 폐쇄망 K8s 클러스터·관찰가능성 및 AI 배포 환경] (26.08-현재 / 주 담당, MCP 협업)
스택: K8s(Air-gapped), Cilium(eBPF·Hubble), ArgoCD, Vault·ESO, Coroot
- 배경: OS EOS 해소·HA 최적화용 폐쇄망 클러스터 구축 중 비개발 부서 Vibe Coding 배포 수용
- 실행: 내부 레지스트리 관리(ArgoCD·Vault HA)·서비스 분리, Manual Sync·AppProject 격리, ESO·cert-manager TLS 자동화. Cilium LB·L2·Egress GW·VIP Binder로 단일 대표 IP 구현, Coroot(eBPF)·Hubble 구축
- 성과: MCP ImageBase·승인 GitOps로 리드타임 3일→수 시간(8개 운영), VM 대비 자원(RAM 4G→100M, Disk 60G→1G) 절감
- 회고: 초기 안정화 후 공개 중이며 etcd·Vault 백업, auto-unseal, SSO·알람 등 순차 보완 중

[3. FastAPI 인프라 자동화·레거시 현대화 및 BAU 최적화] (상시 / 개발 담당)
스택: Python, FastAPI, PostgreSQL, IPMI, Akamai, AI
- 배경: BAU 편차 해소용 VM(22~), H/W·IPMI(23~), 인증서·IIS(24~) 콘솔 및 레거시·CDN 최적화
- 실행: 멀티 VM(Proxmox·VMware·Azure·Hyper-V) 표준화·시각화, CrossCert 자동화, 비표준 H/W·IPMI 통합. 부팅 장애 계기 레거시 해체(FastAPI 단일화·Redis 제거), CDN Purge API화·Akamai LFO 규명, AI SPLA 계산기
- 성과: VM 생성 5분 내 단축, 연 100건+ 인증서 무누락 관리, 레거시 결합도·수작업 대폭 감축
- 회고: 플랫폼 인터페이스 분리, 27년 인증서 100일 단축 무인 갱신, Key 중심 H/W·AI Mapping 고도화

[4. ELK 운영·업그레이드 및 Prometheus PoC] (ELK 24.03~ 보조 / Prom 26.02~ 주 담당)
스택: ELK(7.17→8.19), Beats, ElastAlert, Prometheus(remote_write)
- 배경: ELK 보안·버전 전환·ElastAlert 운영 및 Zabbix 보완용 App Metric·구 서버 통합
- 실행: 사전 검증 후 3개 클러스터(20대) Rolling Upgrade, Shard 추적·ElastAlert 조치. Prometheus remote_write·dpkg 배포(Squid·BIND·Nextcloud·메신저) 및 Sentry·구 서버 회수
- 성과: ELK 20대 최소 영향 전환, 일 600GB·3,000 인덱스 안정 운영, 노후 수집 서버 회수
- 회고: 대용량 로그 운영 포인트 습득. 팀 리뷰로 Prometheus 비효율 인지→K8s Coroot·Zabbix 8.0 통합 계획