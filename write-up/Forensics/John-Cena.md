- solved by @Yanamachi

![images](../../images/JohnCena-1.jpg)

주어진 파일의 원본 이미지와 사본 이미지의 다른 부분을 확인하는 하단의 solve.py를 통해 플래그를 획득할 수 있다. 
```
import io
import re
import sys
import urllib.request

import numpy as np
from PIL import Image


REFERENCE_URL = (
    "<https://upload.wikimedia.org/wikipedia/commons/thumb/2/2e/>"
    "John_Cena_by_Gage_Skidmore.jpg/"
    "500px-John_Cena_by_Gage_Skidmore.jpg"
)


def download_reference(url: str) -> bytes:
    request = urllib.request.Request(
        url,
        headers={"User-Agent": "scriptctf-writeup/1.0"},
    )
    with urllib.request.urlopen(request) as response:
        return response.read()


def load_rgb(source) -> np.ndarray:
    return np.asarray(Image.open(source).convert("RGB"), dtype=np.uint8)


if len(sys.argv) != 2:
    raise SystemExit(f"Usage: {sys.argv[0]} enc.png")

reference_data = download_reference(REFERENCE_URL)
cover = load_rgb(io.BytesIO(reference_data))
encrypted = load_rgb(sys.argv[1])

if cover.shape != encrypted.shape:
    raise SystemExit(
        f"Image size mismatch: cover={cover.shape}, encrypted={encrypted.shape}"
    )

# Confirm where the altered pixel components are located.
different = np.argwhere(cover != encrypted)
print(f"Different components: {len(different)}")

if len(different):
    print(f"Changed rows: {different[:, 0].min()} ... {different[:, 0].max()}")
    print(f"Changed columns: {np.unique(different[:, 1]).tolist()}")
    print(f"Changed channels: {np.unique(different[:, 2]).tolist()}")

# Channel index 2 is Blue. Read the first column from top to bottom.
bits = ((cover[:, 0, 2] ^ encrypted[:, 0, 2]) & 1).astype(np.uint8)
decoded = np.packbits(bits, bitorder="big").tobytes()

match = re.search(rb"scriptCTF\{[^}]+\}", decoded)
if not match:
    raise SystemExit("Flag not found")

print(match.group().decode("ascii"))
```
![images](../../images/JohnCena-2.jpg)

- Flag: `scriptCTF{y0u_c4nt_s33_m3_unl355_y0u_s33_m3???}`
