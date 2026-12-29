# EvidenceLens

Check whether quoted evidence exists in a source. Serve the folder locally with `python3 -m http.server 8181 --bind 127.0.0.1`. Open http://127.0.0.1:8181/ and replay the sample. It shows a supported statement, a conflicting date and an unknown. Sample mode uses fixed data with no network request.

## Direct inference

On your own trusted copy, expand Live analysis, supply an enabled model ID and your own Nebius Token Factory key. Use public text only. Sending the form can incur inference charges. The browser posts directly to the Token Factory chat completions endpoint. There is no router. The app clears the key field when sending. Browser network permissions and provider CORS support are required. Live calls remain unverified.

The model returns verdicts and passages in claim order. Each quote must match a literal substring to appear as evidence. An offline check injected an invented quote and confirmed suppression. Exact text can still be irrelevant or misleading. Review each interpretation against context.

OpenAI Codex assisted with implementation, writing and local checks.

## Optional Tavily search

On a trusted copy, enter a public query and Tavily key under Find a source. Choose one of up to three snippets. Verify the source link before analysis. Only the selected snippet is checked, not the entire original document. Editing the text clears attribution. This integration needs live credentials for validation.
