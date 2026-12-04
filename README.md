<div align="center">

# 🎯 행맨 게임 (Hangman Game)
**Python 표준 라이브러리만으로 구현한 터미널 행맨(Hangman) 게임**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)
![CLI](https://img.shields.io/badge/Interface-CLI-1F2937?style=flat-square)

<p><strong>📅 <code>2017.12.27</code></strong></p>

</div>

---

## 📸 실행 화면

<div align="center">
  <img src="screenshots/cli.png" alt="실행 화면" width="760" />
</div>

---

## 📌 프로젝트 소개

외부 패키지 없이 Python 기본 문법과 `random` 모듈만으로 단어 추리 루프, 단계별 ASCII 그래픽, 사용자 입력 예외 검사를 구현한 **콘솔 행맨 게임**입니다.

---

## 🛠 기술 스택

| 구분 | 기술 | 사용 목적 |
| :--- | :--- | :--- |
| **Language** | Python 3.x | 게임 루프, 문자열 슬라이싱 및 입력 검증 |
| **Standard Library** | `random.randint` | 내장 단어 목록에서 문제 단어 무작위 선택 |

---

## ⚙️ 작동 흐름

1. **문제 단어 및 상태 초기화 (`word`, `blank`)**
   - 내장된 영단어 목록에서 랜덤으로 1개 단어를 뽑고, 글자 수만큼 `-`로 마스킹된 `비밀단어` 문자열을 생성합니다.
2. **사용자 입력 및 유효성 검사 (`guess`)**
   - 입력값이 1글자가 아니거나 영문 소문자가 아니면 `"다시입력하세요"`를 출력하고 재입력을 받습니다.
   - 이미 틀린 글자(`xWord`) 또는 이미 맞힌 글자(`SuccesChr`)를 다시 입력하면 안내 문구를 출력해 불필요한 오답 처리를 막습니다.
3. **판정 및 ASCII 아트 갱신**
   - 입력 글자가 단어에 포함되면 해당 위치의 `-`를 실제 알파벳으로 치환합니다.
   - 포함되지 않으면 `아뇨아뇨` 출력 후 오답 목록에 추가하고, `HangmanImage` 인덱스를 올려 7단계 ASCII 행맨 그림(`picture[0..6]`)을 갱신합니다.
4. **승패 결정 및 재시작 루프**
   - 오답이 **6회** 누적되면 정답 단어를 공개하고 패배(`패배~~`) 처리합니다.
   - 모든 글자를 맞히면(`isWin == len(word1)`) 승리(`승리~~`) 처리 후 `다시 하시겠습니까?(no or yes)` 입력에 따라 새 판을 시작하거나 종료합니다.

---

## 📂 프로젝트 구조

```text
├── hangman.py              # 단어 선택, 입력 검증, ASCII 출력 및 게임 루프
├── screenshots/cli.png     # 실제 실행 화면 캡처
└── README.md
```

---

## 🚀 실행 방법

```bash
python hangman.py
```

실행 후 터미널에 영문 소문자 알파벳을 한 글자씩 입력해 단어를 맞힙니다.
