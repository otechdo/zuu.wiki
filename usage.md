Use `zuu init` first and use your versioning tools.


## Track repository

```bash
git|hg init
zuu init
```

## Hook call by they command

```sh
git|hg add .
git|hg commit -m "commit msg"
```

## Detect language

```bash
zuu
zuu --watch
```

## Rust language checkup

```bash
zuu --rust
zuu --rust --watch
```

## Go language checkup

```bash
zuu --go
zuu --go --watch
```


### Files

- `docker-compose.yml`  Use docker
- `Cargo.toml`  Use zuu for rust 
- `go.mod`  Use zuu for go   


## Using docker compose

```yaml
version: '3'
services:
  zuu:
    environment:
      TERM: xterm-color
    image: taishingi/zuu:latest
    volumes:
      - .:/app
    entrypoint: ["/app/zuu.sh"]
```

### Run tests

```bash
docker-compose up
```

### Stop tests container

```bash
docker-compose down
```

## GitHub workflow

```yaml
name: zuu
on:
  push:
    branches: [ "main" , "master" , "develop" ]
  pull_request:
    branches: [ "main",  "master" , "develop" ]
env:
  CARGO_TERM_COLOR: always
  TERM: xterm-256color
jobs:
  zuu:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - name: deps
      run: cargo install cargo-audit zuu 
    - name: zuu
      run: git clone <repo_url> app && cd app &&  git checkout "${GITHUB_REF##*/}"  && zuu
```