# IntraDesign

Interior design ideas from a text prompt (2023). A Flask app sends your description of a room to OpenAI's image generation API and shows the designs it returns.

## Run

```bash
pip install flask openai requests pillow
export OPENAI_API_KEY=...
python app.py
```

Open http://127.0.0.1:5000 and describe the room you want.
