---
title: "성공 메시지를 믿지 마라 — ClickHouse 9·12장"
date: 2026-12-12 02:30:00 +0900
categories: ["DB", "ClickHouse"]
tags: ["clickhouse", "kubernetes", "monitoring", "backup", "security", "발표자료"]
description: "K8s 배포와 운영·모니터링·보안을 '실행은 성공했는데 효과는 없다'로 묶은 발표 자료. 12장은 ClickHouse 25.8 컨테이너에서 직접 실행했고, 교재와 다르게 동작한 18가지와 객관식 퀴즈 12문제를 담았다."
---

『Learn ClickHouse 마스터클래스』 9장(K8s + Helm 프로덕션 배포)과 12장(운영·모니터링·보안)을 공부하며 만든 발표 자료입니다.
12장은 **Prometheus 엔드포인트와 백업 경로를 켠 ClickHouse 25.8.33 컨테이너에서** 직접 실행했습니다. 9장은 Kubernetes를 띄우지 않았고, Altinity clickhouse-operator(release-0.27.4) 소스와 공식 문서로 대조했습니다. 9장은 [9·10장 발표](/posts/clickhouse-k8s-and-distributed/)에서 자세히 다뤘으므로 여기서는 핵심만 복습합니다.

<div style="position: relative; width: 100%; aspect-ratio: 16 / 9; border-radius: 8px; overflow: hidden; background: #191919;">
  <iframe src="/assets/slides/clickhouse-operations-and-security.html" title="성공 메시지를 믿지 마라 — 슬라이드" loading="lazy" allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>

> 슬라이드를 클릭하거나 `←` `→` 키로 넘깁니다. `F` 는 전체 화면, `N` 은 발표 메모.
> [새 탭에서 크게 보기](/assets/slides/clickhouse-operations-and-security.html)
{: .prompt-tip }

## 다루는 내용

| 파트 | 질문 | 다루는 것 |
| --- | --- | --- |
| 1 | 9장 복습: apply는 성공, 파드는 실패 | CHI 설정 위치, Keeper 정족수, PDB, 커널 설정 |
| 2 | 관측: 무엇을 어디서 보나? | system 테이블, query_log, 로그 보존, Prometheus 메트릭, 알림 |
| 3 | 복구: 복제는 백업이 아니다 | BACKUP/RESTORE, 증분 체인, 복구 훈련 |
| 4 | 자원: 한 쿼리보다 서버 생존 | 메모리 세 단계 한도, 오버커밋, Workload scheduling |
| 5 | 보안: 누구에게 걸렸는가 | RBAC, Row Policy, Quota |
| 마무리 | | 안티패턴 15, 운영 런북, 객관식 퀴즈 12문제, 질문 리스트 |

## 실행은 성공했는데 효과가 없던 숫자 세 개

| 숫자 | 무엇 | 이유 |
| --- | --- | --- |
| **0건** | 교재 쿼리(`type = 'QueryFinish'`)로 찾은 실패 쿼리 수 | 실패는 `ExceptionBeforeStart`, `ExceptionWhileProcessing` 행에 따로 남는다 |
| **3행 → 3행** | `TO` 없이 만든 Row Policy를 건 뒤 테넌트 사용자가 본 행 수 | 정책 대상(`apply_to_list`)이 비어 아무에게도 걸리지 않았다 |
| **query_log_0** | `ALTER … MODIFY TTL` 후 재시작하자 TTL이 붙은 테이블의 새 이름 | config와 다른 system 로그 테이블은 옆으로 밀려나고 TTL 없는 새 테이블이 생긴다 |

## 교재와 실제(25.8)가 달랐던 것

🔬는 직접 실행한 결과, 📎는 Altinity 소스·공식 문서로 대조한 결과입니다.

| 장 | 교재 내용 | 실제 확인 결과 |
| --- | --- | --- |
| 9 | CHI `configuration.settings`에 `async_insert` | 🔬 서버 설정이 되어 **기동 실패**. `profiles`에 둬야 |
| 9 | `<default><path>…</path></default>` 스토리지 XML | 🔬 **기동 실패** (`UNKNOWN_ELEMENT_IN_CONFIG`) |
| 9 | "7일 후 Cold" 정책 | XML만 있고 `TTL … TO VOLUME` + `storage_policy` DDL이 없음 |
| 9 | `vm.overcommit_memory` 0 또는 2 (예시 2) | 📎 공식: **0 또는 1** |
| 9 | `stopClickHouseOnSync` | 📎 Altinity 0.27.4 CRD에 **없음** |
| 9 | 수동 PDB `minAvailable: 1` + `app: chop` | 📎 4개 파드를 한 묶음으로 잡아 3개 동시 중단 허용. Operator가 클러스터별 PDB 자동 생성 |
| 9 | 안티 어피니티 `app In [chop]` | 📎 샤드·레플리카 구분 없음 → `podDistribution` |
| 9 | Keeper 9181 / Raft 9444 | 📎 공식 예시 Raft 9234, Altinity CHK 기본 클라이언트 2181 |
| 12 | `type = 'QueryFinish'` + `exception_code`로 실패 조회 | 🔬 QueryFinish엔 예외 **0건**. 실패는 `Exception*` 타입 |
| 12 | `ALTER TABLE system.query_log MODIFY TTL` | 🔬 재시작 시 `query_log_0`으로 밀려나고 TTL 없는 새 테이블 → config `<ttl>` |
| 12 | `ClickHouseMetrics_ReplicasMaxAbsoluteDelay` | 🔬 실제는 `ClickHouseAsyncMetrics_…` (틀린 이름의 알림은 영원히 안 울림) |
| 12 | `… BASE BACKUP …` 증분 백업 | 🔬 **문법 에러**. `SETTINGS base_backup = …` (증분 60 KB, 복원 1,001,000행) |
| 12 | 로컬 백업 = 하드 링크 | 🔬 `File()` 백업은 복사본(링크 수 1) |
| 12 | `max_server_memory_usage`를 세 단계 한도 중 하나로 | 🔬 서버 config 전용. `SET`하면 `Code: 115` |
| 12 | "Resource Queues" | 🔬 그런 기능 없음. **Workload scheduling** (`CREATE RESOURCE` / `CREATE WORKLOAD`) |
| 12 | 12.6.3 "사용자별 프로파일" 예시 | 같은 SELECT 권한만 줌. `CREATE SETTINGS PROFILE`이 필요 |
| 12 | Row Policy 예시 (`TO` 없음) | 🔬 **아무에게도 적용 안 됨** → 격리 0 |
| 12 | (교재에 없음) 정책 대상이 아닌 사용자 | 🔬 25.8에서는 **모든 행을 봄** |

