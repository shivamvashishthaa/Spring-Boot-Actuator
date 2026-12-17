# Spring Boot Actuator – Complete Configuration Guide

## 1. Actuator kya hai?

Spring Boot Actuator ek production-ready module hai jo Spring Boot application ko monitor aur manage karne ke liye endpoints provide karta hai.

Actuator ke through hum:

- Application health check kar sakte hain.
- JVM memory aur CPU-related metrics dekh sakte hain.
- HTTP requests monitor kar sakte hain.
- Application ke beans aur configurations inspect kar sakte hain.
- Runtime logging levels change kar sakte hain.
- Prometheus ke liye metrics expose kar sakte hain.
- Application ke environment aur configuration properties inspect kar sakte hain.
- Application startup aur shutdown information inspect kar sakte hain.

## 2. Actuator Dependency Setup

Maven project ke `pom.xml` mein dependency add karo.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

**Explanation:**

- `spring-boot-starter-actuator`: Actuator ke endpoints aur auto-configuration provide karta hai.
- Spring Boot dependency management automatically compatible version select karta hai.
- Is dependency ko add karne ke baad application mein Actuator auto-configuration activate ho jati hai.

Gradle:

```groovy
implementation 'org.springframework.boot:spring-boot-starter-actuator'
```

## 3. Basic Actuator Configuration

File: `src/main/resources/application.yml`

```yaml
management:
  endpoints:
    web:
      exposure:
        include:
          - health
          - info
```

**Explanation:**

| Configuration | Purpose |
|---|---|
| `management` | Management-related configuration ka root |
| `endpoints` | Actuator endpoints ki configuration |
| `web` | HTTP ke through endpoints expose karna |
| `exposure` | Kaunse endpoints HTTP par available honge |
| `include` | Expose hone wale endpoints ki list |

Application run karne ke baad:

```text
http://localhost:8080/actuator/health
http://localhost:8080/actuator/info
```

Important: Endpoint ka available hona aur HTTP par expose hona alag concepts hain. Endpoint access allowed hona aur endpoint exposed hona, dono conditions satisfy honi chahiye.

## 4. Actuator Endpoint Exposure Configuration

### 4.1 Include All Endpoints

```yaml
management:
  endpoints:
    web:
      exposure:
        include: "*"
```

**Explanation:**

- `include: "*"` ka matlab sabhi available web endpoints expose karna.
- YAML mein `*` ko quotes mein rakhna zaroori hai.
- Development environment mein debugging ke liye useful hai.
- Production mein bina security ke use nahi karna chahiye.

### 4.2 Selected Endpoints Expose Karna

```yaml
management:
  endpoints:
    web:
      exposure:
        include:
          - health
          - info
          - metrics
          - prometheus
          - loggers
```

**Explanation:**

Sirf required endpoints expose honge. Observability lab ke liye ye ek useful starting configuration hai.

### 4.3 Endpoints Exclude Karna

```yaml
management:
  endpoints:
    web:
      exposure:
        include: "*"
        exclude:
          - env
          - beans
          - configprops
          - shutdown
```

**Explanation:**

- `include`: Endpoints expose karne ki initial list.
- `exclude`: Un endpoints ki list jo expose nahi hone chahiye.
- `exclude` ko `include` par priority milti hai.

### 4.4 JMX Exposure

```yaml
management:
  endpoints:
    jmx:
      exposure:
        include:
          - health
          - info
          - metrics
```

**Explanation:**

JMX (Java Management Extensions) JVM applications ko monitor aur manage karne ka mechanism hai.

- Web exposure HTTP-based monitoring ke liye hai.
- JMX exposure JMX-compatible monitoring tools ke liye hai.

Dono exposure mechanisms independently configure kiye ja sakte hain.

## 5. Individual Endpoint Access Configuration

Modern Spring Boot versions mein endpoint access ko control karne ke liye `access` property use hoti hai.

```yaml
management:
  endpoints:
    access:
      default: none

  endpoint:
    health:
      access: unrestricted

    info:
      access: read-only

    metrics:
      access: read-only

    loggers:
      access: read-only
```

**Explanation:**

| Property | Meaning |
|---|---|
| `default: none` | Default mein endpoints inaccessible |
| `access: none` | Endpoint access completely disabled |
| `access: read-only` | Sirf read operations allowed |
| `access: unrestricted` | Available operations allowed |

Important:

`access` aur `exposure` alag controls hain. `access: unrestricted` karne se endpoint automatically HTTP par expose nahi hota.

Older Spring Boot versions mein individual endpoint enable/disable karne ke liye ye property milti hai:

