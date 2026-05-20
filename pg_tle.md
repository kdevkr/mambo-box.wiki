> https://github.com/aws/pg_tle

- [Amazon RDS for PostgreSQL의 확장 버전](https://docs.aws.amazon.com/ko_kr/AmazonRDS/latest/PostgreSQLReleaseNotes/postgresql-extensions.html)
- [Aurora PostgreSQL용 TLE 확장 생성](https://docs.aws.amazon.com/ko_kr/AmazonRDS/latest/AuroraUserGuide/PostgreSQL_trusted_language_extension-creating-TLE-extensions.html)
- [Amazon Aurora 및 RDS용 Trusted Language Extensions for PostgreSQL 지원](https://aws.amazon.com/ko/blogs/korea/new-trusted-language-extensions-for-postgresql-on-amazon-aurora-and-amazon-rds/)
- [Amazon RDS for PostgreSQL에서 암호 정책을 생성하려면 어떻게 해야 합니까?](https://repost.aws/ko/knowledge-center/rds-postgresql-password-policy)

PostgreSQL 에서 제공하는 TLE 를 사용하여 확장을 설치하는 `pg_tle` 를 지원

- `timescaledb` 확장 설치는 불가능
- [`pgmq`](https://github.com/pgmq/pgmq) 확장 설치 가능 (`pgtle.install_extension()` 함수로 [`pgmq.sql`](https://github.com/pgmq/pgmq/blob/main/pgmq-extension/sql/pgmq.sql) 호출)

```sql
SHOW rds.extensions;
SELECT * FROM pg_available_extensions;
SELECT * FROM pgtle.available_extensions();

CREATE EXTENSION pgtle;
[0A000] ERROR: extension "pgtle" is not available
  Detail: Could not open extension control file "/rdsdbbin_1/aurora-16.11.16.11.2.1042.0/share/postgresql/extension/pgtle.control": No such file or directory.
  Hint: The extension must first be installed on the system where PostgreSQL is running.
```
- `shared_preload_libraries` 파라미터에 `pgtle` 추가 필요
- AWS Aurora DB 재시작 후 `rds_superuser` 권한을 가진 관리자 계정(postgres)으로 확장을 생성

<img width="1248" height="354" alt="image" src="https://github.com/user-attachments/assets/2429cf9e-9163-48d8-a80c-0db7ac2c66a0" />
