<p align="center">
    <img width="412" height="146" alt="image" src="https://github.com/user-attachments/assets/c7a48949-262e-4a3c-a920-701da0d03e01" />
 <br> <br>
  site: https://www.stockit.live (자세한 내용과 시작 방법!)
</p>

## Table of Contents
- [Demo](#demo)
- [System Architecture](#system-architecture)
- [ERD](#erd)
- [Tech Stack](#tech-stack)
- [Monitoring](#monitoring)
<br>

## Demo

| **메인화면** | **자산 및 포트폴리오** | **주식 상세** |
| --- | --- | --- |
| <img src="https://github.com/user-attachments/assets/8e4a5877-fee6-46c4-97e3-47735b6ea1f8" height="500"/> | <img src="https://github.com/user-attachments/assets/47f8be05-20f0-409b-ae29-43f66aa9635a" height="500"/> | <img src="https://github.com/user-attachments/assets/bd258b5e-0671-4998-ac99-cc36177dcbcd" height="500"/> |

| **주식 매매** | **투자 분석** | **인사이트** |
| --- | --- | --- |
| <img src="https://github.com/user-attachments/assets/b5a01ced-7a24-4aae-b031-438d14c72373" height="500"/> | <img src="https://github.com/user-attachments/assets/272a2f82-3b73-4c65-8c5e-190e25a74fde" height="500"/> | <img src="https://github.com/user-attachments/assets/f0c4ac05-d727-4ecd-b1ba-0935750ee8b5" height="500"/> |

| **대회 만들기** | **랭킹** | **미션/업적** |
| --- | --- | --- |
| <img src="https://github.com/user-attachments/assets/d945dc82-5dc7-443d-8e4e-949c421e8545" height="500"/> | <img src="https://github.com/user-attachments/assets/7c541836-6908-46cf-97d7-aa162ee0d756" height="500"/> | <img src="https://github.com/user-attachments/assets/0bc272ad-24c7-4d14-a857-04dd5b711823" height="500"/> |

<br><br>

## System Architecture

### 지금 운영 중인 구성
서버 한 대(AWS EC2)에 게이트웨이, 백엔드, AI 서버, PostgreSQL 을 Docker Compose 로 띄웁니다. 프론트엔드는 Vercel 에 있습니다.
백엔드 [`toss/main`](https://github.com/Industry-Academic-SW-Capstone/Backend/tree/toss/main) 브랜치입니다.

<img width="1000" alt="운영 구성" src="https://raw.githubusercontent.com/Industry-Academic-SW-Capstone/.github/main/profile/images/architecture-operation.png" />

### 확장 구조 (백엔드 `develop`)
백엔드를 시세, 거래소, 증권사, 부가 네 서비스로 나누고 Kafka 로만 주고받게 한 구조입니다.
종목마다 작성자가 하나인 매칭 엔진, 아웃박스와 워터마크로 한 번만 반영하는 정산, 거래소 DB 샤딩을 담았습니다.
실시간 시세는 시세 서버가 Redis Pub/Sub 으로 한 번 보내고, 사용자 웹소켓만 받는 소켓 서버들이 나눠 보냅니다.
아래 수치(소켓 서버 3대, 거래소 서버 6대, 샤드 4개)는 부하 측정 때의 구성이고, 자세한 설계는 [백엔드 README](https://github.com/Industry-Academic-SW-Capstone/Backend) 에 있습니다.

<img width="1000" alt="develop 구조" src="https://raw.githubusercontent.com/Industry-Academic-SW-Capstone/.github/main/profile/images/architecture-develop.png" />

<br><br>

## ERD
<img width="1499" height="665" alt="image" src="https://github.com/user-attachments/assets/763880e2-5217-4088-b03e-b14537d007e8" />

<br><br>

## Tech Stack
<div align="center">
  <table>
    <tr>
      <th>Field</th>
      <th>Technology of Use</th>
    </tr>
    <tr>
      <td><b>Frontend</b></td>
      <td>
        <img src="https://img.shields.io/badge/react_native-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB">
        <img src="https://img.shields.io/badge/Next-000000?style=for-the-badge&logo=next.js&logoColor=white">
        <img src="https://img.shields.io/badge/yarn-%232C8EBB.svg?&style=for-the-badge&logo=yarn&logoColor=white" />
        <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white">
        <img src="https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white">
        <img src="https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white">
        <img src="https://img.shields.io/badge/TailwindCSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white">
        <img src="https://img.shields.io/badge/Prettier-F7B93E?style=for-the-badge&logo=prettier&logoColor=white">
        <img src="https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white">
        <img src="https://img.shields.io/badge/React%20Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white">
        <img src="https://img.shields.io/badge/Zustand-000000?style=for-the-badge&logo=zustand&logoColor=white">
        <img src="https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white">
      </td>
    </tr>
    <tr>
      <td><b>Backend</b></td>
      <td>
        <img src="https://img.shields.io/badge/spring-6DB33F?style=for-the-badge&logo=spring&logoColor=white"> 
        <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white">
        <img src="https://img.shields.io/badge/gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white">
        <img src="https://img.shields.io/badge/Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white">
        <img src="https://img.shields.io/badge/WebFlux-6DB33F?style=for-the-badge&logo=spring&logoColor=white">
        <img src="https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi">
      </td>
    </tr>
    <tr>
      <td><b>Database</b></td>
      <td>
        <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white">
        <img src="https://img.shields.io/badge/pgvector-4169E1?style=for-the-badge&logo=postgresql&logoColor=white">
        <img src="https://img.shields.io/badge/redis-DC382D?style=for-the-badge&logo=redis&logoColor=white">
      </td>
    </tr>
    <tr>
      <td><b>Messaging</b></td>
      <td>
        <img src="https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white">
      </td>
    </tr>
    <tr>
      <td><b>AI</b></td>
      <td>
        <img src="https://img.shields.io/badge/google%20gemini-8E75B2?style=for-the-badge&logo=google%20gemini&logoColor=white">
      </td>
    </tr>
    <tr>
      <td><b>DevOps</b></td>
      <td>
        <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white">
        <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
        <img src="https://img.shields.io/badge/Github Actions-2496ED?style=for-the-badge&logo=githubactions&logoColor=white">
        <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white">
        <img src="https://img.shields.io/badge/Traefik-24A1C1?style=for-the-badge&logo=Traefik%20Proxy&logoColor=white">
      </td>
    </tr>
    <tr>
      <td><b>Monitoring</b></td>
      <td>
        <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white">
        <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white">
        <img src="https://img.shields.io/badge/cAdvisor-0078D7?style=for-the-badge">
        <img src="https://img.shields.io/badge/Node Exporter-FF9900?style=for-the-badge&logo=prometheus&logoColor=white">
      </td>
    </tr>
  </table>
</div>
</br>
</br>

## Monitoring
<h3 align="left">Prometheus & Grafana</h3>


<table>
    <tr>
        <th colspan="2">Spring</th>
    </tr>
    <tr>
        <td><img width="2812" height="1226" alt="image" src="https://github.com/user-attachments/assets/9ae01668-bb71-46a0-90c4-a9bbdfa78ff6" /></td>
        <td><img width="2806" height="616" alt="image" src="https://github.com/user-attachments/assets/12c8e5f4-30f2-445c-ac63-c54fc4e0bd72" />
</td>
    </tr>
    <tr>
    <tr>
        <th colspan="2">PostgreSQL</th>
    </tr>
    <tr>
        <td><img width="1406" height="731" alt="image" src="https://github.com/user-attachments/assets/8cd90cba-689a-439d-b05f-ed91c51563e2" />
</td>
        <td><img width="1409" height="647" alt="image" src="https://github.com/user-attachments/assets/22dfaa7c-d009-4469-a33d-9992f4f70ac6" />
</td>
    </tr>
    <tr>
        <th colspan="2">Node Exporter</th>
    </tr>
    <tr>
        <td><img width="1400" height="688" alt="image" src="https://github.com/user-attachments/assets/97c27f5d-7d44-4185-b672-5a30ed265718" />
</td>
        <td><img width="1234" height="615" alt="image" src="https://github.com/user-attachments/assets/663fece0-ba52-49ae-81e5-356c4365d48d" />
</td>
    </tr>
</table>
<br><br>