```yaml
management:
  endpoint:
    health:
      enabled: true

    shutdown:
      enabled: false
```

Version ke according supported properties verify karna.

## 6. Actuator HTTP Configuration

### 6.1 Base Path Change Karna

```yaml
management:
  endpoints:
    web:
      base-path: /manage
```

Default URL:

```text
http://localhost:8080/actuator/health
```

Custom URL:

```text
http://localhost:8080/manage/health
```

**Explanation:**

`base-path` Actuator endpoints ka common URL prefix change karta hai.

### 6.2 Individual Endpoint Path Change Karna

```yaml
management:
  endpoints:
    web:
      path-mapping:
        health: application-health
        info: application-info
        metrics: application-metrics
```

URLs:

```text
/manage/application-health
/manage/application-info
/manage/application-metrics
```

**Explanation:**

`path-mapping` endpoint ki URL identity change karta hai, endpoint ki actual functionality nahi.

### 6.3 Separate Management Port

```yaml
server:
  port: 8080

management:
  server:
    port: 9090
```

**Explanation:**

| Port | Purpose |
|---|---|
| 8080 | Business APIs |
| 9090 | Management / Actuator endpoints |

Ab:

```text
Business API:
http://localhost:8080/api/products

Actuator:
http://localhost:9090/actuator/health
```

Benefits:

- Business traffic aur monitoring traffic separate ho jata hai.
- Network-level access restrictions implement karna easy hota hai.
- Monitoring endpoints ko separate network par restrict kar sakte hain.

### 6.4 Management Address

```yaml
management:
  server:
    address: 127.0.0.1
```

**Explanation:**

Management server ko specified network address par bind karta hai.

Agar separate management port use kar rahe ho, to address ko carefully configure karo. Loopback binding ka matlab remote Prometheus server directly endpoint access nahi kar payega.

### 6.5 Management Server Base Path

```yaml
management:
  server:
    base-path: /
```

Separate management server ke context mein management application ka base path control karta hai. Isko web endpoint ke `base-path` se confuse nahi karna.

### 6.6 Endpoint Request Cache

```yaml
management:
  endpoints:
    web:
      discovery:
        enabled: true

  endpoint:
    beans:
      cache:
        time-to-live: 10s
```

**Explanation:**

`time-to-live` supported endpoint responses ke cache duration ko control karta hai.

Discovery endpoint default mein available hota hai, jo exposed endpoints ki links provide karta hai. Use disable karne ke liye:

```yaml
management:
  endpoints:
    web:
      discovery:
        enabled: false
```

## 7. Health Endpoint Configuration

Health endpoint Actuator ka sabse important endpoint hai.

URL:

```text
GET /actuator/health
```

Default response ka example:

```json
{
  "status": "UP"
}
```

### 7.1 Health Details Enable Karna

```yaml
management:
  endpoint:
    health:
      show-details: always
```

**Explanation:**

Health endpoint ke andar individual components ki detailed status information show hoti hai.

Possible values:

| Value | Meaning |
|---|---|
| `never` | Details kabhi show nahi hongi |
| `when-authorized` | Authorized users ko details |
| `always` | Har request par details |

Production mein `when-authorized` recommended hai.

### 7.2 Health Components Enable Karna

```yaml
management:
  health:
    defaults:
      enabled: true
```

**Explanation:**

Default health indicators ko enable karta hai.

Spring Boot automatically available integrations ke liye health indicators provide kar sakta hai, jaise:

- Database
- Redis
- Disk space
- RabbitMQ
- Elasticsearch

Indicator tabhi available hoga jab corresponding integration aur required dependencies/configuration present hon.

### 7.3 Individual Health Indicator Disable Karna

```yaml
management:
  health:
    db:
      enabled: true

    diskspace:
      enabled: true

    ping:
      enabled: false
```

**Explanation:**

- `db`: Database connectivity health check.
- `diskspace`: Available disk space check.
- `ping`: Basic application availability indicator.

### 7.4 Disk Space Configuration

```yaml
management:
  health:
    diskspace:
      enabled: true
      path: .
      threshold: 10MB
```

**Explanation:**

| Property | Meaning |
|---|---|
| `enabled` | Disk space health check enable/disable |
| `path` | Filesystem path jiska disk space check hoga |
| `threshold` | Minimum required available space |

Agar available disk space threshold se kam ho jata hai, health status DOWN ho sakta hai.

### 7.5 Health Status Order

```yaml
management:
  endpoint:
    health:
      status:
        order:
          - DOWN
          - OUT_OF_SERVICE
          - UNKNOWN
          - UP
```

