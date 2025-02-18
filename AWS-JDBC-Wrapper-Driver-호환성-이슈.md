```groovy
implementation 'org.postgresql:postgresql:42.6.0' // 기본값
implementation 'software.amazon.jdbc:aws-advanced-jdbc-wrapper:2.5.2' // IAM 기반 인증
```

- IAM 역할 기반 인증을 위해 [Amazon Web Services (AWS) JDBC Driver](https://github.com/aws/aws-advanced-jdbc-wrapper)로 변경
- [PostgreSQL JDBC Driver](https://jdbc.postgresql.org/) 기반 RowMapper의 PgArray 관련 코드 호환성 이슈 발생
- PgResultSet -> ResultSetWrapper, PgArray -> ArrayWrapper 로 감싸진 형태로 변경
- ArrayWrapper 결과가 "[]" 가 되는 경우 No results were returned by the query. 예외가 발생함