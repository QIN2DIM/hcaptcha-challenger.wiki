> [PyPI tutorial](https://pypi.org/project/hcaptcha-challenger/)

## Installation

```bash
pip insatll -U pip
pip install -U hcaptcha-challenger
```

## Usage

Once installed, you can `import` hcaptcha_challenger in a Python script, and call any of the 2 AI components (`Classifier`, `AreaSelector`).

```python
import os
from pathlib import Path

import hcaptcha_challenger as solver

# Init local-side of the ModelHub
solver.install()

# Challenge prompt of binary challenge 
prompt = "diamond bracelet"

# Load challenge images, assuming you've already downloaded them.
label_dir = Path(__file__).parent.joinpath("diamond_bracelet")
images = [label_dir.joinpath(fn).read_bytes() for fn in os.listdir(label_dir)]


def bytedance():
    classifier = solver.BinaryClassifier()

    # type: List[bool | None]
    # IF True --> click image
    # ELIF False --> bypass image
    # ELSE --> Something err  
    if result := classifier.execute(prompt, images):
        for i, name in enumerate(os.listdir(label_dir)):
            print(f"{name} - {result[i]}")


if __name__ == "__main__":
    bytedance()

```