# JobGuard Helper with Ollama

The JobGuard website can chat with an Ollama model running on the same computer. It uses qwen3:8b by default. The chatbot is separate from the trained Linear SVM: it can discuss warning signs and the project, but it does not make the SVM prediction or verify employers.

## Run the website chatbot

1. Install and open Ollama.
2. Make sure qwen3:8b is available in Ollama.
3. In a terminal in the JobGuardAI project folder, start the website:

   ```powershell
   .\.venv\Scripts\python.exe app.py
   ```

4. Open http://127.0.0.1:8000 and choose **Chat with JobGuard**.

The website sends recent chat messages to Ollama's local API at 127.0.0.1:11434. The app does not send them to an online AI service. Messages remain in the page until cleared or you leave it.

To use another model, set JOBGUARD_OLLAMA_MODEL before starting app.py. For example:

```powershell
$env:JOBGUARD_OLLAMA_MODEL = "qwen3:8b"
.\.venv\Scripts\python.exe app.py
```

No custom Ollama model file is required. The helper provides educational guidance, not verified facts about an employer. Never send it passwords, bank details, or identity documents.
