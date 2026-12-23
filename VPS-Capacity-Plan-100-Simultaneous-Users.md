# VPS Capacity and Resource Requirements for 100 Concurrent Users

## CallWave Real-Time Communication Platform

**Document purpose:** This document determines the minimum and recommended virtual private server (VPS) resources required to support at least 100 concurrent users on the CallWave platform.

**System context:** CallWave uses Flutter clients, an authenticated REST API, Socket.IO signaling, PostgreSQL, Redis, RabbitMQ, Docker Compose, Mediasoup for media routing, and CoTURN for TURN/STUN NAT traversal.

**Assumed concurrent-traffic model:**

- 100 users are online and authenticated.
- The 100 users participate in meetings or direct calls.
- 50 simultaneous two-party video calls are used for the medium-bandwidth estimate.
- 100 users are not all publishing 1080p video in one room.
- Media uses the Mediasoup SFU, not direct peer-to-peer forwarding for every participant.
- STUN/TURN is available on the same server or a dedicated relay capacity is included.
- Audio calls require approximately 64 kbps per media direction.
- Standard video calls require approximately 1.2 Mbps per media direction.
- A high-quality video call requires approximately 2.5 Mbps per media direction.

## 1. Capacity Definition

For this capacity plan, one **concurrent user** means one active authenticated device connected to the platform. This should not be confused with:

- a logged-in but inactive user;
- a registered user who is not connected;
- a user starting multiple application sessions;
- 100 simultaneous group-video streams on a single 100-person call.

The platform should be planned for both of the following workloads:

1. **Web capacity:** 100 devices use registration, login, contacts, call history, presence, and signaling concurrently.
2. **Media capacity:** 100 devices actively send and receive audio or video media.

The more demanding scenario is one or more group calls with many simultaneous participants. The server must also scale to handle bursts created by 100 users joining almost simultaneously.

## 2. Resource Calculation

### 2.1 CPU

CPU is generally the first resource limitation for WebRTC. It is consumed by media packet processing, WebRTC/DTLS and SRTP operations, video encryption, Mediasoup workers, signaling, REST services, Redis operations, PostgreSQL operations, and container overhead.

**Approximate CPU allocation:**

| Workload | CPU requirement estimate |
|---|---:|
| REST, Socket.IO, and PostgreSQL for 100 users | 2 to 4 vCPU |
| 100 audio-only call participants | 2 to 4 vCPU |
| 50 two-party video calls | 4 to 8 vCPU |
| 100 active standard-video participants distributed across meetings | 8 to 16 vCPU |
| Video transcoding or forwarding | Not supported efficiently; Mediasoup forwarding uses less CPU than transcoding |
| Docker and operating-system overhead | 1 to 2 vCPU |

**Recommended minimum:** 8 dedicated vCPU cores.

**Recommended capacity:** 12 to 16 dedicated vCPU cores.

### 2.2 Memory

Memory is required for PostgreSQL, Redis, RabbitMQ, Node.js services, Docker, Mediasoup workers, WebRTC state, room state, transport state, and producer/consumer objects.

**Estimated memory use:**

| Component | Estimated memory |
|---|---:|
| Operating system and Docker engine | 2 GB |
| PostgreSQL | 2 to 4 GB |
| Redis | 1 to 2 GB |
| RabbitMQ | 1 to 2 GB |
| User-management and background services | 1 to 2 GB |
| Audio-calls and video-calls services | 3 to 6 GB |
| CoTURN and media buffers | 1 to 3 GB |
| Operating and traffic safety margin | 4 GB |

**Recommended minimum:** 16 GB RAM.

**Recommended capacity:** 32 GB RAM, especially for group calls, logs, or multiple Mediasoup workers.

### 2.3 Bandwidth

Bandwidth must be calculated separately for outbound and inbound traffic because a VPS may have a public network limit for the entire server.

#### Audio traffic

Each participant typically uses:

- approximately 64 kbps outbound;
- approximately 64 kbps inbound;
- approximately 128 kbps for that participant in a simple bidirectional call.

For 100 active audio participants:

$$100 \times 128\text{ kbps} = 12.8\text{ Mbps}$$

#### Video traffic

A normal bidirectional video call is calculated using approximately 1.2 Mbps per direction. A call with two participants therefore consumes approximately 4.8 Mbps after accounting for both participants receiving and transmitting.

