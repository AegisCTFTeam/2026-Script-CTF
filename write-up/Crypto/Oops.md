
- solved by @Yanamachi

타 문제에서 zip 파일 다운로드 링크 형식을 확인할 수 있다. 
```
https://scriptctf-2026-wave1-randomchars-4f7d3a6b.s3.us-east-1.amazonaws.com/Crypto/문제이름/파일
```

획득한 링크 형식에 우리 문제 이름과 파일을 잘 조합해 위치를 확인한다. 
```
https://scriptctf-2026-wave1-randomchars-4f7d3a6b.s3.us-east-1.amazonaws.com/Crypto/Oops/chall.zip
```
해당 위치의 숨겨진 파일을 획득하고 하단 solve.py로 플래그를 획득한다. 

```
import random
from datetime import datetime, timezone, timedelta
from Crypto.Cipher import AES
from Crypto.Util.Padding import unpad

enc = bytes.fromhex(open("enc.txt").read().strip())

# ZIP 내부 enc.txt 시간: 2069-11-30 05:39:00
t = datetime(2069, 11, 30, 5, 39)

for utc_offset in range(-12, 15):
    for second in range(60):
        dt = t.replace(
            second=second,
            tzinfo=timezone(timedelta(hours=utc_offset))
        )

        rng = random.Random(int(dt.timestamp()))
        key = rng.randbytes(32)

        try:
            plain = unpad(AES.new(key, AES.MODE_ECB).decrypt(enc), 16)
            if b"scriptCTF{" in plain:
                print(f"UTC{utc_offset:+}, second={second}")
                print(plain.decode().strip())
        except ValueError:
            pass
```
![images](../../images/Oops-1.jpg)

![images](../../images/Oops-2.jpg)
- Flag: scriptCTF{mY_buck37_ls_l34klng!}