**Explanation:**

Health indicators ki multiple statuses hone par aggregate health status determine karne mein status order use hota hai.

### 7.6 Custom HTTP Status Mapping

```yaml
management:
  endpoint:
    health:
      status:
        http-mapping:
          UP: 200
          DOWN: 503
          OUT_OF_SERVICE: 503
          UNKNOWN: 200
```

**Explanation:**

Health status ko HTTP response status code ke saath map karta hai.

| Health Status | HTTP Code |
|---|---:|
| UP | 200 |
| DOWN | 503 |
| OUT_OF_SERVICE | 503 |
| UNKNOWN | 200 |

HTTP status mapping customize karte waqt default mappings ko bhi dhyan mein rakho.

### 7.7 Health Groups

```yaml
management:
  endpoint:
    health:
      group:
        readiness:
          include:
            - readinessState
            - db

        liveness:
          include:
            - livenessState
```

**Explanation:**

Health groups ek specific purpose ke liye health indicators ka subset create karte hain.

| Group | Purpose |
|---|---|
| Readiness | Application traffic receive karne ke liye ready hai ya nahi |
| Liveness | Application process alive hai ya nahi |

URLs:

```text
/actuator/health/readiness
/actuator/health/liveness
```

### 7.8 Kubernetes Probes

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true

      group:
        liveness:
          include:
            - livenessState

        readiness:
          include:
            - readinessState
```

**Explanation:**

Kubernetes application ke do important health checks perform karta hai:

**Liveness Probe**

- Application process healthy hai ya nahi.
- Failure hone par Kubernetes container restart kar sakta hai.

**Readiness Probe**

- Application incoming traffic handle karne ke liye ready hai ya nahi.
- Failure hone par application ko Service traffic se temporarily remove kiya ja sakta hai.

Important: Database ko blindly liveness probe mein include mat karo. Database unavailable hone par application restart loop mein ja sakti hai.

## 8. Info Endpoint Configuration

Info endpoint application ke metadata ko expose karta hai.

URL:

```text
GET /actuator/info
```

### 8.1 Custom Application Information

```yaml
info:
  app:
    name: SpringBoot Observability Lab
    description: Production-ready monitoring implementation
    version: 1.0.0

  team:
    name: Backend Engineering
    contact: engineering@example.com
```

Response:

```json
{
  "app": {
    "name": "SpringBoot Observability Lab",
    "description": "Production-ready monitoring implementation",
    "version": "1.0.0"
  },
  "team": {
    "name": "Backend Engineering",
    "contact": "engineering@example.com"
  }
}
```

### 8.2 Build Information

Maven ke `pom.xml` mein Spring Boot Maven Plugin configuration:

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>

            <executions>
                <execution>
                    <goals>
                        <goal>build-info</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

**Explanation:**

Build ke time `META-INF/build-info.properties` generate hoti hai.

Isse Actuator info endpoint build-related metadata expose kar sakta hai.

### 8.3 Git Information

Git information expose karne ke liye Maven mein Git commit ID plugin use kar sakte ho.

Example:

```xml
<plugin>
    <groupId>io.github.git-commit-id</groupId>
    <artifactId>git-commit-id-maven-plugin</artifactId>
    <version>9.0.1</version>

    <executions>
        <execution>
            <goals>
                <goal>revision</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

**Explanation:**

Git metadata generate karne ke baad Actuator info endpoint par commit information available ho sakti hai.

Typical information:

- Git branch
- Commit ID
- Commit time
- Commit message

Generated Git properties file aur plugin configuration ko project ke hisaab se verify karna.

### 8.4 Info Contributors

```yaml
management:
  info:
    env:
      enabled: true

    build:
      enabled: true

    git:
      enabled: true

      mode: full
```

**Explanation:**

| Property | Purpose |
|---|---|
| `info.env.enabled` | Environment se info properties include karna |
| `info.build.enabled` | Build metadata include karna |
| `info.git.enabled` | Git metadata include karna |
| `info.git.mode` | Git information ka detail level |

`full` mode mein additional Git details expose hoti hain. Production mein sensitive information expose karne se bachna chahiye.

## 9. Metrics Endpoint Configuration

Metrics endpoint application ke registered metrics inspect karne ke liye use hota hai.

URL:

```text
GET /actuator/metrics
```

Specific metric:

```text
GET /actuator/metrics/jvm.memory.used
GET /actuator/metrics/process.cpu.usage
GET /actuator/metrics/system.cpu.usage
GET /actuator/metrics/http.server.requests
```

### 9.1 Metrics Exposure

