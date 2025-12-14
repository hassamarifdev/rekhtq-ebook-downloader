## 🐍 Step 1: Install Python

### 🔹 Check if Python is already installed
Open **Command Prompt / Terminal** and run:

```bash
python --version
```

If Python is **not installed**, follow the steps below.

---

### 🔹 Download Python

1. Go to:  
   👉 https://www.python.org/downloads/
2. Download **Python 3.10 or newer**
3. Run the installer
4. **IMPORTANT:**  
   ✅ Check the box **“Add Python to PATH”**
5. Click **Install**

After installation, verify again:

```bash
python --version
```

---

## 🌐 Step 2: Install Firefox Browser

Selenium uses Firefox to automate ebook pages.

1. Download Firefox from:  
   👉 https://www.mozilla.org/firefox/
2. Install Firefox normally
3. Open Firefox once to ensure it works

---

## 🧩 Step 3: Install GeckoDriver (Very Important)

Firefox automation **requires GeckoDriver**.

### 🔹 Download GeckoDriver

1. Go to:  
   👉 https://github.com/mozilla/geckodriver/releases
2. Download the version for your OS:
   - **Windows** → `geckodriver-win64.zip`
   - **macOS** → `geckodriver-macos.tar.gz`
   - **Linux** → `geckodriver-linux64.tar.gz`

---

### 🔹 Setup GeckoDriver

#### 🪟 On Windows

1. Extract `geckodriver.exe`
2. Move it to:

```text
C:\Windows\
```

(or any folder already added to PATH)

---

#### 🍎 On macOS / 🐧 Linux

```bash
chmod +x geckodriver
sudo mv geckodriver /usr/local/bin/
```

---

### 🔹 Verify GeckoDriver

```bash
geckodriver --version
```

---

## 📦 Step 4: Install Required Python Libraries

Open **Command Prompt / Terminal** and run:

```bash
pip install selenium pillow
```

---

### 🔹 Libraries Used in This Project

| Library     | Purpose |
|------------|---------|
| selenium   | Controls Firefox browser |
| pillow     | Image processing & PDF creation |
| argparse  | Command-line arguments (built-in) |
| os         | File & folder management (built-in) |
| time       | Delays between actions (built-in) |
| sys        | System arguments (built-in) |
| urllib    | URL handling (built-in) |

---

## 📁 Step 5: Project Folder Structure

```text
content/
 └── ebook_name/
     ├── browser-screenshot/
     ├── single-page-screenshot/
     └── pdf-file/
```

---

## ▶️ Step 7: How to Run the Script

```bash
python python EbookConvertor.py --url <url_link> --name <book_name>
```

---

## ❤️ Final Words

Happy Coding 🚀📘

**Hassam Arif** [Follow me on GitHub](https://github.com/hassamarifdev)
