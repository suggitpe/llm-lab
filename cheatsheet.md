# Cheetsheet

## Ollama
* `ollama list` to list all the downloaded models
* `ollama ps` to see all the currently running models
* `curl -s http://localhost:11434/api/tags | jq -r '.models[].name'` this should give you scriptable access to the models
