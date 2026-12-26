# ZCode for Kali Linux — GLM-5.4 Guide

![Kali Linux](https://img.shields.io/badge/Kali-Linux-blue?style=flat-square&logo=kalilinux&logoColor=white)
![GLM-5.4](https://img.shields.io/badge/Model-GLM--5.4-black?style=flat-square)
![ZCode](https://img.shields.io/badge/ZCode-4.2.1-red?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Linux%20x64-lightgrey?style=flat-square)

A simple guide by **UNFORGOUND** to install and use **ZCode** with **GLM-5.4** on **Kali Linux**.

ZCode is an AI coding agent desktop application by Z.ai. It can help with real software projects, project files, terminal commands, Git, and browser checks.

> Official GLM-5.4 announcement: https://z.ai/blog/glm-5.4

---

## Demo Videos

Watch the videos included in this repository:

- **Video 1:** [Watch Video 1](./1.mp4)
- **Video 2:** [Watch Video 2](./2.mp4)

---

## Download for Kali Linux

Download the official ZCode Linux x64 `.deb` package:

**[Download ZCode 4.2.1 for Linux x64 (.deb)](https://cdn-zcode.z.ai/zcode/electron/releases/4.2.1/linux-x64/ZCode-4.2.1-linux-x64.deb)**

Direct link:

```text
https://cdn-zcode.z.ai/zcode/electron/releases/4.2.1/linux-x64/ZCode-4.2.1-linux-x64.deb
```

---

## Installation on Kali Linux

### Method 1 — Download with wget

Open a terminal and run:

```bash
wget https://cdn-zcode.z.ai/zcode/electron/releases/4.2.1/linux-x64/ZCode-4.2.1-linux-x64.deb
```

Then install it:

```bash
sudo apt install ./ZCode-4.2.1-linux-x64.deb
```

### Method 2 — Install a downloaded file

If you already downloaded the `.deb` file, go to the download folder:

```bash
cd ~/Downloads
sudo apt install ./ZCode-4.2.1-linux-x64.deb
```

If dependencies are missing, run:

```bash
sudo apt --fix-broken install
```

---

## Launch ZCode

After installation, launch ZCode from the Kali application menu, or run:

```bash
zcode
```

Then:

1. Sign in with your Z.ai account, or use your API key.
2. Select **GLM-5.4** from the model picker.
3. Open your project folder.
4. Give ZCode a clear task and review changes before applying them.

---

## Requirements

- Kali Linux x64
- Internet connection
- Z.ai account, GLM Coding Plan, or API key
- A project folder to work on

---

## Useful Links

- GLM-5.4 official blog: https://z.ai/blog/glm-5.4
- ZCode Linux `.deb` download: https://cdn-zcode.z.ai/zcode/electron/releases/4.2.1/linux-x64/ZCode-4.2.1-linux-x64.deb

---

## Important Notes

- This is an unofficial community guide by **UNFORGOUND**.
- ZCode and GLM-5.4 belong to their respective owners.
- Always download software from official links.
- Review AI-generated code and terminal commands before running them.
- Do not share your API key, password, or private project data.

---

## UNFORGOUND

Learn. Build. Secure.
