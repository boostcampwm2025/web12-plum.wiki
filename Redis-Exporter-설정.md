### 다른 네트워크를 대표해서 redis-exporter를 예시로 좀 더 상세하게 정리했습니다.

> docker-compose.yml에서의 Exporter 코드이며 네트워크간의 관계를 함께 작성했습니다.
> 

<aside>

```jsx
redis-exporter:
    image: oliver006/redis_exporter:v1.55.0-alpine
    container_name: ${CONTAINER_PREFIX:-plum}-redis-exporter
    restart: always
    ports:
      - "${REDIS_EXPORTER_PORT:-9121}:9121"
    environment:
      - REDIS_ADDR=redis:6379
    depends_on:
      - redis
    networks:
      - redis-network
```

**먼저 서버와 컨테이너 확인하고 들어가기!**

<img width="800" alt="image" src="https://github.com/user-attachments/assets/5f535947-88e3-4050-94de-17a4e8bde7a1" />
</aside>

---

# redis-exporter

<aside>

Docker Compose 서비스 이름 정의

- **Redis 메트릭을 수집해서** Prometheus가 스크래핑할 수 있도록 `/metrics` 엔드포인트 노출한다.
- 같은 Docker 네트워크 내에서 `redis-exporter:9121`로 접근 가능

**네트워크 관점**

- 같은 Docker 네트워크 내에서 `redis-exporter:9121`로 접근 가능

<img width="800" alt="image" src="https://github.com/user-attachments/assets/cc1a7360-8a62-4e41-9647-e3112962b74c" />
</aside>

---

# image: oliver006/redis_exporter:v1.55.0-alpine

<aside>

<img width="800" alt="image" src="https://github.com/user-attachments/assets/2a470666-8be0-4906-9c32-efec6967fc17" />

**이미지 분석**

- **작성자**: `oliver006` (Redis Exporter 공식 메인테이너)
- **이미지**: `redis_exporter` (Redis 메트릭 수집 전용)
- **버전**: `v1.55.0` (특정 버전 고정)
- **베이스**: `alpine` (경량 Linux)

**왜 Alpine을 사용했냐면**

Redis Exporter 이미지 크기를 비교 해보면 

- alpine 기반: ~15MB
- debian 기반: ~80MB

**⇒ 그래서 alpine 기반의 장점**

- 빠른 다운로드/배포
- 적은 디스크 사용량
- 보안 취약점 최소화

- ⚠️ 버전을 `latest`가 아닌 `v1.55.0`으로 고정해두었습니다.
    - 작성자의 버전 변경으로 인한 예상치 못한 변경을 방지할 수 있었습니다.
    - `latest`는 편리해 보이지만, 
    안정성과 예측 가능성을 해칠 수 있어서 저희 협업환경과 프로덕션 환경에서는 적절치 않다고 생각했습니다.
</aside>

---

# container_name: ${CONTAINER_PREFIX:-plum}-redis-exporter

<aside>

<img width="800" alt="image" src="https://github.com/user-attachments/assets/5cd4957e-a614-40b1-b4a7-c35c35d2fe94" />

**변수 치환 흐름**

### 환경별 컨테이너 이름 결정 방식

| 환경 | CONTAINER_PREFIX | 최종 컨테이너 이름 |
| --- | --- | --- |
| 로컬 | (없음 → 기본값 `plum`) | `plum-redis-exporter` |
| 개발 | `plum-dev` | `plum-dev-redis-exporter` |
| 운영 | `plum-prod` | `plum-prod-redis-exporter` |

> ${CONTAINER_PREFIX:-plum}
> 
> 
> → 환경변수가 없으면 기본값 `plum` 사용
> 

### 같은 호스트에서 여러 환경 실행 가능 (이름 충돌 방지)

- 동일한 Redis Exporter라도
    
    **환경(prefix)** 으로 구분 가능
    

- 환경 별 구분으로 컨테이너 이름 충돌 방지
- 기본값 `plum`으로 로컬 환경에서도 명확한 이름
- 💡지금은 `container_name`을 명시하면 Docker Compose의 자동 스케일링은 안되지만 계획중의 스케일링은 아니였습니다.
- 스케일링이 필요할 경우는 부하가 크거나 메모리가 부족했을때를 생각했기 때문에
    
    당장의 스케일 아웃은 서버의 내부에서 컨테이너를 늘릴것이 가 아니라
    서버 단에서 복제하는것으로 생각하고 있습니다.
    
    그래서 그렇게 된다면 같은 컨테이너 명을 작성해도 호스트가 다르기때문에 문제가 없어서 추후 필요하다면 자동으로 바꾸려 합니다.
    
</aside>

---

# restart: always

<aside>

**재시작 정책 비교**

| 정책 | 컨테이너 중지 시 | 호스트 재부팅 시 | Docker 재시작 시 |
| --- | --- | --- | --- |
| no | 재시작 안 함 | 재시작 안 함 | 재시작 안 함 |
| on-failure | 에러 코드만 재시작 | 재시작 안 함 | 재시작 안 함 |
| unless-stopped | 재시작 | 재시작 | 수동 중지는 제외 |
| always ⭐ | 항상 재시작 | 항상 재시작 | 항상 재시작 |

**시나리오 분석**

