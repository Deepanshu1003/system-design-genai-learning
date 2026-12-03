# Git Workflow

Run these commands from the repository root:

```bash
cd /Users/deepanshu/Desktop/Study/System_design
git init
git add .
git commit -m "Create system design and GenAI learning repository"
```

Create an empty repository on GitHub, then connect and push it:

```bash
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repository>.git
git push -u origin main
```

For future daily notes:

```bash
git status
git add daily/ system-design/ genai/ governance-control-plane/ projects/
git commit -m "Add daily AI learning notes"
git push
```

## Useful checks before committing

```bash
find . -name '*.md' -not -path './.git/*' | sort
git diff --check
git status
```

## Recommended `.gitignore`

Do not commit API keys, local environments, model weights, datasets, or generated secrets. Keep credentials in environment variables or a local secrets manager.
