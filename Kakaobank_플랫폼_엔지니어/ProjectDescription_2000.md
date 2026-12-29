[1. Zabbix 모니터링 자동화 및 알람 구축] (23.03-24.06 / 주 담당)
스택: Zabbix, Python, PostgreSQL, TimescaleDB, Grafana
- 배경: 4개국 IDC·5개 지역 Azure 약 3,000대 Zabbix(4.4.7) 업그레이드, 수기 불일치·Master/Proxy 비효율·과다 알람 개선
- 실행: CMDB 규칙 기반 Python 스케줄 스크립트로 수집 자동화. N/W·OS Master 분리(ACL·성능 최적화), Slack 알람 정제. 난수 벤치마크(20대·30초·100개) 후 TimescaleDB 도입, 부서별 Grafana 제공
- 성과: 운영 표준화, 2년치 메트릭 12TB->3~4TB 압축, 알람 빈도 기존 60% 수준 감축 및 반복 알람 통합
- 회고: 비-LTS(6.2.9) 채택으로 빠른 EOS를 겪으며 OS·미들웨어 LTS 주기 검증 기준 수립. Group 로직 의존으로 변칙 요구 대응 한계 체감

[2. K8s 클러스터 및 AI(Vibe Coding) 배포 환경 구축] (26.08-현재 / 주 담당, MCP 협업)
스택: Kubernetes, Cilium, ArgoCD, Vault
- 배경: OS EOS 해소·HA·리소스 최적화 클러스터 구축 중 비개발 부서 Vibe Coding 앱 배포 긴급 요청 수용
- 실행: VM 중심 CMDB 호환을 위해 Cilium LB·L2 Announcement·Egress Gateway로 Ingress/Egress IP 단일화(대표 IP 관리). 관리(ArgoCD·Vault)·서비스 클러스터 분리로 안정성 확보
- 성과: MCP 통일 ImageBase·자동 배포로 요청 처리 최대 3일->수 시간 단축(8개 운영). VM 대비 기본 리소스(RAM 4GB->~100MB, Disk 60GB->~1GB) 절감·보안 자동화
- 회고: 긴급 오픈 우선으로 초기 장애 대응 표준이 부족했으나 보완 완료. 기존 VM 체계와의 표준화 연동 지속 필요

[3. FastAPI 인프라 자동화 웹 콘솔 구축] (상시 / 개발 담당)
스택: Python, FastAPI, PostgreSQL
- 배경: 수기 BAU 에러·편차 해소를 위해 VM 관리(22.03-09), 인증서·IIS 갱신(24.11-25.03), H/W 상태·재고(23.05-10) 콘솔 개발
- 실행: 업무 절차 로직화로 Proxmox·Azure·VMware VM 표준화, 감사로그·비동기 View 구현. CrossCert API·재무/직책자 확인 자동화. 비표준 H/W 수집 규칙 설계·DB화
- 성과: 시간 단위 VM 작업을 5분 내로 단축. 연 100건+ 인증서 행정 간소화·누락 방지, H/W 실시간 통계로 증설 계획 지원
- 회고: Hyper-V 등 확장으로 코드 중복 증가 -> 인터페이스 분리 필요. 인증서 대상 통합 및 반복 Key 생성 부하 리팩토링 과제 도출

[4. ELK 운영·업그레이드 및 Prometheus PoC] (ELK 24.03-현재 보조 / Prometheus 26.02-현재 주 담당)
스택: ELK(7.17->8.19), File/Winlog/Auditbeat, Prometheus(Agent)
- 배경: ELK 보안·유지보수 업그레이드 및 정책 관리, Zabbix 한계 보완용 App Metric 수집 검토
- 실행: 테스트 Deprecation·HTTPS 검증 후 운영 3개 클러스터(20대) Rolling Upgrade. API로 Index별 Shard·Document 추적 및 Beats 수정. Prometheus Agent->Central 및 dpkg 패키징 표준화(Nextcloud·BIND·Squid)
- 성과: 운영 ELK 20대 최소 영향 전환 완료, 일 600GB·3,000개 인덱스 안정 운영. App 지표 수집·표준 배포 검증
- 회고: 보조 참여로 초기 사이징·ILM은 제한적이나 대용량 로그 운영 포인트 습득. Prometheus는 이중 운영 부담으로 테스트 단계이며 향후 K8s 연계 통합 필요