For 50 two-party video calls:

$$50 \times 4.8\text{ Mbps} = 240\text{ Mbps}$$

For 100 users in one 100-person group call:

- inbound: 100 streams to the VPS;
- outbound: approximately 99 streams to each participant;
- total theoretical transfer can exceed 1 Gbps.

For example, 100 users publishing 1.2 Mbps video and receiving 99 streams would require much more than 100 Mbps. Therefore, group-call fan-out must be load-tested or split across additional media servers.

**Recommended minimum public network capacity:** 1 Gbps.

**Recommended capacity:** 2 to 10 Gbps, depending on group-call size and available-call quality.

Use a provider that measures and bills bandwidth clearly. Avoid a VPS with only a nominal 1 Gbps interface but a low monthly transfer allowance.

### 2.4 Disk and Storage

The database primarily stores accounts, profiles, contacts, sessions, settings, and call logs. Large call recordings are not stored locally unless a recording service is added.

**Estimated storage:**

| Usage | Recommended storage |
|---|---:|
| Operating system and Docker images | 20 GB |
| PostgreSQL data | 20 to 100 GB |
| Redis data and snapshots | 10 GB |
| RabbitMQ data | 10 GB |
| Logs and temporary data | 20 to 50 GB |
| Backups and database snapshots | 100 GB or more |

**Recommended minimum:** 100 GB NVMe SSD.

**Recommended capacity:** 250 to 500 GB NVMe SSD with automated backups.

## 3. Recommended VPS Tiers

### Tier 1: Functional Testing and Early Testing

**Configuration:**

- 8 vCPU
- 16 GB RAM
- 100 GB NVMe SSD
- 1 Gbps network
- 10 TB or higher monthly transfer allowance

**Suitable for:**

- approximately 100 registered devices;
- 100 connected signaling clients;
- 20 to 30 standard concurrent video calls;
- small group calls;
- development, staging, and limited production use.

### Tier 2: Recommended Production Baseline

**Configuration:**

- 12 to 16 dedicated or high-performance vCPU
- 32 GB RAM
- 250 GB NVMe SSD
- 2 Gbps network interface or guaranteed 1 Gbps
- 20 TB or higher monthly transfer allowance

**Suitable for:**

- at least 100 simultaneous authenticated participants;
- approximately 50 two-party video calls;
- several group calls with 5 to 10 participants;
- TURN/STUN traffic;
- normal room traffic and database operations.

### Tier 3: Large or High-Quality Deployment

**Configuration:**

- 32 vCPU
- 64 GB RAM
- 500 GB NVMe SSD
- 5 to 10 Gbps network
- generous or unmetered monthly transfer

**Suitable for:**

- 100 or more high-quality video participants;
- very large group calls;
- stable 1080p streaming;
- recording, analytics, or additional services;
- lower latency and lower CPU contention.

## 4. Recommended Production Architecture

For reliable 100-user operation, the platform should use more than one server:

### Application VPS

- User-management REST API
- Audio-calls service
- Video-calls service
- Background-processes service
- PostgreSQL
- Redis
- RabbitMQ

### Media/TURN VPS

- CoTURN
- dedicated STUN/TURN bandwidth
- optional additional Mediasoup media workers

### Optional Database VPS

- PostgreSQL only
- regular backups
- restricted internal network access

### Optional Load-Balancer Layer

- HTTPS termination
- REST API routing
- WebSocket routing
- health checks
- failover and horizontal scaling

The Docker Compose `network_mode: host` comment and the current port publications show that local Mediasoup media can work on a single server, but a multi-server media deployment requires Redis signaling coordination and load balancing designed for sticky WebSocket connections.

## 5. Port and Firewall Requirements

The VPS firewall must allow:

- TCP 3000: user-management API
- TCP 3001: audio-calls service
- TCP 3002: video-calls Socket.IO service
- TCP 3478: CoTURN
- UDP 3478: CoTURN
- UDP 49152–49252: CoTURN relay ports
- UDP/TCP 40000–40099: Mediasoup media
- TCP 443 and TCP 80: recommended HTTPS/WSS deployment

Database ports should remain restricted:

- TCP 5432: PostgreSQL
- TCP 6379: Redis
- TCP 5672: RabbitMQ AMQP
- TCP 15672: RabbitMQ management UI

