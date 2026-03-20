OAIS (Open-Agent-Infrastructure-Server) 프로젝트 규격서
버전: 1.0
목표: RTX 1060 기반의 로컬 SLM을 활용한 자율형 보안 지휘 서버 구축
1. 하드웨어 구성 (Resource Map)
Main PC (Master): Ubuntu 22.04+, RTX 1060 (6GB 예상), USB Wi-Fi (외부 통신).
Worker PC (Sub): Ubuntu 22.04+, RTX 1060 (6GB 예상), 유선 LAN 직결 (메인 PC와 통신).
연결 방식: 하이브리드 이중망 (외부 Wi-Fi / 내부 유선 직결 192.168.10.x).
2. 핵심 에이전트 구조 (Cognitive Architecture)
Master Control Agent: 사용자 명령 수신, 하위 에이전트 지휘, 최종 의사결정.
Admin/SRE Agent (Parallel): 시스템 자원 모니터링, 실시간 보안 감시, 백업/롤백 전담 (독립 프로세스).
Dynamic Scaling: 하드웨어 스캔 후 VRAM/CPU 상황에 따라 에이전트 인스턴스(Docker)를 자동 생성/삭제.
3. 능동적 보안 체계 (Active Defense)
선 차단 후 승인 (Deny First): 이상 징후(2FA 실패, 무차별 대입 등) 감지 시 즉시 IP 차단(ufw deny).
침입 시각화: 텔레그램으로 공격 IP 정보, 물리적 위치(국가/도시), 구글 지도 링크를 관리자에게 전송.
역전송 2FA: 1. 웹 UI 접속 시 6자리 핀번호 생성 및 화면 표시.
2. 관리자가 텔레그램 봇으로 해당 번호를 3분 이내 역전송하여 최종 승인.
4. 데이터 및 지식 관리 (Agentic RAG)
자율 연구 루틴: AI가 스스로 최적의 임베딩 모델과 청크(Chunk) 전략을 테스트하고 성능을 평가.
이중 롤백: - Daily: 매일 새벽 4시 전체 시스템 스냅샷.
JIT (Just-In-Time): 시스템 파일/코드 수정 직전 해당 파일 원본을 /backup/jit/에 복사.
5. 자원 관리 가드레일 (Hardware Safety)
VRAM Watchdog: nvidia-smi를 상시 모니터링하여 VRAM 90% 도달 시 하위 에이전트 생성 차단.
Dynamic Limit: 하드웨어 스캔 결과에 따른 최대 병렬 에이전트 수 자동 계산 및 config.json 기록.
6. Claude Code를 위한 구축 가이드라인
단계별 구축: 인프라 스캔 → SSH/보안 설정 → 백업 시스템 → 에이전트 오케스트레이션 순으로 진행.
모듈화: 모든 기능은 독립적인 .py 파일로 작성하고 main.py에서 통합 관리.
블랙박스 로그: 모든 에이전트의 추론 과정과 실행된 Bash 명령어는 /logs/에 기록하여 감사 가능하게 할 것.
