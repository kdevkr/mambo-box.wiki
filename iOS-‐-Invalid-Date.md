<img width="329" height="232" alt="image" src="https://github.com/user-attachments/assets/0d1addb9-2ccd-469f-90cf-875f295552d0" />

<img width="409" height="145" alt="image" src="https://github.com/user-attachments/assets/a87092b7-6dc9-4978-a541-7796d2274a3d" />

날짜 문자열을 가지고 [Day.js](https://day.js.org/)에서 날짜 객체를 만들때 iOS 및 사파리 브라우저에서 Invalid Date 가 발생할 수 있음

- Day.js 1.11.0 + [CustomParseFormat](https://day.js.org/docs/en/plugin/custom-parse-format)
- Day.js 는 [ISO 8601 형태의 문자열](https://day.js.org/docs/en/parse/string)을 지원함
- 브라우저의 Date 객체를 이용함에 따라 사파리 브라우저에서 지원하지 않는 포맷이 아닐 수 있음
- YYYY.MM.DD 를 YYYY-MM-DD 로 변환하여 사용해야함