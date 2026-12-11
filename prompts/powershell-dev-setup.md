Create a `script-setup.ps1` file at the repository root.

It should set up the development environment for this repository.

The goal is to make the two commands needed to set up the development environment `git clone` and running `script-setup.ps1`.

It must include:
- Copying `.env.example` to `.env`
- Installing dependencies (even when using Docker, as some tasks may require local dependencies)
- Starting the stack

It should also:
- Install Git hooks if this repository has them.

Requirements:
- No comments in the final script.
- The script itself must not be documented.

Example:
```ps1
Copy-Item ".env.example" ".env"
npm ci
npx playwright install chromium webkit
docker compose --profile dev up --build --watch
```