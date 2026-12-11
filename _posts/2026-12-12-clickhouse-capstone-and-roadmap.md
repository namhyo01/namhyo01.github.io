---
title: "있다 ≠ 켜져 있다 ≠ 보장된다 — ClickHouse 13·20장"
date: 2026-12-12 02:35:00 +0900
categories: ["DB", "ClickHouse"]
tags: ["clickhouse", "kafka", "pipeline", "htap", "transactions", "promql", "발표자료"]
description: "Kafka 캡스톤 파이프라인과 로드맵·HTAP·10대 설계 원칙을 '보장 수준부터 적는다'로 묶은 발표 자료. 중복 재전달, 샤드 간 중복, 트랜잭션·PromQL·경량 UPDATE를 ClickHouse 25.8에서 직접 실행했고, 교재와 다르게 동작한 18가지와 객관식 퀴즈 12문제를 담았다."
---

『Learn ClickHouse 마스터클래스』 13장(실전 캡스톤: 엔드투엔드 실시간 파이프라인)과 20장(미래 로드맵, HTAP, 10대 설계 원칙)을 공부하며 만든 발표 자료입니다.
ClickHouse **25.8.33**에서 세 가지 환경으로 직접 실행했습니다.

- 단일 노드: 퍼널, 중복 재전달, 경량 UPDATE, PromQL
- 2샤드×2레플리카 클러스터(교재와 같은 `prod_cluster`): 샤드 간 중복
- 서버 설정과 내장 Keeper를 켠 컨테이너: 트랜잭션

Kafka 브로커는 띄우지 않았고, 같은 구조의 `Null` 엔진 테이블에 같은 배치를 두 번 넣어 재전달을 흉내 냈습니다.

<div style="position: relative; width: 100%; aspect-ratio: 16 / 9; border-radius: 8px; overflow: hidden; background: #191919;">
  <iframe src="/assets/slides/clickhouse-capstone-and-roadmap.html" title="있다 ≠ 켜져 있다 ≠ 보장된다 — 슬라이드" loading="lazy" allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;"></iframe>
</div>

> 슬라이드를 클릭하거나 `←` `→` 키로 넘깁니다. `F` 는 전체 화면, `N` 은 발표 메모.
> [새 탭에서 크게 보기](/assets/slides/clickhouse-capstone-and-roadmap.html)
{: .prompt-tip }

## 다루는 내용

| 파트 | 질문 | 다루는 것 |
| --- | --- | --- |
| 1 | P-1 웹 로그 파이프라인: 큐 하나, MV 둘 | Kafka 엔진, 프로듀서 설정, Simple/AggregateFunction, 샤딩 키, 세션 퍼널 |
| 2 | 중복은 어디서 고쳐지고 어디서 안 고쳐지나? | 같은 배치 2번(원본·집계·UV), 샤드 간 중복과 FINAL |
| 3 | P-2 ROAS와 사이징 | SummingMergeTree, Decimal, Dictionary 비밀번호, 100k EPS 견적 |
| 4 | 20장 기능 셋: 문서에는 있다 | 기능 상태 분류, 사용자 트랜잭션, PromQL, 경량 UPDATE |
| 5 | HTAP · 10대 원칙 · 기능 채택 게이트 | 분리형 HTAP, Zero-ETL, 설계 리뷰 질문 |
| 마무리 | | 객관식 퀴즈 12문제, 질문 리스트 |

## 직접 돌려 보고 놀란 숫자 세 개

| 숫자 | 무엇 | 이유 |
| --- | --- | --- |
| **1.8초** | 밀리초 타임스탬프에 교재의 창 `1800`을 넣었을 때 실제 퍼널 창 | `windowFunnel`의 창 단위는 넣은 타임스탬프 단위를 따른다. 에러 없이 3단계 사용자가 1단계로 나온다 |
| **4 → 4** | 같은 배치를 두 번 넣은 뒤 집계 요청 수, `OPTIMIZE FINAL` 전과 후 | MV는 원본이 아니라 큐에서 바로 읽는다. 원본은 `FINAL`로 2가 되지만 집계 합계는 머지로 안 고쳐진다 |
| **42** | 트랜잭션을 켜려고 서버 config에 넣어야 하는 값 | 세션 `SET`은 `UNKNOWN_SETTING`. config 값 42와 Keeper가 있어야 롤백이 동작한다 |

## 교재와 실제(25.8)가 달랐던 것

🔬는 직접 실행한 결과, 📎는 공식 문서로 확인한 결과입니다.

