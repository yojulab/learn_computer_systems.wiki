- doc with me : [04.linux](https://docs.google.com/presentation/d/1tetpo7jx-LIAZi7SttypYX1RTG0jzI15s8k4NNeRlDE/edit?usp=sharing)

### 리눅스란 무엇인가?
- **리눅스의 정의와 특징**
  - 오픈 소스 운영체제
  - 다중 사용자, 다중 태스킹 지원
  - 안정성과 보안성

![[history of OS](https://www.reddit.com/media?url=https%3A%2F%2Fpreview.redd.it%2Fe21s2vb3a2a81.png%3Fwidth%3D4613%26format%3Dpng%26auto%3Dwebp%26s%3Da2bc24827b9caf90eb0c85dae83893976a6d8183)](https://preview.redd.it/e21s2vb3a2a81.png?width=4613&format=png&auto=webp&s=a2bc24827b9caf90eb0c85dae83893976a6d8183)

### 기본 시스템 구조
```mermaid
graph TD
    A[Hardware] --> B[Kernel]
    B --> C[System Libraries]
    C --> D[Shell]
    D --> E[User Applications]
    B --> F[Device Drivers]
    B --> G[System Calls]
```
