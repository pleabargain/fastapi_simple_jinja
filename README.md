# fastapi_simple_jinja
* inspired by https://www.youtube.com/watch?v=IxXtDOI9RUo

Basically I took this code
* https://github.com/ianrufus/youtube/tree/main/fastapi-forms-file-upload

# URL for this repo
https://github.com/pleabargain/fastapi_simple_jinja

# URLs in the app
* http://127.0.0.1:8000/awesome
* http://127.0.0.1:8000/basic

## documentation
* http://127.0.0.1:8000/docs#/default/post_basic_form_basic_post
* http://127.0.0.1:8000/docs


# issue
* https://app.diagrams.net/?src=about#G14VeSCuQOn5kZkIoHJReGhElBJ9D8sAJi
Not getting the next screen as per video: https://www.youtube.com/watch?v=L4WBFRQB7Lk


# requires

* fastapi == 0.85.0
* uvicorn == 0.18.3
* python-multipart == 0.0.5

# TODO
* load a JSON file and render ALL conents to HTML
    * if too many rows then paginate
* Create a template for a 
    * simple table
        * if too many rows then paginate
    * simple search
        * global search (walk the whole db)
        * search by model names
    * add data to db (session)
    * simple form to take in user email and password
        * should check against existing user db! :)
    * simple form to register a user (good exercise)

# errors
Trying to get fastapi to restart, I got an error
```
ERROR:    [Errno 10048] error while attempting to bind on address ('127.0.0.1', 8000): only one usage of each socket address (protocol/network address/port) is normally permitted

```

working  fix for me
```
(windows)
Run resmon for resource monitor dialog

On Network tab search for Listening ports section

Look for the one taking 8000 port (my case: python.exe)

taskkill.exe /PID 17280 /F
```

here's how I found that FASTAPI apparently was stil running
```netstat -aon | findstr :8000```

how to kill PID on windows.
```taskkill.exe /PID {PIDINQUESTION} /F ```


## Security reminders for contributors

Please follow these practices so this repository stays safe to share:

- **Never commit secrets.** API keys, tokens, passwords, private keys, certificates and service-account files do not belong in git.
- **Keep real values in a local `.env` file** that is listed in `.gitignore`. Commit only a `.env.example` with placeholder values.
- **Do not commit virtual environments or installed libraries** (`venv/`, `env/`, `node_modules/`). List dependencies in `requirements.txt` or `package.json` instead.
- **Check `.gitignore` before your first commit** so env files, keys, caches, logs and build output are never staged.
- **Treat any committed secret as compromised.** Revoke or rotate it at the provider straight away. Deleting it in a later commit does not remove it from git history.
- **Scan for secrets before you push.** Run a scanner such as Betterleaks or Gitleaks locally, or as a pre-commit hook or CI step.
- **Review what you are about to commit** with `git status` and `git diff --staged`.
- **Use separate, least-privilege keys** for development and production, and prefer environment variables or a secrets manager.
