# trouble-shooting

오픈소스 프로젝트를 수행하면서 겪은 트러블슈팅을 모아두는 레포입니다.

## 문서 목록

| 대상 | 문서 | 증상 |
|---|---|---|
| ai-heatmap | [ai-heatmap-multi-machine-merge](ai-heatmap-multi-machine-merge.md) | 두 컴퓨터의 데이터가 합쳐지지 않고 현재 컴퓨터 것만 남음 |
| ai-heatmap | [ai-heatmap-npx-cache](ai-heatmap-npx-cache.md) | 새 버전을 배포했는데 `npx`가 옛 버전을 계속 실행함 |
| claude-command | [claude-command-install-non-idempotent](claude-command-install-non-idempotent.md) | 설치 스크립트를 두 번째 실행하면 멈춤 |
| agent9s (옛 claude-dashboard) | [claude-dashboard-command-injection](claude-dashboard-command-injection.md) | 세션 이름의 특수문자로 의도하지 않은 명령이 실행될 수 있음 |
| cron-manager | [cron-manager-run-now-bugs](cron-manager-run-now-bugs.md) | 앱을 강제로 끈 뒤 Run Now 버튼이 계속 비활성화됨 |
| cron-manager | [cron-manager-run-now-wsl-path](cron-manager-run-now-wsl-path.md) | 설치된 Windows 앱에서만 즉시실행 버튼이 반응하지 않음 |
| mac-ops | [mac-ops-homebrew-wrong-version](mac-ops-homebrew-wrong-version.md) | Homebrew로 설치하면 엉뚱한 버전이 표시됨 |
| win-ops | [win-ops-scheduled-task-powershell-window](win-ops-scheduled-task-powershell-window.md) | 예약 실행 때 PowerShell 창이 닫히지 않고 남음 |
| Supabase | [supabase-free-tier-auto-pause](supabase-free-tier-auto-pause.md) | 무료 플랜 프로젝트가 활동이 없어 자동으로 일시정지됨 |
| Supabase | [supabase-migration-version-conflict](supabase-migration-version-conflict.md) | 마이그레이션 버전이 겹쳐 적용되지 않음 |
| Cron | [cron-zshrc-environment-loading](cron-zshrc-environment-loading.md) | cron에서 `~/.zshrc`의 환경 변수를 읽지 못함 |
