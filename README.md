# Python Universal Egg
### The Official Recommended Python Egg by https://consolex1.com

A universal, lightweight, optimized and regularly maintained Python egg for Pterodactyl.

Developed and maintained with ❤️ by [consolex1](https://me.consolex1.com)

[🌐 Official Website](https://consolex1.com) · [👤 Developer Profile](https://me.consolex1.com) · [📦 GitHub Repository](https://github.com/consolex1/pterodactyl-egg-python)

---

## 📖 About

The Python Universal Egg is a custom Pterodactyl egg designed to make deploying, hosting and managing Python applications easier.

It provides an optimized installation and startup environment with automatic virtual environment handling, dependency installation through uv, support for multiple Python versions, and compatibility with standard Python dependency files such as `requirements.txt`, `pyproject.toml` and `uv.lock`.

Whether you're running a Discord bot, an API, a web application, a backend service, a script or any other Python application, this egg provides a simple, flexible and reliable environment.

This egg is also the officially recommended Python egg by [consolex1](https://consolex1.com), a French free hosting provider offering accessible hosting solutions for developers and enthusiasts.

## ⭐ Officially Recommended by consolex1

This Python Universal Egg is the officially recommended Python egg for [consolex1](https://consolex1.com).

[consolex1](https://consolex1.com) is an independent French free hosting project providing hosting solutions for Node.js applications, Python services, Discord bots and web projects.

This egg is part of the consolex1 hosting ecosystem and is regularly maintained to ensure compatibility, reliability and access to updated Python environments.

### 🔄 Regular Updates & Maintenance

Unlike abandoned or outdated Pterodactyl eggs, this project receives regular maintenance and improvements.

Our maintenance priorities include:

- Keeping supported Python versions up to date.
- Updating Docker images and dependencies.
- Improving uv, pip and dependency installation compatibility.
- Fixing bugs and installation issues.
- Improving performance and overall reliability.
- Maintaining compatibility with the consolex1 hosting infrastructure.
- Adding improvements and new features when necessary.

Choosing this egg means choosing the same Python environment recommended by consolex1.

Whether you manage your own Pterodactyl infrastructure or use [consolex1 free Python hosting](https://consolex1.com), this egg provides a convenient and regularly maintained solution for deploying Python applications.

## ✨ Features

- **Universal Python Support** – Run different types of Python applications.
- **Multiple Python Versions** – Choose between Python 3.9, 3.10, 3.11, 3.12, 3.13, 3.14 and 3.15.
- **Automatic Virtual Environment** – Provides an isolated Python environment for application dependencies.
- **uv Integration** – Uses uv for fast Python dependency installation.
- **Dependency File Support** – Supports `requirements.txt`, `pyproject.toml` and `uv.lock`.
- **Additional Packages** – Install extra Python packages directly through the egg configuration.
- **Custom Arguments** – Pass additional arguments to the Python application at startup.
- **Configurable Entry File** – Define the Python file used as the application's main entry point.
- **Docker-Based** – Uses custom Docker images hosted on GitHub Container Registry.
- **Regularly Maintained** – Updated to provide a reliable and consistent Python environment.
- **consolex1 Recommended** – The official recommended Python egg for the consolex1 hosting ecosystem.

## 📦 Docker Images

All Docker images are publicly available through GitHub Container Registry (GHCR).

| Python Version | Docker Image |
| --- | --- |
| Python 3.15 | `ghcr.io/consolex1/pterodactyl-egg-python:3.15` |
| Python 3.14 | `ghcr.io/consolex1/pterodactyl-egg-python:3.14` |
| Python 3.13 | `ghcr.io/consolex1/pterodactyl-egg-python:3.13` |
| Python 3.12 | `ghcr.io/consolex1/pterodactyl-egg-python:3.12` |
| Python 3.11 | `ghcr.io/consolex1/pterodactyl-egg-python:3.11` |
| Python 3.10 | `ghcr.io/consolex1/pterodactyl-egg-python:3.10` |
| Python 3.9 | `ghcr.io/consolex1/pterodactyl-egg-python:3.9` |

### Container Registry

Browse all available Python Docker images on the [GitHub Container Registry](https://github.com/orgs/consolex1/packages/container/package/pterodactyl-egg-python).

## 🐍 Python Dependency Management

The egg is designed to work with common Python dependency formats.

### Supported Dependency Files

| File | Purpose |
| --- | --- |
| `requirements.txt` | Standard pip/uv dependency file. |
| `pyproject.toml` | Modern Python project configuration and dependencies. |
| `uv.lock` | Locked dependency resolution for uv projects. |

The egg automatically detects the dependency files available in the server directory and installs dependencies accordingly.

Dependencies are installed into the application's Python environment rather than globally.

### Additional Packages

You can also define additional packages directly through the `PY_PACKAGES` variable.

Example:

```text
discord.py aiohttp
```

This allows packages to be installed without modifying the project's dependency file.

## 🚀 Installation

### 1. Download the Egg

Download the latest `egg-python-universal.json` file from this repository.

### 2. Import into Pterodactyl

1. Open your Pterodactyl administration panel.
2. Navigate to **Nests**.
3. Select the Nest where you want to install the egg.
4. Open the **Import Egg** option.
5. Upload `egg-python-universal.json`.
6. Save your changes.

### 3. Create a Server

Create a new server using the imported **Python Universal** egg.

Select the Python Docker image that matches your application's requirements.

Configure the **Python File** variable with your application's entry point.

For example:

```text
main.py
```

Your server is now ready!

## 🔧 Configuration

The egg provides four configurable startup and dependency variables.

| Variable | Default Value | Description |
| --- | --- | --- |
| `PY_FILE` | `main.py` | Main Python file to run, for example `main.py`, `app.py` or `bot.py`. |
| `PY_ARGS` | Empty | Optional arguments appended to the Python startup command. |
| `REQUIREMENTS_FILE` | `requirements.txt` | Dependency file used by pip/uv. |
| `PY_PACKAGES` | Empty | Extra Python packages to install, separated by spaces. |

### Startup Command

The default startup command is:

```text
python {{PY_FILE}} {{PY_ARGS}}
```

For example:

```text
PY_FILE=bot.py
PY_ARGS=--production
```

Results in:

```text
python bot.py --production
```

### Custom Entry Point

You can run any Python file by changing `PY_FILE`.

Examples:

```text
main.py
```

```text
app.py
```

```text
bot.py
```

```text
src/main.py
```

## 📁 Repository Structure

```text
pterodactyl-egg-python/
├── docker/
│   └── python/
├── egg-python-universal.json
├── build.ps1
└── LICENSE
```

## 🐳 Docker Images & Container Registry

The Docker images are maintained separately from the egg configuration and published to GitHub Container Registry.

The images provide the Python runtime used by Pterodactyl servers and are available for Python 3.9 through Python 3.15.

You can browse the source code, build configuration and available images directly through the official repository.

- [Python Universal Egg Repository](https://github.com/consolex1/pterodactyl-egg-python)
- [Python Docker Images (GHCR)](https://github.com/orgs/consolex1/packages/container/package/pterodactyl-egg-python)

## 🌐 About consolex1 — Free Hosting in France

[consolex1](https://consolex1.com) is an independent French hosting project providing accessible and free hosting solutions for developers, beginners and enthusiasts.

Based in Paris, France, with infrastructure hosted at the Equinix PA5 datacenter, [consolex1](https://consolex1.com) makes it easier to deploy and manage applications without having to manage an entire VPS infrastructure.

The goal of consolex1 is simple: make hosting more accessible and allow everyone to learn, experiment and deploy their projects.

### 🚀 What Does consolex1 Offer?

- **Free Node.js Hosting** – Deploy Node.js applications, APIs and backend services.
- **Free Python Hosting** – Run Python applications, scripts and services.
- **Discord Bot Hosting** – Host and manage lightweight Discord bots.
- **Pterodactyl Panel** – Manage applications through an intuitive hosting interface.
- **French Hosting Infrastructure** – Hosting infrastructure located in Paris, France.
- **Developer-Friendly Environment** – Focus on your projects instead of infrastructure management.

The free hosting offering is designed for small projects, experimentation and learning.

### 💻 Why This Python Egg?

This Python Universal Egg is part of the [consolex1](https://consolex1.com) ecosystem.

It is the recommended egg for Python deployments on consolex1 and receives regular updates to provide a consistent and reliable experience.

By making this Pterodactyl Python egg publicly available on GitHub, we also allow other Pterodactyl administrators, developers and hosting providers to benefit from the same implementation.

If you are looking for a reliable Python egg for your Pterodactyl server, this is the implementation recommended by consolex1.

### 👤 Developer & Project Owner

This project is developed and maintained by the founder of consolex1.

Discover the developer's profile, projects and background:

[me.consolex1.com](https://me.consolex1.com)

### 🔗 Official Links

| Resource | Link |
| --- | --- |
| Official Website | [consolex1.com](https://consolex1.com) |
| Support | [discord.consolex1.com](https://discord.consolex1.com) |
| Free Hosting | [Discover Free Hosting](https://consolex1.com) |
| Developer Profile | [me.consolex1.com](https://me.consolex1.com) |
| Python Egg | [GitHub Repository](https://github.com/consolex1/pterodactyl-egg-python) |
| Docker Images | [GitHub Container Registry](https://github.com/orgs/consolex1/packages/container/package/pterodactyl-egg-python) |

## 📜 License

This project is licensed under the Apache License 2.0.

See the LICENSE file for more information.

---

## 🚀 Looking for Free Python Hosting?

# Discover consolex1

Free Hosting for Node.js, Python Applications and Discord Bots.

Deploy your Python applications with a French hosting provider powered by Pterodactyl.

This Python Universal Egg is regularly maintained and officially recommended by [consolex1](https://consolex1.com).

Made with ❤️ by [consolex1](https://me.consolex1.com)

[Official Website](https://consolex1.com) · [Developer Profile](https://me.consolex1.com) · [GitHub](https://github.com/consolex1/pterodactyl-egg-python)

Making hosting accessible to everyone.
