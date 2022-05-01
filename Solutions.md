> You may be surprised by the lack of a `pass rate` in the following table, but if you have run the `hcaptcha-challenger` demo, you will see that it is almost impossible to fail a challenge, i.e. the `pass rates` for the various solutions provided by `hcaptcha-challenger` are almost close to THE ONE.

## YOLOv5(onnx)

The following table shows the average solving time of the `hCAPTCHA` challenge for 30 rounds (one round for every 9 challenge images) of mixed categories processed by onnx models of different sizes.

- Use of the `YOLOv5n6(onnx)` embedded scheme to obtain solution speeds close to the limit.
- Use of the `YOLOv5s6(onnx)` embedded solution, which allows for an optimal balance between stability, power consumption, and solution efficiency.

|                         model(onnx)                          | avg_time(s) | model_size(MB) |
| :----------------------------------------------------------: | :---------: | :------: |
| [yolov5n6](https://github.com/QIN2DIM/hcaptcha-challenger/wiki/Gallery#yolov5n6onnx) |  **0.71**   | **12.4** |
| [yolov5s6](https://github.com/QIN2DIM/hcaptcha-challenger/wiki/Gallery#yolov5s6onnx) |    1.422    |   48.2   |
|                           yolov5m6                           |    3.05     |   136    |

## SK-IMAGE

The following table shows the speed statistics of solving for **specific labels** using image segmentation in the same experimental setting.

- The solving time is negligible using the `rainbow` method, which is as fast as taking a dictionary value.
- The advantage of the `base` method is that it does not rely on any external model and can perform tasks in a variety of low-configuration containers through image processing alone.

|                       method(SK-IMAGE)                       | avg_time(ms) | size(MB) |
| :----------------------------------------------------------: | :----------: | :------: |
| [vertical river (base)](https://github.com/QIN2DIM/hcaptcha-challenger/issues/5) |     2883     |  **/**   |
| [airplane in the sky flying left (base)](https://github.com/QIN2DIM/hcaptcha-challenger/issues/9) |      30      |  **/**   |
| [vertical river (rainbow)](https://github.com/QIN2DIM/hcaptcha-challenger/issues/12) |    **/**     |   0.58   |
| [airplane in the sky flying left (rainbow)](https://github.com/QIN2DIM/hcaptcha-challenger/issues/12) |    **/**     |   0.58   |
| [airplanes in the sky that are flying to the right (rainbow)](https://github.com/QIN2DIM/hcaptcha-challenger/issues/27) | **/** | 0.58 |

## ResNet-Minimize(onnx)
|                       challenge                       | filter | model_size(KB) |
| :----------------------------------------------------------: | :----------: | :------: |
| [elephants drawn with leaves (rainbow)](https://github.com/QIN2DIM/hcaptcha-challenger/issues/36) | de-stylized | 294 |
| [seaplane (base)](https://github.com/QIN2DIM/hcaptcha-challenger/issues/37) | **/** | 294 |