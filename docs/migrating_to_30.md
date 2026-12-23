# Migrating to Bento v30

## 1. Update the Bento environment

Source the Bento virtual environment and update `bentoctl` dependencies:

```bash
source env/bin/activate
pip install -U pip
pip install -r requirements.txt
```


## 2. Pull latest Docker containers and stop Bento

```bash
./bentoctl.bash stop
./bentoctl.bash pull
```

## 3. (Optional) Configure the Bento Public announcement banner

Bento Public can now show an announcement banner, loaded from the GitHub issues of a repository you choose.
Three new variables control it:

- `BENTO_PUBLIC_BANNER_FEED_SOURCE` (default `''`): the GitHub API URL of the repository's issues. When empty, no
  banner is shown. The banner shows the newest open issue with the `announcement` label.
- `BENTO_PUBLIC_BANNER_FEED_TOKEN` (default `''`): bearer token sent in the `Authorization` header when calling
  `BENTO_PUBLIC_BANNER_FEED_SOURCE`. Needed for private repositories or to avoid GitHub's unauthenticated rate
  limits; a fine-grained token with read-only access to issues is enough. When empty, requests are unauthenticated.
- `BENTO_PUBLIC_BANNER_CACHE_TTL` (default `3600`): how many seconds the announcement is cached before Bento
  Public checks GitHub again. It must be a whole number of seconds. If it is unset or invalid, the default is used.

To turn on the banner, add the following to `local.env`:

```bash
# local.env
BENTO_PUBLIC_BANNER_FEED_SOURCE='https://api.github.com/repos/<owner>/<repo>/issues'
BENTO_PUBLIC_BANNER_FEED_TOKEN='<token>'
BENTO_PUBLIC_BANNER_CACHE_TTL=3600
```

## 4. Restart Bento

```bash
./bentoctl.bash start
```

