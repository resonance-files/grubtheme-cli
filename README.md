![logo](./.github/assets/banner.svg)

![NPM Version](https://img.shields.io/npm/v/grubtheme.svg?style=flat)
![NPM Downloads](https://img.shields.io/npm/dy/grubtheme?style=flat)
![GitHub Issues](https://img.shields.io/github/issues-raw/HarukaYamamoto0/grubtheme-cli?color=green)

Uma ferramenta de linha de comando (CLI) leve para visualizar e testar temas do GRUB2 sem precisar reiniciar o
computador.

Em vez de emular ou reimplementar a interface gráfica do GRUB, o `grubtheme` inicia uma máquina virtual QEMU
extremamente minimalista
que carrega diretamente o próprio GRUB. Isso permite testar seus temas utilizando o mecanismo de renderização real do
GRUB,
sem a necessidade de carregar um sistema operacional completo ou modificar o gerenciador de inicialização (bootloader)
instalado em sua máquina.

* [Features](#features)
* [Instalação](#instalação)
    * [Dependências necessárias](#dependências-necessárias)
        * [Linux](#linux)
        * [Windows](#windows)
* [Quick Start](#quick-start)
* [Performance](#performance)
* [Installation](#installation)
    * [System Dependencies](#system-dependencies)
    * [Platform Support](#platform-support)
* [Getting Started](#getting-started)
    * [1. Prepare the ISO image](#1-prepare-the-iso-image)
    * [2. Preview a theme](#2-preview-a-theme)
* [Commands](#commands)
    * [`prepare`](#prepare)
    * [`preview `](#preview-path)
* [How It Works](#how-it-works)
* [Known Issues](#known-issues)
    * [`unaligned pointer`](#unaligned-pointer)
* [Contributing](#contributing)
* [License](#license)

## Features

- Preview a theme
- Test themes at different screen resolutions.
- Usa o GRUB real, não uma engine customizada
- Sem arquivos adicionais de configuração (é optional)
- Carregamento automático de fontes `PF2`
- Run previews without root privileges, loop devices, or mounted disk images.

## Instalação

There are two distributions available:

- A npm package published as [grubtheme](https://www.npmjs.com/package/grubtheme), which requires [Bun](https://bun.sh)
  at runtime.
- A standalone compiled binary, available
  through [GitHub Releases](https://github.com/HarukaYamamoto0/grubtheme-cli/releases), which already includes the Bun
  runtime.

```shell
bun add grubtheme
```

### Dependências necessárias

Tanto a versão publicada no npm quanto a versão compilada precisam que alguns utilitários estejam instalados para poder
funcionar corretamente.

```shell
sudo apt install qemu-system-x86 qemu-system-gui grub-common grub-pc-bin grub-efi-amd64-bin xorriso 
```

| Package              | Purpose                                                                     |
|----------------------|-----------------------------------------------------------------------------|
| `qemu-system-x86`    | Provides the x86 QEMU system emulator.                                      |
| `qemu-system-gui`    | Provides os backends graphical for QEMU.                                    |
| `grub-common`        | Provides GRUB utilities, including `grub-mkrescue` and `grub-script-check`. |
| `grub-pc-bin`        | Provides GRUB's BIOS boot images and modules.                               |
| `grub-efi-amd64-bin` | Provides GRUB's BIOS boot images and modules.                               |
| `xorriso`            | Builds the bootable ISO image used by the CLI.                              |

> O comando de `preview` precisa apenas dos `qemu-system-x86` e `qemu-system-gui`, os outros pacotes são para o comando
> de
> `prepare`.

#### Windows

No Windows você deve conseguir baixar o QEMU pelo [site oficial](https://www.qemu.org/download/), apenas se lembre de
adicionar a pasta `C:\Program Files\qemu` ao `PATH`

No Windows você também não deve conseguir usar o comando de `prepare` devido ao utilitário `grub-mkrescue` que não
existe uma versão `.exe` dele, assim você deve baixar a imagem ISO
no [GitHub Releases](https://github.com/HarukaYamamoto0/grubtheme-cli/releases)

## Quick Start

### 1. Prepare the ISO image

Before launching your first preview, generate a bootable ISO image:

```shell
grubtheme prepare
```

On Linux, the default output path is:

```text
~/.local/share/grubtheme/grubtheme-preview.iso
```

This step only needs to be performed once. You can reuse the generated ISO when previewing different themes or changing
the screen resolution.

Alternatively, download ISO file from the [GitHub Releases](https://github.com/HarukaYamamoto0/grubtheme-cli/releases)
page.

### 2. Preview a theme

Pass the path to a directory containing a GRUB theme. The `theme.txt` file must be located at the root of that
directory:

```text
Stardew-Valley/
├── theme.txt
├── background.png
├── font.pf2
└── icons/
```

```shell
grubtheme preview ~/Downloads/Stardew-Valley
```

To test the theme at a different resolution:

```shell
grubtheme preview ~/Downloads/Stardew-Valley --resolution 1280x720
```

To use a custom or prebuilt ISO rather than the default:

```shell
grubtheme preview ./Stardew-Valley --iso ./grubtheme-preview.iso
```

The selected theme is rendered in a virtual GRUB menu. The menu contains sample operating system entries for testing
purposes; it does not boot operating systems installed on your host.

## Performance

The preview environment is designed to minimize resource usage. QEMU runs with a single virtual CPU and 256 MiB of guest
RAM by default, using hardware acceleration when available and falling back to software emulation.

The following results were obtained in local tests on Linux using an Intel Xeon E5-2697 v3:

| Metric                      |  Result |
|-----------------------------|--------:|
| Average initialization time |  672 ms |
| Fastest initialization      |  606 ms |
| Slowest initialization      |  757 ms |
| QEMU memory usage (PSS)     | ~88 MiB |
| Configured guest RAM        | 256 MiB |

Initialization time was measured across 15 runs, from launching QEMU to detecting a GRUB startup marker in the serial
output. Memory usage was measured across four snapshots using `/proc/<pid>/smaps_rollup`.

These measurements describe the local test environment. The initialization benchmark measures a GRUB serial marker
rather than the first visible frame, and guest RAM is not the same as host process memory usage.

## Installation

There are two distributions available:

- An npm package published as [grubtheme](https://www.npmjs.com/package/grubtheme), which requires [Bun](https://bun.sh)
  at runtime.
- A standalone compiled binary, available
  through [GitHub Releases](https://github.com/HarukaYamamoto0/grubtheme-cli/releases), which already includes the Bun
  runtime.

| Package Manager | Command                    |
|-----------------|----------------------------|
| Bun             | `bun add -g grubtheme`     |
| npm             | `npm install -g grubtheme` |

The npm package requires Bun even when installed through npm. Make sure `bun` is available in your `PATH`.

### System Dependencies

The CLI depends on external system utilities. These are required separately from the Bun runtime, regardless of how the
CLI is installed.

On Debian-based distributions, such as Ubuntu and Linux Mint:

```shell
sudo apt install qemu-system-x86 qemu-system-gui grub-common grub-pc-bin xorriso
```

| Package           | Purpose                                                                     |
|-------------------|-----------------------------------------------------------------------------|
| `qemu-system-x86` | Provides the x86 QEMU system emulator.                                      |
| `qemu-system-gui` | Provides graphical display support for QEMU.                                |
| `grub-common`     | Provides GRUB utilities, including `grub-mkrescue` and `grub-script-check`. |
| `grub-pc-bin`     | Provides GRUB's BIOS boot images and modules.                               |
| `xorriso`         | Builds the bootable ISO image used by the CLI.                              |

Only QEMU with compatible graphical display support is required to run a preview using a prepared ISO, provided syntax
checking is optional in the CLI version being used. The GRUB utilities and `xorriso` are used to generate the ISO
locally.

### Platform Support

Linux is the primary development and testing platform. Windows support is under development and has not yet been fully
validated. A prebuilt ISO removes the need to generate one on Windows, but a compatible QEMU installation is still
required.

> [!NOTE]
> In versions where `grub-script-check` is optional for `preview`, the CLI skips syntax validation if the executable is
> unavailable. Windows users can optionally install the GRUB Windows utilities to enable this check. The `prepare`
command
> still requires the GRUB image-building utilities.

## Getting Started

### 1. Prepare the ISO image

Before launching your first preview, generate a bootable ISO image:

```shell
grubtheme prepare
```

On Linux, the default output path is:

```text
~/.local/share/grubtheme/grubtheme-preview.iso
```

This step only needs to be performed once. You can reuse the generated ISO when previewing different themes or changing
the screen resolution.

Alternatively, download `grubtheme-preview.iso` from
the [GitHub Releases](https://github.com/HarukaYamamoto0/grubtheme-cli/releases) page. Prefer the ISO corresponding to
your installed CLI version.

### 2. Preview a theme

Pass the path to a directory containing a GRUB theme. The `theme.txt` file must be located at the root of that
directory:

```text
Stardew-Valley/
├── theme.txt
├── background.png
├── font.pf2
└── icons/
```

```shell
grubtheme preview ~/Downloads/Stardew-Valley
```

To test the theme at a different resolution:

```shell
grubtheme preview ~/Downloads/Stardew-Valley --resolution 1280x720
```

To use a custom or prebuilt ISO rather than the default:

```shell
grubtheme preview ./Stardew-Valley --iso ./grubtheme-preview.iso
```

The selected theme is rendered in a virtual GRUB menu. The menu contains sample operating system entries for testing
purposes; it does not boot operating systems installed on your host.

## Commands

### `prepare`

Creates a bootable ISO containing GRUB and its bootstrap configuration.

| Option                | Description                                           |
|-----------------------|-------------------------------------------------------|
| `-o, --output <path>` | Writes the ISO to a custom path.                      |
| `-s, --source <path>` | Uses an existing directory as the source for the ISO. |
| `-v, --verbose`       | Enables verbose logging.                              |

### `preview <path>`

Launches the preview environment using the specified theme directory.

| Option                          | Description                               |
|---------------------------------|-------------------------------------------|
| `-i, --iso <path>`              | Uses a specific prepared ISO image.       |
| `-c, --config <path>`           | Uses a custom GRUB session configuration. |
| `-r, --resolution <resolution>` | Sets the requested video resolution.      |
| `-s, --serial <path>`           | Sets the QEMU serial output file.         |
| `-v, --verbose`                 | Enables verbose logging.                  |

For the complete list of options available in your installed version:

```shell
grubtheme prepare --help
grubtheme preview --help
```

## How It Works

The preview environment consists of three independent inputs:

1. A **bootable ISO** containing GRUB and its bootstrap configuration, generated with `grub-mkrescue` or downloaded from
   a release.
2. A **theme disk**, which exposes the selected directory as a read-only FAT filesystem using QEMU's virtual FAT
   (`vvfat`) driver.
3. A **session disk**, which exposes a generated `session.cfg` containing settings specific to the current preview, such
   as the requested video resolution and font-loading commands.

Both FAT disks are connected to the virtual machine through VirtIO block devices. GRUB reads the session configuration,
locates the theme and renders it using its own graphical interface. This makes it possible to change the theme or
session settings without rebuilding the ISO.

Close the preview before editing the directories exposed to QEMU. The virtual FAT driver is not intended to provide live
synchronization.

For a more detailed explanation of the architecture, see [how-it-works.md](./how-it-works.md).

## Known Issues

### `unaligned pointer`

```text
unaligned pointer 0x50e00028
Aborted. Press any key to exit.
```

This error has been observed when GRUB loads certain PF2 font files, including fonts named `Heiti` and `Xiangsu` found
in themes available online. An incompatible or corrupted font is a possible cause.

If you encounter this error, try temporarily removing or replacing the suspected font and run the preview again with
verbose logging and serial output enabled:

```shell
grubtheme preview ./my-theme --verbose --serial ./grub-debug.log
```

## Contributing

Contributions are always welcome!

The `development` branch is where new features and fixes are developed. If you are interested in contributing, several
TODO comments throughout the codebase describe small, well-defined tasks that may be a good starting point.

Even if the project appears inactive from time to time, feel free to open an issue or pull request. I'll review them
whenever I can.

## License

This project is licensed under the MIT License. See [LICENSE](./LICENSE) for details.
