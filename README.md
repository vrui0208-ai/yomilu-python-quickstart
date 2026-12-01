# Yomilu Python quickstart

Send a chat request to the Yomilu OpenAI-compatible API with the Python SDK.

Install the SDK with `pip install openai`. Set the environment variables `YOMILU_API_KEY` and `YOMILU_MODEL_ID` using the dashboard and model catalog.

```python
import os
from openai import OpenAI

client = OpenAI(base_url="https://www.yomilu.ai/v1", api_key=os.environ["YOMILU_API_KEY"])
response = client.chat.completions.create(
    model=os.environ["YOMILU_MODEL_ID"],
    messages=[{"role": "user", "content": "Reply with OK"}],
)
print(response.choices[0].message.content)
```

- [Developer guide](https://www.yomilu.ai/en/developers#python-openai-sdk)
- [Model catalog](https://www.yomilu.ai/pricing?lang=en)
- [Token cost calculator](https://www.yomilu.ai/en/tools/token-cost-calculator)
