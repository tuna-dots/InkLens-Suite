# InkLens Suite

> **만화 · 이미지 · 스트리밍 · 게임 · 웹까지 — 설치 없이 압축만 풀어 바로 쓰는 올인원 AI 번역 & 식질 패키지 (Windows)**

[![Latest Release](https://img.shields.io/github/v/release/tuna-dots/InkLens-Suite?style=for-the-badge&color=6366f1&label=Download%20Latest)](https://github.com/tuna-dots/InkLens-Suite/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20(x64)-0ea5e9?style=for-the-badge)](#)
[![Auth](https://img.shields.io/badge/Auth-ChatGPT%20Login%20%2B%20API%20%2B%20Local%20LLM-10b981?style=for-the-badge)](#)

---

## 빠른 다운로드 & 시작하기

1. **[Releases 페이지](https://github.com/tuna-dots/InkLens-Suite/releases/latest)**에서 최신 **`InkLens-Suite-vX.Y.Z-Full.zip`**을 다운로드합니다.
2. 원하는 폴더에 압축을 모두 풉니다. (`.NET`, `Python`, `Node.js` 별도 설치 불필요!)
3. **`InkLens 실행.bat`**을 실행하고 설정(`⚙`)에서 **`[ChatGPT 로그인]`**을 완료합니다.
   - 한 번 로그인하면 **`HitomiLens`**와 **`GameLens`**에도 인증과 AI 엔진이 자동 공유됩니다.
   - 로그인 토큰은 본인 PC의 Windows DPAPI로만 로컬 암호화 저장됩니다.
4. 새 버전이 출시되면 세 프로그램 모두 상단(또는 사이드바)에 **`[업데이트 vX.Y.Z]`** 버튼이 자동으로 표시되며, 클릭 한 번으로 기존 설정·모델·캐시를 유지한 채 최신 버전으로 업데이트됩니다.

---

## 상세 기능 & 사용법 포스터 (6 Pages)

### Page 1 · InkLens Suite 전체 개요
<p align="center">
  <img src="docs/posters/poster-01-overview.png" alt="Page 1: InkLens Suite 전체 개요" width="900" />
</p>

---

### Page 2 · 3분 초간단 시작 가이드 & 원클릭 자동 업데이트
<p align="center">
  <img src="docs/posters/poster-02-quickstart.png" alt="Page 2: 3분 초간단 시작 가이드 및 자동 업데이트" width="900" />
</p>

---

### Page 3 · InkLens (메인 AI 만화·이미지 뷰어 & 식질 스튜디오)
<p align="center">
  <img src="docs/posters/poster-03-inklens.png" alt="Page 3: InkLens 핵심 기능" width="900" />
</p>

---

### Page 4 · HitomiLens (무다운 스트리밍 리더 & 스마트 다운로더)
<p align="center">
  <img src="docs/posters/poster-04-hitomilens.png" alt="Page 4: HitomiLens 핵심 기능" width="900" />
</p>

---

### Page 5 · GameLens (쯔꾸르 네이티브 & 범용 게임 실시간 번역기)
<p align="center">
  <img src="docs/posters/poster-05-gamelens.png" alt="Page 5: GameLens 핵심 기능" width="900" />
</p>

---

### Page 6 · Companion 브라우저 확장 & 핵심 단축키 치트시트
<p align="center">
  <img src="docs/posters/poster-06-extension-shortcuts.png" alt="Page 6: 브라우저 확장 및 단축키 치트시트" width="900" />
</p>

---

## 모듈 구조

```text
InkLens-Suite/
├── InkLens/                    # 메인 코어: AI 만화·이미지 뷰어, 로컬 OCR/LaMa, llama.cpp, 브라우저 확장
├── HitomiLens/                 # 하위 모듈: 무다운 스트리밍 리더 · 실시간 번역 · 다운로더 (..\InkLens 자동 연동)
├── GameLens/                   # 하위 모듈: 쯔꾸르(MV/MZ) · QSP · Ren'Py · HTML · Unity · 범용 게임 번역기 (..\InkLens 자동 연동)
├── docs/posters/               # 상세 기능·사용법 포스터 (6 Pages)
└── scripts/build-suite.ps1     # 통합 포터블(Full) 및 자동 업데이트(AppUpdate) 빌드 스크립트
```

## 라이선스 및 안내

- 오픈소스 및 번들 폰트(SIL OFL 1.1) 라이선스 고지는 [`THIRD_PARTY_LICENSES.txt`](THIRD_PARTY_LICENSES.txt)를 참고하세요.
- 개인이 합법적으로 보유한 이미지·만화·게임 파일에만 사용해 주세요.
