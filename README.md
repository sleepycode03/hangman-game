<div align="center">

# 🎯 Self-Made Hangman
**Python 표준 라이브러리만으로 구현한 터미널 행맨(Hangman) 게임**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)
![CLI](https://img.shields.io/badge/Interface-CLI-1F2937?style=flat-square)


<p><strong>📅 최초 개발: <code>2019.12.27</code></strong></p>

</div>

---

## 📸 실행 화면

<div align="center">
  <img src="screenshots/cli.png" alt="실행 화면" width="760" />

<p><strong>📅 최초 개발: <code>2019.12.27</code></strong></p>

</div>

---

## ✨ 주요 구현 내용

- **7단계 ASCII 아트** — 오답 횟수에 따라 행맨 그림이 단계별로 완성되도록 출력
- **입력 유효성 · 중복 검사** — 한 글자 영문 소문자 여부, 이미 틀린 글자, 이미 맞힌 글자 재입력 시 안내 메시지 출력
- **승패 판정 및 재시작** — 6회 오답 시 정답을 공개하고 패배 처리, 단어 완성 시 승리 처리 및 다시 하기 선택 지원

---

## 🚀 실행 방법

```bash
python hangman.py
```