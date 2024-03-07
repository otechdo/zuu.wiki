[![zuu](https://github.com/otechdo/zuu/actions/workflows/zuu.yml/badge.svg?branch=main)](https://github.com/otechdo/zuu/actions/workflows/zuu.yml)

```bash
cargo install cargo-audit zuu 
```

## Archlinux install

![Aur version](https://img.shields.io/aur/version/zuu?style=social "Aur version")
![Aur last modified](https://img.shields.io/aur/last-modified/zuu?style=social "Aur last modified")
![Aur votes](https://img.shields.io/aur/votes/zuu?style=social "Aur votes")
![Aur maintainer](https://img.shields.io/aur/maintainer/zuu?style=social "Aur maintainer")
![Aur license](https://img.shields.io/aur/license/zuu?style=social "Aur license")

```bash
paru -S zuu
```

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
    branches: [ "master" , "develop" ]
  pull_request:
    branches: [ "master" , "develop"  ]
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
      run: git clone https://github.com/otechdo/zuu && cd zuu &&  git checkout "${GITHUB_REF##*/}"  && zuu &&  exit 0 || exit 1
```