## 질문 리스트

정답이 없는 질문들입니다. 스터디에서 각자의 운영 경험으로 답해 보려고 만들었습니다.

**왜 그렇게 동작할까?**

- **Q1.** 파드만 여러 개 띄우면 왜 ClickHouse 클러스터가 되지 않을까? Operator는 무엇을 대신 써 주나?  
  <small>생각해 볼 점: `remote_servers` · 매크로 · Keeper 연결 · 롤링 중 복제 확인</small>
- **Q2.** 서버는 왜 config와 다른 system 로그 테이블을 고치지 않고 옆으로 밀어낼까?  
  <small>생각해 볼 점: 기존 데이터 보존 vs 스키마 일치 · `query_log_N` 정리 책임</small>
- **Q3.** 25.8에서 Row Policy 대상이 아닌 사용자는 왜 모든 행을 볼까? 장점과 위험은?  
  <small>생각해 볼 점: 운영 계정 편의 vs 새 계정이 자동으로 전체 접근</small>
- **Q4.** 오버커밋은 왜 '가장 큰 쿼리'가 아니라 '자기 몫보다 많이 쓰는 쿼리'를 멈출까?  
  <small>생각해 볼 점: 분모 1 GiB · 사용자별 몫 · 대기 5초</small>

**우리 팀이라면 어떻게 설계할까?**

- **Q5.** "레플리카가 3개라 백업은 필요 없다"는 주장에 어떻게 답할까?  
  <small>생각해 볼 점: DROP도 복제된다 · RESTORE 성공으로 검증</small>
- **Q6.** RPO 1시간이면 전체·증분 백업 주기와 체인 길이를 어떻게 잡을까?  
  <small>생각해 볼 점: 증분 30개 체인의 복원 시간 · base 보존</small>
- **Q7.** 대시보드 50개가 한 계정을 쓴다. Quota를 계정 단위로 걸까, `KEYED BY`로 나눌까?  
  <small>생각해 볼 점: 재시도 폭주 한 곳이 전체를 막는 문제</small>
- **Q8.** query_log를 7일만 보관하면 '지난달보다 느려졌다'는 회귀는 어떻게 비교할까?  
  <small>생각해 볼 점: 요약 테이블로 내보내기 · 대표 쿼리 벤치마크</small>

**실제 운영에서도 그럴까?**

- **Q9.** 알림 규칙의 메트릭 이름이 틀렸는지 어떻게 알아챌까?  
  <small>생각해 볼 점: `absent()` 알림 · 배포 전 `/metrics` 조회 · 알림 테스트</small>
- **Q10.** 파드 limit과 `max_server_memory_usage`가 어긋나면 어느 쪽이 먼저 터질까?  
  <small>생각해 볼 점: cgroup OOMKill vs 서버 메모리 한도 에러 · ratio 0.9</small>
- **Q11.** 같은 데이터를 담은 MV 타깃이나 Dictionary로 우회 조회하면 Row Policy가 막아 줄까?  
  <small>생각해 볼 점: 정책은 테이블 단위 · 우회 경로 목록</small>
- **Q12.** 15대 안티패턴 중 우리 팀에서 가장 먼저 터질 것은? 감시 지표와 임계치는?  
  <small>생각해 볼 점: 안티패턴 → 물리 원인 → 메트릭 → 대책</small>

## 재현 환경

```xml
<!-- lab12/ops.xml: Prometheus 엔드포인트 + 백업 경로 허용 -->
<clickhouse>
  <prometheus><endpoint>/metrics</endpoint><port>9363</port></prometheus>
  <backups><allowed_path>/backups/</allowed_path></backups>
</clickhouse>
```

수치는 모두 ClickHouse 25.8.33 단일 노드 컨테이너에서 측정한 값입니다.
