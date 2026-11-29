# Development environment

## Host requirements

The project uses NixOS 26.05 as its host.
You need rootless Podman, devcontainer CLI 0.87.0, and a Wayland desktop.
You also need `secret-tool` with a Linux keyring.
The build needs network access and several GB of image storage.

The start script uses these keyring lookups:

- `secret-tool lookup service openrouter` for `OPENROUTER_API_KEY`.
- `secret-tool lookup service github-mcp` for `GITHUB_PERSONAL_ACCESS_TOKEN`.

The keys are never printed or written to files.
They are available only in shells opened by `start-dev.sh`.
Other shells do not have them.

## Build the image

On the host, from the repository root, run:

```sh
bash dev/scripts/build-image.sh
```

This builds the image tagged `localhost/phosphor-devcontainer:latest`.
A source mismatch stops the build and names the source.

## Start the environment

On the host, from the repository root, run:

```sh
bash dev/scripts/start-dev.sh
```

This starts the container, the nested Hyprland session, and the fixture window.
It then opens a shell with the keys.

If start fails, run the stop script inside the container before starting again.
A failed start can leave processes running until the stop script is run.

## Open another shell

With the container running, run this on the host from the repository root:

```sh
bash dev/scripts/start-dev.sh --shell
```

This opens a shell with the keys.
It does not start the container or the session.
It exits with code 1 if the container is not running.

## Start the fixture

With the session running, run this inside the container:

```sh
bash /workspace/dev/scripts/start-fixture.sh
```

This starts the fixture window.
It reports `Session not running` if there is no session.
It reports `Fixture already running` if a fixture is already open.

## Check the session

Inside the container, run:

```sh
bash /workspace/dev/scripts/check-session.sh
```

This prints OK or FAIL for `wpctl`, `pactl`, `nmcli`, and the fixture window.
It exits with code 0 when all checks pass, and code 1 otherwise.
The audio check shows that the audio server answers.
It does not prove that sound is heard.

## Stop the session

Inside the container, run:

```sh
bash /workspace/dev/scripts/stop-session.sh
```

This stops the nested session and closes its window.
It does not stop the container.
It refuses to run outside the container.

To stop and remove the container, run these commands on the host from the repository root.
First, find the container name:

```sh
podman ps
```

Then replace `<container>` with that name.
Stop the container:

```sh
podman stop <container>
```

Remove the stopped container:

```sh
podman rm <container>
```

## Logs

Inside the container, the logs are:

- `/tmp/phosphor-dev/logs/hyprland.log`
- `/tmp/phosphor-dev/logs/quickshell.log`

Look at WARNING, ERROR, and CRITICAL lines first.

## Known limitations

- `hyprctl dispatch exit` does not work with the Lua config.
- Wi-Fi control from the container is not tested.
- Ubuntu packages are not pinned.
- The GPU device is fixed to `/dev/dri/renderD128`.
- NixOS 26.05 is the only target host.
- The Hyprland build reports a dirty tree.
  The reason is unknown.
- OpenCode has no version pin.
  Its version can change between builds.
- The image keeps `network-manager` and `wireplumber` because `check-session.sh` uses `nmcli` and `wpctl`.
  Their daemons are not started in the container.
- `start-dev.sh --shell` finds the container by folder label only.
  It can select another container from the same folder.
- `check-session.sh` prints FAIL without the reason.
- Key values are passed as arguments to `devcontainer exec`.
  They may be visible in the host process list.
