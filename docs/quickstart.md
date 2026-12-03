# Run the Physics Lab Notebook

Browse [`/experiments`](http://127.0.0.1:8000/experiments) after starting the server. Choose a subject or textbook, open a lab, and select a practice level. All sample readings are simulated. See the [knowledge sources](knowledge-sources.md) for the textbook crosswalk and references.


Use Python 3.11 or newer. The first startup downloads dependencies. For the English interface, choose **English** in the header. Some materials remain in Chinese.

1. Extract the entire project to a folder you can write to.
2. On macOS, double-click `start.command`. On Linux or macOS, you can instead open a terminal in this folder and run `sh start.sh`. On Windows, double-click `start.cmd`.
3. Wait for the server to start, then open **http://127.0.0.1:8000** in your browser. Keep the terminal open. Press `Ctrl+C` in that terminal to stop.

The launcher installs packages only inside the project's `.venv` folder. It creates `.env` from `.env.example` only when `.env` does not already exist. The supplied configuration sets `ENABLE_LLM=false`, so all local features work without a model account. Later launches reuse the environment; dependency installation is repeated if the dependency files change.

## Try the whole workflow

1. Open **Start a lab** and choose an experiment under **Change lab or draft settings**. You can use the generated record ID or edit it.
2. On **Record**, enter your readings or load a teaching sample. On **Calculate**, enter your result, units, and steps.
3. Choose **View feedback**. Review the evidence, record your revision, then go back to Calculate to check it again.
4. Open **History** to resume or download a saved record. Open **Reference** for background and measurement guidance, or **Classroom** to join a class or assign labs.

See [accessibility](accessibility.md) for keyboard controls and [the classroom guide](classroom.zh-CN.md) for teacher and student accounts.

## Optional model mode

Edit `.env` in a text editor:

```dotenv
ENABLE_LLM=true
OPENAI_API_KEY=your_key_here
OPENAI_MODEL=gpt-5-mini
```

Use a model available to your account that supports the app's structured response format, then restart the server. The key stays on the server. The app displays whether each diagnosis used a model, local rules, or a fallback. Set `ENABLE_LLM=false` to disable model requests. Model requests include the submitted evidence; avoid entering information you do not intend to send.

## Data and common fixes

- **Saved work:** local sessions live in `data/adaptive_tutor.db`. Stop the server before backing up the `data` folder. A downloaded session JSON is a readable export; there is no JSON import operation.
- **Port already in use:** on macOS/Linux run `TUTOR_PORT=8001 sh start.sh`. In Windows Command Prompt, run `set TUTOR_PORT=8001` and then `start.cmd`. Open `http://127.0.0.1:8001`.
- **Python missing or too old:** install Python 3.11 or newer, reopen the terminal, and rerun the launcher. If an old `.venv` already exists, rename that folder before retrying.
- **No module named venv:** install your operating system's Python venv component, then rerun. The launcher does not install system software.
- **Page will not open:** wait for the terminal's server startup message; use `http://`, confirm the port, and check that the terminal is still running. Do not open `app/static/index.html` directly as a file.
- **Need a manual install:** use the commands in the [repository README](../README.md).

The launch scripts bind to `127.0.0.1` by default. See [deployment](render-deployment.zh-CN.md) for a shared installation with persistent storage.
