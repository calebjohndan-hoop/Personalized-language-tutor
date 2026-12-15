# Personalized Language Tutor

An AI language tutor built on the OpenAI API. It takes a spoken audio clip, transcribes it, translates it into a target language, checks the grammar of the translation, and gives pronunciation feedback.

## How it works

| Step | What happens | Model |
|------|--------------|-------|
| 1. Transcribe | Converts `data/sample.wav` to English text | `whisper-1` |
| 2. Translate | Translates the transcript into a target language (French by default) | `gpt-4o-mini` |
| 3. Grammar check | Corrects the translation and explains each change | `gpt-4o-mini` |
| 4. Pronunciation | Compares the transcript to the reference sentences with a local word-level diff, then has the model explain the differences | `difflib` + `gpt-4o-mini` |

## Quick start

```bash
git clone https://github.com/calebjohndan-hoop/Personalized-language-tutor.git
cd Personalized-language-tutor
pip install -r requirements.txt
cp .env.example .env        # then add your OpenAI API key to .env
jupyter notebook notebook.ipynb
```

Run the cells top to bottom. The notebook stops with a clear error if the API key or audio file is missing.

## Project structure

```
.
├── notebook.ipynb      # the full pipeline
├── data/sample.wav     # sample audio (Harvard sentences)
├── images/app.jpg      # notebook header image
├── requirements.txt
├── .env.example        # template for your API key
└── .gitignore          # keeps .env and other local files out of git
```

## Example output (translation step)

> L'odeur rance de vieille bière persiste. Il faut de la chaleur pour faire ressortir l'odeur. Un bain froid restaure la santé et l'entrain.

Change `target_language` in the translation cell to use another language.

## Limitations

- Whisper returns text, not sounds, so this cannot score individual phonemes. Pronunciation feedback is based on how closely the transcript matches the reference sentences, which is a useful signal but not a full pronunciation assessment.
- The reference sentences are hardcoded for the included sample audio. If you swap in your own recording, update `target_text` in the pronunciation cell.
- Each run makes several paid OpenAI API calls.

## Security

Your API key is read from the `OPENAI_API_KEY` environment variable (or a local `.env` file). `.env` is git-ignored. Never commit a real key.

## Acknowledgements

The project brief and sample data come from a DataCamp guided project.
