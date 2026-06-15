# jihoonjang.github.io

Personal academic homepage built with the Academic Pages Jekyll template.

## Local preview

On Ubuntu/Debian, install the native build prerequisites first:

```bash
sudo apt install ruby-dev build-essential
```

Install Ruby dependencies once:

```bash
bundle config set --local path vendor/bundle
bundle install
```

Run the local server:

```bash
bundle exec jekyll serve -l -H localhost
```

With VS Code Remote SSH, forward port `4000` and open:

```text
http://localhost:4000
```

## Publish

Push this directory to a public GitHub repository named `jihoonjang.github.io`.
GitHub Pages will serve it at:

```text
https://jihoonjang.github.io
```
