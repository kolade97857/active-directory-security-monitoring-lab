# GitHub publishing guide

Suggested repository name: `active-directory-security-monitoring-lab`.

## Option A — GitHub website

1. Create a new repository with the suggested name.
2. Extract the project ZIP on your computer.
3. Open the extracted `Project-6-Active-Directory-Security-Monitoring-Lab` folder.
4. Upload the folder contents (including `README.md`, `architecture`, `config`, `detection-rules`, `docs`, `dashboard`, and `evidence`) to the repository root.
5. Confirm that the root `README.md` renders and that the images in `evidence/highlights/` appear.

## Option B — Git command line

Open PowerShell inside the extracted project folder and run:

```powershell
git init
git add .
git commit -m "Add Active Directory security monitoring lab"
git branch -M main
git remote add origin https://github.com/<your-account>/active-directory-security-monitoring-lab.git
git push -u origin main
```

Replace `<your-account>` with your GitHub username and use the exact repository URL GitHub provides.

## Before making the repository public

- Review the full screenshot archive for any hostnames, usernames, paths, IPs, or UI details you do not want public. The current screenshots show lab-only internal addresses and a local Windows profile name; no readable password was included in the curated highlights.
- Do not add real credentials, secrets, licence files, production logs, or real user data.
- Consider starting with a private repository, reviewing every screenshot, then switching visibility to public.
- Add a licence only if you want to grant reuse rights; this package intentionally does not select one for you.
