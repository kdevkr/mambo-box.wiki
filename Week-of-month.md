#### Week of month and Day of week

https://kdbfaq.com/how-do-i-get-the-day-of-the-week/

- dow, 일요일(0) 부터
- isodow: 월요일(0)부터

[KDB+는 토요일부터 시작](https://code.kx.com/q/basics/cmdline/#-w-start-week)

#### KS X ISO8601

<img width="921" alt="image" src="https://github.com/user-attachments/assets/1d96537d-b458-4857-8bf2-67a76b2922bd">

> https://www.standard.go.kr/KSCI/standardIntro/getStandardSearchView.do?ksNo=KSXISO8601

#### KDB+

```q
weekOfMonth:{
  start:`date$`month$x;
  end:`date$.Q.addmonths[start;1] - 1D00:00;
  
  dates:start + til end - start;
  week:1!flip {`start_date`end_date!(`week$x;6 + `week$x)} dates;
  week:(0#week) upsert week;
  week}
weekOfMonth .z.d
```