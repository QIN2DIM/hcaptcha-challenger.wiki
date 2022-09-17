**menu**

- [Scaffold Commands](#scaffold-commands)
- [System Design](#system-design)

## Scaffold Commands
<span id="scaffold-commands"></span>

1. You can download ONNX models of different sizes by specifying the `model` parameter in the `install` command.

   - Download `yolov5s6` by default when no parameters are specified. 

   - The models that can be chosen are `yolov5n6`, `yolov5s6`, `yolov5m6`, `yolov6n`, `yolov6t`, `yolov6s`.

   ```bash
   # hcaptcha-challenger/src
   python main.py install --model=yolov6t
   ```

   Alternatively, you can upgrade local assets-index with the `--upgrade` parameter. **You do not need to download all ONNX models from Releases in advance**, there is a "smart" mechanism that automatically pulls missing local models or automatically updates outdated local models based on the current challenges encountered. 

   This mechanism maintains an `assets object` that records all types of challenges that the upstream challenger parent repository can handle. And your locally running program makes further logical judgments based on this object cache. 
This file is valid for 24h after each update, or you can update it manually.
   
   ```bash
   # hcaptcha-challenger/src
   python main.py install --upgrade 
   ```

   In hcaptcha-challenger, the pluggable ONNX models are single-task models, made from lightweight ResNet, named after assigned tasks, such as `dog_shaped_cookie` and `smiling_dog`, which you can see in the Releases of this project. 

2. You can run different yolo models by specifying the `model` parameter to compare the performance difference between them.

   - Similarly, when the `model` parameter is not specified, the `yolov5s6` model is used by default.

   - Note that you should use `install` to download the missing (Large-size) models before running the demo.

   ```bash
   # hcaptcha-challenger/src
   python main.py demo --model=yolov6t
   ```

3. Specify the challenge source.

   Mapping the target site's `hcaptcha iframe` to the demo site by specifying the `site-key`. The selectable sources can be viewed in the variable [_SITE_KEYS](https://github.com/QIN2DIM/hcaptcha-challenger/blob/main/src/services/settings.py).

   ```bash
   # hcaptcha-challenger/src
   python main.py demo --target=discord
   ```

    Alternatively, you can specify the challenge source by specifying `sitekey`.

   ```bash
   # hcaptcha-challenger/src
   python main.py demo --sitekey=c86d730b-300a-444c-a8c5-5312e7a93628
   ```
   
4. Specify the challenge language.

   Start the challenge in the specified language and the page elements will be replaced. Currently only `zh` and `en` are supported.

   ```bash
   # hcaptcha-challenger/src
   python main.py demo --lang=en  --target=discord --model=yolov6t

## System Design
<span id="system-design"></span>

### Relayed Match Reflection

<p align="center">
  <img width="45%" src="https://user-images.githubusercontent.com/62018067/190869740-078492ee-b966-4fdb-ab4b-75dd6c3af2f8.svg">
  <br>
  <figcapton>Fig1. - Flow chat of ModelHub AssetsPuller.</figcapton>
</p>