```yaml
management:
  endpoints:
    web:
      exposure:
        include:
          - health
          - info
          - metrics
```

### 9.2 Common Built-in Metrics

| Metric | Purpose |
|---|---|
| `jvm.memory.used` | JVM memory usage |
| `jvm.memory.max` | JVM maximum memory |
| `jvm.threads.live` | Active JVM threads |
| `jvm.gc.pause` | Garbage collection pause |
| `process.cpu.usage` | Process CPU usage |
| `system.cpu.usage` | System CPU usage |
| `system.load.average.1m` | One-minute system load |
| `http.server.requests` | Incoming HTTP request metrics |
| `http.client.requests` | Outgoing HTTP request metrics |
| `jdbc.connections.active` | Active JDBC connections |
| `jdbc.connections.idle` | Idle JDBC connections |
| `hikaricp.connections.active` | Active HikariCP connections |
| `hikaricp.connections.pending` | Waiting HikariCP connections |

Actual metric availability application ki dependencies aur runtime instrumentation par depend karti hai.

### 9.3 Common Metric Tags

```yaml
management:
  metrics:
    tags:
      application: ${spring.application.name}
      environment: ${APP_ENV:local}
```

**Explanation:**

Common tags har supported metric ke saath attach kiye ja sakte hain.

Example:

```text
application="observability-lab"
environment="local"
```

Benefits:

- Multiple applications ke metrics differentiate kar sakte ho.
- Environment-wise dashboard bana sakte ho.
- Grafana mein filtering easy ho jati hai.

High-cardinality tags jaise user ID, email, request UUID aur raw URL avoid karo.

### 9.4 Distribution Statistics

```yaml
management:
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true

      percentiles:
        http.server.requests:
          - 0.50
          - 0.90
          - 0.95
          - 0.99

      slo:
        http.server.requests:
          - 100ms
          - 200ms
          - 500ms
          - 1s
```

**Explanation:**

| Property | Purpose |
|---|---|
| `percentiles-histogram` | Histogram data enable karta hai |
| `percentiles` | Selected percentile values calculate karta hai |
| `slo` | Service Level Objective boundaries configure karta hai |

Important:

- P50 = 50% requests is duration ke andar complete.
- P90 = 90% requests is duration ke andar complete.
- P95 = 95% requests is duration ke andar complete.
- P99 = 99% requests is duration ke andar complete.

Prometheus ke liye histogram particularly useful hai, kyunki Prometheus alag instances ke histogram buckets aggregate kar sakta hai.

### 9.5 Metric Registration Filters

```yaml
management:
  metrics:
    enable:
      all: true
      jvm: true
      process: true
      system: true
```

**Explanation:**

Metric groups ki registration enable/disable karne ke liye metric enable properties use ki ja sakti hain.

Ye global metric registration ko affect karti hain. Specific metric ke liye `management.metrics.enable.<metric-name>` pattern bhi use ho sakta hai.

## 10. Prometheus Configuration

Prometheus integration ke liye additional dependency required hai.

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

Configuration:

```yaml
management:
  endpoints:
    web:
      exposure:
        include:
          - health
          - info
          - metrics
          - prometheus
```

Prometheus endpoint:

```text
GET /actuator/prometheus
```

**Explanation:**

- Actuator metrics generate aur expose karta hai.
- Micrometer metrics ko common instrumentation API ke through manage karta hai.
- Prometheus registry metrics ko Prometheus-compatible format mein convert karti hai.
- Prometheus configured interval par application se metrics scrape karta hai.

Prometheus integration ke liye `prometheus` endpoint expose karna mandatory hai.

## 11. Logger Endpoint Configuration

Logger endpoint runtime par logging levels inspect aur modify karne ke liye use hota hai.

URL:

```text
GET /actuator/loggers
```

Specific logger:

```text
GET /actuator/loggers/com.example
```

### 11.1 Logger Exposure

```yaml
management:
  endpoints:
    web:
      exposure:
        include:
          - health
          - loggers
```

### 11.2 Runtime Logger Level Change

Request:

```http
POST /actuator/loggers/com.example
Content-Type: application/json
```

Body:

```json
{
  "configuredLevel": "DEBUG"
}
```

Possible levels:

- TRACE
- DEBUG
- INFO
- WARN
- ERROR
- OFF

**Explanation:**

Runtime debugging ke liye useful hai. Application restart ki zaroorat nahi hoti.

Default logger level restore karne ke liye:

```json
{
  "configuredLevel": null
}
```

Security ke perspective se is endpoint ko restricted rakhna chahiye.

## 12. Environment Endpoint Configuration

