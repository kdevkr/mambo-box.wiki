#### 카드번호 보관

- BIN을 제외한 중간 번호를 마스킹하여 단순 확인용으로 보관
- BIN(Bank Identification Number)은 카드번호 앞 6~8자리

#### 카드번호로 유형을 확인하는 방법

- BIN의 첫번째 숫자는 MII(Major Industry Identifier)
- Amex(3), Visa(4), Mastercard(5), 국내전용(9)

#### [Algorithm to Identify and Validate a Credit Card Number](https://www.baeldung.com/java-validate-cc-number)

- Luhn algorithm : 신용카드 번호의 유효성을 검사하는 오류 검출 알고리즘
