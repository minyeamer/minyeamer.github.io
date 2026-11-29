---
title: "Airflow Time Schedule - 여러 Dag의 실행 패턴을 한눈에 보기"
date: "2026-11-29T22:30:09+09:00"
layout: "post"
description: >
  Dag 스케줄이 겹치는 시간대를 파악하기 어려웠던 경험에서 시작한 Apache Airflow PR #71558 기여 기록입니다.
  대시보드 진입점부터 Day/Week 타임라인, FastAPI의 필터와 집계, NDJSON 스트리밍까지 최종 구현을 살펴봅니다.
  일정 막대에서 Dag run을 찾는 방법과 PR 리뷰, Slack 논의, 사용자 문서 갱신 과정을 정리합니다.
cover: "https://dl.dropboxusercontent.com/scl/fi/8oxi6rw0kesl9l3egs78s/airflow-00-cover.webp?rlkey=6abx67jiweasmlwehj4o4gdle&raw=1"
categories: ["Data Engineering", "Apache Airflow"]
tags: ["Apache Airflow", "Time Schedule", "Airflow UI", "Dag 스케줄", "React", "TypeScript", "FastAPI", "SQLAlchemy", "NDJSON", "Sphinx", "Slack", "코드 리뷰", "오픈소스 기여", "Codex", "GitHub Copilot"]
---

{{% hint info %}}
<i class="icon-magic"></i> **AI 요약 & 가이드**

