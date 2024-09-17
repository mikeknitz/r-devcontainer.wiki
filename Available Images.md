## In this page

- [In this page](#in-this-page)
- [Configurable options in commands](#configurable-options-in-commands)
- [`knitz/r-devcontainer:r441-amd64-2024-09-09`](#knitzr-devcontainerr441-amd64-2024-09-09)
  - [Usage](#usage)
  - [Info](#info)
- [Another heading](#another-heading)
  - [Usage](#usage-1)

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

## `knitz/r-devcontainer:r441-amd64-2024-09-09`

### Usage from terminal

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

- Named, persistent container and open up a terminal
- Run `start-rstudio` inside container to start rserver
- Container will stop when this terminal is exited or use `docker stop`
- `docker start <container-id>` to start it again
- `docker rm <container-id>` to delete container

``` bash
docker run -it \
  --name "my-container" \
  -v "$(pwd):/workspaces/$(basename "$(pwd)")" \
  -w /workspaces/$(basename "$(pwd)") \
  -p 8787:8787 \
  knitz/r-devcontainer:r441-amd64-2024-09-09
```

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

### Info

- Image built on 2024-09-10
- Architecture: `linux/amd64`
- OS: Ubuntu 22.04 (Jammy)
- R version: 4.4.1
- RSPM date: 2024-09-09
- Size (uncompressed): 5.33GB
- Repo commit: 1e4754f75517b315b7ab3f44623762aaa223d804
- `start-rstudio` starts rserver on port 8787
