# Ollama Server and API Testing

[Back to main guide](../README.md)

## Ollama Server Check

When you launch the Ollama app, the server usually starts automatically. The default address is:

```text
http://localhost:11434
```

If connection fails, launch the Ollama app or run the following command in a separate terminal:

macOS:

```bash
ollama serve
```

Windows PowerShell:

```powershell
ollama serve
```

If the server is already running, you may see a "port in use" message. This is usually not a problem.

## 1. Check Local Model List

macOS:

```bash
curl http://localhost:11434/api/tags
```

Windows PowerShell:

```powershell
Invoke-RestMethod http://localhost:11434/api/tags
```

If you see the default model `gemma4:e4b`, model preparation is complete. For 8GB memory devices, seeing `gemma4:e2b` is also fine.

If only `gemma4:latest` appears and `gemma4:e4b` is not listed, the Ollama API's model name check may fail. For event preparation, run `ollama pull gemma4:e4b` once more to match the explicit tag. If you need to proceed immediately, change the `"model"` value in the API examples below to `gemma4:latest`.

## 2. Ollama Chat API Test

macOS:

```bash
curl http://localhost:11434/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gemma4:e4b",
    "messages": [
      {
        "role": "user",
        "content": "This is a setup test. Please respond in one sentence."
      }
    ],
    "stream": false
  }'
```

Windows PowerShell:

```powershell
$body = @{
  model = "gemma4:e4b"
  messages = @(
    @{
      role = "user"
      content = "This is a setup test. Please respond in one sentence."
    }
  )
  stream = $false
} | ConvertTo-Json -Depth 5

Invoke-RestMethod `
  -Uri http://localhost:11434/api/chat `
  -Method Post `
  -ContentType "application/json" `
  -Body $body
```

## 3. OpenAI-Compatible API Test

Some tools require an OpenAI-style API address. In that case, the base URL is:

```text
http://localhost:11434/v1
```

macOS:

```bash
curl http://localhost:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gemma4:e4b",
    "messages": [
      {
        "role": "user",
        "content": "Say this is a local Ollama test."
      }
    ],
    "stream": false
  }'
```

Windows PowerShell:

```powershell
$body = @{
  model = "gemma4:e4b"
  messages = @(
    @{
      role = "user"
      content = "Say this is a local Ollama test."
    }
  )
  stream = $false
} | ConvertTo-Json -Depth 5

Invoke-RestMethod `
  -Uri http://localhost:11434/v1/chat/completions `
  -Method Post `
  -ContentType "application/json" `
  -Body $body
```

If a tool requires an API key, you can often use an arbitrary value like `ollama`. Ollama's local OpenAI-compatible API typically does not use this value for actual authentication.

## Next Steps

If the API test succeeded, check [Google Antigravity 2.0 and CLI Preparation Guide](./07-google-antigravity.md) if you need a code editor or agent tool, then proceed to [Final Checklist and Troubleshooting](./10-checklist-troubleshooting.md).
