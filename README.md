# Physics Lab Notebook

[中文说明](README.zh-CN.md)

Use the notebook to record university physics lab readings, show your calculations, and revise your work with feedback. Teachers can assign labs to a class and review each student’s submitted revisions. The project includes 128 lab topics, simulated datasets, and practice questions.

## Run locally

Use Python 3.11 or newer. From the repository root, create and activate a virtual environment, then run:

```sh
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --host 127.0.0.1 --port 8002
```

Open `http://127.0.0.1:8002/?lang=en` or choose **English** in the header. The experiment directory accepts English names and keywords. Some textbook materials, exercises, and reference entries are shown in the original Chinese. The [startup guide](docs/quickstart.md) covers the included launch scripts and optional model configuration.

## Work through a lab

1. **Record.** Choose an experiment and enter or import your readings. The sample readings are simulated teaching data.
2. **Calculate.** Enter your result, units, and calculation steps. Check the observations and conditions that apply to your measurements.
3. **Feedback.** Review the evidence, record changes, and return to Calculate to check the revision.

To join or manage a class, open **Classroom**. Teachers see the versions their students choose to submit. Draft readings in the notebook are stored in the current browser session.

The default setup uses local feedback rules. Keep any model API keys and account databases out of the repository.

## Repository layout

- [`app/`](app/) contains the FastAPI service, interface files in `app/static/`, and teaching materials in `app/data/`.
- [`tests/`](tests/) contains the Python and JavaScript checks. [`examples/`](examples/) contains sample inputs.
- [`docs/`](docs/) contains setup, classroom, and deployment guides. [`archive/`](archive/) contains an earlier frontend snapshot.

## Contributors

This project is a collaboration between [Taoenze0107](https://github.com/Taoenze0107) and [lizhuolun22206-sketch](https://github.com/lizhuolun22206-sketch). See the [original repository](https://github.com/Taoenze0107/AI-Education) for the project’s earlier history.
