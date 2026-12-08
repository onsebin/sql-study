# sql-study
sql 학습기록 &amp; 오답노트
# SQL Study Log

목표: 2027년 하반기 데이터 직군 이직 / 매주 SQL 문제 풀이 기록

## 오답노트
| 날짜 | 문제 | 틀린 이유 | 다시 볼 포인트 |
|---|---|---|---|
| 2026-12-01 | 프로그래머스 - (평균값구하기) | 잘 몰랐음| SELECT ROUND(AVG(DAILY_FEE)) AS AVERAGE_FEE FROM CAR WHERE CAR_TYPE='SUV' |
| 2026-12-07 | 프로그래머스 - (오름차순/내림차순) | 잘 몰랐음| SELECT FLAVOR FROM FIRST_HALF ORDER BY TOTAL_ORDER DESC, SHIPMENT_ID ASC; |
| 2026-12-07 | 프로그래머스 - (조인=이너조인) | 잘 몰랐음| SELECT H.FLAVOR FROM FIRST_HALF H JOIN ICECREAM_INFO I ON H.FLAVOR=I.FLAVOR WHERE TOTAL_ORDER>3000 AND INGREDIENT_TYPE='fruit_based' ORDER BY TOTAL_ORDER DESC; |
| 2026-12-07 | 프로그래머스 - (GROUP BY 사용) | 날짜 형식/대소문자 구별이 중요/이 부분 잘 기억하기| SELECT BOOK_ID, DATE_FORMAT(PUBLISHED_DATE, '%Y-%m-%d') AS PUBLISHED_DATE FROM BOOK WHERE CATEGORY='인문' AND PUBLISHED_DATE>='2021-01-01' AND PUBLISHED_DATE<'2022-01-01' ORDER BY PUBLISHED_DATE ; |
| 2026-12-08 | 프로그래머스 - (NULL값 대체하기) | 모든 DBMS에서 모두 사용-COALESCE, MYSQL-IFNULL(컬럼, '대체값') , 문자는 '', 숫자는 없이 그냥| SELECT PT_NAME, PT_NO, GEND_CD, AGE, COALESCE(TLNO, 'NONE' AS TLNO FROM PATIENT WHERE AGE<=12 AND GEND_CD='W' ORDER BY AGE DESC, PT_NAME ; |
