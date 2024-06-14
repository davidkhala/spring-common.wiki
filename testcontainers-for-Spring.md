# spring-boot-testcontainers
`org.springframework.boot:spring-boot-testcontainers:latest.release`

provides [`@ServiceConnection`](https://docs.spring.io/spring-boot/reference/testing/testcontainers.html#testing.testcontainers.service-connections)
- `@ServiceConnection` requires a corresponding `org.springframework.boot:spring-boot-starter-data-*` driver or a customized implementation
- `@ServiceConnection` itself will not consume application.properties. Instead, it injects a Bean with type `*ConnectionDetails` into context by itself
- Limit: Containers of type `MariaDBContainer`, `MSSQLServerContainer`, `MySQLContainer`, `OracleContainer`, or `PostgreSQLContainer` only provide `R2dbcConnectionDetails`, instead of jdbc connection details


Tutorials
- https://www.baeldung.com/spring-boot-built-in-testcontainers#:~:text=The%20%40ServiceConncetion%20allows%20SpringBoot%E2%80%99s%20autoconfiguration%20to%20dynamically%20register,container%20class%2C%20or%20on%20the%20Docker%20image%20name.

# Limit
- 