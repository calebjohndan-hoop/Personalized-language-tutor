# Personalized Language Tutor (OpenAI API Project)

An AI language tutor that transcribes speech, translates it, checks grammar and gives pronunciation feedback.

## Features
- Speech-to-text with Whisper-1
- Translation with GPT-4o-mini (translation only, no chatter)
- Grammar check and corrections on the translated text
- Pronunciation feedback: a local word-level diff against the reference sentences, explained by GPT-4o-mini

## Setup
```bash
pip install -r requirements.txt
cp .env.example .env      # then put your OpenAI key in .env
jupyter notebook notebook.ipynb
```

The key is read from the `OPENAI_API_KEY` environment variable. Never commit `.env`.

## Notes
Whisper returns text only, so true phoneme-level pronunciation scoring is not possible with this pipeline. The feedback is based on how closely the transcript matches the reference sentences.

Sample audio (`data/sample.wav`) contains Harvard sentences.