Environment endpoint application ke configuration properties aur environment variables inspect karne ke liye use hota hai.

URL:

```text
GET /actuator/env
```

### 12.1 Exposure

```yaml
management:
  endpoints:
    web:
      exposure:
        include:
          - health
          - env
```

### 12.2 Sanitization

```yaml
management:
  endpoint:
    env:
      show-values: never
```

**Explanation:**

Environment endpoint mein sensitive information ho sakti hai:

- Database passwords
- API keys
- Access tokens
- Secret configuration

`show-values` ke options:

| Value | Meaning |
|---|---|
| `never` | Values kabhi expose nahi hongi |
| `when-authorized` | Authorized users ko values |
| `always` | Values expose hongi |

Modern Spring Boot mein sanitization ka behavior `management.endpoint.env.keys-to-sanitize` se bhi customize kiya ja sakta hai.

### 12.3 Keys to Sanitize

```yaml
management:
  endpoint:
    env:
      keys-to-sanitize:
        - password
        - secret
        - token
        - api-key
        - credentials
```

**Explanation:**

Sensitive property names identify karne ke patterns configure kiye ja sakte hain, taaki unki values sanitize ho sakein.

## 13. ConfigProps Endpoint

URL:

```text
GET /actuator/configprops
```

**Purpose:**

Application ke `@ConfigurationProperties` beans aur unki bound configuration values inspect karta hai.

Configuration:

```yaml
management:
  endpoint:
    configprops:
      show-values: never
```

**Explanation:**

Is endpoint se hum dekh sakte hain:

- Configuration properties bind hui hain ya nahi.
- Expected values bind hui hain ya nahi.
- Configuration classes properly register hui hain ya nahi.

Production mein sensitive values expose nahi karni chahiye.

## 14. Beans Endpoint

URL:

```text
GET /actuator/beans
```

**Purpose:**

Spring ApplicationContext mein registered beans ki information provide karta hai.

Exposure:

```yaml
management:
  endpoints:
    web:
      exposure:
        include:
          - beans
```

Useful for:

- Bean registration debugging.
- Dependency injection troubleshooting.
- Application context inspection.
- Bean dependency relationships samajhna.

Production mein ise publicly expose nahi karna chahiye.

## 15. Conditions Endpoint

URL:

```text
GET /actuator/conditions
```

**Purpose:**

Spring Boot auto-configuration conditions ka evaluation result show karta hai.

Useful for:

- Auto-configuration debugging.
- Configuration class match hui ya nahi.
- `@ConditionalOnClass` evaluation.
- `@ConditionalOnProperty` evaluation.
- Kisi bean ka create na hone ka reason identify karna.

## 16. Mappings Endpoint

URL:

```text
GET /actuator/mappings
```

**Purpose:**

Application ke registered HTTP request mappings show karta hai.

Useful for:

- Controller endpoints inspect karna.
- Request mapping conflicts identify karna.
- HTTP method aur path verify karna.
- Application routes debug karna.

## 17. Scheduled Tasks Endpoint

URL:

```text
GET /actuator/scheduledtasks
```

**Purpose:**

Application mein registered scheduled tasks ki information provide karta hai.

Useful for:

- `@Scheduled` methods inspect karna.
- Fixed delay tasks.
- Fixed rate tasks.
- Cron-based scheduling inspect karna.

## 18. Caches Endpoint

URL:

```text
GET /actuator/caches
```

**Purpose:**

Application mein available cache managers aur caches inspect karta hai.

Useful for:

- Cache names inspect karna.
- Cache manager information.
- Cache configuration debugging.
- Supported cache clear operations.

## 19. Thread Dump Endpoint

URL:

```text
GET /actuator/threaddump
```

**Purpose:**

JVM threads ka current snapshot provide karta hai.

Useful for:

- Deadlock debugging.
- Thread starvation.
- Blocked threads.
- Thread pool investigation.
- Application hang analysis.

Production incident debugging mein useful hai.

## 20. Heap Dump Endpoint

URL:

```text
GET /actuator/heapdump
```

**Purpose:**

JVM heap ka dump generate/download karne ke liye use hota hai.

Useful for:

- Memory leak investigation.
- Object retention analysis.
- Unexpected memory growth.
- Heap analysis tools ke through debugging.

Warning:

Heap dumps mein sensitive application data ho sakta hai. Ye large files bhi ho sakti hain. Endpoint ko public access mat dena.

## 21. Startup Endpoint

URL:

```text
GET /actuator/startup
```

Startup tracking enable karne ke liye application mein `BufferingApplicationStartup` configure karo.