```jsx
# Redis Exporter 크래시
$ docker ps
NAME                      STATUS
plum-redis-exporter       Up 10 seconds (restarting)
                          Docker가 자동 재시작 중

#  서버 재부팅
$ sudo reboot
...
$ docker ps  # 재부팅 후
NAME                      STATUS
plum-redis-exporter       Up 30 seconds
                         자동으로 다시 시작됨
```

- 모니터링 인프라는 항상 실행되어야 하므로 `always` 적절하다고 판단
- ⚠️ **Watch**: 무한 재시작 루프 가능성 (Redis 연결 실패 시) → 이후 Redis adapter도입 할때
    - 해결책: `depends_on` + Redis healthcheck로 해결할수 있음

</aside>

---

# ports: - "${REDIS_EXPORTER_PORT:-9121}:9121"

<aside>

<img width="600" alt="image" src="https://github.com/user-attachments/assets/21c0f3db-08ef-41fc-980e-8259391842b4" />

**포트 맵핑 흐름**

<img width="600" alt="image" src="https://github.com/user-attachments/assets/50046450-b0dd-4167-8831-81254fa8d98a" />

**누가 이 포트에 접근하나면** prometheus-dev에서

```jsx
scrape_configs:
  - job_name: 'redis'
    static_configs:
      - targets: ['123.456.789.11:9121']  # Redis 서버 IP:호스트 포트 => Docker 외부에서 접근
```

- 환경변수로 포트 커스터마이징 가능
- 기본값 9121은 Redis Exporter 표준 포트로 사용중
</aside>

---

# environment: - REDIS_ADDR=redis:6379

<aside>

<img width="600" alt="image" src="https://github.com/user-attachments/assets/66a6e805-c2ae-4380-b428-b3a0fcf5d5ad" />

**여기서 Docker DNS가 사용됨!!**

| 상황 | IP를 쓰는 주체 | 방식 |
| --- | --- | --- |
| 컨테이너 ↔ 컨테이너 | Docker DNS | 이름 → IP |
| 외부 → 컨테이너 | iptables NAT | 포트 → IP |

**네트워크 통신 분석**

<img width="600" alt="image" src="https://github.com/user-attachments/assets/80d95f47-3a66-499a-a4d2-d46814635369" />

**왜 IP 주소가 아닌 서비스명을 사용했냐?**

 Docker가 자동으로 IP를 해석하게하기 때문에 서비스 명을 사용한다.

컨테이너 ip는 재시작시에 바뀔수도 있고, 개발자가 직접 관리하지 않는다. (docker가 관리해줌)

```jsx
❌ 하드코딩된 IP
environment:
  - REDIS_ADDR=172.18.0.2:6379
            컨테이너 재시작 시 변경될 수 있음!

✅ 서비스명 사용
environment:
  - REDIS_ADDR=redis:6379
         Docker가 자동으로 IP 해석
```

</aside>

---

# depends_on: - redis

<aside>

**컨테이너 시작 순서 제어**

Docker Compose 실행 흐름
``

<img width="600" alt="image" src="https://github.com/user-attachments/assets/496efe27-6392-4dc5-876a-d607ab7eaaf7" />

- ⚠️ Redis 컨테이너가 "시작"되길 기다림
- **⚠️ Redis가 "준비"되길 기다리지 않음!**

**지금 시나리오**

```jsx
T+0s: Redis 컨테이너 시작
T+1s: Redis Exporter 시작
      ->  REDIS_ADDR=redis:6379 연결 시도
      -> ❌ Connection refused (Redis가 아직 준비 안 됨)
      
T+5s: Redis 준비 완료
T+6s: Redis Exporter 재연결 시도 (애플리케이션 로직)
      -> ✅ 연결 성공
```

이렇게 실패 이후에 재 연결을 한다.

**더 나은 해결책 (healthcheck 사용)**

```jsx
# redis 서비스에 healthcheck 추가
redis:
  healthcheck:
    test: ["CMD", "redis-cli", "ping"]
    interval: 10s
    timeout: 3s
    retries: 3

# depends_on을 확장
      condition: service_healthy  # Redis가 healthy 될 때까지 대기
```

- 기본적인 시작 순서 보장되어있는데
- 지금은 Redis가 실제로 준비되었는지는 보장하고 있진 않는다.
- `condition: service_healthy` 추가하기
- Redis Exporter 자체에 재연결 로직이 있어 당장은 큰 문제 없음 ⇒ 추후 개선사항으로 추가해두기
</aside>

---

# networks: - redis-network

<aside>

**네트워크 격리 아키텍처**

<img width="600" alt="image" src="https://github.com/user-attachments/assets/be3b1b13-5285-4ff3-a45e-413ccb80fed1" />

**네트워크 격리**

 만약 다른 네트워크였다면?

```jsx
services:
  redis:
    networks:
      - redis-network
  
  redis-exporter:
    networks:
      - monitoring-network  # ❌ 다른 네트워크!
    environment:
      - REDIS_ADDR=redis:6379  # ❌ DNS 해석 실패!
```

- 같은 네트워크로 Redis와 Exporter 연결
- 네트워크 격리로 불필요한 서비스 간 통신 차단
- `bridge` 드라이버로 컨테이너 간 통신 + 호스트 포트 바인딩
</aside>

---