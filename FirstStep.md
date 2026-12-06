# Environment Setup & Running the Project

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
> **Notes:** 
> * After completing the installation, **close and reopen your terminal** so the system recognizes the updated environment variables (PATH).
> * On Linux, `apt` installs the stable repository version of Go, which is sufficient for this workshop.

---

## Cloning & Running the Project

### 1. Clone the Repository and Enter the Directory
```bash
git clone https://github.com/fdikmen/go-webapp-sample.git
cd go-webapp-sample
```

Once inside the project folder, let's start the application. On the first run, Go may take a moment to download the required dependency modules (**Go modules**) from the internet. Depending on your internet connection or proxy settings, this step might take a short while.

### 2. Start the Application
```bash
go run main.go
```

When the application starts successfully, you should see the `http server started` message in your terminal, indicating that it is listening on port **8080**.

### 3. Verify in Browser
1. Open your web browser and go to [http://localhost:8080](http://localhost:8080).
2. Log in using the following test credentials to confirm everything works properly:
   * **Username:** `test`
   * **Password:** `test`
