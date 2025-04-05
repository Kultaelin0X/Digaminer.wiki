# 🚀 Quick Start (Windows)

Digaminer comes with ready-to-use binaries and example `.cmd` files for mining **Goldiga (GDG)** — a coin based on the RX0 algorithm. Follow these simple steps to get started:

---

## ✅ 1. Download and Extract

1. Download the latest release from the [Releases](https://github.com/Kultaelin0X/Digaminer/releases) page.
2. Extract the zip file to a folder of your choice.

---

## ⚙️ 2. Edit the `.cmd` File

In the extracted folder, locate the example file:

```
Start smartpool GDG.cmd
```

Right-click it and choose **Edit** to open it in a text editor (e.g., Notepad).

You will see something like this:

```
@echo off
cd %~dp0

cls
:loop

REM ------------------------------------------------------------
REM Change --login to your Wallet
REM We are using max-hashrate 900 to give us a margin
REM Adjust --threads to something that works well.
REM   I suggest starting with 2 or 3 but it all depends on your CPU
REM ------------------------------------------------------------

DigaMiner.exe --url smartpool.goldi.ga:7272 --login YOUR_WALLET_ADDRESS --threads 4 --fetch-status 1 --pool-balance 1 --max-hashrate 940
if ERRORLEVEL 1 goto custom
timeout /t 10
goto loop

:custom
echo Some error occurred. <Add custom commands here>
timeout /t 10
goto loop
```

---

### 🔁 What to Change

Replace:

- `YOUR_WALLET_ADDRESS` → with your **own Goldiga wallet address**

Optional adjustments:

- `--threads 4` → Number of threads used by the miner. Tune based on your CPU.
- `--max-hashrate 940` → Maximum allowed hashrate. This provides a safety margin.
- `--fetch-status 1` → Enables periodic status output from the pool.
- `--pool-balance 1` → Queries pool balance (for transparency).

---

## ▶️ 3. Start Mining

After saving the file, simply **double-click** it to start mining.  
A command window will open showing mining stats and accepted shares.

---

## 🧠 Tips

- Try different `--threads` settings to see what gives best performance without generating too many in the submit queue.
- The miner loops automatically and retries on errors.
- You can edit the `:custom` section to handle errors in your own way.
- If Windows Defender flags the miner, add an exclusion (this is a common false positive for mining software).

---

## 📄 Advanced Parameters

You can see all available parameters by running:

```
DigaMiner.exe --help
```

---

Happy mining! ⛏️