```java
@SpringBootApplication
public class ObservabilityApplication {

    public static void main(String[] args) {

        SpringApplication application =
                new SpringApplication(ObservabilityApplication.class);

        application.setApplicationStartup(
                new BufferingApplicationStartup(2048)
        );

        application.run(args);
    }
}
```

**Explanation:**

- `BufferingApplicationStartup` startup events collect karta hai.
- `2048` startup steps ke liye buffer capacity specify karta hai.
- Actuator startup endpoint collected startup information expose karta hai.

Useful for:

- Slow application startup investigate karna.
- Bean initialization timing inspect karna.
- Startup phases identify karna.

## 22. Shutdown Endpoint

```yaml
management:
  endpoint:
    shutdown:
      access: none
```

URL:

```text
POST /actuator/shutdown
```

**Purpose:**

Application ko gracefully shutdown karne ke liye endpoint provide karta hai.

Important:

- Default mein shutdown endpoint enabled nahi hota.
- Isko explicitly enable aur expose karna padta hai.
- Is endpoint ko public access dena dangerous hai.
- Production mein generally disabled rakhna chahiye.

## 23. HTTP Exchanges Endpoint

URL:

```text
GET /actuator/httpexchanges
```

**Purpose:**

Recent HTTP request-response exchanges inspect karne ke liye use hota hai.

Default implementation ke liye repository bean required hota hai.

```java
@Configuration
public class HttpExchangeConfig {

    @Bean
    public InMemoryHttpExchangeRepository
            httpExchangeRepository() {

        return new InMemoryHttpExchangeRepository();
    }
}
```

Exposure:

```yaml
management:
  endpoints:
    web:
      exposure:
        include:
          - httpexchanges
```

**Explanation:**

Useful for:

- Recent HTTP requests inspect karna.
- Request methods aur URIs verify karna.
- HTTP status codes inspect karna.
- Basic request-response debugging.

Note: In-memory repository limited history store karta hai. Ye production distributed tracing ka replacement nahi hai.

## 24. CORS Configuration

```yaml
management:
  endpoints:
    web:
      cors:
        allowed-origins:
          - http://localhost:3000

        allowed-methods:
          - GET
          - POST

        allowed-headers:
          - Content-Type
          - Authorization
```

**Explanation:**

CORS browser-based cross-origin requests ko control karta hai.

| Property | Purpose |
|---|---|
| `allowed-origins` | Allowed frontend origins |
| `allowed-methods` | Allowed HTTP methods |
| `allowed-headers` | Allowed request headers |

Wildcard origin ko production mein carefully use karo.

## 25. Actuator Security Configuration

Actuator endpoints application ke internal information ko expose kar sakte hain. Isliye security important hai.

Example Spring Security configuration:

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(
            HttpSecurity http) throws Exception {

        http
            .authorizeHttpRequests(auth -> auth

                // Health endpoint public rakha hai.
                .requestMatchers("/actuator/health")
                .permitAll()

                // Baaki actuator endpoints restricted.
                .requestMatchers("/actuator/**")
                .hasRole("ACTUATOR")

                // Baaki APIs authenticated users ke liye.
                .anyRequest()
                .authenticated()
            )

            .httpBasic(Customizer.withDefaults());

        return http.build();
    }
}
```

**Explanation:**

- `permitAll()`: Health endpoint ko authentication ke bina access.
- `hasRole("ACTUATOR")`: Management endpoints ke liye specific role.
- `anyRequest().authenticated()`: Baaki APIs authentication require karti hain.
- `httpBasic()`: HTTP Basic authentication enable karta hai.

Ye example illustrative hai. Agar application mein already custom JWT/Keycloak security configuration hai, to usi filter chain mein Actuator authorization integrate karna.

## 26. Logging Configuration

Actuator ke saath application logging bhi configure kar sakte hain.

```yaml
logging:
  level:
    root: INFO

    org.springframework.web: INFO

    org.springframework.boot.actuate: INFO

    com.example: DEBUG
```

**Explanation:**

| Level | Purpose |
|---|---|
| TRACE | Most detailed logs |
| DEBUG | Debugging information |
| INFO | Normal application events |
| WARN | Potential problems |
| ERROR | Application errors |
| OFF | Logging disabled |

Runtime logging level change karne ke liye `/actuator/loggers` endpoint use hota hai.

## 27. Application Name Configuration

```yaml
spring:
  application:
    name: observability-lab
```

**Explanation:**

Application name ko common metrics tags, service identification aur observability tools mein use kar sakte hain.

## 28. Management Port Security Separation

```yaml
server:
  port: 8080

