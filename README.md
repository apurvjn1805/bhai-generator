# Bhai Simulator

A fun page that randomly shows messages from your friend.

## Project Structure

```
bhai-simulator/
├── index.html       ← the page
├── messages.csv     ← all the bhai messages (edit this!)
└── README.md
```

## How to use

### 1. Add your messages
Open `messages.csv` and replace the sample lines with real messages.
One message per line. The first line (`message`) is the header — keep it.

```
message
bhai sun na yaar
bhai ek second
...
```

### 2. Open the page
You need a local server because the page fetches the CSV file.

**Easiest way — Python:**
```bash
cd bhai-simulator
python3 -m http.server 8000
```
Then open → http://localhost:8000

**Or use VS Code:**
Install the Live Server extension → right-click `index.html` → Open with Live Server

> ⚠️ Double-clicking index.html directly won't work (browser blocks local file fetches).
> Always use a local server.