여러 Dag의 스케줄을 최대한 겹치지 않게 배치하고 싶다는 필요에서 출발해,
Apache Airflow에 **Time Schedule** UI를 추가한 PR [#71558](https://github.com/apache/airflow/pull/71558) 기여 기록입니다.
대시보드에서 화면을 여는 순간부터 서버가 Dag 실행 이력을 필터링 및 집계하고,
브라우저가 Day/Week 일정 막대로 표시하기까지의 흐름을 실제 코드와 함께 설명합니다.

- **[배경과 목적](#배경과-목적)**: 여러 Dag을 운영하면서 실행이 덜 겹치는 시간대를 찾고 싶었던 이유를 설명합니다.
- **[전체 흐름도](#전체-흐름도)**: 화면 진입부터 Dag run 조회와 집계까지의 흐름을 그래프로 정리했습니다.
- **[프론트엔드 구현](#프론트엔드-구현)** / **[백엔드 구현](#백엔드-구현)**: 일정 막대가 만들어지고 표시되는 코드를 살펴봅니다.
- **[화면 조작과 API 연동](#화면-조작과-api-연동)**: 확대/축소와 일정 막대 클릭이 API 요청으로 이어지는 과정을 설명합니다.
- **[초기 설계와 리뷰 반영](#초기-설계와-리뷰-반영)**: Slack 논의에 따라 구현을 바꾼 과정과 문서 업데이트를 돌아봅니다.
{{% /hint %}}

## 배경과 목적

저는 Airflow에 새로운 Dag을 만들 때마다 기존 Dag과 실행 시간이 최대한 겹치지 않게 하려고
다른 Dag에 지정된 스케줄을 확인합니다.
대부분이 하루 한 번 호출되는 배치 작업이고 엔터프라이즈 수준에서 봤을 때 Dag의 개수도 많은 편은 아니지만,
같은 시간에 동시에 돌아가는 작업의 수를 최소화하고자 스케줄을 관리하고 있습니다.

초기에 Dag이 몇 개 없을 때는 크론 표현식과 Dag의 대략적인 실행 시간만 보고 판단할 수 있었지만,
Dag이 몇 페이지에 달할 정도로 늘어나고 모든 Dag의 실행 시간을 파악하기도 어려워지면서
이를 쉽게 확인할 수 있는 전용 UI의 필요성을 느꼈습니다.

이런 불편을 해결하기 위해 여러 Dag의 실행 시간대를 한눈에 볼 수 있는
Time Schedule을 만들고, Apache Airflow에 PR을 올렸습니다.

{{< bookmark "https://github.com/apache/airflow/pull/71558" >}}

### airflow-dag-gantt 플러그인

Time Schedule의 화면을 구상할 때 가장 큰 영향을 받은 것이 `airflow-dag-gantt` 플러그인입니다.
Time Schedule UI의 필요성을 느끼기 전부터 이 플러그인을 알고 있었는데,
Airflow의 커미터 [추영욱](https://github.com/choo121600)님이
Airflow 한국사용자모임 포럼에 올린 글
"[여러 Dag 실행 시간을 한눈에 보고 싶어서 플러그인으로 만들어봤습니다](https://discourse.airflow-kr.org/t/dag/558)"을
통해 처음 접했습니다.
당시 이 글을 보고 이러한 기능이 Airflow에 정식으로 들어가게 되면 좋겠다고 생각했습니다.

![airflow-dag-gantt](https://dl.dropboxusercontent.com/scl/fi/iefhigktrsmznz6c3wike/pr-71558-01-gantt-chart.webp?rlkey=ww3c3zl548zzqwygt7bvjawfu&raw=1)

{{< bookmark "https://github.com/choo121600/airflow-dag-gantt" >}}

`airflow-dag-gantt` 플러그인은 위 이미지와 같이 `HH:MM` 시간을 열로 사용하고
각각의 Dag run이 실행 시간만큼의 막대 길이를 가지면서
화면에 행 단위로 표시되는 방식입니다.

제가 이번에 만든 Time Schedule은 해당 플러그인의 UI를 참고하여,
추가로 이와 유사한 구글 캘린더와 애플의 iCalendar를 참고하여
전체적인 외형과 기능을 구성했습니다.

### 과거 Airflow 기여 경험

해당 PR을 올리기 전에 Airflow의 마크다운 렌더링을 개선하는 PR을 올리고 이러한 경험을 정리한
[Airflow PR 머지 후기 - 마크다운 렌더링 개선 (코드 블록, 수식, Mermaid)](/blog/pr-66809-md-render/)
글을 작성한 적이 있습니다.

![Task Documentation](https://dl.dropboxusercontent.com/scl/fi/sr2d5o5c84mdfmdofebw2/pr-66809-09-task-doc-md.webp?rlkey=vgnkmhx59qil2uxpuyl4ur6ap&raw=1)

저는 프론트엔드에 대한 지식도 얕고 관련 개발 경험도 없어서
Airflow의 React 및 TypeScript 코드를 직접 수정하긴 어려웠고 생성형 AI의 도움을 받았습니다.
하지만, 맥락 없이 작성된 코드가 Airflow의 내부 규범과 맞지 않는 경우가 많았습니다.
리뷰에 대처하면서 Airflow UI의 구조와 React 코드에 대해서도 일부 이해할 수 있었습니다.

이때 어려웠던 것은 초기에 위 이미지에서 보이는 Dag/Task Documentation 화면에 대한
마크다운 렌더링 개선만을 의도하고 기여를 시작했지만, 수정한 코드가
실제로는 Airflow의 여러 곳에서 마크다운 렌더링을 위해 공용으로 사용되는 기능이어서
해당 변경이 미칠 영향을 다시 고려해야 했던 것이었습니다.

처음엔 코드 블록 렌더링 개선과 함께 수식과 Mermaid 렌더링 기능도 추가했지만,
수식 렌더링을 표현하는 `$` 기호가 문서 내 달러 통화와 겹칠 수 있는 경우 등을 고려해서
기능도 일부 변경 또는 축소해야 했습니다.

과거 경험을 토대로, 이번 Time Schedule은 기존 Airflow UI에 영향을 주지 않는 독립적인 화면으로 의도하고
다른 기존 기능을 건드리지 않는 방향으로 기획했습니다.

## 주요 기능

Time Schedule은 최근 실행 이력을 하루 또는 요일별 시간축에 모아 보여 주어,
사용자가 스케줄을 조정할 때 판단할 근거를 제공합니다.

Time Schedule 화면으로 진입하기 위해 홈페이지 우측 상단에 링크가 연결된 카드 컴포넌트를 추가했습니다.
처음에는 Dags 페이지 상단의 탭을 통해 이동하는 방식을 기획했지만,
커미터의 제안으로 Chakra UI에서 제공하는 [Card component](https://www.chakra-ui.com/docs/components/card)를
사용하는 방식으로 변경했습니다.

![Card component](https://dl.dropboxusercontent.com/scl/fi/f851814xhis4ghd29q2qj/pr-71558-02-time-schedule-card.webp?rlkey=sjs5ogaq8yfb7cqtuoseml2eo&raw=1)

### Day view (시간별 집계)

Time Schedule은 조회 조건을 만족하는 최근 Dag run을 선택하고,
Day view 또는 Week view에서 집계 구간별로 일정 막대를 그립니다.

먼저 Day view는 앞선 `airflow-dag-gantt` 플러그인의 모습을 그대로 채용하여
`HH:MM` 시간을 열로, Dag ID를 행으로 두는 간트 차트 형태로 구성했습니다.
특정 시간 구간에 실행된 Dag run을 막대 형태로 보여주는데,
실행 상태를 배경색과 아이콘으로 알기 쉽게 표시합니다.

![Day view](https://dl.dropboxusercontent.com/scl/fi/ku2qtqafly39yvz2jw6lh/pr-71558-03-day-view.webp?rlkey=yh009otafy34bgidelzywup49&raw=1)

### Week view (요일+시간별 집계)

Week view는 일요일부터 토요일까지의 요일을 열로, `HH:MM` 시간을 행으로 두는 형태로 구성했습니다.
구글 캘린더나 iCalendar 등에서 주간 화면을 참고했습니다.

같은 시간대에 서로 다른 Dag의 일정 막대가 많으면, 아래 이미지처럼 막대마다 표시할 공간이 좁아져
Dag ID를 읽기 어려울 수 있습니다. 제가 참고한 캘린더에서도 일정이 빼곡할 때 비슷한 문제가 있었습니다.
이럴 때는 일정 막대에 마우스를 올려 툴팁에서 Dag ID와 상세 정보를 확인할 수 있습니다.

![Week view](https://dl.dropboxusercontent.com/scl/fi/8uckc7ml58xv4l3cvpigo/pr-71558-04-week-view.webp?rlkey=xg7565v3zekg8q1ghax2psefa&raw=1)

### Timeline bar (일정 막대)

Day view와 Week view의 일정 막대에 마우스를 올리면 Dag ID, 실행 상태, 집계된 시작/종료 시각,
Dag run 수, 실행 시간이 툴팁에 나옵니다.

두 뷰 모두 배경색과 아이콘으로 상태를 표시합니다. 막대 안의 라벨은 Day view에서 실행 시간,
Week view에서 Dag ID를 보여줍니다.

![일정 막대 - 툴팁](https://dl.dropboxusercontent.com/scl/fi/cejvd0q07mbl5g6vqlsxy/pr-71558-05-timeline-bar-tooltip.webp?rlkey=3qu1wz97tx3ra6ae0m3s3a4w9&raw=1)

일정 막대가 Dag run 하나를 나타내면 클릭했을 때 `/dags/{dag_id}/runs/{dag_run_id}`의 상세 페이지로 이동합니다.
여러 Dag run을 묶은 막대는 `/dags/{dag_id}/runs`의 Runs 목록을 엽니다.
목록에는 상태와 `Run After` 범위, 시작 시간 구간이 필터로 적용되고, Week view에서는 시작 요일도 적용됩니다.

![일정 막대 - Dag runs](https://dl.dropboxusercontent.com/scl/fi/uiygos814y0bhc603lutx/pr-71558-06-timeline-bar-dag-runs.webp?rlkey=ax1gll8s3386clykks9m6fize&raw=1)

### Zoom (확대/축소)

Time Schedule은 기본적으로 1시간 단위로 Dag run을 집계합니다.
24시간 전체 일정을 보는데 있어선 적절한 방식이지만 고빈도 Dag의 경우 막대가 연속해서 보여지면서
실제로 비어있는 시간을 구분하기 어려울 수 있습니다.

또한, 일정 막대 그 자체의 길이로 실행 시간을 파악하기 어려운 문제도 있습니다.
일정 막대는 실행 시간만큼의 길이를 갖도록 만들었지만 라벨 길이만큼의 최소 너비는 보장해야 하기 때문에,
예시로 아래 영상에서 `✓ 25m` 라벨을 가진 막대를 보면 00:00 ~ 01:00 구간에서 2/3를 넘는 길이를 차지하고 있습니다.

확대/축소 기능은 이러한 문제를 보완하기 위해 설계했습니다.
만약 24시간 중 일부 시간대에서 스케줄을 잡아야 하는 경우, 해당 구간만 확대하면
집계 구간을 세분화하고 막대 길이를 실행 시간에 맞춰서 더 정확한 판단이 가능해집니다.

이러한 확대/축소 기능은 Day view와 Week view에서 모두 지원됩니다.
Day view에서 확대하면 시간 열의 간격이 넓어지면서 가로로 확대됩니다.
반대로 Week view에서는 확대하면 시간 행의 간격이 늘어나면서 세로로 확대됩니다.

간트 차트 상단의 `+`, `-` 버튼으로 확대/축소를 제어할 수도 있고,
Ctrl/Command 키를 누른 상태에서 위/아래 화살표 키 또는 마우스 휠을 조작해서 확대/축소할 수도 있습니다.
마우스 휠로 조작하면 현재 커서 위치를 기준으로 확대/축소합니다.
버튼이나 단축키는 차트 위에서 마지막으로 기록한 포인터 위치를 사용하고, 기본으로는 화면 중앙을 기준으로 삼습니다.

<video controls preload="metadata" style="width: 100%;">
  <source src="https://dl.dropboxusercontent.com/scl/fi/5jjftxzg2ruz7fvloh23o/pr-71558-07-zoom-day-view.mp4?rlkey=7e3fxtfodmquok54r3jyaa11z&st=vyfppq6f&raw=1" type="video/mp4">
  브라우저가 video 태그를 지원하지 않습니다.
</video>

<video controls preload="metadata" style="width: 100%;">
  <source src="https://dl.dropboxusercontent.com/scl/fi/0iz8mi018ww5tkszvaup9/pr-71558-08-zoom-week-view.mp4?rlkey=og83a35rll6im5s27sohi3s79&st=j9k0k97z&raw=1" type="video/mp4">
  브라우저가 video 태그를 지원하지 않습니다.
</video>

### 집계 방식 및 개수 조절

차트의 오른쪽 위에 있는 드롭다운에서 Dag run 조회 상한과 집계 방식을 각각 선택할 수 있습니다.

조회 상한은 200, 600, 1,000, 2,000, 5,000 중에서 선택합니다. 기본값인 `Limit 200`에서는
서버가 필터에 맞는 최근 Dag run을 최대 200개 골라 집계합니다. 한 막대에 여러 Dag run이 묶일 수 있으므로
화면에 표시되는 일정 막대 수는 선택된 Dag run 수보다 적을 수 있습니다.

같은 집계 구간에 묶인 Dag run에서 다음 방식으로 일정 막대의 시작과 끝을 정합니다.

- **Average duration**은 시작 시각의 평균부터 종료 시각의 평균까지를 사용합니다. 기본 집계 방식입니다.
- **Full time range**는 가장 이른 시작 시각부터 가장 늦은 종료 시각까지를 사용합니다.
- **Shortest run**은 실행 시간이 가장 짧은 Dag run 하나의 시작과 종료 시각을 사용합니다.

![Limit 200 / Average duration](https://dl.dropboxusercontent.com/scl/fi/d1vvebck42f3mwvvlsgpp/pr-71558-09-controls.webp?rlkey=a37qg65xid7xrm7f1kwjap0j8&raw=1)

화면 왼쪽 위에는 Airflow의 공용 `FilterBar`를 배치했습니다.
Dag ID, 상태, 실행 유형, 날짜 범위, 실행 시간 등으로 조회 범위를 좁힐 수 있습니다.

## 전체 흐름도

앞에서는 Time Schedule에서 Dag run의 실행 시간대를 어떻게 확인할 수 있는지 살펴봤습니다.
이 화면은 홈페이지의 Time Schedule 카드에서 열 수 있습니다. 카드를 클릭하면
`/time-schedule` 경로로 이동하고, 라우터가 `TimeSchedule` 컴포넌트를 렌더링합니다.

`TimeSchedule`은 선택한 Day view 또는 Week view와 필터, 집계 방식, 확대/축소 단위 등을
`GET /ui/time-schedule` API 요청으로 전달합니다. 서버는 조회 조건에 맞는 Dag run을 선택하고,
서로 다른 Dag를 최대 25개씩 묶어 집계합니다. 집계 결과는 배치 하나당 JSON 한 줄을 담는 NDJSON으로 반환합니다.

브라우저는 배치가 도착하는 순서대로 결과를 읽어 일정 막대를 그립니다.
Day view는 Dag ID별 행에, Week view는 요일별 열에 배치하지만
두 화면 모두 일정 막대를 그릴 때 `TimelineBar`를 사용합니다.

```mermaid
flowchart TD
    Home["Home · TimeScheduleCard"] --> Route["router · /time-schedule"]
    Route --> Page["TimeSchedule"]
    Page --> Filters["useTimeScheduleFilters<br/>URL 필터와 요청 옵션"]
    Filters --> Query["useTimeScheduleData<br/>React Query와 NDJSON 파서"]
    Query -->|"GET /ui/time-schedule"| API["FastAPI private UI route<br/>인증 · 권한 · 파라미터 검증"]
    API --> DB[("DagModel · DagRun")]
    DB --> Aggregate["서버 집계 · 배치당 서로 다른 Dag 최대 25개"]
    Aggregate -->|"NDJSON 배치"| Query
    Query -->|일정 막대와 Dag run 수| Page
    Page --> Day["DayTimeline<br/>Dag 행 · 가로 시간축"]
    Page --> Week["WeekTimeline<br/>요일 열 · 세로 시간축"]
    Day --> Bar["TimelineBar"]
    Week --> Bar
    Bar -->|단일 실행| Detail["Dag run 상세"]
    Bar -->|집계 실행| Runs["해당 Dag의 Runs 목록"]
    Runs -->|"GET /api/v2/dags/{dag_id}/dagRuns"| RunAPI["FastAPI public REST API"]
```

일정 막대를 클릭하면 집계에 포함된 Dag run도 살펴볼 수 있습니다.
Dag run이 1개면 해당 상세 페이지로 이동하고, 여러 개면 상태와 시작 시간 구간 등의 필터를 적용해
해당 Dag의 Runs 목록을 엽니다.

이어서 코드를 프론트엔드와 백엔드로 나눠 살펴보겠습니다.
프론트엔드는 홈페이지 카드에서 화면을 열고 일정 막대를 그리는 부분부터,
백엔드는 Time Schedule API가 요청을 받아 Dag run을 조회하고 집계하는 부분부터 설명하겠습니다.

## 프론트엔드 구현

초기에는 기존 Dag 목록과 Dag run 목록 API에서 데이터를 받아 브라우저에서 필터링하고 집계했습니다.
커미터의 리뷰를 반영하면서 두 작업을 서버로 옮겼고, 프론트엔드는 서버가 집계한 데이터를
Day view나 Week view에 맞게 배치하는 역할을 맡게 됐습니다.

### TimeScheduleCard 라우팅

Airflow 홈페이지에서 `Failed Dags`, `Running Dags` 등의 `Stats` 오른쪽에
Time Schedule 카드가 있습니다. 이 카드가 여러 Dag의 실행 시간대를 확인하는 화면의 진입점입니다.

![Card component](https://dl.dropboxusercontent.com/scl/fi/f851814xhis4ghd29q2qj/pr-71558-02-time-schedule-card.webp?rlkey=sjs5ogaq8yfb7cqtuoseml2eo&raw=1)

이 배치는 `Dashboard.tsx`에서 정합니다. `Stats`와 `TimeScheduleCard`를 같은 `Flex` 안에 두고
`wrap="wrap"`을 지정했습니다. 공간이 충분하면 두 컴포넌트가 같은 줄에 표시되고,
좁은 화면에서는 카드가 다음 줄로 내려갈 수 있습니다.

```tsx
// src/pages/Dashboard/Dashboard.tsx

<Flex alignItems="center" gap={6} justifyContent="space-between" order={3} wrap="wrap">
  <Stats />
  <TimeScheduleCard />
</Flex>
```

처음 PR을 올렸을 때는 아래 이미지처럼 Dags 페이지 상단에 Time Schedule 탭을 추가했습니다.
리뷰에서 [bbovenzi](https://github.com/bbovenzi)님께서 링크를 홈페이지로 옮기자고 제안하셨습니다.
Slack에서 구체적인 구현 방법을 여쭤보니 Chakra UI의
[Card component](https://www.chakra-ui.com/docs/components/card)를 알려주셨고,
이를 사용해 지금의 형태로 바꿨습니다.

{{< image
  src="https://dl.dropboxusercontent.com/scl/fi/gvf9jkxhcymqsj5h8aa7n/pr-71558-10-dags-tab.webp?rlkey=xk26bxxcrepo4ka71btyfwvcc&raw=1"
  alt="Dags | Dag Runs | Task Instances | Time Schedule"
  caption="초기 Time Schedule 진입 경로 - Dags 페이지 상단 탭" >}}

홈페이지에 카드가 표시되면, 다음으로 클릭했을 때 이동할 경로를 연결해야 합니다.
`TimeScheduleCard.tsx`에서는 `Card.Root`에 `asChild`를 지정하고 `RouterLink`를 자식으로 넣었습니다.
이렇게 하면 카드 전체를 클릭해서 `/time-schedule`로 이동할 수 있습니다.

```tsx
// src/pages/Dashboard/TimeScheduleCard.tsx

import { Card, HStack } from "@chakra-ui/react";
import { RouterLink } from "src/system-components";

export const TimeScheduleCard = () => {
  return (
    <Card.Root aria-labelledby="time-schedule-card-title" asChild /* ... */>
      <RouterLink _hover={{ textDecoration: "none" }} color="fg" to="../time-schedule">
        ...
      </RouterLink>
    </Card.Root>
  );
};
```

`RouterLink`가 이동할 경로는 `router.tsx`에 등록했습니다.
`time-schedule`은 `home`과 같은 단계의 경로이고, 이 경로를 열면 라우터가
`TimeSchedule` 컴포넌트를 렌더링합니다.

```tsx
// src/router.tsx

export const routerConfig = [
  {
    children: [
      { element: <Dashboard />, path: "home" },
      ...
      { element: <TimeSchedule />, path: "time-schedule" },
    ]
  }
]

const baseUrl = document.querySelector("base")?.href ?? "http://localhost:8080/";
const basename = new URL(baseUrl).pathname;

export const router = createBrowserRouter(routerConfig, { basename });
```

### Day view, Week view 연결

라우터가 `TimeSchedule`을 열면, 이 컴포넌트는 먼저 어떤 뷰를 보여주고 어떤 데이터를 받아올지 결정합니다.
Day view와 Week view 중 어느 쪽을 열었는지, 어떤 집계 방식을 선택했는지, Dag run 개수를 얼마로 지정했는지는
localStorage에 저장해 화면을 다시 열어도 유지합니다. 확대/축소는 `useTimelineZoom`에서 관리하고,
시간대는 Airflow UI의 공용 설정에서 가져옵니다.

이 설정과 필터로 API 요청을 만들면, `useTimeScheduleData`에서 서버가 집계한 일정 막대 목록
`timelineItems`와 화면 상단에 표시할 Dag run 수를 받습니다.

```tsx
// src/pages/TimeSchedule/TimeSchedule.tsx

export const TimeSchedule = () => {
  const { i18n, t: translate } = useTranslation();
  const { selectedTimezone } = useTimezone();

  // 저장된 설정이 없으면 Day view, Average duration, Limit 200으로 시작합니다.
  const [viewMode, setViewMode] = useLocalStorage<ViewMode>(TIME_SCHEDULE_VIEW_MODE_KEY, "day");
  const [aggregationMode, setAggregationMode] = useLocalStorage<AggregationMode>(TIME_SCHEDULE_AGGREGATION_MODE_KEY, "mean");
  const [dagRunLimit, setDagRunLimit] = useLocalStorage<DagRunLimit>(TIME_SCHEDULE_DAG_RUN_LIMIT_KEY, 200);
  const [rowSortMode, setRowSortMode] = useState<RowSortMode>("dagIdAscending");
  const zoom = useTimelineZoom(viewMode);

  // 필터와 화면 설정으로 요청을 만들고, API가 집계한 일정 막대와 Dag run 수를 받습니다.
  const { controls, streamQuery } = useTimeScheduleFilters({
    aggregationMode,
    dagRunLimit,
    selectedTimezone,
    timeScale: zoom.timeScale,
    viewMode,
  });
  const { dagRunCount, error, isLoading, timelineItems } = useTimeScheduleData(streamQuery);
  // ... Day view의 행 배치와 정렬, 공용 툴팁을 준비한 뒤 필터와 선택한 타임라인을 렌더링합니다.
};
```

`viewMode`에 따라 일정 막대 목록을 전달하는 방식이 달라집니다.
Day view에는 Dag ID별 행과 막대 위치를 계산한 `dayRowLayouts`를 넘깁니다.
Week view에는 `timelineItems`를 그대로 넘기고, `WeekTimeline`에서 요일별로 나눕니다.
두 뷰에 전달하는 `renderTimelineTooltip`은 같은 함수입니다.

```tsx
// src/pages/TimeSchedule/TimeSchedule.tsx

{viewMode === "day" ? (
  <DayTimeline
    layouts={dayRowLayouts}
    renderTooltip={renderTimelineTooltip}
    selectedTimezone={selectedTimezone}
    /* ... */
  />
) : (
  <WeekTimeline
    items={timelineItems}
    renderTooltip={renderTimelineTooltip}
    selectedTimezone={selectedTimezone}
    timeScale={zoom.timeScale}
    /* ... */
  />
)}
```

### Day view의 Dag ID별 배치

앞에서 Day view에 넘긴 `dayRowLayouts`는 `TimeSchedule`에서 두 단계로 만듭니다.
`buildTimelineRows`는 일정 막대를 Dag ID별로 모아 어떤 행에 속하는지 정합니다.
`buildDayRowLayouts`는 선택한 시간대와 차트 너비를 기준으로, 각 행 안에서 일정 막대를
어느 줄에 놓을지와 행 높이를 계산합니다.

```tsx
// src/pages/TimeSchedule/TimeSchedule.tsx

const dayRows =
  viewMode === "day" ? buildTimelineRows({ items: timelineItems, rowSortMode, selectedTimezone }) : [];
const dayRowLayouts = buildDayRowLayouts({
  locale: i18n.language,
  rows: dayRows,
  selectedTimezone,
  timelineWidth: zoom.chartWidth - TIMELINE_HORIZONTAL_PADDING,
});
```

먼저 `buildTimelineRows`는 `dag_id`를 키로 하는 `Map`을 만듭니다.
같은 Dag ID에 일정 막대가 여러 개 있으면 같은 행에 모이지만, 각 막대의 시작 시각과 상태는 그대로 유지됩니다.
같은 Dag가 오전과 오후에 실행됐다면 한 행에서 두 시간대의 막대를 볼 수 있습니다.

```typescript
// src/pages/TimeSchedule/timelineUtils.ts

export const buildTimelineRows = ({
  items, rowSortMode, selectedTimezone,
}: BuildTimelineRowsParams): Array<TimelineRow> => {
  const rowsByDagId = new Map<string, Array<TimeScheduleItem>>();

  items.forEach((item) => {
    const rowItems = rowsByDagId.get(item.dag_id);

    if (rowItems) {
      rowItems.push(item);
    } else {
      // 처음 만난 Dag ID라면 새로운 행을 만듭니다.
      rowsByDagId.set(item.dag_id, [item]);
    }
  });
  // ... 행 안의 막대는 현지 시작 시각 순으로 정렬합니다.
};
```

이렇게 모은 막대는 한 행 안에서도 겹칠 수 있습니다. 예를 들어 짧은 Dag run의 막대는
실행 시간에 비례한 너비보다 상태 아이콘과 실행 시간 라벨에 필요한 최소 너비가 더 클 수 있습니다.
그래서 `buildDayRowLayouts`는 두 너비 중 큰 값을 기준으로 겹침을 판단합니다.

`laneEnds`에는 각 줄에 마지막으로 배치한 막대의 오른쪽 끝 위치를 기록합니다.
다음 막대의 시작 위치가 그 끝과 같거나 오른쪽에 있으면 같은 줄에 놓을 수 있고,
들어갈 줄이 없으면 새 줄을 만듭니다. 줄이 늘어나면 해당 Dag 행의 높이도 함께 조정합니다.

```typescript
// src/pages/TimeSchedule/timelineUtils.ts

export const buildDayRowLayouts = ({
  locale, rows, selectedTimezone, timelineWidth,
}: BuildDayRowLayoutsParams): Array<DayRowLayout> =>
  rows.map((row) => {
    const laneEnds: Array<number> = [];
    const items = row.items
      // ... 시작 시각이 없는 항목을 제외하고, 선택한 시간대의 시작 시각 순으로 정렬합니다.
      .map((item) => {
        // 현재 시간대에서 자정으로부터의 시작 위치를 픽셀로 환산합니다.
        const start = dayjs(item.start_date).tz(selectedTimezone);
        const startX = (getPosition(start, start.startOf("day")) / 100) * timelineWidth;
        const width = Math.max(
          getTimelineBarMinimumWidth(item.duration_ms, locale),
          (item.duration_ms / DAY_DURATION_MS) * timelineWidth,
        );
        let lane = laneEnds.findIndex((laneEnd) => laneEnd <= startX);

        if (lane === -1) {
          // 기존 줄에 빈자리가 없으면 현재 행에 한 줄을 더 추가합니다.
          lane = laneEnds.length;
          laneEnds.push(startX + width);
        } else {
          laneEnds[lane] = startX + width;
        }

        return { item, lane };
      });
    // ... 줄 수와 여백으로 행 높이를 계산하고, 최소 높이를 보장해 배치 정보를 반환합니다.
  });
```

행의 배치를 계산했어도, Dag이 많을 때 모든 행의 라벨과 막대를 DOM에 그리면 화면이 무거워집니다.
`DayTimeline`에서는 TanStack Virtual로 현재 보이는 행과 그 주변만 렌더링합니다.
왼쪽 Dag 라벨과 오른쪽 일정 막대가 같은 `virtualRows`를 사용하므로
스크롤해도 라벨과 막대의 행이 어긋나지 않습니다.

UI 가상화라는 개념은 알고 있었지만, 초기 구현에서는 이 화면에도 필요하다는 생각을 하지 못했습니다.
리뷰에서 [bbovenzi](https://github.com/bbovenzi)님이 가상화를 제안해 주셨고,
그 제안을 반영해 보이는 행만 그리도록 바꿨습니다.

```tsx
// src/pages/TimeSchedule/DayTimeline.tsx

import { useVirtualizer } from "@tanstack/react-virtual";

export const DayTimeline = ({
  layouts, scrollRegionRef, // ...
}: DayTimelineProps) => {
  const rowVirtualizer = useVirtualizer({
    count: layouts.length,
    estimateSize: (index) => layouts[index]?.height ?? 0,
    getItemKey: (index) => layouts[index]?.row.dag_id ?? index,
    getScrollElement: () => scrollRegionRef.current,
    overscan: 5,
  });
  const rowSizes = layouts.map(({ height }) => height).join(",");

  // 확대/축소로 겹치는 막대 수가 바뀌면 행 높이를 다시 계산합니다.
  useLayoutEffect(() => {
    rowVirtualizer.measure();
  }, [rowSizes, rowVirtualizer]);

  const virtualRows = rowVirtualizer.getVirtualItems();
  // ... 왼쪽 Dag 라벨과 오른쪽 일정 막대 모두 virtualRows를 사용합니다.

  <TimelineBar
    height="12px"
    item={item}
    left={getTimelineBarLeft(Math.min(startPosition, endPosition), barWidth)}
    renderTooltip={renderTooltip}
    selectedTimezone={selectedTimezone}
    testId={`time-schedule-run-bar-${item.dag_run_id}`}
    width={barWidth}
  />
};
```

### Week view의 요일별 배치

Day view가 Dag ID별 행을 기준으로 막대를 배치한다면, Week view의 기준은 요일입니다.
일요일부터 토요일까지 열을 만들고, 각 막대의 `start_date`를 선택한 시간대로 바꿔 어느 요일 열에 넣을지 정합니다.
이어 `buildWeekItemLayouts`에서 막대의 세로 위치와 높이를 계산합니다.
같은 요일에 막대가 겹치면 옆으로 나란히 놓을 수 있도록 열 번호와 열 개수도 함께 구합니다.

```tsx
// src/pages/TimeSchedule/WeekTimeline.tsx

const contentHeight = (DAY_MINUTES * TIME_SLOT_SIZE_PX) / timeScale;

export const WeekTimeline = ({
  items, renderTooltip, selectedTimezone, timeScale, // ...
}: WeekTimelineProps) => {
  // ... 요일 헤더와 왼쪽 시간 눈금을 그린 뒤, 요일별 일정 막대를 배치합니다.
  {WEEKDAYS.map((_, day) => {
    const dayItems = items.filter(
      (item) => item.start_date !== null && dayjs(item.start_date).tz(selectedTimezone).day() === day,
    );
    const layouts = buildWeekItemLayouts({ contentHeight, items: dayItems, selectedTimezone });

    return (
      <Box key={WEEKDAYS[day]} /* ... */>
        {/* 겹치는 막대에 배정된 열 번호로 왼쪽 위치와 너비를 정합니다. */}
        {layouts.map(({ column, columnCount, height, item, top }) => (
          <TimelineBar
            height={`${height}px`}
            item={item}
            key={item.dag_run_id}
            labelLineClamp={Math.max(1, Math.floor(height / WEEK_LABEL_LINE_HEIGHT_PX))}
            left={`calc(${(column / columnCount) * 100}% + 2px)`}
            renderTooltip={renderTooltip}
            selectedTimezone={selectedTimezone}
            showDagLabel
            testId={`time-schedule-week-bar-${item.dag_run_id}`}
            top={`${top}px`}
            width={`calc(${100 / columnCount}% - 4px)`}
          />
        ))}
      </Box>
    );
  })}
};
```

같은 요일 안에서도 서로 겹치는 막대끼리 묶어 너비를 나눕니다.
오전 10시에 일정 막대가 3개 겹친다면 그 구간의 막대만 요일 열을 나눠 씁니다.
오후에 혼자 있는 막대는 같은 요일이라도 열 너비를 넓게 쓸 수 있습니다.
아래 코드는 다음 막대가 그룹의 끝과 같거나 그 이후에 시작하면 구간을 끊고,
그룹마다 필요한 열 개수를 기록하는 부분입니다.

```typescript
// src/pages/TimeSchedule/timelineUtils.ts

export const buildWeekItemLayouts = ({
  contentHeight, items, selectedTimezone,
}: BuildWeekItemLayoutsParams): Array<WeekItemLayout> => {
  // ... 시작 시각이 없는 항목은 제외하고, 일정 막대의 세로 위치와 높이를 계산합니다.
  for (let clusterStart = 0; clusterStart < positionedItems.length;) {
    const firstItem = positionedItems[clusterStart];

    let clusterEnd = firstItem.startY + firstItem.height;
    let clusterEndIndex = clusterStart + 1;

    while (clusterEndIndex < positionedItems.length) {
      const item = positionedItems[clusterEndIndex];

      // 다음 막대가 현재 구간과 겹치지 않으면 여기에서 그룹을 끊습니다.
      if (item === undefined || item.startY >= clusterEnd) {
        break;
      }

      clusterEnd = Math.max(clusterEnd, item.startY + item.height);
      clusterEndIndex += 1;
    }
    // ... 그룹 안에서 각 막대에 column을 배정합니다.
    layouts.push(...clusterLayouts.map((layout) => ({ ...layout, columnCount: columnEnds.length })));
    clusterStart = clusterEndIndex;
  }
  return layouts;
};
```

### 공용 TimelineBar

두 가지 뷰의 배치 방식은 다르지만, 일정 막대의 상태 색과 아이콘, 툴팁, 클릭 링크는
공용 `TimelineBar`에서 처리합니다. `WeekTimeline`이 `showDagLabel`을 넘기면 막대에 Dag ID를 표시하고,
Day view에서는 상태 아이콘 옆에 실행 시간을 표시합니다.

```tsx
// src/pages/TimeSchedule/TimelineBar.tsx

export const TimelineBar = ({
  item, renderTooltip, selectedTimezone, showDagLabel, // ...
}: TimelineBarProps) => {
  // ... 접근성 라벨에 사용할 번역과 실행 시간 포맷 함수를 가져옵니다.
  const durationLabel = renderDuration(getTimelineDurationSeconds(item.duration_ms));

  return (
    <Tooltip content={renderTooltip(item)}>
      <Link asChild colorPalette={item.state} /* ... 접근성 라벨과 위치/모양 속성 */>
        <ReactRouterLink to={getTimelineItemDestination(item, selectedTimezone)}>
          {showDagLabel ? (
            <Text /* ... */>
              <StateIcon state={item.state} /* ... 상태 아이콘 */ />
              {/* Week view에는 Dag ID를 표시합니다. */}
              {item.dag_display_name}
            </Text>
          ) : (
            <Box /* ... */>
              <StateIcon state={item.state} /* ... 상태 아이콘 */ />
              {/* Day view에는 상태 아이콘 옆에 실행 시간을 표시합니다. */}
              {item.duration_ms > 0 ? (
                <Text /* ... */>{durationLabel}</Text>
              ) : null}
            </Box>
          )}
        </ReactRouterLink>
      </Link>
    </Tooltip>
  );
};
```

일정 막대 위에 마우스를 올리면 자세한 정보를 `TimelineTooltip`에서 확인할 수 있습니다.
툴팁에는 Dag ID, 상태, 시작/종료 시각, Dag run 수, 실행 시간을 표시합니다.
시작과 종료는 화면에서 선택한 시간대의 `HH:mm` 형식으로 보여주고, 값이 비어 있으면 `—`로 표시합니다.

같은 집계 구간의 Dag run 2개가 막대 하나로 합쳐졌다면 툴팁의 `run_count`는 2입니다.
실행 시간은 집계된 막대의 시작부터 끝까지의 길이이며, `duration_ms`가 0보다 클 때만
밀리초를 초로 바꿔 공용 실행 시간 포맷 함수에 전달합니다.

```tsx
// src/pages/TimeSchedule/TimelineTooltip.tsx

const formatTime = (datetime: string | null, selectedTimezone: string) =>
  datetime === null ? "—" : formatDate(datetime, selectedTimezone, "HH:mm");

export const TimelineTooltip = ({ item, selectedTimezone }: TimelineTooltipProps) => {
  const { t: translate } = useTranslation();
  const { renderDuration } = useDurationFormat();
  const startTime = formatTime(item.start_date, selectedTimezone);

  return (
    <VStack /* ... 툴팁의 정렬 및 간격 */>
      {/* ... Dag ID와 상태를 표시합니다. */}
      <Text fontSize="xs">
        {startTime} – {formatTime(item.end_date, selectedTimezone)}
      </Text>
      <Text fontSize="xs">
        {item.run_count} {translate("dagRun", { count: item.run_count })}
      </Text>
      {/* 공용 실행 시간 포맷 함수에 넘기기 전에 밀리초를 초로 바꿉니다. */}
      {item.duration_ms > 0 ? <Text fontSize="xs">{renderDuration(item.duration_ms / 1000)}</Text> : null}
    </VStack>
  );
};
```

화면에서 일정 막대를 그리는 데 사용한 시작/종료 시각과 Dag run 수는 API 응답에 들어 있습니다.
이 값들이 어떤 요청을 거쳐 만들어지는지 이어서 살펴보겠습니다.

## 백엔드 구현

Time Schedule API는 요청 조건에 맞는 최근 Dag run을 고르고,
선택한 시간대와 집계 방식에 맞춰 일정 막대를 만듭니다.
집계 결과는 Dag 단위로 나눠 보내므로, 브라우저는 먼저 도착한 배치부터 화면에 표시할 수 있습니다.

### Time Schedule API

화면에서 `Limit 200`을 `Limit 600`으로 바꾸면,
브라우저는 `/ui/time-schedule`에 `limit=600`을 담아 다시 요청합니다.
`useTimeScheduleFilters`는 브라우저 주소의 Dag ID와 상태 같은 필터에
Dag run 조회 상한, 집계 방식, 시간대 등 화면 설정을 더해 요청에 사용할 쿼리 문자열 `streamQuery`를 만듭니다.

시간대를 UTC로 설정하고 기본 옵션인
`Day view`, `Average duration`, `Limit 200`을 사용하면 다음과 같은 요청을 보냅니다.

```http
GET /ui/time-schedule?aggregation_mode=mean&limit=200&show_scheduled_only=true&time_scale=60&timezone=UTC&view_mode=day
```

`useTimeScheduleData`의 `streamTimeSchedule()`이 이 쿼리 문자열을 URL에 붙여 `fetch`로 GET 요청을 보냅니다.
응답이 성공하면 `response.body.getReader()`로 본문을 읽을 준비를 합니다. 이 `reader`는 뒤에서 NDJSON 응답을 읽을 때 다시 나옵니다.

```typescript
// src/queries/useTimeScheduleData.ts

const streamTimeSchedule = async function* (streamQuery: string, signal: AbortSignal) {
  // 응답 본문을 스트림으로 읽기 위해 fetch를 사용합니다.
  const response = await fetch(`${OpenAPI.BASE}/ui/time-schedule?${streamQuery}`, { signal });

  if (!response.ok || !response.body) {
    throw new Error(`Time Schedule request failed with status ${response.status}`);
  }
  const reader = response.body.getReader();
  // ... reader에서 NDJSON을 읽어 JSON 줄 단위로 처리합니다.
};
```

이 요청이 서버에 도착하는 경로는 두 라우터의 접두사를 합쳐 만듭니다.
공용 UI 라우터의 `/ui` 아래에 Time Schedule의 `/time-schedule` 라우터가 연결되어
`GET /ui/time-schedule`이 됩니다. 공용 라우터에 지정된 `get_user`는 요청한 사용자를 확인합니다.

```python
# airflow/api_fastapi/core_api/routes/ui/__init__.py

ui_router = AirflowRouter(prefix="/ui", include_in_schema=False, dependencies=[Depends(get_user)])
# ... 다른 UI 라우터를 등록합니다.
ui_router.include_router(time_schedule_router)
```

Time Schedule 라우터에서는 `get_time_schedule_stream()`이 요청을 받습니다.
여기에서 Dag run을 읽을 권한을 확인하고, 요청의 `limit`이 1~5,000 범위인지 검사합니다.
확대/축소 단위와 시간대까지 확인하면, 그 값으로 어떤 Dag run을 조회할지 쿼리를 구성합니다.

```python
# airflow/api_fastapi/core_api/routes/ui/time_schedule.py

time_schedule_router = AirflowRouter(prefix="/time-schedule", tags=["Time Schedule"])
_DAG_BATCH_SIZE = 25
_SUPPORTED_TIME_SCALES = (1, 5, 10, 15, 20, 30, 40, 50, 60)

@time_schedule_router.get(
    "",
    response_class=StreamingResponse,
    response_model=TimeScheduleBatch,
    dependencies=[Depends(requires_access_dag(method="GET", access_entity=DagAccessEntity.RUN))],
    # ... OpenAPI 응답 명세의 미디어 타입과 설명을 지정합니다.
)
def get_time_schedule_stream(
    limit: Annotated[int, Query(ge=1, le=5000)] = 200,
    time_scale: Annotated[int, Query(...)] = 60,
    # ... Dag 및 Dag run 필터, 화면 설정, 읽기 권한 의존성
) -> StreamingResponse:
    if time_scale not in _SUPPORTED_TIME_SCALES:
        raise HTTPException(
            status.HTTP_422_UNPROCESSABLE_CONTENT,
            f"Unsupported time scale: {time_scale}",
        )
    # ... 시간대 검증과 조회 쿼리 구성은 다음 발췌에서 이어집니다.
```

조회 쿼리는 두 단계로 만듭니다.

1. `_build_selected_dags_query()`는 `DagModel`에 Dag ID, Tag, Team 등의 조건을 적용합니다.
  FastAPI가 `ReadableDagsFilterDep`를 통해 전달한 `readable_dags_filter`도 여기에 적용하므로
  현재 사용자가 읽을 수 있는 Dag만 남습니다.
  Scheduled Dags only가 켜져 있으면 주기 스케줄이 있는 Dag로 범위를 좁힙니다.

```python
# airflow/api_fastapi/core_api/routes/ui/time_schedule.py

def _build_selected_dags_query(
    # ... Dag ID, 태그, 팀, 스케줄, 일시정지 및 읽기 권한 필터
) -> Select[tuple[DagModel]]:
    query = select(DagModel).where(DagModel.is_stale == false())
    query = apply_filters_to_select(
        statement=query,
        filters=[dag_id_pattern, tags, teams, timetable_type, readable_dags_filter, paused],
    )
    if show_scheduled_only:
        # Dag에 주기 스케줄이 있는지 확인합니다.
        query = query.where(DagModel.timetable_periodic.is_(True))
    return query
```

2. `_build_selected_runs_query()`는 앞에서 만든 Dag 쿼리를 받아, 그 Dag ID에 속한 Dag run에 상태,
  실행 유형, 실행 날짜 등의 조건을 적용합니다. 시작 시각이 없으면 `run_after`를 사용해
  최신순으로 정렬한 뒤 `limit`을 적용합니다.

```python
# airflow/api_fastapi/core_api/routes/ui/time_schedule.py

def _build_selected_runs_query(
    # ... 앞에서 만든 Dag 쿼리, Dag run 필터와 limit
) -> Select[tuple[int, str]]:
    query = select(DagRun.id, DagRun.dag_id).where(
        DagRun.dag_id.in_(dag_ids_query.with_only_columns(DagModel.dag_id))
    )
    query = apply_filters_to_select(
        statement=query,
        filters=[run_after, start_date_range, duration_range, run_type, state],
    )
    # 시작 시각이 없는 Dag run은 run_after를 기준으로 최신순에 포함합니다.
    return query.order_by(func.coalesce(DagRun.start_date, DagRun.run_after).desc()).limit(limit)
```

`get_time_schedule_stream()`은 `_build_selected_runs_query()`의 반환값을
`selected_runs_query`에 담습니다. 이 쿼리는 같은 라우트 함수 안의 `_generate()`에서 실행합니다.
`Limit 200`이면 전체 결과에서 최신 Dag run을 최대 200개 선택합니다. 이 쿼리로 가져오는 값은
행을 다시 조회할 때 쓸 DB 기본 키인 `DagRun.id`와 배치를 만드는 데 쓸 `DagRun.dag_id`입니다.

`_generate()`는 이 기본 키를 Dag ID별로 모으고, 한 배치에 **서로 다른 Dag 최대 25개**를 담습니다.
선택한 Dag run 200개가 Dag 30개에 걸쳐 있다면 첫 배치는 Dag 25개의 Dag run을,
두 번째 배치는 나머지 Dag 5개의 Dag run을 처리합니다.
이렇게 하면 같은 Dag의 선택된 Dag run을 한 배치에서 집계할 수 있습니다.

각 배치에서는 기본 키로 실제 행을 조회한 뒤 DB 세션을 닫습니다. 그다음 집계 결과를 JSON 한 줄로 보내므로
브라우저가 응답을 읽는 동안 DB 연결을 유지할 필요가 없습니다.

```python
# airflow/api_fastapi/core_api/routes/ui/time_schedule.py

def get_time_schedule_stream(
    # ... 요청 파라미터와 필터 의존성
) -> StreamingResponse:
    # ... 시간대를 검증하고 dag_ids_query를 구성합니다.
    selected_runs_query = _build_selected_runs_query(
        dag_ids_query=dag_ids_query,
        limit=limit,
        # ... 상태, 실행 유형, 실행 날짜 등 나머지 필터
    )

    def _generate() -> Generator[str, None, None]:
        # LIMIT이 적용된 DB 기본 키 목록을 먼저 한 번 조회합니다.
        with create_session(scoped=False) as session:
            selected_runs = session.execute(selected_runs_query).all()

        run_ids_by_dag: dict[str, list[int]] = {}
        for run_id, dag_id in selected_runs:
            run_ids_by_dag.setdefault(dag_id, []).append(run_id)
        dag_ids_with_runs = sorted(run_ids_by_dag)

        for dag_id_batch in chunks(dag_ids_with_runs, _DAG_BATCH_SIZE):
            run_id_batch = [run_id for dag_id in dag_id_batch for run_id in run_ids_by_dag[dag_id]]
            with create_session(scoped=False) as session:
                # ... run_id_batch에 해당하는 DagRun과 DagModel을 함께 조회합니다.
                rows = session.execute(...).all()

            # DB 세션을 닫은 뒤 집계 결과를 NDJSON 한 줄로 보냅니다.
            batch_items = aggregate_time_schedule_items(...)  # ... 변환된 항목과 집계 설정
            yield TimeScheduleBatch(dag_run_count=len(rows), items=batch_items).model_dump_json() + "\n"

    return StreamingResponse(content=_generate(), media_type="application/x-ndjson")
```

배치에 들어갈 행을 읽을 때는 `DagModel`을 함께 조회해 주기 스케줄 여부 등 필요한 정보도 가져옵니다.
`_build_run_item()`은 이렇게 읽은 Dag run을 집계 함수가 받는 형태로 변환합니다.
시작 시각이 없으면 `run_after`를 사용하고, 종료 시각이 없으면 시작 시각에 저장된 실행 시간을 더합니다.
막대의 상세 링크에 들어가는 Dag run ID는 모델의 `DagRun.run_id`에서 가져옵니다.

```python
# airflow/api_fastapi/core_api/routes/ui/time_schedule.py

def _build_run_item(dag_run: DagRun, *, dag_display_name: str, is_time_scheduled: bool) -> TimeScheduleItem:
    start_date = dag_run.start_date or dag_run.run_after
    duration_ms = (dag_run.duration or 0) * 1000
    end_date = dag_run.end_date or start_date + timedelta(milliseconds=duration_ms)
    return TimeScheduleItem(
        start_date=start_date,
        end_date=end_date,
        duration_ms=duration_ms,
        # ... Dag ID, Dag run ID, 상태와 run_after 범위를 담습니다.
    )
```

초기 버전에는 실행 이력이 없는 Dag의 예정 막대도 있었습니다. 현재는 조건에 맞는 Dag run으로 배치를 만들기 때문에
선택된 Dag run이 하나도 없으면 NDJSON 응답 본문도 비어 있습니다.

### Dag run의 시간대별 집계

`_generate()`에서 변환한 항목을 `aggregate_time_schedule_items()`에 넘기면, 이 함수가 어떤 Dag run을
하나의 일정 막대로 묶을지 정합니다. 먼저 선택한 시간대에서 시작 시각이 자정으로부터 몇 분 지났는지 구하고,
현재 확대/축소 단위에 맞춰 내림합니다. 60분 단위라면 10:05와 10:40이 모두 10:00~11:00 구간에 들어갑니다.

```python
# airflow/api_fastapi/core_api/services/ui/time_schedule.py

def aggregate_time_schedule_items(
    *, items: list[TimeScheduleItem], time_scale: int, timezone: str, view_mode: ViewMode, # ...
) -> list[TimeScheduleItem]:
    groups: dict[tuple[str, int | None, int, object], list[TimeScheduleItem]] = defaultdict(list)

    for item in items:
        if item.start_date is None:
            continue
        local_start = pendulum.instance(item.start_date).in_timezone(timezone)
        minute = local_start.hour * 60 + local_start.minute
        bucket_minute = minute // time_scale * time_scale

        # Week view에서는 일요일을 0으로 두고 요일을 집계 키에 추가합니다.
        weekday = (local_start.day_of_week + 1) % 7 if view_mode == "week" else None
        groups[(item.dag_id, weekday, bucket_minute, item.state)].append(item)

    # ... 각 그룹의 시작과 종료를 계산하고 집계된 일정 막대를 반환합니다.
```

Dag ID와 상태, 시작 시간 구간이 같으면 Day view에서는 월요일과 화요일의 Dag run도 하나로 묶입니다.
Week view는 집계 키에 요일을 추가하므로 이 두 Dag run이 각각 다른 막대로 나옵니다.

이렇게 그룹을 정하고 나면, 다음은 막대의 시작과 끝을 정할 차례입니다. 날짜가 다른 Dag run의 시각을
비교할 수 있도록, 각 Dag run의 시작과 종료가 해당 날짜의 현지 자정에서 얼마나 떨어져 있는지 계산합니다.
그 값을 아래 코드에서 집계 방식에 따라 평균을 내거나, 범위를 구하거나, 가장 짧은 Dag run에서 가져옵니다.

```python
# airflow/api_fastapi/core_api/services/ui/time_schedule.py

def aggregate_time_schedule_items(
    *, aggregation_mode: AggregationMode, timezone: str,
    # ... 나머지 파라미터
) -> list[TimeScheduleItem]:
    # ... Dag ID, 요일, 집계 구간, 상태에 따라 groups를 구성합니다.
    for (_, weekday, bucket_minute, _), group in groups.items():
        # ... 집계 구간과 대표 항목의 현지 자정을 구합니다.
        timed_items: list[tuple[TimeScheduleItem, float, float]] = []
        for item in group:
            if item.start_date is None:
                continue
            item_day_start = _get_local_day_start(item.start_date, timezone)
            start_offset = _get_local_offset(item.start_date, day_start=item_day_start, timezone=timezone)
            end_offset = _get_local_offset(
                item.end_date or item.start_date, day_start=item_day_start, timezone=timezone,
            )
            timed_items.append((item, start_offset, end_offset))

        if aggregation_mode == "max":
            start_offset = min(value[1] for value in timed_items)
            end_offset = max(value[2] for value in timed_items)
        elif aggregation_mode == "min":
            shortest = min(timed_items, key=lambda value: value[0].duration_ms)
            start_offset, end_offset = shortest[1], shortest[2]
        else:
            start_offset = sum(value[1] for value in timed_items) / len(timed_items)
            end_offset = sum(value[2] for value in timed_items) / len(timed_items)
        # ... 시간 차이를 datetime으로 바꿔 집계 결과를 만듭니다.
    # ... 집계된 일정 막대 목록을 반환합니다.
```

같은 집계 구간에 10:05\~10:25와 10:40\~10:50에 각각 실행된 Dag run이 있다면,
집계 방식에 따라 다음과 같은 일정 막대가 만들어집니다.

| 집계 방식 | 일정 막대 | 실행 시간 |
| --- | --- | --- |
| Average duration | 10:22:30~10:37:30 | 15분 |
| Full time range | 10:05~10:50 | 45분 |
| Shortest run | 10:40~10:50 | 10분 |

세 방식 모두 같은 두 Dag run을 집계합니다. Full time range는 가장 이른 시작부터 가장 늦은 종료까지를 사용하므로,
두 Dag run 사이에 실행이 없었던 시간도 막대에 포함됩니다. Shortest run은 10분 걸린 두 번째 Dag run의 구간을 쓰지만,
그룹에는 두 Dag run이 모두 들어 있으므로 `run_count`는 2입니다.

마지막으로 그룹의 첫 번째 Dag run이 시작한 날의 현지 자정에 계산한 값을 더해
막대의 `start_date`와 `end_date`를 만듭니다. 막대를 클릭해 Runs 목록을 열 때 쓸
`run_after` 범위와 집계 구간도 함께 저장합니다.

```python
# airflow/api_fastapi/core_api/services/ui/time_schedule.py

def aggregate_time_schedule_items(
    # ... 앞 발췌와 같은 파라미터
) -> list[TimeScheduleItem]:
    # ... groups를 만들고 집계 결과를 담을 목록을 초기화합니다.
    for (_, weekday, bucket_minute, _), group in groups.items():
        # ... 대표 항목과 기준 날짜를 구하고 집계 방식에 따라 시간 차이를 계산합니다.
        aggregated_start = day_start + timedelta(milliseconds=start_offset)
        aggregated_end = day_start + timedelta(milliseconds=end_offset)
        aggregated_items.append(
            representative.model_copy(
                update={
                    "duration_ms": (aggregated_end - aggregated_start).total_seconds() * 1000,
                    "end_date": aggregated_end,
                    "run_count": len(group),
                    "run_after_min": min(item.run_after_min for item in group),
                    "run_after_max": max(item.run_after_max for item in group),
                    "start_date": aggregated_start,
                    # 아래 값은 일정 막대를 클릭했을 때 Runs 목록의 조회 조건으로 사용합니다.
                    "start_time_gte": f"{bucket_minute // 60:02d}:{bucket_minute % 60:02d}",
                    "start_time_lt": f"{bucket_end_minute // 60:02d}:{bucket_end_minute % 60:02d}",
                    "start_weekday": weekday,
                }
            )
        )

    return aggregated_items
```

### NDJSON 응답과 일정 막대

집계 함수가 일정 막대 목록을 반환하면, `_generate()`는 그 목록과 이번 배치에서 조회한 Dag run 수를
`TimeScheduleBatch`에 담습니다. 이 객체 하나가 앞에서 본 NDJSON 응답의 한 줄이 됩니다.

```python
# airflow/api_fastapi/core_api/datamodels/ui/time_schedule.py

class TimeScheduleItem(BaseModel):
    dag_id: str
    dag_run_id: str
    duration_ms: float
    # ... 시작/종료 시각, 상태, 원본 run_after 범위, 집계 구간
    run_count: int  # 막대 하나에 집계된 Dag run 수


class TimeScheduleBatch(BaseModel):
    dag_run_count: int  # 배치에서 조회한 Dag run 수
    items: list[TimeScheduleItem]
```

앞의 두 Dag run에 Average duration을 적용하면 아래와 같은 응답을 받습니다.
배치에서 조회한 `dag_run_count`는 2이고, 집계한 일정 막대를 담는 `items`에는 `run_count`가 2인 항목이 하나 들어 있습니다.
보기 편하도록 예시에 줄바꿈을 넣었지만, 실제 응답에서는 JSON 객체 하나가 한 줄에 들어갑니다.

```jsonc
// airflow/api_fastapi/core_api/datamodels/ui/time_schedule.py 응답 예시

{
  "dag_run_count": 2,
  "items": [
    {
      "dag_id": "example_sync",
      "dag_run_id": "scheduled__2026-11-24T10:00:00+00:00",
      "dag_display_name": "Example Sync",
      "is_time_scheduled": true,
      "state": "success",
      "run_count": 2,
      "start_date": "2026-11-24T10:22:30Z",
      "end_date": "2026-11-24T10:37:30Z",
      "duration_ms": 900000,
      "run_after_min": "2026-11-23T10:00:00Z",
      "run_after_max": "2026-11-24T10:00:00Z",
      "start_time_gte": "10:00",
      "start_time_lt": "11:00",
      "start_weekday": null
    }
  ]
}
```

이제 처음 요청을 보낼 때 준비했던 `streamTimeSchedule()`의 `reader`로 돌아가겠습니다.
네트워크에서 한 번 읽은 청크에는 JSON 줄 여러 개가 들어올 수도 있고, 한 줄의 일부만 들어올 수도 있습니다.
`TextDecoder`를 스트리밍 모드로 사용해 한글처럼 여러 바이트로 된 문자가 중간에서 끊기는 경우를 처리합니다.
완성된 줄은 파싱하고, 남은 조각은 `buffer`에 넣어 다음 청크에 이어 붙입니다.

```typescript
// src/queries/useTimeScheduleData.ts

const streamTimeSchedule = async function* (streamQuery: string, signal: AbortSignal) {
  // ... 위에서 본 fetch 호출과 reader 생성 후, UTF-8 디코더와 취소 리스너를 준비합니다.
  let buffer = "";

  try {
    while (!signal.aborted) {
      const { done, value } = await reader.read();

      signal.throwIfAborted();
      buffer += done ? decoder.decode() : decoder.decode(value, { stream: true });
      const lines = buffer.split("\n");

      buffer = lines.pop() ?? "";
      // 스트림이 끝나면 마지막 줄에 줄바꿈이 없어도 처리합니다.
      if (done && buffer.trim()) {
        lines.push(buffer);
      }
      yield* lines.filter((line) => line.trim()).map((line) => JSON.parse(line) as TimeScheduleBatch);
      if (done) {
        break;
      }
    }
  } finally {
    // ... 취소 리스너를 제거하고 reader를 정리합니다.
  }
};
```

`streamTimeSchedule()`이 JSON 한 줄에서 만든 배치는 React Query의 `streamedQuery`로 전달됩니다.
새 쿼리의 첫 조회에서는 배치가 도착하는 대로 막대를 그릴 수 있습니다. 같은 쿼리를 자동 갱신할 때는
`refetchMode: "replace"`를 사용해 새 스트림을 끝까지 읽은 뒤 기존 결과를 교체합니다.

`useTimeScheduleData`는 받은 배치의 `dag_run_count`를 더하고 각 배치의 `items`를 하나의 배열로 합칩니다.

```typescript
// src/queries/useTimeScheduleData.ts

export const useTimeScheduleData = (streamQuery: string) => {
  // ... 설정에서 자동 갱신 주기를 가져옵니다.
  const nonZoomQuery = new URLSearchParams(streamQuery);
  nonZoomQuery.delete("time_scale");
  const nonZoomStreamQuery = nonZoomQuery.toString();

  const query = useQuery({
    // 확대/축소 단위만 바뀌었으면 새 결과가 올 때까지 직전 데이터를 사용합니다.
    placeholderData: (previousData, previousQuery) =>
      previousQuery?.queryKey[1] === nonZoomStreamQuery ? previousData : undefined,
    queryFn: streamedQuery<TimeScheduleBatch>({
      refetchMode: "replace",
      streamFn: ({ signal }) => streamTimeSchedule(streamQuery, signal),
    }),
    queryKey: ["time-schedule", nonZoomStreamQuery, streamQuery],
    // ... 자동 갱신 주기와 재시도 설정
  });

  return {
    dagRunCount: query.data?.reduce((count, batch) => count + batch.dag_run_count, 0) ?? 0,
    // ... 쿼리 오류와 로딩 상태
    timelineItems: query.data?.flatMap((batch) => batch.items) ?? [],
  };
};
```

`TimeSchedule`은 합산한 `dagRunCount`를 차트 상단에 표시하고,
합쳐진 `timelineItems`를 앞에서 설명한 Day view 또는 Week view에 연결합니다.
API 요청이나 JSON 파싱에 실패하면 쿼리의 `error`가 `ErrorAlert`에 전달됩니다.

```mermaid
%% src/queries/useTimeScheduleData.ts → src/pages/TimeSchedule/TimeSchedule.tsx
flowchart TD
    Stream["NDJSON 한 줄"] --> Cache["React Query에 배치 추가"]
    Cache --> Count["dag_run_count 합산 → 상단 Dag run 수"]
    Cache --> Items["items 연결 → 일정 막대 목록"]
    Items --> Day["Day view · Dag ID별 행"]
    Items --> Week["Week view · 요일별 열"]
```

## 화면 조작과 API 연동

앞에서는 API 응답이 일정 막대로 표시되는 과정을 살펴봤습니다.
시간축을 확대하면 더 좁은 구간으로 다시 집계하고, 일정 막대를 클릭하면 해당 Dag run의 상세나 Runs 목록을 엽니다.

### 확대/축소와 집계 구간 갱신

Day view의 60분 눈금에서는 같은 Dag에서 10:05와 10:40에 시작해 성공한 Dag run 두 개가 하나의 일정 막대로 묶일 수 있습니다.
30분 눈금으로 확대하면 두 Dag run은 서로 다른 집계 구간에 들어갑니다.
눈금을 바꾸는 일과 서버에서 새 집계 결과를 받는 일은 서로 다른 시점에 일어납니다.

먼저 `useTimelineZoom`이 화면의 눈금과 차트 크기를 바꿉니다. 확대하기 전에 기준 위치가 전체 시간축에서
어느 지점에 있는지 비율로 저장해 두면, 크기가 바뀐 뒤에도 보고 있던 시각이 같은 위치에 오도록 스크롤을 맞출 수 있습니다.
Day view에서는 가로축을, Week view에서는 세로축을 기준으로 이 비율을 계산합니다.

```typescript
// src/pages/TimeSchedule/useTimelineZoom.ts

const zoomTimeline = ({
  chartBodyRef, viewMode, nextScale, pendingZoomAnchorRef, timeScaleRef, setTimeScale,
  // ... 포인터 좌표와 마지막 위치
}: ZoomTimelineParams) => {
  const viewport = chartBodyRef.current;
  // ... 뷰포트가 없으면 눈금만 바꾸고 종료합니다.

  const axis = viewMode === "week" ? "vertical" : "horizontal";
  // ... 포인터 위치 또는 뷰포트의 중앙을 기준으로 offset을 구합니다.
  const scrollPosition = axis === "horizontal" ? viewport.scrollLeft : viewport.scrollTop;
  const contentSize = Math.max(1, axis === "horizontal" ? viewport.scrollWidth : viewport.scrollHeight);

  pendingZoomAnchorRef.current = {
    axis,
    offset,
    ratio: (scrollPosition + offset) / contentSize,
  };
  timeScaleRef.current = nextScale;
  setTimeScale(nextScale); // 화면 눈금과 차트 크기에 바로 반영합니다.
};
```

차트 크기가 바뀌면 `useLayoutEffect`가 저장한 비율을 새 크기에 적용해 스크롤 위치를 맞춥니다.
아래 코드는 Week view의 `scrollTop`을 보정하는 부분입니다. Day view에서는 `scrollLeft`를 보정하고
상단 시간 헤더의 스크롤 위치도 함께 맞춥니다.

```typescript
// src/pages/TimeSchedule/useTimelineZoom.ts

export const useTimelineZoom = (viewMode: ViewMode) => {
  // ... 눈금 상태와 차트 본문/헤더를 참조하는 ref를 준비합니다.

  useLayoutEffect(() => {
    const anchor = pendingZoomAnchorRef.current;
    const viewport = chartBodyRef.current;
    const header = viewMode === "week" ? weekHeaderRef.current : headerRowRef.current;

    if (!anchor || !viewport) {
      return;
    }

    if (anchor.axis === "vertical") {
      const maxScrollTop = Math.max(0, viewport.scrollHeight - viewport.clientHeight);

      // 새 차트에서 같은 지점이 보이도록 스크롤 위치를 계산합니다.
      viewport.scrollTop = Math.min(
        maxScrollTop,
        Math.max(0, anchor.ratio * viewport.scrollHeight - anchor.offset),
      );
    } else {
      // ... Day view의 가로 스크롤 및 헤더 위치 보정
    }
    pendingZoomAnchorRef.current = null;
  }, [timeScale, viewMode]);

  // ... 헤더 스크롤 동기화와 키보드/마우스 입력을 연결하고 화면에서 쓸 값을 반환합니다.
};
```

API 요청에 새 눈금을 반영하는 곳은 `useTimeScheduleFilters`입니다.
`useDebounce(timeScale, 200)`을 사용해 입력이 멈춘 뒤 200ms가 지나면 마지막 눈금을 `time_scale`로 보냅니다.
앞의 예에서 `time_scale=30`으로 요청하면 서버는 10:05와 10:40의 Dag run을 다른 구간으로 집계합니다.
그 응답이 도착하면 기존 막대 하나가 두 개로 바뀝니다.

### 일정 막대에서 Dag run 확인

처음에 `TimelineBar`의 링크를 만들 때 호출했던 함수가 `getTimelineItemDestination`입니다.
Dag run이 1개만 있으면 Dag ID와 Dag run ID가 들어간 상세 경로를 반환합니다.
여러 Dag run을 집계했다면 해당 Dag의 Runs 목록을 열고, 상태와 원본 `run_after` 범위를 필터로 적용합니다.
시간 구간이 있으면 UTC로 변환해 시작 시간 필터를 추가하고, Week view에서는 요일 조건도 적용합니다.

```typescript
// src/pages/TimeSchedule/timelineUtils.ts

export const getTimelineItemDestination = (item: TimeScheduleItem, selectedTimezone: string) => {
  const runsPath = `/dags/${encodeURIComponent(item.dag_id)}/runs`;

  if (item.run_count === 1) {
    return `${runsPath}/${encodeURIComponent(item.dag_run_id)}`;
  }

  const searchParams = new URLSearchParams({
    [SearchParamsKeys.RUN_AFTER_GTE]: item.run_after_min,
    [SearchParamsKeys.RUN_AFTER_LTE]: item.run_after_max,
    [SearchParamsKeys.STATE]: item.state,
  });

  if (item.start_time_gte !== null && item.start_time_gte !== undefined) {
    searchParams.set(
      SearchParamsKeys.START_TIME_GTE,
      getTimeFilterValue(item.start_time_gte, item.run_after_min, selectedTimezone),
    );
  }
  // ... start_time_lt도 같은 방식으로 변환합니다.
  if (item.start_weekday !== null && item.start_weekday !== undefined && item.start_date !== null) {
    searchParams.set(SearchParamsKeys.START_WEEKDAY, String(dayjs(item.start_date).utc().day()));
  }

  return `${runsPath}?${searchParams.toString()}`;
};
```

Runs 목록은 이 파라미터를 읽어 기존 Dag runs API를 호출합니다.
Time Schedule에서 집계된 구간을 링크로 표현하려면 날짜 범위 외에도
하루 중 몇 시에 시작했는지와 어떤 요일에 시작했는지를 전달할 수 있어야 해서,
public REST API에도 시작 시간과 요일 필터를 추가했습니다.

```tsx
// src/pages/DagRuns/DagRuns.tsx

export const DagRuns = () => {
  // ... 라우트에서 Dag ID를 읽습니다.
  const [searchParams] = useSearchParams();
  // ... 기존 필터와 목록의 페이지 크기 및 정렬 상태를 읽습니다.
  const { data, error, isLoading } = useDagRunServiceGetDagRuns(
    {
      // ... Dag ID, 상태, run_after 범위 등
      startTimeGte: searchParams.get(SearchParamsKeys.START_TIME_GTE) ?? undefined,
      startTimeLt: searchParams.get(SearchParamsKeys.START_TIME_LT) ?? undefined,
      startWeekday: searchParams.has(SearchParamsKeys.START_WEEKDAY)
        ? searchParams.getAll(SearchParamsKeys.START_WEEKDAY).map(Number)
        : undefined,
      // ... 나머지 목록 필터를 넘깁니다.
    },
    // ... 쿼리 옵션을 지정합니다.
  );
  // ... 응답의 Dag run으로 목록을 렌더링합니다.
};
```

```python
# airflow/api_fastapi/core_api/routes/public/dag_run.py

def get_dag_runs(
    start_time_range: Annotated[RangeFilter, Depends(time_range_filter_factory("start_time", DagRun))],
    start_weekday_filter: QueryDagRunStartWeekdayFilter,
    # ... 나머지 조회 조건과 세션 의존성
) -> DAGRunCollectionResponse:
    # ... Dag run 목록 쿼리를 준비합니다.
    filters: list[OrmClause] = [
        # ... 상태, 날짜 범위 등 기존 필터
        start_time_range,
        start_weekday_filter,
    ]
    # ... 페이지네이션에 맞춰 필터를 적용하고 목록 응답을 반환합니다.
```

예를 들어 한국 표준시에서 40분 눈금을 사용하면 08:40~09:20이 하나의 집계 구간입니다.
이를 UTC로 바꾸면 전날 23:40부터 당일 00:20까지가 됩니다.
이때 UTC 기준으로 23:40부터 자정 직전까지, 그리고 자정부터 00:20 직전까지 시작한 Dag run을 조회합니다.

```python
# airflow/api_fastapi/common/parameters/range.py

def time_range_filter_factory(filter_name: str, model: Base) -> Callable[..., RangeFilter]:
    timestamp = func.coalesce(getattr(model, "start_date"), getattr(model, "run_after"))

    def depends_time_range(
        start_time_gte: time | None = Query(None, alias=f"{filter_name}_gte"),
        start_time_lt: time | None = Query(None, alias=f"{filter_name}_lt"),
    ) -> RangeFilter:
        # ... 시작 시간의 하한과 상한을 UTC 분 단위로 바꾸고 같은 값을 거부합니다.
        minute = extract("hour", timestamp) * 60 + extract("minute", timestamp)
        if start_time_gte is not None and start_time_lt is not None and lower > upper:
            # UTC 자정을 지나는 구간을 하한부터 시작하는 분 범위로 바꿉니다.
            minute = (minute - lower + 24 * 60) % (24 * 60)
            upper = (upper - lower) % (24 * 60)
            lower = 0
        # ... 하한 이상, 상한 미만 조건으로 조회합니다.

    return depends_time_range
```

이렇게 하면 일정 막대에서 관심 있는 시간대의 Dag run을 Runs 목록에서 바로 살펴볼 수 있습니다.
목록은 전달받은 필터를 기준으로 다시 조회합니다. Time Schedule의 전체 Dag run 조회 상한이나
실행 시간 필터는 링크에 포함되지 않아, 목록의 Dag run 수가 막대의 `run_count`와 달라질 수 있습니다.

## 초기 설계와 리뷰 반영

처음 PR을 올렸을 때는 기존 목록 API로 필요한 데이터를 받아 브라우저에서 가공하면 될 거라고 생각했습니다.
첫 PR에는 Day view와 Week view의 화면을 올리고, 확대/축소와 일정 막대 링크가 동작하는 모습을 영상으로 보여줬습니다.
하지만 첫 리뷰에서는 Dag과 실행 이력이 훨씬 많은 환경에서도 같은 방식으로 화면을 열 수 있는지 살펴봐야 한다는 의견을 받았습니다.
기존 API를 재사용한다는 설명만으로는 화면을 여는 데 몇 번 요청해야 하고 어떤 데이터를 얼마나 읽는지 답할 수 없었습니다.

{{< columns >}}
{{< image
  src="https://dl.dropboxusercontent.com/scl/fi/8h37n30tkyjy2wx8nm1go/pr-71558-11-my-first-comment.webp?rlkey=rfofdxu7ohhky0kr0lqifw985&raw=1"
  alt="Add a Time Schedule tab for comparing Dag start times and durations across an Airflow environment."
  caption="첫 PR 내용" >}}
<--->
{{< image
  src="https://dl.dropboxusercontent.com/scl/fi/4ordueud2nvqg9mvuiee3/pr-71558-12-bbovenzi-second-comment.webp?rlkey=3qnkd1ruoj2i6fslmwsvbntrd&raw=1"
  alt="Very cool! I could see a world where we could even show arrows between runs that are connected via partition keys. Or highlighting when Max active dag runs is being hit."
  caption="bbovenzi님의 답변 및 개선 요청" >}}
{{< /columns >}}

사용성에 관한 의견도 있었습니다. 예를 들어 초기에는 일정 막대의 상태를 배경색으로만 표시했고,
집계 방식도 `Mean`, `Max`, `Min`이라고 적었습니다. 코드를 작성한 저는 세 옵션의 차이를 알고 있었지만,
화면에서 이 이름만 보면 어떤 값의 평균이나 최댓값을 보여주는지 알기 어려웠습니다.
이 의견을 반영해 상태 아이콘을 추가하고, 집계 옵션의 이름과 도움말에 막대의 시작과 끝을 어떻게 계산하는지 설명했습니다.

![Zoom controls](https://dl.dropboxusercontent.com/scl/fi/mdnqbeot9kundye7yl022/pr-71558-13-tooltip-zoom-controls.webp?rlkey=qp595uslm279mjdp2nlxrjxud&raw=1)
![Dag run limit](https://dl.dropboxusercontent.com/scl/fi/6nxsgahy5lwwmpviw3vss/pr-71558-14-tooltip-dag-run-limit.webp?rlkey=q8ifq9r7lhqcet6miukxi3yti&raw=1)
![Duration aggregation](https://dl.dropboxusercontent.com/scl/fi/h1u5ra6wpkez682mn2im1/pr-71558-15-tooltip-duration-aggregation.webp?rlkey=1wpsmtoelghjzivibo6z8r9fo&raw=1)

### Slack에서 구현 방향 확인하기

데이터 조회와 집계를 전용 API로 옮긴 뒤에도 설계에 관한 질문은 남았습니다.
후속 리뷰에서 [bbovenzi](https://github.com/bbovenzi)님은 실행 이력이 많은 환경에서 조회 범위를 어떻게 제한할지,
확대/축소 후 다시 요청하는 방식이나 자동 갱신, Day view의 가상화를 어떻게 처리할지 짚어 주셨습니다.
API와 화면 설계를 [Slack](https://apache-airflow-slack.herokuapp.com/)에서 이야기해도 좋다고 하셔서,
우선 수정할 수 있는 항목부터 작업하고 해당 리뷰 스레드에 변경한 코드를 발췌해 답변을 달았습니다.
판단이 필요한 항목은 따로 정리해 Slack DM으로 여쭤봤습니다.

{{< columns >}}
{{< image
  src="https://dl.dropboxusercontent.com/scl/fi/tqbr9xaaywzvs2m3mulf0/pr-71558-16-my-slack-dm.webp?rlkey=73p2maakmmlgoc382qib7xtsq&raw=1"
  alt="Hi bbovenzi. I'm minyeamer, the author of the Time Schedule PR (#71558)"
  caption="Slack DM으로 질문" >}}
<--->
{{< image
  src="https://dl.dropboxusercontent.com/scl/fi/oin71he9nhdozsbvm3lih/pr-71558-17-bbovenzi-slack-response.webp?rlkey=qnwea9lybs64d2hgrbv4b5sqf&raw=1"
  alt="Yes I don't think stats is right. Let's give it its own section with a Card component"
  caption="bbovenzi님의 Slack 답변" >}}
{{< /columns >}}

| Slack에서 물어본 것 | 논의 후 반영한 내용 |
| --- | --- |
| Time Schedule을 Dashboard의 `Stats` 안에 두는 게 적절한가? | `Stats` 옆에 Chakra UI의 Card를 별도로 두고, 카드 전체를 눌러 Time Schedule로 이동하도록 바꿨습니다. |
| 기본 조회 기간을 최근 7일로 제한하면 충분한가? | 하루에도 Dag run이 수천 개 쌓이는 환경이 있을 수 있다는 의견을 듣고, DB에서 Dag run 수에 직접 상한을 적용했습니다. 이렇게 고른 실행과 관련된 Dag만 읽으므로 표시할 Dag 수도 선택한 실행 수를 넘지 않습니다. |
| 확대/축소 재조회와 별도로 React Query와 `useAutoRefresh`를 사용해 자동 갱신해도 되는가? | 이 방향을 확인하고 Airflow의 자동 갱신 설정을 연결했습니다. 같은 쿼리를 갱신할 때는 스트림을 다 받은 뒤 이전 배치를 교체하도록 했습니다. |
| Day view의 행 가상화에 `@tanstack/react-virtual`을 써도 되는가? | 기존 Grid, Graph, 목록 화면을 참고하라는 답을 받아 Day view에 적용했습니다. 화면에 보이는 행과 그 주변의 Dag 라벨 및 일정 막대만 렌더링합니다. |
| 집계 막대에서 해당 구간의 Dag run을 볼 수 있도록 Runs 목록을 열면 되는가? | 해당 Dag의 Runs 목록으로 연결하고 상태와 `Run After` 범위, 시작 시간 구간을 전달했습니다. Week view에서는 시작 요일도 전달합니다. |

특히 최근 7일이라는 기본값은 Week view를 온전히 표시하기 위해 적절한 수치라 생각해 제안한 것이었습니다.
커미터가 하루에도 수천 건이 쌓일 수 있다고 짚어 주고 나니, **얼마나 최근의 데이터를 볼지**와
**한 번의 요청에서 얼마만큼 처리할지**를 구분해서 생각하게 됐습니다.
후자는 날짜 범위보다 Dag run 수로 표현하는 편이 확실했습니다.
앞에서 본 기본 200개와 최대 5,000개의 상한,
그리고 선택된 실행이 있는 Dag만 화면에 표시하는 구조가 이 논의에서 나왔습니다.

카드 배치는 `Stats` 옆에 따로 놓은 화면을 캡처해 Slack으로 보여드리고 방향을 확인했습니다.
반영을 마친 뒤에는 GitHub PR로 돌아와 다섯 개의 항목을 각각 관련 코드의 리뷰 스레드에 남겼습니다.
일정 막대에서 Runs 목록을 여는 기능은 기존 목록 API에 시작 시간과 요일 필터를 추가하는 변경도 포함했기 때문에,
이 부분은 Slack DM으로 다시 봐달라고 요청했습니다.

![Hi bbovenzi! For aggregated-bar navigation, date-range filters alone also include runs outside the recurring time bucket represented by the bar](https://dl.dropboxusercontent.com/scl/fi/1yvmzjmglzdqexfmt8v0c/pr-71558-18-my-slack-dm-second.webp?rlkey=ik86ebmtxymnw7uz49ctpy9tc&raw=1)

### 문서 업데이트

마지막으로, 제가 의도한 Time Schedule의 기능과 사용법을 안내하도록 문서를 일부 수정해야 했습니다.
`airflow-core/docs/ui.rst` 문서 파일 하단에 **Time Schedule Views** 문단을 추가하고
홈페이지에서 진입하는 방법부터 Day view와 Week view의 차이,
일정 막대의 표시와 클릭 동작, 확대/축소와 집계 방식 순으로 설명했습니다.
Time Schedule 화면 캡처도 라이트 모드와 다크 모드에 맞춰 추가했습니다.

![VSCode - Time Schedule Views](https://dl.dropboxusercontent.com/scl/fi/idgb49jf8xn55ns8k4lrx/pr-71558-19-time-schedule-views.webp?rlkey=t4midbk9x2qlvdq5w0cv1u7jy&raw=1)

{{< image
  src="https://dl.dropboxusercontent.com/scl/fi/qu46sg02kqvpphr7ngiit/pr-71558-20-ui-documentation.webp?rlkey=cwe8wg07xpp8zgh6lc513s3bi&raw=1"
  alt="Airflow Documentation - UI Overview"
  caption="Time Schedule Views 문단이 추가될 UI Overview 문서 (클릭 시 이동)"
  href="https://airflow.apache.org/docs/apache-airflow/stable/ui.html" >}}

## 배운 점

처음에는 새로운 Dag의 스케줄을 정할 때 기존 실행과 겹치는지 한눈에 볼 수 있으면 좋겠다고 생각했습니다.
리뷰를 받으며 그 화면을 열기까지 얼마나 많은 데이터를 읽는지, 좁은 시간대를 다시 볼 때 무엇을 요청하는지,
일정 막대에서 실제 Dag run까지 찾아갈 수 있는지도 기능의 일부라는 걸 배웠습니다.
제가 만든 데모에서는 잘 보였던 화면도 다른 운영 환경을 전제로 보면 설계에서 다시 답해야 할 질문이 생겼습니다.

리뷰에 대응할 때는 고칠 수 있는 부분을 먼저 반영하고,
판단이 필요한 부분에는 제가 생각한 안을 붙여 질문하는 방식이 도움이 됐습니다.
덕분에 최근 7일이라는 기본 조회 기간 제안이 왜 충분하지 않을 수 있는지 구체적으로 이야기할 수 있었습니다.
논의한 결과를 다시 PR의 코드 옆에 남기는 과정도 좋았습니다. 나중에 제가 변경 내용을 다시 읽을 때도
왜 시작 시간과 요일 필터까지 추가했는지, 왜 Dag run 수를 기준으로 조회 범위를 정했는지 되짚을 수 있었습니다.

저는 여전히 새로운 Dag을 만들 때 기존 작업과 실행이 덜 겹치는 시간을 찾습니다.
이번에는 그 일을 조금 편하게 만들고 싶다는 생각에서 출발해, 다른 환경의 사용자도 같은 화면을 쓸 수 있도록
조회 범위와 화면 동작, 문서까지 함께 고민해 볼 수 있었습니다.

최근 Airflow 3.4.0으로 업데이트하면서,
이전에 기여했던 마크다운 렌더링 개선이 실제 화면에 반영된 것을 확인했습니다.
이번에 제안한 Time Schedule PR은 3.5.0 마일스톤에 올라 있습니다.
이 기능도 정식 릴리스에 포함되어, 저처럼 새로운 Dag의 스케줄을 정할 때
기존 실행과 겹치는 시간대를 살펴보는 분들께 도움이 되면 좋겠습니다.
