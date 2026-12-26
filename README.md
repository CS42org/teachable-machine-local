# Teachable Machine on your own computer

Train an image model in [Google Teachable Machine](https://teachablemachine.withgoogle.com/), then run it locally in Python with your webcam. The sample model here tells a mouse from a keyboard.

The window shows the full webcam picture. A dashed square marks the part the model sees, and the predicted class and its confidence appear in the corner.

## Run it

You need a webcam and Python 3.9 to 3.11. The versions in `requirements.txt` are fixed on purpose: newer TensorFlow versions often fail to open the `keras_model.h5` file that Teachable Machine exports.

```bash
git clone https://github.com/CS42org/teachable-machine-local.git
cd teachable-machine-local
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python TM_Fix.py
```

On a Mac or Linux, activate with `source .venv/bin/activate` instead. Press **Esc** to close the window.

You can also open `TM_Fix.ipynb` in Jupyter. It holds the same code.

## Use your own model

1. In Teachable Machine, choose **Export Model**, then **Tensorflow**, then **Keras**, and download the file.
2. Put your `keras_model.h5` and `labels.txt` in this folder, in place of the samples.
3. Run `python TM_Fix.py` again.

## If something goes wrong

| Problem | Fix |
|---|---|
| "Could not open webcam." | The script opens the second camera. With one webcam, change `cv2.VideoCapture(1)` to `cv2.VideoCapture(0)` in `TM_Fix.py`. |
| The model file is not found on Linux | The script looks for `keras_Model.h5`, with a capital M. Change `MODEL_PATH` to `keras_model.h5`. |
| `pip` cannot find TensorFlow 2.12.1 | Your Python is too new. Use Python 3.11 or earlier. |

## What is in the repo

| File | What it is |
|---|---|
| `TM_Fix.py` | The webcam script |
| `TM_Fix.ipynb` | The same code as a notebook |
| `keras_model.h5`, `labels.txt` | The sample model and its two class names |
| `requirements.txt` | The versions that work together |

## Licence

[MIT](LICENSE)
