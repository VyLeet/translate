# translate

Tiny macOS CLI that builds the TranslateGemma prompt and runs it via `ollama run translategemma`.

Uses `osascript` (JXA) + Foundation to resolve language names/codes (e.g. `English` / `en`).

## Quickstart

1) Install Ollama and pull the model:
```bash
ollama pull translategemma
```
2) Put translate on your PATH:
```bash
mkdir -p ~/.local/bin
cp translate ~/.local/bin/translate
chmod +x ~/.local/bin/translate
```
3) Run:
```bash
translate English to French "Hello, how are you?"
echo "Hello, how are you?" | translate English to Ukrainian ""
```