| 장 | 교재 내용 | 실제 (25.8.33) |
| --- | --- | --- |
| 13 | 퍼널: `windowFunnel(1800)(event_time, …)`, `event_time`은 `DateTime64(3)` | 🔬 ❌ `Code: 43 ILLEGAL_TYPE`. `toDateTime()` 또는 밀리초 정수 + 창 `1800000` |
| 13 | (교재에 없음) 밀리초 정수에 창 `1800` | 🔬 에러 없이 **1.8초 창** (퍼널 레벨 3 → 1) |
| 13 | Distributed 샤딩 키 `cityHash64(tenant_id)` | 📎 MV가 `_local`에 쓰므로 Kafka 경로 데이터에는 적용 안 됨 |
| 13 | 원본 Replacing만으로 집계 MV 중복이 취소되지 않음 | 🔬 ✅ 맞음. sum 2배, `OPTIMIZE FINAL` 후에도 그대로. UV(HLL)는 영향 없음 |
| 13 | 원본은 `ReplacingMergeTree` + 필요 시 `FINAL` | 🔬 ⚠️ 같은 `event_id`가 **다른 샤드**에 있으면 `_all FINAL`도 2행 |
| 13 | Dictionary DDL에 `PASSWORD '…'` | 🔬 SHOW CREATE·query_log는 `[HIDDEN]`, **디스크 메타데이터 파일에는 평문** |
| 13 | 사이징 "20% 수준 여유" | 계산상 4.2/15 ≈ 28%. 집계 테이블, 머지 임시 공간, Kafka 보존은 빠져 있음 |
| 13 | Grafana 포트 8123/8443/9000/9440 | ✅ |
| 20 | 트랜잭션: 안 되면 `allow_experimental_transactions` 확인 | 🔬 세션 `SET`은 `Code: 115`. 서버 config에 값 `42` + Keeper 필요 |
| 20 | `BEGIN … ROLLBACK` 예제 | 🔬 ✅ 설정 후 안에서 1행, 롤백 후 0행. DDL·Log 엔진은 `Code: 48` |
| 20 | `system.transactions_info_log` 조회 | 🔬 기본 컨테이너에는 테이블 없음. config 섹션 추가 후 Begin/Commit/Rollback/AddPart/LockPart 기록 |
| 20 | `echo ruok \| nc … 9181` | 🔬 ✅ `imok` (생존 확인일 뿐 정족수는 아님) |
| 20 | `prometheusQuery` / `prometheusQueryRange` | 🔬 함수는 있음. `TimeSeries` 테이블과 `rate`에 실험 플래그가 각각 필요 |
| 20 | `sum(rate(…)) by (service)` 예제 | 🔬 ❌ `AggregationOperator is not implemented` (25.8, 26.3은 미확인) |
| 20 | `TimeSeries`에 메트릭 적재 | 🔬 직접 INSERT 불가. remote write 또는 내부 테이블 |
| 20 | `UPDATE … SET … WHERE` | 🔬 ❌ 일반 테이블은 `Code: 48`. `enable_block_number_column = 1` (+ `enable_block_offset_column = 1`) 필요 |
| 20 | `ALTER TABLE … APPLY PATCHES IN PARTITION` | 🔬 ✅ mutation으로 실행, 패치 파트가 합쳐짐 |
| 20 | 목차 | 8장 다음이 10장 (9절 없음) |

## 질문 리스트

정답이 없는 질문들입니다. 우리 시스템에 대입해 보려고 만들었습니다.

**13장 · 같은 이벤트가 두 번 오면**

- **Q1.** 우리 파이프라인에서 같은 이벤트가 두 번 들어오는 경로를 전부 적으면? 각각을 어느 층에서 막을까?  
  <small>생각해 볼 점: 프로듀서 재시도 · 오프셋 커밋 전 장애 · 리밸런싱 · 재처리 배치</small>
- **Q2.** 매출 대시보드라면 '집계 MV를 원본 뒤로 옮긴다', '정산은 원본에서 다시 센다', 'Kafka 쪽에서 exactly-once' 중 무엇을 고를까?  
  <small>생각해 볼 점: 원본은 FINAL로 고쳐지고 집계는 안 고쳐진다</small>
- **Q3.** 샤드 간 중복을 막으려고 MV 대상을 `_local`에서 `_all`(Distributed)로 바꾸면 무엇을 얻고 잃을까?  
  <small>생각해 볼 점: 10장의 Distributed INSERT 스풀</small>
- **Q4.** 15~16 TB/노드 견적에서 빠진 항목은? 무엇으로 측정해 채울까?  
  <small>생각해 볼 점: 집계 테이블 · 머지 중 2배 공간 · Kafka 보존</small>

**20장 · 기능을 채택하기 전에**

- **Q5.** 교재 예제 셋(트랜잭션, PromQL `sum by`, UPDATE)이 25.8에서 그대로 안 돌았다. 기능 채택 게이트에 어떤 확인 단계를 넣으면 미리 잡을까?  
  <small>생각해 볼 점: 실제 버전 · 기본값 · 서버/세션/테이블 설정 구분</small>
- **Q6.** 경량 UPDATE를 허용한다면 어떤 지표에 알림을 걸까?  
  <small>생각해 볼 점: 패치 파트 수 · SELECT 지연 · 머지 큐</small>
- **Q7.** 10대 원칙 중 우리 시스템이 지금 가장 많이 어기는 하나는? 근거가 될 system 테이블 쿼리는?  
  <small>생각해 볼 점: 추측 말고 query_log · parts · merges</small>
- **Q8.** "Zero-ETL"이라는 말을 들으면 회의에서 바로 확인할 세 가지는?  
  <small>생각해 볼 점: 늦은 이벤트 · 재처리 · 스키마 변경</small>

## 재현 환경

```xml
<!-- lab20/tx.xml: 트랜잭션 + 내장 Keeper -->
<clickhouse>
  <allow_experimental_transactions>42</allow_experimental_transactions>
  <keeper_server>…9181 (Raft 9234)…</keeper_server>
  <zookeeper><node><host>localhost</host><port>9181</port></node></zookeeper>
  <transactions_info_log>…</transactions_info_log>
</clickhouse>
```

```sql
-- 경량 UPDATE: 테이블 설정이 없으면 Code: 48
CREATE TABLE cp (customer_id UInt64, marketing_opt_in UInt8, updated_at DateTime, d Date DEFAULT '2026-08-01')
ENGINE = MergeTree PARTITION BY toYYYYMM(d) ORDER BY customer_id
SETTINGS enable_block_number_column = 1, enable_block_offset_column = 1;

-- PromQL: 실험 플래그 2개
SET allow_experimental_time_series_table = 1, allow_experimental_time_series_aggregate_functions = 1;
```

수치는 모두 ClickHouse 25.8.33에서 측정한 값입니다.
