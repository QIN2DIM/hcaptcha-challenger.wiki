## Intro

>[!IMPORTANT]
>**`hcaptcha-challenger` currently stocks models that can handle all types of hCaptcha challenges.** Including and not limited to:

| Challenge Type                          | Pluggable Resource                                           |
| --------------------------------------- | ------------------------------------------------------------ |
| `image_label_binary`                    | [#challenge](https://github.com/QIN2DIM/hcaptcha-challenger/issues?q=label%3A"🔥+challenge"+), [the largest animal](https://github.com/QIN2DIM/hcaptcha-challenger/issues/881), [the smallest animal](https://github.com/QIN2DIM/hcaptcha-challenger/issues/826), [warmer object](https://github.com/QIN2DIM/hcaptcha-challenger/issues/914) |
| `image_label_area_select: point`        | [#Please click on the X](https://github.com/QIN2DIM/hcaptcha-challenger/issues/588),  [animal head](https://github.com/QIN2DIM/hcaptcha-challenger/issues?q=is%3Aissue+animal+head), [appears only once](https://github.com/QIN2DIM/hcaptcha-challenger/issues/752), [star with a texture of bricks](https://github.com/QIN2DIM/hcaptcha-challenger/issues?q=is%3Aissue+star+with+a+texture+of+bricks) |
| `image_label_area_select: bounding box` | [#Please draw a bounding box around the X](https://github.com/QIN2DIM/hcaptcha-challenger/issues/592) |
| `image_label_multiple_choice`           | [#Select the most accurate description of X](https://github.com/QIN2DIM/hcaptcha-challenger/issues/917) |

## Installation

[PyPI tutorial](https://pypi.org/project/hcaptcha-challenger/)

```bash
pip insatll -U pip
pip install -U hcaptcha-challenger[playwright]
```

A small number of test samples are prepared in the [project examples](https://github.com/QIN2DIM/hcaptcha-challenger/tree/main/examples), you can learn the component API of hcaptcha_challenger by running them.

```bash
git clone https://github.com/QIN2DIM/hcaptcha-challenger.git
```

## Usage


>[!warning]
>You can access best practice examples for the hcaptcha-challenger in [`examples/`](https://github.com/QIN2DIM/hcaptcha-challenger/tree/main/examples). 
>Please keep an eye on the examples, the wiki documentation may be out of date.

where [demo_normal_playwright.py](https://github.com/QIN2DIM/hcaptcha-challenger/blob/main/examples/demo_normal_playwright.py) and [demo_undetected_playwright.py](https://github.com/QIN2DIM/hcaptcha-challenger/blob/main/examples/demo_undetected_playwright.py) describe how to integrate hcaptcha-challenger in a Playwright context.

The model provided by `hcaptcha-challenger` can autonomously determine the object to be handled based on the challenge prompt.

Once installed, you can `import` hcaptcha_challenger in a Python script, and call any of the AI components.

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

