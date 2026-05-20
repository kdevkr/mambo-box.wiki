> https://github.com/aws/pg_tle

- [Aurora PostgreSQL용 TLE 확장 생성](https://docs.aws.amazon.com/ko_kr/AmazonRDS/latest/AuroraUserGuide/PostgreSQL_trusted_language_extension-creating-TLE-extensions.html)
- [Amazon Aurora 및 RDS용 Trusted Language Extensions for PostgreSQL 지원](https://aws.amazon.com/ko/blogs/korea/new-trusted-language-extensions-for-postgresql-on-amazon-aurora-and-amazon-rds/)
- [Amazon RDS for PostgreSQL에서 암호 정책을 생성하려면 어떻게 해야 합니까?](https://repost.aws/ko/knowledge-center/rds-postgresql-password-policy)

PostgreSQL 에서 제공하는 TLE 를 사용하여 확장을 설치하는 `pg_tle` 를 지원

- `timescaledb` 확장 설치는 불가능
- [`pgmq`](https://github.com/pgmq/pgmq) 확장 설치 가능 (`pgtle.install_extension()` 함수로 [`pgmq.sql`](https://github.com/pgmq/pgmq/blob/main/pgmq-extension/sql/pgmq.sql) 호출)
