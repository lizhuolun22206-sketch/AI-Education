# Physics Lab Notebook

[中文说明](README.md)

Use the notebook to record university physics lab readings, show your calculations, and revise your work with feedback. Teachers can assign labs to a class and review the submitted versions of a student's work.

## Run locally

Use Python 3.11 or newer. From the repository root, create and activate a virtual environment, then run:

```sh
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --host 127.0.0.1 --port 8002
```

Open `http://127.0.0.1:8002/?lang=en` or choose **English** in the header. The notebook remembers your language in this browser. The experiment directory accepts English names and keywords. Some textbook materials, exercises, and reference entries are available in the original Chinese.

## Work through a lab

1. **Record.** Choose an experiment and enter or import your readings. The sample readings are simulated teaching data.
2. **Calculate.** Enter your result, units, and calculation steps. Check the observations and conditions that apply to your measurements.
3. **Feedback.** Review the evidence, record changes, and return to Calculate to check the revision.

To join or manage a class, open **Classroom**. Teachers see the versions their students choose to submit. Draft readings in the notebook are stored in the current browser session.

The default setup uses local feedback rules. Keep any model API keys and account databases out of the repository.
