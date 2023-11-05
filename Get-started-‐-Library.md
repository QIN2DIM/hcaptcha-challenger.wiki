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

Note that you can access best practice examples for this project in [`examples/`](https://github.com/QIN2DIM/hcaptcha-challenger/tree/main/examples).

where [demo_normal_playwright.py](https://github.com/QIN2DIM/hcaptcha-challenger/blob/main/examples/demo_normal_playwright.py) and [demo_undetected_playwright.py](https://github.com/QIN2DIM/hcaptcha-challenger/blob/main/examples/demo_undetected_playwright.py) describe how to integrate hcaptcha-challenger in a Playwright context.

### Example: Run with Playwright

- https://github.com/QIN2DIM/hcaptcha-challenger/blob/main/examples/demo_normal_playwright.py

```python
# -*- coding: utf-8 -*-
# Time       : 2023/9/2 3:30
# Author     : QIN2DIM
# GitHub     : https://github.com/QIN2DIM
# Description:
from __future__ import annotations

import asyncio
from pathlib import Path

from loguru import logger
from playwright.async_api import BrowserContext as ASyncContext, async_playwright

import hcaptcha_challenger as solver
from hcaptcha_challenger.agents import AgentT
from hcaptcha_challenger.utils import SiteKey

# Init local-side of the ModelHub
clip_available = True
solver.install(upgrade=True, clip=clip_available)

# Save dataset to current working directory
tmp_dir = Path(__file__).parent.joinpath("tmp_dir")

sitekey = SiteKey.user_easy


@logger.catch
async def hit_challenge(context: ASyncContext, times: int = 8):
    page = await context.new_page()
    agent = AgentT.from_page(page=page, tmp_dir=tmp_dir, self_supervised=clip_available)
    await page.goto(SiteKey.as_sitelink(sitekey))

    await agent.handle_checkbox()

    for pth in range(1, times):
        result = await agent.execute()
        probe = list(agent.qr.requester_restricted_answer_set.keys())
        question = agent.qr.requester_question
        print(f">> {pth} - Challenge Result: {result} - {question=} {probe=}")
        match result:
            case agent.status.CHALLENGE_BACKCALL:
                await page.wait_for_timeout(500)
                fl = page.frame_locator(agent.HOOK_CHALLENGE)
                await fl.locator("//div[@class='refresh button']").click()
            case agent.status.CHALLENGE_SUCCESS:
                return


async def bytedance():
    # playwright install chromium --with-deps
    async with async_playwright() as p:
        browser = await p.chromium.launch(headless=False)
        context = await browser.new_context(locale="en-US")
        await hit_challenge(context)


if __name__ == "__main__":
    asyncio.run(bytedance())

```

### Example: self-supervised BinaryClassifier

Fully automated splitting of prompts. solving image binary classification challenges that exist today and may be updated in the future.

- https://github.com/QIN2DIM/hcaptcha-challenger/blob/main/examples/demo_classifier_self_supervised.py

```python
# -*- coding: utf-8 -*-
# Time       : 2022/9/23 17:28
# Author     : QIN2DIM
# Github     : https://github.com/QIN2DIM
# Description:
import os
from pathlib import Path
from typing import List

import hcaptcha_challenger as solver
from hcaptcha_challenger import handle, ModelHub, DataLake, register_pipline

# Init local-side of the ModelHub
solver.install(upgrade=True, clip=True)

assets_dir = Path(__file__).parent.parent.joinpath("assets")
images_dir = assets_dir.joinpath("image_label_binary", "off_road_vehicle")

prompt = "Please click each image containing a sedan car"

# Patch datalake maps not updated in time
datalake_post = {
    # => prompt: sedan car
    handle(prompt): {
        "positive_labels": ["sedan car"],
        "negative_labels": ["bicycle", "off-road vehicle"],
    }
}


def prelude_self_supervised_config():
    modelhub = ModelHub.from_github_repo()
    modelhub.parse_objects()
    for prompt_, serialized_binary in datalake_post.items():
        modelhub.datalake[prompt_] = DataLake.from_serialized(serialized_binary)
    clip_model = register_pipline(modelhub)

    return modelhub, clip_model


def get_test_images() -> List[Path]:
    images = []
    for image_name in os.listdir(images_dir):
        image_path = images_dir.joinpath(image_name)
        if image_path.is_file():
            images.append(image_path)

    return images


def demo():
    modelhub, clip_model = prelude_self_supervised_config()
    image_paths = get_test_images()

    classifier = solver.BinaryClassifier(modelhub=modelhub, clip_model=clip_model)
    if results := classifier.execute(prompt, image_paths, self_supervised=True):
        for image_path, result in zip(image_paths, results):
            print(f"{image_path.name=} - {result=} {classifier.model_name=}")


if __name__ == "__main__":
    demo()

```

### Example: Object Detection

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
