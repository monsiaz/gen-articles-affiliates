# gen-articles-affiliates

An old one-off Python script from 2024 that mass-produces French articles for affiliate sites: GPT-4o writes the titles, an outline and a long HTML article for each, and the script uploads every article to Google Drive as a `.docx` file.

## Input and output

Input, all set as variables at the top of `src/generate_articles.py`:

- `subject`: the topic, as a French paragraph
- `num_titles`: how many articles to write (8)
- `project_name`: the name of the Drive folder the script creates
- `drive_folder_id`: the parent Drive folder
- `temperature`: sampling temperature for titles and articles (0.4)

Output: one `.docx` per article in the new Drive folder. Each file holds a suggested SEO title, a meta description, a URL path and the raw HTML of the article. The script writes nothing to disk.

## Stack and requirements

- Python 3.8 or later
- `openai` 0.28 (the code calls `openai.ChatCompletion`, which version 1.0 removed), `python-docx`, `google-api-python-client`, `google-auth`
- An OpenAI API key with access to `gpt-4o`
- A Google Cloud service account with the Drive API enabled and write access to the parent folder

## Run

```bash
pip install -r requirements.txt
```

Put the OpenAI key on the first line of `keys.txt` and the service account key in `service_account.json`, both at the repository root. Git ignores both files. Edit the variables listed above, then:

```bash
python src/generate_articles.py
```

## Result

For each title the script asks for an outline, then for an article of at least 2,200 words in HTML (`<h1>`, `<h2>`, `<h3>`, `<p>`, `<strong>`). If the article comes back shorter, it asks for more text, up to three passes. It then asks for a title under 42 characters, a description under 126 characters and a URL path. The repository holds no sample output.

## Limits

- Nobody checks the text. The prompt asks the model for statistics and examples without giving it a source, so every figure in an article needs verification before publication.
- Each article costs between 5 and 9 paid `gpt-4o` calls.
- The subject, the folder name and the Drive folder ID are hard-coded for one site.
- The script needs the `openai` client pinned below 1.0.

## Licence

MIT, see `LICENSE`.
