# 2026 ScriptCTF Write-Up

**AegisCTFTeam**의 2026 ScriptCTF 문제 풀이를 정리한 저장소입니다.

> ⚠️ 각 라이트업에는 풀이 과정과 플래그가 포함되어 있습니다.

## Write-ups

### Crypto

| 문제 | 핵심 내용 | Solved by |
| --- | --- | --- |
| [Misdirection](write-up/Crypto/Misdirection.md) | 이진수를 Baconian cipher로 복호화 | [@Yanamachi](https://github.com/Yanamachi) |
| [Misdirection-Again](write-up/Crypto/Misdirection-Again.md) | 이진수 → 십진수 → 아스키 코드 변환 | [@cooku222](https://github.com/cooku222) |
| [Oops](write-up/Crypto/Oops.md) | S3 링크 형식 유추, 타임스탬프 시드 기반 AES 키 복구 | [@Yanamachi](https://github.com/Yanamachi) |

### Forensics

| 문제 | 핵심 내용 | Solved by |
| --- | --- | --- |
| [John-Cena](write-up/Forensics/John-Cena.md) | 원본 이미지와 비교해 Blue 채널 LSB 데이터 추출 | [@Yanamachi](https://github.com/Yanamachi) |

## 저장소 구조

```
.
├── images/          # 라이트업 첨부 이미지
├── write-up/
│   ├── Crypto/
│   └── Forensics/
├── LICENSE
└── README.md
```

## 풀이 코드 실행 환경

Oops와 John-Cena 라이트업의 풀이 코드는 Python 3.9 이상에서 아래 패키지를 설치한 뒤 실행할 수 있습니다.

```bash
pip install pycryptodome numpy pillow
```

## License

[MIT License](LICENSE)
