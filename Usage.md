> [PyPi tutorial (dev)](https://github.com/QIN2DIM/hcaptcha-challenger/issues/226)

1. **Clone the project code in the way you like.**

2. **Execute the following command in the project root directory.**

   ```bash
   # hcaptcha-challenger
   pip install -r ./requirements.txt
   ```

3. **Download Project Dependencies.**

   The implementation includes downloading the `YOLOv5` object detection model and detecting `google-chrome` in the current environment.

   If `google-chrome` is missing please follow the [prompts](https://github.com/QIN2DIM/hcaptcha-challenger/wiki/Tour) to download the latest version of the client, if google-chrome is present you need to make sure it is up to date.

   Now you need to execute the `cd` command to access the  `src/` directory of project and execute the following command to download the project dependencies.

   ```bash
   # hcaptcha-challenger/src
   python main.py install
   ```

4. **Start the test program.**

   Check if `chromedriver` is compatible with `google-chrome`.

   ```bash
   # hcaptcha-challenger/src
   python main.py test
   ```

5. **Start the demo program.**

   If the previous test passed perfectly, now is the perfect time to run the demo!

   ```bash
   # hcaptcha-challenger/src
   python main.py demo
   ```