management:
  server:
    port: 9090

  endpoints:
    web:
      exposure:
        include:
          - health
          - prometheus
```

**Explanation:**

Business application aur management interface alag ports par available honge.

Production architecture mein:

- Port 8080 application traffic ke liye.
- Port 9090 internal monitoring ke liye.
- Port 9090 ko private network/firewall rules se restrict karna.
- Prometheus ko management endpoint tak network access dena.

## 29. Profile-Based Actuator Configuration

Different environments mein different endpoints expose karna chahiye.

### application.yml

```yaml
spring:
  application:
    name: observability-lab

management:
  endpoints:
    web:
      base-path: /actuator
```

### application-local.yml

```yaml
management:
  endpoints:
    web:
      exposure:
        include: "*"

  endpoint:
    health:
      show-details: always

    env:
      show-values: always
```

### application-prod.yml

```yaml
management:
  endpoints:
    web:
      exposure:
        include:
          - health
          - info
          - prometheus

  endpoint:
    health:
      show-details: when-authorized

    env:
      show-values: never

    configprops:
      show-values: never
```

**Explanation:**

| Environment | Configuration |
|---|---|
| Local | Debugging ke liye broad exposure |
| Production | Sirf required endpoints |
| Production | Sensitive configuration values hidden |
| Production | Authentication aur network restrictions |

Local configuration mein bhi real secrets ko expose karne se bachna chahiye.

## 30. Complete Actuator application.yml

Ye observability lab ke liye ek consolidated configuration example hai.

```yaml
spring:
  application:
    name: observability-lab

management:

  # Actuator endpoints
  endpoints:
    web:
      base-path: /actuator

      exposure:
        include:
          - health
          - info
          - metrics
          - prometheus
          - loggers
          - caches
          - scheduledtasks
          - httpexchanges

    # JMX exposure
    jmx:
      exposure:
        include:
          - health
          - info
          - metrics

  # Individual endpoint configuration
  endpoint:

    # Health configuration
    health:
      show-details: when-authorized

      probes:
        enabled: true

      group:
        liveness:
          include:
            - livenessState

        readiness:
          include:
            - readinessState
            - db

    # Info configuration
    info:
      access: read-only

    # Environment security
    env:
      show-values: never

    # Config properties security
    configprops:
      show-values: never

    # Logger endpoint
    loggers:
      access: read-only

  # Application information
  info:
    env:
      enabled: true

    build:
      enabled: true

    git:
      enabled: true
      mode: simple

  # Common metric tags
  metrics:
    tags:
      application: ${spring.application.name}
      environment: ${APP_ENV:local}

    # HTTP distribution settings
    distribution:
      percentiles-histogram:
        http.server.requests: true

      percentiles:
        http.server.requests:
          - 0.50
          - 0.90
          - 0.95
          - 0.99

      slo:
        http.server.requests:
          - 100ms
          - 200ms
          - 500ms
          - 1s
```

Note: Ye consolidated example ek starting template hai, blindly copy-paste production configuration nahi. Endpoint access properties aur kuch defaults Spring Boot version ke according verify karne honge. Production mein health aur Prometheus access ko appropriate security/network policy ke saath configure karo.

## 31. Actuator Important Endpoints – Quick Reference

| Endpoint | Purpose |
|---|---|
| `/actuator` | Exposed endpoints discovery |
| `/actuator/health` | Application health |
| `/actuator/info` | Application metadata |
| `/actuator/metrics` | Available metrics |
| `/actuator/prometheus` | Prometheus metrics |
| `/actuator/loggers` | Runtime logging |
| `/actuator/env` | Environment properties |
| `/actuator/configprops` | Configuration properties |
| `/actuator/beans` | Registered Spring beans |
| `/actuator/conditions` | Auto-configuration conditions |
| `/actuator/mappings` | HTTP mappings |
| `/actuator/caches` | Cache information |
| `/actuator/scheduledtasks` | Scheduled jobs |
| `/actuator/httpexchanges` | HTTP exchanges |
| `/actuator/threaddump` | JVM thread dump |
| `/actuator/heapdump` | JVM heap dump |
| `/actuator/startup` | Application startup |
| `/actuator/shutdown` | Application shutdown |

## 32. Troubleshooting

### Problem 1: 404 Not Found

Possible reasons:

- Actuator dependency missing.
- Endpoint HTTP par expose nahi hai.
- Wrong base path use ho raha hai.
- Endpoint access disabled hai.

Solution:

```yaml
management:
  endpoints:
    web:
      exposure:
        include:
          - health
          - info
