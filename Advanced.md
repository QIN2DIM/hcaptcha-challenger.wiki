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

使用延迟反射机制确保分布式网络的两端一致性。当前版本中，挑战者管理可插拔模型的大致流程如图 1 所示：

<p align="center">
  <img width="45%" src="https://user-images.githubusercontent.com/62018067/190869740-078492ee-b966-4fdb-ab4b-75dd6c3af2f8.svg">
  <br>
  <figcapton>Fig1. - Flow chart of ModelHub AssetsPuller.</figcapton>
</p>

1. **初始化阶段**，检查 *objects.yaml*，读取并注册登记在文件中且已存在在指定目录下的 ONNX 模型文件，并将整个 *objects.yaml* 内容转码、编排并缓存到内存中。

2. **运行时**，通过 `match_net()` 方法调用预加载的模型进行分类任务。整个匹配的过程遵循 *objects.yaml* 中的编排信息，即， puller 会自动调用已从“本地”加载的模型或下载已编排但未保存在“本地”的模型文件，这些临时下载的模型文件会被自动读回内存。换句话说，不在 *objects.yaml* 中的挑战视为无法处理的新挑战，该挑战将被自然跳过。

3. **两端一致性问题**，对于一开始就存在本地且被自然加载的模型，其持有一枚 `node_id`。`node_id` 标注了该模型的本地运行时版本，而在 `_assets` 本地缓存中纪录着远程仓库“最新的”模型的 `node_id`。模型注册时，若 `local_node_id != remote_node_id` 则视为该模型（同名文件）已更新，此时 puller 会自动下载对应的新版本模型，替换掉本地的旧模型文件。

4. **AssetsPuller**, 全自动插拔管理器，其在“本地”缓存一个 `_assets `资源对象。`_assets` 纪录 modelhub 的摘要信息，包括模型下载链接，版本号，更新时间等。挑战者初始化时会自动创建这个资源对象，如果它已存在，这个重复的网络请求将被省略。`_assets` 通常有 2h 的有效时间。puller 在有效期内不会发起重复的网络请求，资源过期后它将自动维护 _assets 的健康状态。此外，你可以通过 `python main.py install --upgrade` 命令手动刷新缓存。