> [PyPI tutorial](https://pypi.org/project/hcaptcha-challenger/)

## Installation

```bash
pip insatll -U pip
pip install -U hcaptcha-challenger
```

A small number of test samples are prepared in the [project examples](https://github.com/QIN2DIM/hcaptcha-challenger/tree/main/examples), you can learn the component API of hcaptcha_challenger by running them.

```bash
git clone https://github.com/QIN2DIM/hcaptcha-challenger.git
```

## Usage

Once installed, you can `import` hcaptcha_challenger in a Python script, and call any of the 2 AI components (`Classifier`, `AreaSelector`).

### Example: BinaryClassifier
- https://github.com/QIN2DIM/hcaptcha-challenger/blob/main/examples/demo_classify.py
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

### Example: Objects Detection

- https://github.com/QIN2DIM/hcaptcha-challenger/blob/main/examples/demo_detect.py

```python

import os
from pathlib import Path

import hcaptcha_challenger as solver
from hcaptcha_challenger.components.image_label_area_select import AreaSelector

# Init local-side of the ModelHub
solver.install(flush_yolo=True)

# please click on the elephant
# please click on the raccoon
# please click on the digit 9
prompt = "please click on the elephant"

label_dir = Path(__file__).parent.joinpath("image_label_area_select", "raccoon")

images = [label_dir.joinpath(fn).read_bytes() for fn in os.listdir(label_dir)]


def bytedance():
    tool = AreaSelector()
    results = tool.execute(prompt, images, shape_type="point")
    if not results:
        return
    for i, filename in enumerate(os.listdir(label_dir)):
        alts = results[i]
        if len(alts) > 1:
            alts = sorted(alts, key=lambda x: x[-1])
        if len(alts) > 0:
            best = alts[-1]
            class_name, (center_x, center_y), score = best
            print(f"{label_dir.name}.{filename} - {class_name=} {(center_x, center_y)=}")
        else:
            print(f"{label_dir.name}.{filename} - ObjectsNotFound")


if __name__ == "__main__":
    bytedance()

```