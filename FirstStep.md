# Environment Check & Setup

Before we start writing commands, let's do a quick environment check. 

Please verify that **Git** and **Go** are installed and active on your machine by running the following commands:

```bash
git --version
go version
```

* **If installed:** The version numbers will appear on your screen.
* **If not installed:** Follow the installation instructions for your operating system below.

---

## Installation Instructions

### Windows (PowerShell)
```powershell
winget install --id Git.Git -e --source winget
winget install --id GoLang.Go -e --source winget
```

### macOS
```bash
brew install git go
```

### Linux (Ubuntu/Debian)
```bash
sudo apt update && sudo apt install -y git golang-go
```
