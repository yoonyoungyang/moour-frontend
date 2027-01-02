# Moour Frontend

모아워(moour)는 개인과 팀의 계획 및 집중 시간을 관리하고 함께 집중하는 서비스입니다.

이 저장소는 프론트엔드 웹 애플리케이션를 관리합니다. 현재는 기본 개발 환경만 구성되어 있습니다.

## 기술 스택

- React 19.3.1 / React DOM 19.3.1
- Vite 8.4.6 / @vitejs/plugin-react 6.4.0
- Node.js 26.15.1 LTS (.nvmrc 및 CI 기준) / npm 11.21.3

React 19 메이저를 유지하고 Vite 8의 지원 중인 패치로 전환한다. Node.js는 LTS 및 플러그인 호환성을 기준으로 선택하며, lockfile과 npm ci로 의존성 설치를 재현한다.

## 실행 방법

```bash
npm ci
npm run dev
```

## 검증

```bash
npm run build
```

## 개발 방식

이슈 → 작업 브랜치 → PR → 개발자 리뷰 및 머지

- [Backend 저장소](https://github.com/yoonyoungyang/moour-backend)
