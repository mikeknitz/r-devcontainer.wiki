## In this page

- [Configurable options in commands](#configurable-options-in-commands)

Images (newest to oldest)

- [`knitz/r-devcontainer:r442-2024-11-04`](#knitzr-devcontainerr442-2024-11-04)
- [`knitz/r-devcontainer:r441-2024-10-25`](#knitzr-devcontainerr441-2024-10-25)
- [`knitz/r-devcontainer:r441-2024-09-23`](#knitzr-devcontainerr441-2024-09-23)
- [`knitz/r-devcontainer:r441-amd64-2024-09-18`](#knitzr-devcontainerr441-amd64-2024-09-18)
- [`knitz/r-devcontainer:r441-arm64-2024-09-18`](#knitzr-devcontainerr441-arm64-2024-09-18)
- [`knitz/r-devcontainer:r441-amd64-2024-09-09`](#knitzr-devcontainerr441-amd64-2024-09-09)


## Configurable options in commands

- `--name` = name of created container
- `-v` = bind mounting `host_dir:container_dir`
- `-w` = initial working directory in container
- `-p` = port mapping `host:container`
- `-d` = detached container running in background
  - Can attach a terminal with `docker exec <container-id> zsh`
- `-it` = Attach an interactive terminal
- `--rm` = Automatically stop & delete container when all terminals / processes done

~

Typically I'll bind mount the working directory into `/workspaces/` in the container and also set that as the working directory.

When using Windows, use `wsl` to enter a bash shell first before entering these commands.

<br>

## `knitz/r-devcontainer:r442-2024-11-04`

<br>

### Pull image

``` bash
docker pull knitz/r-devcontainer:r442-2024-11-04
```

<br>

### Usage from terminal

<br>

- Disposable container in background with rserver running
- `docker stop <container-id>` when done to stop & remove container

``` bash
docker run -d --rm \
  -v "$(pwd):/workspaces/$(basename "$(pwd)")" \
  -w "/workspaces/$(basename "$(pwd)")" \
  -p 8787:8787 \
  knitz/r-devcontainer:r442-2024-11-04 \
  start-rstudio
```

<br>

- Disposable container and open up a terminal
- Run `start-rstudio` inside container to start rserver
- Kill terminal to stop and delete container

``` bash
docker run -it --rm \
  -v "$(pwd):/workspaces/$(basename "$(pwd)")" \
  -w "/workspaces/$(basename "$(pwd)")" \
  -p 8787:8787 \
  knitz/r-devcontainer:r442-2024-11-04
```

<br>

- Named, persistent container in background with rserver running
- `docker stop <container-id>` when done to stop
- `docker start <container-id>` to start it again
- `docker rm <container-id>` to delete container

``` bash
docker run -d \
  --name "my-container" \
  -v "$(pwd):/workspaces/$(basename "$(pwd)")" \
  -w "/workspaces/$(basename "$(pwd)")" \
  -p 8787:8787 \
  knitz/r-devcontainer:r442-2024-11-04 start-rstudio
```

<br>

- Named, persistent container and open up a terminal
- Run `start-rstudio` inside container to start rserver
- Container will stop when this terminal is exited or use `docker stop`
- `docker start <container-id>` to start it again
- `docker rm <container-id>` to delete container

``` bash
docker run -it \
  --name "my-container" \
  -v "$(pwd):/workspaces/$(basename "$(pwd)")" \
  -w "/workspaces/$(basename "$(pwd)") \
  -p 8787:8787 \
  knitz/r-devcontainer:r442-2024-11-04
```

<br>

### Usage from VS Code

Using Dev Containers extension, add a `devcontainer.json` specification then VS Code command: `Dev Containers: Reopen in Container`, this should drop you in the container with the host's working directory mounted inside of `/workspaces`.

``` bash
# In project directory
mkdir .devcontainer
touch .devcontainer/devcontainer.json
```

`.devcontainer/devcontainer.json`

- `name`: Name that appears in VS Code
- `image`: image:tag to build container from
- `runArgs`: The --name argument will appear in list of docker containers when running `docker ps -a`. Port mapping seems to be done automagically in VS Code but you can specify here e.g., if running in terminal outside of VS Code.
- `customizations`: VS Code extensions to install by default inside of container
- `mounts`: Bind mounts, in addition to working directory from host
- `remoteUser`: User to connect as


``` json
{
  "name": "r-devcontainer-r442-2024-11-04",
  "image": "knitz/r-devcontainer:r442-2024-10-25",
  "runArgs": ["--name", "NAME-OF-CONTAINER-IN-DOCKER", "-p", "8787:8787"],
  "customizations": {
    "vscode": {
      "settings": {},
      "extensions": [
        "reditorsupport.r",
        "rdebugger.r-debugger"
      ]
    }
  },
  "mounts": [
    {
      "source": "/path/to/dir/on/host",
      "target": "/path/to/dir/in/container",
      "type": "bind"
    }
  ],
  "remoteUser": "ubuntu"
}
```

<br>

### Info

- Image built on 2024-11-05
- Architecture: `linux/amd64` or `linux/arm64` (cross-platform build)
- OS: Ubuntu 24.04 (Noble)
- R version: 4.4.2
- RSPM date: 2024-11-04
- Repo commit: 4a2ffe5c29559a424a5018e9176475e588ed943f
- `start-rstudio` starts rserver on port 8787, or `start-rstudio XXXX` to start on port XXXX

### Included software, configuration, and R packages

- RStudio server, Pandoc, and Quarto (built into base image `rocker/rstudio:4.4.2`)
- zsh as default shell for user `ubuntu`: [common-utils · devcontainers/features · GitHub](https://github.com/devcontainers/features/tree/main/src/common-utils)
- git: [git · devcontainers/features · GitHub](https://github.com/devcontainers/features/tree/main/src/git)
- tmux: [tmux · duduribeiro/devcontainer-features · GitHub](https://github.com/duduribeiro/devcontainer-features/tree/main/src/tmux)
- neovim: [neovim · duduribeiro/devcontainer-features · GitHub](https://github.com/duduribeiro/devcontainer-features/tree/main/src/neovim)
- neofetch: [neofetch · devcontainers-contrib/features · GitHub](https://github.com/devcontainers-contrib/features/tree/main/src/neofetch)
- Apt: `openssh-client` and `openssh-server`
- Custom scripts sylminked to `/usr/local/bin`: `start-rstudio` and `copy-code-workspace`
- Apt: Python3 with pip and venv
- [radian](https://github.com/randy3k/radian) installed with pip into `/opt/venv/bin/radian` and symlinked into `/usr/local/bin` for system-wide usage
- User installation for user `ubuntu`: [TinyTeX](https://yihui.org/tinytex/) and Chromium (`quarto install chromium`)
- Apt: `ttf-mscorefonts-installer` for Arial fonts, etc.
- Many R build dependencies (see `Dockerfile`)
- Apt: `imagemagick` and `libmagick++-dev`
- Configuration files for user `ubuntu`:
  - `~/.lintr`
  - `~/.Rprofile`
  - `~/.zshrc`
  - `~/.config/rstudio/rstudio-prefs.json`
- R CRAN packages (+ dependencies)
  - tidyverse
  - devtools
  - languageserver
  - extrafont
  - Cairo
  - hexbin
  - BiocManager
  - imputeLCMD
  - Hmisc
  - magick
  - Seurat
  - clustree
  - DT
  - ggh4x
  - ggsci
  - ggpubr
  - ggplotify
  - HGNChelper
  - openxlsx
  - ggnewscale
  - ggbeeswarm
  - dendsort
  - msigdbr
  - hdf5r
  - officer
  - rsvg
- R Bioconductor packages (version 3.20) (+ dependencies)
  - SummarizedExperiment
  - AnnotationDbi
  - org.Hs.eg.db
  - org.Mm.eg.db
  - DESeq2
  - clusterProfiler
  - ComplexHeatmap
  - limma
  - PhosR
  - vsn
  - impute
  - ggkegg
- GitHub packages
  - nx10/httpgd
  - 10XGenomics/loupeR
  - immunogenomics/presto

<br>

## `knitz/r-devcontainer:r441-2024-10-25`

<br>

### Pull image

``` bash
docker pull knitz/r-devcontainer:r441-2024-10-25
```

<br>

### Usage from terminal

<br>

- Disposable container in background with rserver running
- `docker stop <container-id>` when done to stop & remove container

``` bash
docker run -d --rm \
  -v "$(pwd):/workspaces/$(basename "$(pwd)")" \
  -w "/workspaces/$(basename "$(pwd)")" \
  -p 8787:8787 \
  knitz/r-devcontainer:r441-2024-10-25 \
  start-rstudio
```

<br>

- Disposable container and open up a terminal
- Run `start-rstudio` inside container to start rserver
- Kill terminal to stop and delete container

``` bash
docker run -it --rm \
  -v "$(pwd):/workspaces/$(basename "$(pwd)")" \
  -w "/workspaces/$(basename "$(pwd)")" \
  -p 8787:8787 \
  knitz/r-devcontainer:r441-2024-10-25
```

<br>

- Named, persistent container in background with rserver running
- `docker stop <container-id>` when done to stop
- `docker start <container-id>` to start it again
- `docker rm <container-id>` to delete container

``` bash
docker run -d \
  --name "my-container" \
  -v "$(pwd):/workspaces/$(basename "$(pwd)")" \
  -w "/workspaces/$(basename "$(pwd)")" \
  -p 8787:8787 \
  knitz/r-devcontainer:r441-2024-10-25 start-rstudio
```

<br>

- Named, persistent container and open up a terminal
- Run `start-rstudio` inside container to start rserver
- Container will stop when this terminal is exited or use `docker stop`
- `docker start <container-id>` to start it again
- `docker rm <container-id>` to delete container

``` bash
docker run -it \
  --name "my-container" \
  -v "$(pwd):/workspaces/$(basename "$(pwd)")" \
  -w "/workspaces/$(basename "$(pwd)") \
  -p 8787:8787 \
  knitz/r-devcontainer:r441-2024-10-25
```

<br>

### Usage from VS Code

Using Dev Containers extension, add a `devcontainer.json` specification then VS Code command: `Dev Containers: Reopen in Container`, this should drop you in the container with the host's working directory mounted inside of `/workspaces`.

``` bash
# In project directory
mkdir .devcontainer
touch .devcontainer/devcontainer.json
```

`.devcontainer/devcontainer.json`

- `name`: Name that appears in VS Code
- `image`: image:tag to build container from
- `runArgs`: The --name argument will appear in list of docker containers when running `docker ps -a`. Port mapping seems to be done automagically in VS Code but you can specify here e.g., if running in terminal outside of VS Code.
- `customizations`: VS Code extensions to install by default inside of container
- `mounts`: Bind mounts, in addition to working directory from host
- `remoteUser`: User to connect as


``` json
{
  "name": "r-devcontainer-r441-2024-10-25",
  "image": "knitz/r-devcontainer:r441-2024-10-25",
  "runArgs": ["--name", "NAME-OF-CONTAINER-IN-DOCKER", "-p", "8787:8787"],
  "customizations": {
    "vscode": {
      "settings": {},
      "extensions": [
        "reditorsupport.r",
        "rdebugger.r-debugger"
      ]
    }
  },
  "mounts": [
    {
      "source": "/path/to/dir/on/host",
      "target": "/path/to/dir/in/container",
      "type": "bind"
    }
  ],
  "remoteUser": "ubuntu"
}
```

<br>

### Info

- Image built on 2024-11-02
- Architecture: `linux/amd64` or `linux/arm64` (cross platform build)
- OS: Ubuntu 22.04 (Jammy)
- R version: 4.4.1
- RSPM date: 2024-10-25
- Size (compressed): 1.85 GB
- Repo commit: 88d2974c9bb0d3905161f649498f996022481f9f
- `start-rstudio` starts rserver on port 8787

### Included software, configuration, and R packages

- zsh as default shell
- devcontainer features and software
  - [common-utils · devcontainers/features · GitHub](https://github.com/devcontainers/features/tree/main/src/common-utils)
  - [git · devcontainers/features · GitHub](https://github.com/devcontainers/features/tree/main/src/git)
  - [pandoc · rocker-org/devcontainer-features · GitHub](https://github.com/rocker-org/devcontainer-features/tree/main/src/pandoc)
  - [quarto-cli · rocker-org/devcontainer-features · GitHub](https://github.com/rocker-org/devcontainer-features/tree/main/src/quarto-cli)
  - [rstudio-server · rocker-org/devcontainer-features · GitHub](https://github.com/rocker-org/devcontainer-features/tree/main/src/rstudio-server)
  - [neovim · duduribeiro/devcontainer-features · GitHub](https://github.com/duduribeiro/devcontainer-features/tree/main/src/neovim)
  - [tmux · duduribeiro/devcontainer-features · GitHub](https://github.com/duduribeiro/devcontainer-features/tree/main/src/tmux)
  - [neofetch · devcontainers-contrib/features · GitHub](https://github.com/devcontainers-contrib/features/tree/main/src/neofetch)
  - Chromium
  - Magick
  - [TinyTeX](https://yihui.org/tinytex/)
  - [radian](https://github.com/randy3k/radian)
  - Apt packages `openssh-client` and `openssh-server`
- Configuration
  - `~/.lintr`
  - `~/.Rprofile`
  - `~/.zshrc`
  - `~/.config/rstudio/rstudio-prefs.json`
  - `start-rstudio` script
  - `copy-code-workspace` script
- R CRAN packages
  - tidyverse
  - devtools
  - languageserver
  - httpgd
  - extrafont
  - Cairo
  - BiocManager
  - hexbin
  - imputeLCMD
  - Hmisc
  - magick
  - Seurat
  - clustree
  - DT
  - ggh4x
  - ggsci
  - ggpubr
  - ggplotify
  - HGNChelper
  - openxlsx
  - ggnewscale
  - ggbeeswarm
  - dendsort
  - msigdbr
  - hdf5r
  - officer
  - rsvg
- R Bioconductor packages (version 3.20)
  - SummarizedExperiment
  - AnnotationDbi
  - org.Hs.eg.db
  - org.Mm.eg.db
  - DESeq2
  - clusterProfiler
  - ComplexHeatmap
  - limma
  - PhosR
  - vsn
  - impute
  - ggkegg
- GitHub packages
  - 10XGenomics/loupeR
  - immunogenomics/presto

<br>

## `knitz/r-devcontainer:r441-2024-09-23`

These containers are now cross platform for `linux/amd64` or `linux/arm64` when I haven't specified an architecture in the tag. Use `docker pull` and it should pull the correct image.

<br>

### Pull image

``` bash
docker pull knitz/r-devcontainer:r441-2024-09-23
```

<br>

### Usage from terminal

<br>

- Disposable container in background with rserver running
- `docker stop <container-id>` when done to stop & remove container

``` bash
docker run -d --rm \
  -v "$(pwd):/workspaces/$(basename "$(pwd)")" \
  -w "/workspaces/$(basename "$(pwd)")" \
  -p 8787:8787 \
  knitz/r-devcontainer:r441-2024-09-23 \
  start-rstudio
```

<br>

- Disposable container and open up a terminal
- Run `start-rstudio` inside container to start rserver
- Kill terminal to stop and delete container

``` bash
docker run -it --rm \
  -v "$(pwd):/workspaces/$(basename "$(pwd)")" \
  -w "/workspaces/$(basename "$(pwd)")" \
  -p 8787:8787 \
  knitz/r-devcontainer:r441-2024-09-23
```

<br>

- Named, persistent container in background with rserver running
- `docker stop <container-id>` when done to stop
- `docker start <container-id>` to start it again
- `docker rm <container-id>` to delete container

``` bash
docker run -d \
  --name "my-container" \
  -v "$(pwd):/workspaces/$(basename "$(pwd)")" \
  -w "/workspaces/$(basename "$(pwd)")" \
  -p 8787:8787 \
  knitz/r-devcontainer:r441-2024-09-23 start-rstudio
```

<br>

- Named, persistent container and open up a terminal
- Run `start-rstudio` inside container to start rserver
- Container will stop when this terminal is exited or use `docker stop`
- `docker start <container-id>` to start it again
- `docker rm <container-id>` to delete container

``` bash
docker run -it \
  --name "my-container" \
  -v "$(pwd):/workspaces/$(basename "$(pwd)")" \
  -w "/workspaces/$(basename "$(pwd)") \
  -p 8787:8787 \
  knitz/r-devcontainer:r441-2024-09-23
```

<br>

### Usage from VS Code

Using Dev Containers extension, add a `devcontainer.json` specification then VS Code command: `Dev Containers: Reopen in Container`, this should drop you in the container with the host's working directory mounted inside of `/workspaces`.

``` bash
# In project directory
mkdir .devcontainer
touch .devcontainer/devcontainer.json
```

`.devcontainer/devcontainer.json`

- `name`: Name that appears in VS Code
- `image`: image:tag to build container from
- `runArgs`: The --name argument will appear in list of docker containers when running `docker ps -a`. Port mapping seems to be done automagically in VS Code but you can specify here e.g., if running in terminal outside of VS Code.
- `customizations`: VS Code extensions to install by default inside of container
- `mounts`: Bind mounts, in addition to working directory from host
- `remoteUser`: User to connect as


``` json
{
  "name": "r-devcontainer-r441-2024-09-23",
  "image": "knitz/r-devcontainer:r441-2024-09-23",
  "runArgs": ["--name", "NAME-OF-CONTAINER-IN-DOCKER", "-p", "8787:8787"],
  "customizations": {
    "vscode": {
      "settings": {},
      "extensions": [
        "reditorsupport.r",
        "rdebugger.r-debugger"
      ]
    }
  },
  "mounts": [
    {
      "source": "/path/to/dir/on/host",
      "target": "/path/to/dir/in/container",
      "type": "bind"
    }
  ],
  "remoteUser": "ubuntu"
}
```

<br>

### Info

- Image built on 2024-09-24
- Architecture: `linux/amd64` or `linux/arm64` (cross platform build)
- OS: Ubuntu 22.04 (Jammy)
- R version: 4.4.1
- RSPM date: 2024-09-23
- Size (compressed): 1.84 GB
- Repo commit: 70ecace8c8b35df40f49d04583703405a09417d7
- `start-rstudio` starts rserver on port 8787

### Included software, configuration, and R packages

- zsh as default shell
- devcontainer features and software
  - [common-utils · devcontainers/features · GitHub](https://github.com/devcontainers/features/tree/main/src/common-utils)
  - [git · devcontainers/features · GitHub](https://github.com/devcontainers/features/tree/main/src/git)
  - [pandoc · rocker-org/devcontainer-features · GitHub](https://github.com/rocker-org/devcontainer-features/tree/main/src/pandoc)
  - [quarto-cli · rocker-org/devcontainer-features · GitHub](https://github.com/rocker-org/devcontainer-features/tree/main/src/quarto-cli)
  - [rstudio-server · rocker-org/devcontainer-features · GitHub](https://github.com/rocker-org/devcontainer-features/tree/main/src/rstudio-server)
  - [neovim · duduribeiro/devcontainer-features · GitHub](https://github.com/duduribeiro/devcontainer-features/tree/main/src/neovim)
  - [tmux · duduribeiro/devcontainer-features · GitHub](https://github.com/duduribeiro/devcontainer-features/tree/main/src/tmux)
  - [neofetch · devcontainers-contrib/features · GitHub](https://github.com/devcontainers-contrib/features/tree/main/src/neofetch)
  - Chromium
  - Magick
  - [TinyTeX](https://yihui.org/tinytex/)
  - [radian](https://github.com/randy3k/radian)
  - Apt packages `openssh-client` and `openssh-server`
- Configuration
  - `~/.lintr`
  - `~/.Rprofile`
  - `~/.zshrc`
  - `~/.config/rstudio/rstudio-prefs.json`
  - `start-rstudio` script
  - `copy-code-workspace` script
- R CRAN packages
  - tidyverse
  - devtools
  - languageserver
  - httpgd
  - extrafont
  - Cairo
  - BiocManager
  - hexbin
  - imputeLCMD
  - Hmisc
  - magick
  - Seurat
  - clustree
  - DT
  - ggh4x
  - ggsci
  - ggpubr
  - ggplotify
  - HGNChelper
  - openxlsx
  - ggnewscale
  - ggbeeswarm
  - dendsort
  - msigdbr
  - hdf5r
- R Bioconductor packages
  - SummarizedExperiment
  - AnnotationDbi
  - org.Hs.eg.db
  - org.Mm.eg.db
  - DESeq2
  - clusterProfiler
  - ComplexHeatmap
  - limma
  - PhosR
  - vsn
  - impute
  - ggkegg
- GitHub packages
  - 10XGenomics/loupeR
  - immunogenomics/presto

<br>

## `knitz/r-devcontainer:r441-amd64-2024-09-18`

<br>

### Pull image

``` bash
docker pull knitz/r-devcontainer:r441-amd64-2024-09-18
```

<br>

### Usage from terminal

<br>

- Disposable container in background with rserver running
- `docker stop <container-id>` when done to stop & remove container

``` bash
docker run -d --rm \
  -v "$(pwd):/workspaces/$(basename "$(pwd)")" \
  -w "/workspaces/$(basename "$(pwd)")" \
  -p 8787:8787 \
  knitz/r-devcontainer:r441-amd64-2024-09-18 \
  start-rstudio
```

<br>

- Disposable container and open up a terminal
- Run `start-rstudio` inside container to start rserver
- Kill terminal to stop and delete container

``` bash
docker run -it --rm \
  -v "$(pwd):/workspaces/$(basename "$(pwd)")" \
  -w "/workspaces/$(basename "$(pwd)")" \
  -p 8787:8787 \
  knitz/r-devcontainer:r441-amd64-2024-09-18
```

<br>

- Named, persistent container in background with rserver running
- `docker stop <container-id>` when done to stop
- `docker start <container-id>` to start it again
- `docker rm <container-id>` to delete container

``` bash
docker run -d \
  --name "my-container" \
  -v "$(pwd):/workspaces/$(basename "$(pwd)")" \
  -w "/workspaces/$(basename "$(pwd)")" \
  -p 8787:8787 \
  knitz/r-devcontainer:r441-amd64-2024-09-18 start-rstudio
```

<br>

- Named, persistent container and open up a terminal
- Run `start-rstudio` inside container to start rserver
- Container will stop when this terminal is exited or use `docker stop`
- `docker start <container-id>` to start it again
- `docker rm <container-id>` to delete container

``` bash
docker run -it \
  --name "my-container" \
  -v "$(pwd):/workspaces/$(basename "$(pwd)")" \
  -w "/workspaces/$(basename "$(pwd)") \
  -p 8787:8787 \
  knitz/r-devcontainer:r441-amd64-2024-09-18
```

<br>

### Usage from VS Code

Using Dev Containers extension, add a `devcontainer.json` specification then VS Code command: `Dev Containers: Reopen in Container`, this should drop you in the container with the host's working directory mounted inside of `/workspaces`.

``` bash
# In project directory
mkdir .devcontainer
touch .devcontainer/devcontainer.json
```

`.devcontainer/devcontainer.json`

- `name`: Name that appears in VS Code
- `image`: image:tag to build container from
- `runArgs`: The --name argument will appear in list of docker containers when running `docker ps -a`. Port mapping seems to be done automagically in VS Code but you can specify here e.g., if running in terminal outside of VS Code.
- `customizations`: VS Code extensions to install by default inside of container
- `mounts`: Bind mounts, in addition to working directory from host
- `remoteUser`: User to connect as


``` json
{
  "name": "r-devcontainer-amd64-2024-09-18",
  "image": "knitz/r-devcontainer:r441-amd64-2024-09-18",
  "runArgs": ["--name", "NAME-OF-CONTAINER-IN-DOCKER", "-p", "8787:8787"],
  "customizations": {
    "vscode": {
      "settings": {},
      "extensions": [
        "reditorsupport.r",
        "rdebugger.r-debugger"
      ]
    }
  },
  "mounts": [
    {
      "source": "/path/to/dir/on/host",
      "target": "/path/to/dir/in/container",
      "type": "bind"
    }
  ],
  "remoteUser": "ubuntu"
}
```

<br>

### Info

- Image built on 2024-09-18
- Architecture: `linux/amd64`
- OS: Ubuntu 22.04 (Jammy)
- R version: 4.4.1
- RSPM date: 2024-09-18
- Size (uncompressed): 5.54GB
- Repo commit: e4d63fd9bc170fe35cb8b70ddb77a7e697d84f99
- `start-rstudio` starts rserver on port 8787

### Included software, configuration, and R packages

- zsh as default shell
- devcontainer features and software
  - [common-utils · devcontainers/features · GitHub](https://github.com/devcontainers/features/tree/main/src/common-utils)
  - [git · devcontainers/features · GitHub](https://github.com/devcontainers/features/tree/main/src/git)
  - [pandoc · rocker-org/devcontainer-features · GitHub](https://github.com/rocker-org/devcontainer-features/tree/main/src/pandoc)
  - [quarto-cli · rocker-org/devcontainer-features · GitHub](https://github.com/rocker-org/devcontainer-features/tree/main/src/quarto-cli)
  - [rstudio-server · rocker-org/devcontainer-features · GitHub](https://github.com/rocker-org/devcontainer-features/tree/main/src/rstudio-server)
  - [neovim · duduribeiro/devcontainer-features · GitHub](https://github.com/duduribeiro/devcontainer-features/tree/main/src/neovim)
  - [tmux · duduribeiro/devcontainer-features · GitHub](https://github.com/duduribeiro/devcontainer-features/tree/main/src/tmux)
  - [neofetch · devcontainers-contrib/features · GitHub](https://github.com/devcontainers-contrib/features/tree/main/src/neofetch)
  - Chromium
  - Magick
  - [TinyTeX](https://yihui.org/tinytex/)
  - [radian](https://github.com/randy3k/radian)
- Configuration
  - `~/.lintr`
  - `~/.Rprofile`
  - `~/.zshrc`
  - `~/.config/rstudio/rstudio-prefs.json`
  - `start-rstudio` script
  - `copy-code-workspace` script
- R CRAN packages
  - tidyverse
  - devtools
  - languageserver
  - httpgd
  - extrafont
  - Cairo
  - BiocManager
  - hexbin
  - imputeLCMD
  - Hmisc
  - magick
  - Seurat
  - [presto](https://github.com/immunogenomics/presto)
  - clustree
  - DT
  - ggh4x
  - ggsci
  - ggpubr
  - ggplotify
  - HGNChelper
  - openxlsx
  - ggnewscale
  - ggbeeswarm
  - dendsort
  - msigdbr
  - hdf5r
- R Bioconductor packages
  - SummarizedExperiment
  - AnnotationDbi
  - org.Hs.eg.db
  - org.Mm.eg.db
  - DESeq2
  - clusterProfiler
  - ComplexHeatmap
  - limma
  - PhosR
  - vsn
  - impute
  - ggkegg

<br>

## `knitz/r-devcontainer:r441-arm64-2024-09-18`

<br>

### Pull image

``` bash
docker pull knitz/r-devcontainer:r441-arm64-2024-09-18
```

<br>

### Usage from terminal

<br>

- Disposable container in background with rserver running
- `docker stop <container-id>` when done to stop & remove container

``` bash
docker run -d --rm \
  -v "$(pwd):/workspaces/$(basename "$(pwd)")" \
  -w "/workspaces/$(basename "$(pwd)")" \
  -p 8787:8787 \
  knitz/r-devcontainer:r441-arm64-2024-09-18 \
  start-rstudio
```

<br>

- Disposable container and open up a terminal
- Run `start-rstudio` inside container to start rserver
- Kill terminal to stop and delete container

``` bash
docker run -it --rm \
  -v "$(pwd):/workspaces/$(basename "$(pwd)")" \
  -w "/workspaces/$(basename "$(pwd)")" \
  -p 8787:8787 \
  knitz/r-devcontainer:r441-arm64-2024-09-18
```

<br>

- Named, persistent container in background with rserver running
- `docker stop <container-id>` when done to stop
- `docker start <container-id>` to start it again
- `docker rm <container-id>` to delete container

``` bash
docker run -d \
  --name "my-container" \
  -v "$(pwd):/workspaces/$(basename "$(pwd)")" \
  -w "/workspaces/$(basename "$(pwd)")" \
  -p 8787:8787 \
  knitz/r-devcontainer:r441-arm64-2024-09-18 start-rstudio
```

<br>

- Named, persistent container and open up a terminal
- Run `start-rstudio` inside container to start rserver
- Container will stop when this terminal is exited or use `docker stop`
- `docker start <container-id>` to start it again
- `docker rm <container-id>` to delete container

``` bash
docker run -it \
  --name "my-container" \
  -v "$(pwd):/workspaces/$(basename "$(pwd)")" \
  -w "/workspaces/$(basename "$(pwd)") \
  -p 8787:8787 \
  knitz/r-devcontainer:r441-arm64-2024-09-18
```

<br>

### Usage from VS Code

Using Dev Containers extension, add a `devcontainer.json` specification then VS Code command: `Dev Containers: Reopen in Container`, this should drop you in the container with the host's working directory mounted inside of `/workspaces`.

``` bash
# In project directory
mkdir .devcontainer
touch .devcontainer/devcontainer.json
```

`.devcontainer/devcontainer.json`

- `name`: Name that appears in VS Code
- `image`: image:tag to build container from
- `runArgs`: The --name argument will appear in list of docker containers when running `docker ps -a`. Port mapping seems to be done automagically in VS Code but you can specify here e.g., if running in terminal outside of VS Code.
- `customizations`: VS Code extensions to install by default inside of container
- `mounts`: Bind mounts, in addition to working directory from host
- `remoteUser`: User to connect as


``` json
{
  "name": "r-devcontainer-arm64-2024-09-18",
  "image": "knitz/r-devcontainer:r441-arm64-2024-09-18",
  "runArgs": ["--name", "NAME-OF-CONTAINER-IN-DOCKER", "-p", "8787:8787"],
  "customizations": {
    "vscode": {
      "settings": {},
      "extensions": [
        "reditorsupport.r",
        "rdebugger.r-debugger"
      ]
    }
  },
  "mounts": [
    {
      "source": "/path/to/dir/on/host",
      "target": "/path/to/dir/in/container",
      "type": "bind"
    }
  ],
  "remoteUser": "ubuntu"
}
```

<br>

### Info

- Image built on 2024-09-18
- Architecture: `linux/arm64`
- OS: Ubuntu 22.04 (Jammy)
- R version: 4.4.1
- RSPM date: 2024-09-18
- Size (uncompressed): 5.8GB
- Repo commit: 64e8f5c274f4e6c8b0eb159ef8d83ac4e8291ed2
- `start-rstudio` starts rserver on port 8787

### Included software, configuration, and R packages

- zsh as default shell
- devcontainer features and software
  - [common-utils · devcontainers/features · GitHub](https://github.com/devcontainers/features/tree/main/src/common-utils)
  - [git · devcontainers/features · GitHub](https://github.com/devcontainers/features/tree/main/src/git)
  - [pandoc · rocker-org/devcontainer-features · GitHub](https://github.com/rocker-org/devcontainer-features/tree/main/src/pandoc)
  - [quarto-cli · rocker-org/devcontainer-features · GitHub](https://github.com/rocker-org/devcontainer-features/tree/main/src/quarto-cli)
  - [rstudio-server · rocker-org/devcontainer-features · GitHub](https://github.com/rocker-org/devcontainer-features/tree/main/src/rstudio-server)
  - [neovim · duduribeiro/devcontainer-features · GitHub](https://github.com/duduribeiro/devcontainer-features/tree/main/src/neovim)
  - [tmux · duduribeiro/devcontainer-features · GitHub](https://github.com/duduribeiro/devcontainer-features/tree/main/src/tmux)
  - [neofetch · devcontainers-contrib/features · GitHub](https://github.com/devcontainers-contrib/features/tree/main/src/neofetch)
  - Chromium
  - Magick
  - [TinyTeX](https://yihui.org/tinytex/)
  - [radian](https://github.com/randy3k/radian)
- Configuration
  - `~/.lintr`
  - `~/.Rprofile`
  - `~/.zshrc`
  - `~/.config/rstudio/rstudio-prefs.json`
  - `start-rstudio` script
  - `copy-code-workspace` script
- R CRAN packages
  - tidyverse
  - devtools
  - languageserver
  - httpgd
  - extrafont
  - Cairo
  - BiocManager
  - hexbin
  - imputeLCMD
  - Hmisc
  - magick
  - Seurat
  - [presto](https://github.com/immunogenomics/presto)
  - clustree
  - DT
  - ggh4x
  - ggsci
  - ggpubr
  - ggplotify
  - HGNChelper
  - openxlsx
  - ggnewscale
  - ggbeeswarm
  - dendsort
  - msigdbr
  - hdf5r
- R Bioconductor packages
  - SummarizedExperiment
  - AnnotationDbi
  - org.Hs.eg.db
  - org.Mm.eg.db
  - DESeq2
  - clusterProfiler
  - ComplexHeatmap
  - limma
  - PhosR
  - vsn
  - impute
  - ggkegg

<br>

## `knitz/r-devcontainer:r441-amd64-2024-09-09`

<br>

### Pull image

``` bash
docker pull knitz/r-devcontainer:r441-amd64-2024-09-09
```

<br>

### Usage from terminal

<br>

- Disposable container in background with rserver running
- `docker stop <container-id>` when done to stop & remove container

``` bash
docker run -d --rm \
  -v "$(pwd):/workspaces/$(basename "$(pwd)")" \
  -w "/workspaces/$(basename "$(pwd)")" \
  -p 8787:8787 \
  knitz/r-devcontainer:r441-amd64-2024-09-09 \
  start-rstudio
```

<br>

- Disposable container and open up a terminal
- Run `start-rstudio` inside container to start rserver
- Kill terminal to stop and delete container

``` bash
docker run -it --rm \
  -v "$(pwd):/workspaces/$(basename "$(pwd)")" \
  -w "/workspaces/$(basename "$(pwd)")" \
  -p 8787:8787 \
  knitz/r-devcontainer:r441-amd64-2024-09-09
```

<br>

- Named, persistent container in background with rserver running
- `docker stop <container-id>` when done to stop
- `docker start <container-id>` to start it again
- `docker rm <container-id>` to delete container

``` bash
docker run -d \
  --name "my-container" \
  -v "$(pwd):/workspaces/$(basename "$(pwd)")" \
  -w "/workspaces/$(basename "$(pwd)")" \
  -p 8787:8787 \
  knitz/r-devcontainer:r441-amd64-2024-09-09 start-rstudio
```

<br>

- Named, persistent container and open up a terminal
- Run `start-rstudio` inside container to start rserver
- Container will stop when this terminal is exited or use `docker stop`
- `docker start <container-id>` to start it again
- `docker rm <container-id>` to delete container

``` bash
docker run -it \
  --name "my-container" \
  -v "$(pwd):/workspaces/$(basename "$(pwd)")" \
  -w "/workspaces/$(basename "$(pwd)") \
  -p 8787:8787 \
  knitz/r-devcontainer:r441-amd64-2024-09-09
```

<br>

### Usage from VS Code

Using Dev Containers extension, add a `devcontainer.json` specification then VS Code command: `Dev Containers: Reopen in Container`, this should drop you in the container with the host's working directory mounted inside of `/workspaces`.

``` bash
# In project directory
mkdir .devcontainer
touch .devcontainer/devcontainer.json
```

`.devcontainer/devcontainer.json`

- `name`: Name that appears in VS Code
- `image`: image:tag to build container from
- `runArgs`: The --name argument will appear in list of docker containers when running `docker ps -a`. Port mapping seems to be done automagically in VS Code but you can specify here e.g., if running in terminal outside of VS Code.
- `customizations`: VS Code extensions to install by default inside of container
- `mounts`: Bind mounts, in addition to working directory from host
- `remoteUser`: User to connect as


``` json
{
  "name": "r-devcontainer-amd64-2024-09-09",
  "image": "knitz/r-devcontainer:r441-amd64-2024-09-09",
  "runArgs": ["--name", "NAME-OF-CONTAINER-IN-DOCKER", "-p", "8787:8787"],
  "customizations": {
    "vscode": {
      "settings": {},
      "extensions": [
        "reditorsupport.r",
        "rdebugger.r-debugger"
      ]
    }
  },
  "mounts": [
    {
      "source": "/path/to/dir/on/host",
      "target": "/path/to/dir/in/container",
      "type": "bind"
    }
  ],
  "remoteUser": "ubuntu"
}
```

<br>

### Info

- Image built on 2024-09-10
- Architecture: `linux/amd64`
- OS: Ubuntu 22.04 (Jammy)
- R version: 4.4.1
- RSPM date: 2024-09-09
- Size (uncompressed): 5.33GB
- Repo commit: 1e4754f75517b315b7ab3f44623762aaa223d804
- `start-rstudio` starts rserver on port 8787

### Included software, configuration, and R packages

- zsh as default shell
- devcontainer features and software
  - [common-utils · devcontainers/features · GitHub](https://github.com/devcontainers/features/tree/main/src/common-utils)
  - [git · devcontainers/features · GitHub](https://github.com/devcontainers/features/tree/main/src/git)
  - [pandoc · rocker-org/devcontainer-features · GitHub](https://github.com/rocker-org/devcontainer-features/tree/main/src/pandoc)
  - [quarto-cli · rocker-org/devcontainer-features · GitHub](https://github.com/rocker-org/devcontainer-features/tree/main/src/quarto-cli)
  - [rstudio-server · rocker-org/devcontainer-features · GitHub](https://github.com/rocker-org/devcontainer-features/tree/main/src/rstudio-server)
  - [neovim · duduribeiro/devcontainer-features · GitHub](https://github.com/duduribeiro/devcontainer-features/tree/main/src/neovim)
  - [tmux · duduribeiro/devcontainer-features · GitHub](https://github.com/duduribeiro/devcontainer-features/tree/main/src/tmux)
  - [neofetch · devcontainers-contrib/features · GitHub](https://github.com/devcontainers-contrib/features/tree/main/src/neofetch)
  - Chromium
  - [TinyTeX](https://yihui.org/tinytex/)
  - [radian](https://github.com/randy3k/radian)
- Configuration
  - `~/.lintr`
  - `~/.Rprofile`
  - `~/.zshrc`
  - `~/.config/rstudio/rstudio-prefs.json`
  - `start-rstudio` script
- R CRAN packages
  - tidyverse
  - devtools
  - languageserver
  - httpgd
  - extrafont
  - Cairo
  - BiocManager
  - Seurat
  - [presto](https://github.com/immunogenomics/presto)
  - clustree
  - DT
  - ggh4x
  - ggsci
  - ggpubr
  - ggplotify
  - HGNChelper
  - openxlsx
  - ggnewscale
  - ggbeeswarm
  - dendsort
  - msigdbr
  - hdf5r
- R Bioconductor packages
  - SummarizedExperiment
  - AnnotationDbi
  - org.Hs.eg.db
  - org.Mm.eg.db
  - DESeq2
  - clusterProfiler
  - ComplexHeatmap