```

### Problem 2: Prometheus Endpoint Not Found

Check:

1. Prometheus registry dependency present hai.
2. `prometheus` endpoint exposure configured hai.
3. Application successfully start hui hai.

### Problem 3: Health Endpoint UP but Database Not Showing

Check:

- Database driver dependency.
- Database connection configuration.
- Health indicator available hai ya nahi.
- `db` health indicator disabled to nahi hai.

### Problem 4: Health Details Show Nahi Ho Rahi

Check:

```yaml
management:
  endpoint:
    health:
      show-details: always
```

Production mein ise `when-authorized` rakhna better hai.

### Problem 5: Actuator Endpoint 401 / 403

Check:

- Spring Security rules.
- User authentication.
- Required role.
- Management port security.
- Existing JWT filter chain.

### Problem 6: Custom Metric Available Nahi Hai

Check:

- Metric actually register hua hai.
- Correct metric name use kar rahe ho.
- Relevant code path execute hua hai.
- Meter filters metric ko disable nahi kar rahe.

## 33. Practical Checklist

- [ ] Actuator dependency add ki.
- [ ] Health endpoint verify kiya.
- [ ] Info endpoint configure kiya.
- [ ] Endpoint exposure samjha.
- [ ] Individual endpoint access samjha.
- [ ] Management port configure kiya.
- [ ] Health details configure ki.
- [ ] Readiness probe configure ki.
- [ ] Liveness probe configure ki.
- [ ] Database health indicator verify kiya.
- [ ] Metrics endpoint verify kiya.
- [ ] Prometheus registry dependency add ki.
- [ ] Prometheus endpoint verify kiya.
- [ ] Common metric tags configure kiye.
- [ ] HTTP histogram aur percentiles configure kiye.
- [ ] Runtime logger endpoint test kiya.
- [ ] Environment aur configprops sanitization configure ki.
- [ ] Production endpoint security configure ki.
- [ ] Profile-based configuration banayi.

## 34. Interview Questions

**Q1. What is Spring Boot Actuator?**

Spring Boot Actuator provides production-ready endpoints to monitor and manage Spring Boot applications.

**Q2. What is the difference between Actuator and Micrometer?**

Actuator exposes management endpoints, whereas Micrometer provides an instrumentation API for collecting and publishing application metrics.

**Q3. What is the difference between `/actuator/health` and `/actuator/metrics`?**

Health provides the application's health status, whereas metrics provides measurements such as memory usage, CPU utilization and HTTP request statistics.

**Q4. What is the difference between Liveness and Readiness?**

Liveness checks whether the application should continue running. Readiness checks whether the application is ready to receive traffic.

**Q5. What is endpoint exposure?**

Endpoint exposure determines which management endpoints are accessible through a particular technology, such as HTTP or JMX.

**Q6. Why should we not expose all Actuator endpoints publicly?**

Some endpoints can expose sensitive configuration, application internals, runtime information or management operations.

**Q7. How does Prometheus collect Spring Boot metrics?**

Prometheus periodically scrapes the `/actuator/prometheus` endpoint and stores the exported metrics as time-series data.

**Q8. Can we change logging levels without restarting Spring Boot?**

Yes. The Actuator Loggers endpoint allows runtime logging-level changes.

**Q9. What is the purpose of `management.server.port`?**

It allows management endpoints to run on a separate port from the application's business APIs.

**Q10. What is the difference between P95 and P99 latency?**

P95 represents the latency below which 95% of requests complete, whereas P99 represents the latency below which 99% of requests complete.

## 35. Final Mental Model

```text
Spring Boot Application
        |
        v
Spring Boot Actuator
        |
        +---- Health
        |       |
        |       +---- Database Health
        |       +---- Liveness
        |       +---- Readiness
        |
        +---- Info
        |       |
        |       +---- Build Information
        |       +---- Git Information
        |
        +---- Metrics
        |       |
        |       +---- JVM Metrics
        |       +---- HTTP Metrics
        |       +---- JDBC Metrics
        |       +---- Custom Metrics
        |
        +---- Prometheus Endpoint
        |       |
        |       v
        |    Prometheus
        |       |
        |       v
        |     Grafana
        |
        +---- Loggers
        +---- Environment
        +---- ConfigProps
        +---- Thread Dump
        +---- Heap Dump
```

**Remember:**

- Actuator = Monitoring and management endpoints.
- Micrometer = Metrics instrumentation.
- Prometheus = Metrics collection and storage.
- Grafana = Metrics visualization and dashboards.
- Health indicators = Application and dependency health.
- Security = Management endpoints ko protect karna.
