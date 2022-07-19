1. You can download ONNX models of different sizes by specifying the `model` parameter in the `install` command.

   - Download `yolov5s6` by default when no parameters are specified. 

   - The models that can be chosen are `yolov5n6`, `yolov5s6`, `yolov5m6`, `yolov6n`, `yolov6t`, `yolov6s`.

   ```bash
   # hcaptcha-challenger/src
   python main.py install --model=yolov6t
   ```

   Alternatively, you can upgrade all pluggable ONNX models with the `upgrade` parameter. 
   
   ```bash
   # hcaptcha-challenger/src
   python main.py install --upgrade 
   ```

   In hcaptcha-challenger, the pluggable ONNX models are single-task models, made from lightweight ResNet, named after assigned tasks, such as `seaplane` and `elephants drawn with leaves`, which you can see in the Releases of this project. 

2. You can run different yolo models by specifying the `model` parameter to compare the performance difference between them.

   - Similarly, when the `model` parameter is not specified, the `yolov5s6` model is used by default.

   - Note that you should use `install` to download the missing models before running the demo.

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

   [dev] Start the challenge in the specified language and the page elements will be replaced. Currently only `zh` and `en` are supported.

   ```bash
   # hcaptcha-challenger/src
   python main.py demo --lang=en  --target=discord --model=yolov6t