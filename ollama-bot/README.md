# JobGuard Helper with Ollama

The JobGuard website can chat with an Ollama model running on this computer. It is currently configured to use `qwen3:8b`, which you already have installed. The chatbot is separate from the website’s trained Linear SVM: it can discuss warning signs and the project, but it does not make the SVM prediction or verify employers.

## Run the website chatbot

1. Open the Ollama app and leave it running.
2. In a PowerShell terminal, check that `qwen3:8b` appears in `ollama list`.
3. In VS Code, open a terminal in the `JobGuardAI` project folder and run:

   ```powershell
   .\.venv\Scripts\python.exe app.py
   ```

4. Open `http://127.0.0.1:8000` and choose **Chat with JobGuard**.

The website server sends the recent chat messages to Ollama’s local API at `127.0.0.1:11434`. No Ollama API key or online service is needed. Messages stay in the page until you clear the chat or leave it.

If you want to use a different Ollama model later, set `JOBGUARD_OLLAMA_MODEL` in the terminal before starting `app.py`, for example:

```powershell
$env:JOBGUARD_OLLAMA_MODEL = "qwen3:8b"
.\.venv\Scripts\python.exe app.py
```

You can still create the optional `jobguard-bot` custom model with `Modelfile`, but the website does not require it.

The helper gives educational guidance, not verified facts about a specific employer. Never send it passwords, bank details, or identity documents.
