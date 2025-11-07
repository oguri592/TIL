# Full Observability 스택이란?

- 시스템의 내부 상태와 동작을 외부에서 완전히 이해하고 추론할 수 있는 능력
- 단순 모니터링이 시스템의 상태를 숫자나 로그 형태로 확인하는데 그친다면, full observability는 메트릭, 로그, 트레이싱 등 다양한 데이터(텔레메트리)를 통합적으로 수집/분석하여 문제의 원인과 시스템 내부 작동 방식을 깊이 있게 파악하는 것

# Full Observability 스택의 세 가지 핵심 요소

- 메트릭 (Metrics)
    - CPU, 메모리 사용량 등 수치화된 성능 데이터로 시스템 상태 변화를 실시간 모니터링
    - 비유:
- 로그 (Logging) : 애플리케이션과 시스템의 텍스트 이벤트 기록으로 상세한 이벤트 분석 가능
- 트레이싱 (Tracing) : 분산 시스템에서 요청 흐름과 지연 시간을 추적하여 문제의 위치와 원인 식별

이 세 가지를 통합하여 수집하고 분석하면, 시스템 어디에 문제가 있는지 "무엇이 문제인지" 뿐 아니라 "왜 그런 문제가 발생했는지", "어떻게 해결할 수 있는지"까지 알 수 있다.

---

# 대규모 물류 센터에 비교해보자.

물류 센터로 쉴 새 없이 들어오는 각종 소포(데이터)가 존재하는데 소포를 크게 세가지로 분류할 수 있다.

- 로그(Log): "A 직원이 10시 5분에 3번 창구 방문" 같은 '텍스트 기록'
- 메트릭(Metric): "시간당 처리된 상자 150개" 같은 '숫자/통계'
- 트레이스(Trace): "소포가 1번 게이트 -> 3번 분류기 -> 5번 포장대 거침" 같은 '이동 경로'

Alloy(수집기) 는 물류 센터의 "중앙 분류소" 이다.
모든 소포를 일단 한 곳으로 전부 받고, 이를 필터링하여 전송한다.

전송받은 곳은 저장소로 Loki, Tempo, Mimir 라는 도구가 있는데 각각의 특성을 가진 "전문 보관 창고" 이다.

- Loki (로그 창고): '텍스트 기록' 만 모아서, 나중에 찾아보기 쉽도록 라벨을 붙여 보관
- Mimir (메트릭 창고): '숫자/통계' 만 모아서, 그래프를 그리기 좋게 시간대별로 저장(Prometheus의 대규모 버전)
- Tempo (트레이스 창고): '이동 경로' 만 모아서, 어떤 경로로 이동했는지 추적할 수 있도록 보관

마지막 Grafana 는 대시보드로 물류 센터로 치면, "관제실" 이다.
Grafana를 통해 3개의 저장소(Loki, Mimir, Tempo)의 모든 데이터를 한 눈에 조회할 수 있다.
가령, 시간당 데이터 처리량(Mimir)이 급락했다고 하면, 해당 로그(Loki)를 확인하고, 어떤 곳에 문제가 생겼는지(Tempo) 확인하여 즉시 원인 파악이 가능하다.

---

# 각 도구의 연관 관계 (데이터 흐름)

이 스택의 핵심은 **'데이터의 흐름'**과 **'데이터의 연동'**입니다.

### 1단계: 수집 (Alloy)

- 애플리케이션 / 인프라 → Alloy
- 모든 데이터(로그, 메트릭, 트레이스)는 **Alloy**로 전송됩니다.
- Alloy는 OpenTelemetry(OTLP) 같은 표준 방식을 사용하므로, 어떤 애플리케이션이든 쉽게 데이터를 보낼 수 있습니다.

### 2단계: 처리 및 전송 (Alloy → 저장소)

- Alloy → Loki (로그 데이터)
- Alloy → Mimir (메트릭 데이터)
- Alloy → Tempo (트레이스 데이터)
- Alloy는 수신한 데이터를 종류별로 구분하여 각각의 전문 저장소로 전달합니다. 이 과정에서 불필요한 데이터를 필터링하거나, 검색에 필요한 라벨을 추가하는 등 '처리' 작업을 수행합니다.

### 3단계: 저장 (전문 저장소)

- Loki, Mimir, Tempo
- 각 저장소는 자신의 전문 분야 데이터만 효율적으로 저장하고 쿼리할 수 있도록 준비합니다. 이 3개의 저장소는 **서로 직접 통신하지 않습니다.**

### 4단계: 시각화 및 연동 (Grafana)

- Grafana ← Loki (데이터 소스로 연결)
- Grafana ← Mimir (데이터 소스로 연결)
- Grafana ← Tempo (데이터 소스로 연결)
- Grafana는 3개의 저장소를 각각 '데이터 소스(Data Source)'로 등록합니다.
- 사용자가 Grafana 대시보드를 볼 때, Grafana는 3개의 저장소에 **각각 데이터를 쿼리(요청)**하여 그 결과를 하나의 화면에 합쳐서 보여줍니다.

### 핵심 연관 관계 (가장 중요한 부분):

- Mimir → Loki (메트릭에서 로그로):
    - Grafana 대시보드에서 비정상적인 메트릭 스파이크(Mimir)를 발견했을 때, 클릭 한 번으로 동일한 라벨(예: 동일한 `pod_name`)을 가진 로그(Loki)를 바로 조회할 수 있습니다.

- Loki → Tempo (로그에서 트레이스로):
    - 에러 로그(Loki)를 보다가, 이 로그가 찍힌 구체적인 요청의 전체 흐름(Trace)이 궁금하면, 로그에 포함된 `traceID`를 클릭하여 Tempo에 저장된 트레이스 데이터를 바로 열 수 있습니다.


```mermaid
graph TD
    subgraph Sources["데이터 소스 (Your Applications)"]
        App[애플리케이션 / 인프라]
    end
    
    subgraph Collector["1 - 수집 (Collector)"]
        A[Alloy]
    end
    
    subgraph Storage["2 - 저장 (Storage)"]
        L[Loki<br/>로그 저장소]
        M[Mimir<br/>메트릭 저장소]
        T[Tempo<br/>트레이스 저장소]
    end
    
    subgraph Dashboard["3 - 시각화 (Dashboard)"]
        G[Grafana]
    end
    
    %% 데이터 흐름 정의
    App -->|"Logs, Metrics, Traces<br/>(via OTLP, Prometheus, etc.)"| A
    A -->|Logs| L
    A -->|Metrics| M
    A -->|Traces| T
    
    %% Grafana 쿼리 흐름
    L -.->|"Log Query (LogQL)"| G
    M -.->|"Metric Query (PromQL)"| G
    T -.->|"Trace Query (TraceQL)"| G
    
    style Sources fill:#e1f5ff
    style Collector fill:#fff4e1
    style Storage fill:#ffe1f5
    style Dashboard fill:#e1ffe1
```