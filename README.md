# UFO Typewriter

글자를 칠 때마다 UFO가 그 자리로 레이저를 쏘는 웹 타자기.

![UFO Typewriter](docs/thumbnail.png)

**▶ 써 보기: https://ufo-typewriter.vercel.app** (소리를 켜고 써 보세요)

## 기능

- 키를 칠 때마다 UFO가 커서 위치로 전기 레이저를 쏘고 불티가 튐 (타자기 소리 대신 레이저 소리)
- UFO는 커서를 따라 움직이고, 돔 안에는 민트색 눈의 외계인 조종사
- Enter로 줄바꿈, 한글 입력 지원, 오른쪽 위에 단어 수와 `save` (텍스트 파일로 저장)

## 만든 방법

- 빌드 도구 없는 HTML 파일 하나 + [three.js](https://threejs.org) 0.170 (`vendor/`에 포함)
- UFO 모델 `ufo3.glb`, 레이저·불티·빛은 코드로 그림, 소리는 Web Audio로 합성
- 폰트 [D2Coding](https://github.com/naver/d2codingfont)

## 로컬 실행

모듈을 불러오기 때문에 `file://`로는 열리지 않습니다. 아무 정적 서버로 여세요.

```bash
python3 -m http.server 8000
```

그다음 http://localhost:8000 을 엽니다.

## 배포

`main`에 푸시하면 Vercel이 자동으로 배포합니다. 배포에 올라가는 파일은 `.vercelignore`에 적힌 것만입니다 (index.html, ufo3.glb, vendor, favicon.svg).

---

made by [@justmade.lab](https://www.instagram.com/justmade.lab/)
