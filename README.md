<div align="center">

<img src="https://forum.rclone.org/uploads/default/original/2X/d/da6ccb2784ff3fa73d9339300530e0aae4d6cebd.png" alt="Rclone Logo" width="110" />

# Remote Download to Cloud Drive

**Download files from any URL directly to your cloud storage using Google Colab & Rclone — with full resume support.**

[![Google Colab](https://img.shields.io/badge/Google%20Colab-Notebook-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)](./RemoteDownloadCloud.ipynb)
[![Python](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)](#prerequisites)
[![Rclone](https://img.shields.io/badge/Powered%20by-Rclone-3A75B0?style=for-the-badge&logo=rclone&logoColor=white)](https://rclone.org/)
[![Resume Support](https://img.shields.io/badge/Downloads-Resume%20Supported-2EA44F?style=for-the-badge)](#-step-by-step-usage)

<p>
  <a href="#-features">Features</a> •
  <a href="#-how-it-works">How It Works</a> •
  <a href="#-prerequisites">Prerequisites</a> •
  <a href="#-step-by-step-usage">Usage</a> •
  <a href="#-configuration-reference">Configuration</a> •
  <a href="#-notes--troubleshooting">Notes</a> •
  <a href="#-credits">Credits</a>
</p>

</div>

---

## 📖 Overview

**`RemoteDownloadCloud.ipynb`** is a Google Colab notebook designed to transfer files from direct HTTP/HTTPS URLs straight to any cloud storage remote supported by **Rclone** without consuming your local internet bandwidth or storage.

It uses Google Colab's high-speed cloud runtime to fetch files via `wget` or `curl` (with resume support if a transfer is interrupted) and moves them to your configured Rclone remote or mounted cloud directory.

---

## ✨ Features

| Feature | Description |
| :--- | :--- |
| 🚀 **Server-Side Remote Transfer** | Downloads run on Google Colab servers rather than your local machine. |
| ⏯️ **Resume Support** | Supports `wget -c` and `curl -C` so interrupted downloads can pick up where they left off. |
| ☁️ **Any Rclone Cloud Drive** | Works with any remote configured in your `rclone.conf` file. |
| 🗂️ **Interactive Mount UI** | Built-in `ipywidgets` dropdown and buttons to mount or unmount remotes at `/content/drives/<remote>`. |
| 🔄 **Colab Auto-Reconnect** | Optional browser keep-alive script that periodically clicks reconnect every 60 seconds during long transfers. |
| 📦 **Automated Move Pipeline** | Downloads to `/content/Downloaded` and transfers directly to your target destination using `rclone -v move`. |

---

## 🧭 How It Works

```mermaid
flowchart LR
    A["1. Setup Cell: Install Rclone and Auto-Reconnect"] --> B["2. Upload rclone.conf to /root/.config/rclone/"]
    B --> C["3. Mount Remote (Optional) at /content/drives/remote"]
    C --> D["4. Download with Resume into /content/Downloaded"]
    D --> E["5. Move to Cloud Target via rclone -v move"]
```

---

## 📋 Prerequisites

1. **A Google Account** — Required to open and run the notebook in [Google Colab](https://colab.research.google.com/).
2. **An `rclone.conf` File** — Your Rclone configuration containing at least one configured cloud remote.

   > **Need to generate `rclone.conf`?**
   > Install [Rclone](https://rclone.org/downloads/) on your local machine and run:
   > ```bash
   > rclone config
   > ```
   > After adding your cloud drive(s), locate your config file using:
   > ```bash
   > rclone config file
   > ```
   > Make sure the file you upload to Colab is named **`rclone.conf`**.

3. **A Download Command (`wget` or `curl`)** — Generated from your target download URL (for example, via your browser's DevTools Network tab / Copy as cURL, or a direct URL).

---

## 🚀 Getting Started

1. Upload **`RemoteDownloadCloud.ipynb`** to your GitHub repository or Google Drive.
2. Open the notebook in **Google Colab**:
   - Directly via **File → Upload notebook** in [colab.research.google.com](https://colab.research.google.com/), or
   - Add an **Open in Colab** badge to your repository by replacing `YOUR_USERNAME/YOUR_REPO` and `main` below:

   ```markdown
   [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPO/blob/main/RemoteDownloadCloud.ipynb)
   ```

---

## 🛠️ Step-by-Step Usage

Run the notebook cells in order inside Google Colab:

### 1. Install Rclone & Enable Auto-Reconnect
Run the **`Install rClone`** cell:
- Keep `RCLONE` checked to install the latest Rclone binary (`https://rclone.org/install.sh`) and create `/root/.config/rclone`.
- Keep `AUTO_RECONNECT` checked to inject a JavaScript helper that attempts to click the Colab connect/reconnect buttons every 60 seconds.

### 2. Upload Your `rclone.conf`
Run the **`Upload your Rclone.conf file`** cell and click **Choose Files** to upload your local `rclone.conf`.
- The notebook automatically moves the uploaded file to `/root/.config/rclone/rclone.conf`.

### 3. Mount Your Cloud Remote *(Optional)*
Run the **`Rclone MOUNT / UNMOUNT`** cell:
- Select your remote from the **Rclone available config** dropdown (parsed automatically from `[remote_name]` sections in `rclone.conf`).
- Click **Mount** to mount the remote at:
  ```text
  /content/drives/<your_remote_name>
  ```
- You can inspect mounted folders in Colab's left **Files** sidebar to copy the exact destination folder path.

### 4. Prepare Your `wget` or `curl` Command
Prepare a resumable download command for your file:

- **Using `wget` (with resume):**
  ```bash
  wget -c "https://example.com/path/to/large-file.zip" --no-check-certificate
  ```
- **Using `curl` (with resume & original filename):**
  ```bash
  curl -C - -L -O "https://example.com/path/to/large-file.zip"
  ```

<details>
<summary>📺 Video Guides Included in the Notebook (How to Extract Download Links / Commands)</summary>

The notebook includes three walkthrough links by BoostUpStation showing how to grab `wget` or `curl` commands for Colab:
- **Method 1:** [Watch video guide (0:55 – 1:34)](https://youtu.be/kcNj4NSL30Y?t=55)
- **Method 2:** [Watch video guide (1:48 – 3:34)](https://youtu.be/lL2VWEpWS6E?t=108)
- **Method 3:** [Watch video guide (0:25 – 1:57)](https://youtu.be/YQ-GL8wkdDg?t=25)

</details>

### 5. Download & Move to Target Location
In the **`Download to Target Location`** cell, fill out the two form fields and run the cell:

1. **`location`** — Your target destination, either:
   - A **mounted path**, e.g. `/content/drives/mydrive/Downloads`
   - Or an **Rclone remote path** directly, e.g. `mydrive:Downloads`
2. **`wgetORcurl_command`** — Your full `wget` or `curl` command (e.g. `wget -c "https://..." --no-check-certificate`).

The cell downloads the file into `/content/Downloaded/` and then runs:
```bash
rclone -v move "/content/Downloaded/" "$location"
```

---

## ⚙️ Configuration Reference

### Notebook Form Parameters

| Cell | Parameter | Default | Description |
| :--- | :--- | :--- | :--- |
| **Install rClone** | `AUTO_RECONNECT` | `True` | Periodically triggers Colab connect/reconnect buttons (`60000` ms interval). |
| **Install rClone** | `RCLONE` | `True` | Downloads and installs Rclone into the Colab runtime. |
| **Download to Target Location** | `location` | `"target location in the cloud drive"` | Destination path (mounted folder or `remote:path`) for `rclone -v move`. |
| **Download to Target Location** | `wgetORcurl_command` | `""` | Shell command (`wget` or `curl`) used to fetch the target file. |

<details>
<summary>🔧 Rclone Mount Flags Used by the Notebook</summary>

When clicking **Mount**, the notebook executes `rclone mount` in `--daemon` mode with the following settings:

| Flag | Value | Purpose |
| :--- | :--- | :--- |
| `--user-agent` | `'Mozilla'` | Sets a standard browser user-agent string. |
| `--buffer-size` | `256M` | In-memory read-ahead buffer per open file. |
| `--transfers` | `10` | Number of parallel file transfers. |
| `--vfs-cache-mode` | `minimal` | Enables minimal VFS caching for compatibility. |
| `--vfs-read-chunk-size` | `500M` | Initial read chunk size for range requests. |
| `--vfs-cache-max-size` | `50G` | Maximum total size of cached files in `/content/temp/rCloneTemp`. |
| `--vfs-cache-max-age` | `0h0m1s` | Maximum age before cached objects become eligible for eviction. |
| `--vfs-cache-poll-interval` | `0m1s` | Interval between cache cleanup checks. |
| `--cache-dir` | `'/content/temp/rCloneTemp'` | Local temporary directory for Rclone VFS cache. |
| `--allow-other` | — | Allows non-root processes to access the FUSE mount. |

</details>

---

## 💡 Notes & Troubleshooting

- **Exact Filename Required on Upload:** The upload cell runs `mv rclone.conf /root/.config/rclone/rclone.conf`, so make sure your local file is named `rclone.conf` (lowercase) before uploading.
- **Resuming Interrupted Downloads:** Because `/content/Downloaded` is preserved within the same active Colab runtime session, re-running your `wget -c` or `curl -C -` command inside the same runtime will resume partial files. If the Colab runtime resets, temporary local files in `/content` are cleared.
- **Colab Disk Limits:** Google Colab instances have finite temporary local disk space. Ensure your target file fits on the Colab runtime disk before `rclone move` transfers it to your cloud remote.
- **Unmount Button Caveat:** In the notebook's `unmountCMD()` handler, `fusermount -uz` executes first, followed by a call to `runSh(...)` which is not defined in the notebook. If clicking **Unmount** raises a `NameError`, you can safely unmount manually in a code cell with:
  ```bash
  !fusermount -uz /content/drives/<your_remote_name>
  ```
- **Security Tip:** Keep your `rclone.conf` private — it contains authentication tokens for your cloud drives. Never commit `rclone.conf` to a public GitHub repository.

---

## 🙏 Credits

- **Original Notebook & Tutorials:** [BoostUpStation](https://www.youtube.com/boostupstation)
- **Cloud Transfer Engine:** [Rclone](https://rclone.org/)

