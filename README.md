[At your own risk and lust](https://youreternalsovereign.github.io/YourEternalSovereign/)

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/volodya-banner.jpg">
  <img src="./assets/volodya-living-rain-loop.webp" width="100%" alt="Volodya Khomenko · Go Backend Developer. Rain over a city at night.">
</picture>

## About Me

<img align="right" width="182" src="./docs/assets/workspace.webp" alt="A desk overlooking the city at night">

I'm Volodya. I study software engineering at Ivanovo State Power Engineering University. **Go** is my main language, and I also write **C++**. I like strict interfaces, late-night debugging, and mutual consent between goroutines.

I'm interested in how the backend behaves under load and what happens when part of the system stops responding. I'm getting hands-on experience with networking, queues, and process isolation. Some ideas seem questionable right up until the first successful build.

### Tools

<p>
  <img src="./assets/badges/go.png" height="26" alt="Go">
  <img src="./assets/badges/cpp.png" height="26" alt="C++">
  <img src="./assets/badges/postgresql.png" height="26" alt="PostgreSQL">
  <img src="./assets/badges/kafka.png" height="26" alt="Kafka">
  <img src="./assets/badges/redis.png" height="26" alt="Redis">
  <img src="./assets/badges/mysql.png" height="26" alt="MySQL">
  <img src="./assets/badges/linux.png" height="26" alt="Linux">
  <img src="./assets/badges/docker.png" height="26" alt="Docker">
  <img src="./assets/badges/nginx.png" height="26" alt="Nginx">
  <img src="./assets/badges/git.png" height="26" alt="Git">
</p>

**Testing and Observability** · `GitHub Actions` · `Playwright` · `Prometheus` · `Grafana`

## Projects

### [JudgeRigid](https://github.com/YourEternalSovereign/JudgeRigid) · Go / PostgreSQL / Kafka / nsjail

<sub>Private repository</sub>

An online judge for C++23. Students see queuing, compilation, and testing as separate stages. Reviewers work with their own group's log, and each submission stays linked to the version of the problem it was judged against.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/submission-path.png">
  <img src="./assets/submission-path.gif" width="100%" alt="A submission's path through JudgeRigid, from the Go API through the outbox and Kafka to the nsjail sandbox.">
</picture>

## Technical Focus

`Go Concurrency` · `HTTP/2` · `mTLS` · `Transactional Outbox` · `Linux Sandbox` · `Observability`

### Go Concurrency · Cancellation and Termination

A worker picks up a submission only when a slot is free. On cancellation, the current attempt loses the right to write a verdict, and the worker uses `context` to stop execution in the sandbox.

### Transactional Outbox · Delivery and Retries

The Go API writes the submission and the event in a single transaction. The relay publishes the event to Kafka, and the worker uses the event ID to handle redelivery. Retrying a request with the same idempotency key returns the ID of the submission that was already created.

### HTTP/2, mTLS, and Execution Isolation

Nginx accepts client requests over HTTP/2. The reviewer dashboard uses a client certificate and a session, and access to submissions is limited to assigned groups. Code runs in nsjail, with resource limits set through cgroups v2.

<img src="./assets/scarlet-city.jpg" width="100%" alt="Burgundy city lights reflected in wet glass.">

## How I Test Reliability

I run Go tests for individual components, integration tests with real dependencies, and browser scenarios in Playwright. I separately check how the system behaves when services are turned off, when messages are redelivered, and when restoring from a backup. For load testing, I send concurrent requests and monitor the metrics.

[Telegram](https://t.me/theUniqPath) · [Repositories](https://github.com/YourEternalSovereign?tab=repositories)
