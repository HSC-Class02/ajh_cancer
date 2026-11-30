# 2023년 암종별 발생 현황

출처: [국가암정보센터 — 암종별 발생 현황](https://www.cancer.go.kr/lay1/S1T639C641/contents.do)

`data/cancer_incidence_2023.csv`는 원문 표 2개를 통합한 UTF-8 CSV입니다. 남녀 전체·남자·여자별 주요 암 상위 10개와 집계 2개씩, 총 36행입니다.

- `year`, `sex`: 기준연도와 성별 구분
- `rank`, `cancer_type`, `rank_2022_reported`: 2023년 순위, 암종 또는 집계명, 원문 괄호에 명시된 2022년 순위. 집계 순위와 원문에 표시되지 않은 전년 순위는 공란입니다.
- `cases`, `share_pct`: 발생자 수(명), 분율(%)
- `crude_rate_per_100k`, `age_standardized_rate_per_100k`: 조발생률과 연령표준화발생률(인구 10만 명당). 표준인구는 2020년 우리나라 주민등록연앙인구입니다.

집계 행과 개별 암종 행은 서로 중복되므로 합산하지 않습니다.
