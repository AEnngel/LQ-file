# LQ-file — 링큐 추가 음원 저장소

`https://aenngel.github.io/LingQ-practice/` 연습장의 **추가 녹음 음원(mp3)** 저장소입니다.
GitHub Pages: <https://aenngel.github.io/LQ-file/>

## 주소 규칙

```
https://aenngel.github.io/LQ-file/audio/{언어코드}/{해시}.mp3
```

- 파일 이름 = 문장 원문(연습장의 `buildNaturalSpeechText` + `normSpeechText` 변환 후)을
  FNV-1a 32bit(UTF-8) 로 해시한 8자리 16진수.
- 같은 문장은 언어별 한 파일만 저장합니다(중복 제거).
- 음성은 연습장 `audio/index.json` 의 `voices[언어코드]` 와 같은 Edge TTS 음성입니다.
- `audio/index.json` — 언어별 음성 이름과 이 저장소에 있는 해시 목록.

## 연결 방식

연습장의 `audio/index.json` 에 다음 두 값을 두면, 그 해시들은 본 저장소에서 재생됩니다.

```json
"lq_base": "https://aenngel.github.io/LQ-file/audio/",
"lq": { "es": ["해시", "..."] }
```

연습장의 재생 순서는 ① `LingQ-practice/audio/{code}/{hash}.mp3` → ② `plus_base` 저장소 → ③ 본 저장소(`lq_base`) 입니다.

## 현재 담긴 음원

- `es` — 스페인어(유럽식), `es-ES-ElviraNeural`
- `it` — 이탈리아어, `it-IT-ElsaNeural`