The public firewall should not expose database or management ports.

## 6. Scaling Factors

Several variables change resource use significantly:

- **Number of participants in a single room:** The most important media factor.
- **Video resolution:** 1080p, 720p, and 360p consume progressively less bandwidth.
- **Frame rate:** 30 fps consumes more bandwidth than 15 fps.
- **Call duration:** determines bandwidth transfer, billing, and storage use.
- **TURN usage:** relayed traffic consumes additional server bandwidth.
- **Network quality:** retransmission increases effective bandwidth use.
- **Number of simultaneous rooms:** multiple small rooms are more predictable than one large room.
- **Screen sharing:** increases bandwidth and CPU/media routing requirements.
- **Recording:** can require significant CPU, disk capacity, and a dedicated recording process.
- **Simulcast or SFU multi-layer encoding:** allows quality adaptation but uses more upstream bandwidth and media state.

## 7. Security and Stability Requirements

The VPS should implement:

- HTTPS and WSS in production;
- unique, random JWT and database credentials;
- rotating, short-lived TURN credentials;
- restricted database and internal-service ports;
- rotating refresh tokens;
- automatic service restart;
- Docker health checks;
- host-level firewall rules;
- automated PostgreSQL backups;
- Redis persistence where required;
- centralized logs;
- disk, CPU, memory, network, and container monitoring;
- alert thresholds for CPU, memory, packet loss, and bandwidth;
- failure testing for user-management, Redis, RabbitMQ, and video-calls.

## 8. Monitoring Metrics

The production deployment should collect:

- active Socket.IO connections;
- active rooms;
- room participant count;
- active Mediasoup producers and consumers;
- CPU utilization per container and host;
- RAM utilization;
- network input/output bytes per second;
- packet loss;
- round-trip time;
- TURN relay utilization;
- database connections;
- Redis memory and connected clients;
- RabbitMQ queues and consumer lag;
- API response latency;
- login and registration rates;
- call failure and reconnection counts.

Recommended alert thresholds:

- CPU above 75 percent for 10 minutes;
- RAM above 80 percent;
- disk usage above 80 percent;
- network saturation above 70 percent;
- API response time above 1 second;
- PostgreSQL connections above 80 percent of the configured maximum;
- Redis memory above 80 percent;
- call join failure above 5 percent.

## 9. Load-Test Profile

Before production deployment, the platform should be tested with the following profile:

| Phase | Concurrent users | Duration | Traffic |
|---|---:|---:|---|
| Baseline | 25 | 30 minutes | Login, contact search, presence |
| Web scaling | 100 | 30 minutes | Registration, login, Socket.IO, API requests |
| Direct calls | 50 simultaneous pairs | 60 minutes | Standard-quality 720p video |
| Group calls | 10 groups of 10 users | 60 minutes | Standard-quality group video |
| Large room | 100 users | 30 minutes | Mixed audio and 360p/540p video |
| Stress test | 125 to 150 users | 30 minutes | Burst joins and calls |
| Recovery test | 100 users | 30 minutes | Restart Redis and video-calls individually |

A load test is required because the values in this document are capacity estimates. The host provider, CPU class, virtualization overhead, VPS network class, video profile, and caller location can alter the result.

## 10. Final VPS Recommendation

### Minimum Acceptable for Testing

- 8 vCPU
- 16 GB RAM
- 100 GB NVMe SSD
- 1 Gbps network

### Recommended for 100 Concurrent Users

- 16 vCPU
- 32 GB RAM
- 250 GB NVMe SSD
- 1 Gbps dedicated or 2 Gbps guaranteed network
- separate TURN service or sufficient TURN bandwidth

### Conservative Production Recommendation

- 32 vCPU
- 64 GB RAM
- 500 GB NVMe SSD
- 2 to 10 Gbps network
- PostgreSQL, Redis, and RabbitMQ monitoring
- media and TURN capacity separated from core application services

## 11. Conclusion

A 16 vCPU, 32 GB RAM VPS with a 250 GB NVMe disk and at least 1 Gbps dedicated network capacity is a reasonable production baseline for 100 connected CallWave users, provided that the expected workload consists mainly of direct calls and moderate-size group calls.

One 100-person, high-resolution group call has a much larger network fan-out and should be treated as a separate workload. Such a call may require a dedicated media server cluster or a media relay architecture rather than a single VPS.
