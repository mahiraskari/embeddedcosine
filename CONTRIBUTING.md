# Contributing to embeddedcosine

Thanks for wanting to help. Bug fixes, new features, docs and ideas are all welcome.

## Before you start

- **Small fixes** (typos, obvious bugs, docs): just open a pull request.
- **Bigger changes** (new features, new endpoints, changes to the map or search): open an issue first so we can
  agree on the approach before you spend time on it.
- Look for issues labelled `good first issue` if you want somewhere to start.

## Setting up

Follow [Run it locally](README.md#run-it-locally) in the README. You need Python 3.12 (3.11 also works),
Node.js 20.19+ and a free Supabase project for sign-in.

If you only want to work on maps and search, the **local** branch is easier to run: it has no accounts and needs no
Supabase project. See [Branches](#branches) for where to send your pull request.

## Branches

| Branch | What it is | Send pull requests here when |
|--------|------------|------------------------------|
| `main` | The hosted version at embeddedcosine.com | Almost always. New features and fixes go here first |
| `local` | A version without accounts or limits, for running on your own machine | The change only affects the local version (for example its README or setup) |

Changes that land on `main` are ported to `local` by the maintainer, so you do not need to open two pull requests.

## Making a change

1. Fork the repo and create a branch from `main` with a short, descriptive name, for example `fix-search-empty-query`
   or `radial-layout`.
2. Make your change. Keep each pull request focused on one thing.
3. Check it before you push:

   ```bash
   # frontend
   cd frontend
   npm run lint      # must have no errors (existing warnings are fine)
   npm run build

   # backend: start it and try the parts you changed
   cd backend
   uvicorn main:app --reload
   ```

4. Open a pull request against `main` and fill in the template. Screenshots or a short clip help a lot for anything
   you can see on the map.

GitHub Actions runs the same lint and build checks on every pull request.

## Code style

- **Frontend:** React function components and hooks, following the existing ESLint config. UI text is lowercase.
- **Backend:** FastAPI routers in `backend/routers/`, reusable logic in `backend/services/`. Validate user input at
  the router (see the `_SAFE_ID` checks and size limits in `routers/search.py`).
- Comment *why* something is done, not what each line does.

## Things not to commit

- Real `.env` files or any keys. Use the `.env.example` files.
- Datasets or build output (`data/`, `backend/data/projects/`, `frontend/dist/`). The only data in the repo is
  the demo map in `backend/data/demo/` and the small `backend/data/test_media.csv` test file.

## Security issues

Please do not open a public issue for security problems. Report them privately through
[GitHub's security advisories](https://github.com/mahiraskari/embeddedcosine/security/advisories/new).

## License

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).
