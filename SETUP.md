# Bekalu Adane — GitHub Profile README

## 1. Create the special profile repository

1. Sign in to GitHub as **Bekalu1997et**.
2. Create a **public** repository named exactly `Bekalu1997et`.
3. GitHub should indicate that this is a special profile repository.
4. Do not initialize it with a README if you plan to upload these files as-is (or merge carefully if one already exists).

## 2. Upload the files

Copy the contents of this folder into the root of that repository, preserving this structure:

```text
Bekalu1997et/
├── README.md
└── .github/
    └── workflows/
        └── snake.yml
```

Commit the files to the `main` branch. Your profile README should then appear at:
https://github.com/Bekalu1997et

## 3. Enable the contribution snake

1. Open the repository's **Settings → Actions → General**.
2. Under **Workflow permissions**, allow the workflow to have read and write permissions.
3. Save the setting.
4. Open the **Actions** tab and select **Generate contribution snake**.
5. Choose **Run workflow** once.
6. After it succeeds, GitHub creates/updates the `output` branch. The snake image can take a short time to appear in the README.

The workflow also runs daily and after pushes to `main`.

## 4. Personalize your profile

Edit `README.md`:
- In **Languages, Tools & Technologies**, remove technologies you do not use and add your actual skills.
- In **Currently learning**, add what you are studying now.
- In **Connect with Me**, uncomment the LinkedIn, Telegram, and email examples you want, then replace the placeholder URLs with your real links. Remove platforms you do not use.

The GitHub stats cards are generated from your public GitHub activity. Some stats services can occasionally be unavailable or rate-limited; the rest of your profile will still work.

## 5. Important notes

- No paid GitHub plan or Student Developer Pack is required for this setup.
- The contribution snake visualizes the contribution graph GitHub makes available; it does not create contributions.
- Your README currently lists a starter set of common technologies as editable examples. Keep only the ones that honestly reflect your skills.
