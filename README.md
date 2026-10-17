# hyprcross documentation

| Guide | |
| :--- | :--- |
| [Getting started](getting-started) | Installation and the first cross build |
| [Architecture](architecture) | Direct builds, warm containers and the agent |
| [Configuration](configuration) | `Hyprcross.toml`, `Cross.toml` and environment variables |
| [Targets](targets) | What builds where, and what runs the tests |
| [Images](../docker/README.md) | The per-target images and how they are maintained |
| [hyprlnk](hyprlnk-integration) | How builds are linked |
| [Testing with QEMU](qemu-testing) | Running tests of other architectures |
| [Performance](performance) | Measurements and method |
| [Troubleshooting](troubleshooting) | Common problems and their fixes |

In short: hyprcross builds a target on the host when the host can (its own target, targets that
need no C toolchain, targets whose C cross compiler is installed), and otherwise in that
target's image, in a container that stays warm between builds and takes commands from hyprcross
over a Unix socket. Rune or Cargo does the building; hyprlnk links.
