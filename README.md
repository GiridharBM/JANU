# JANU

A voice assistant that listens, thinks and speaks on your own computer. Web search, memory and tools are all switched off until you allow them.

> **This repository holds the demo and documentation.** The source code is private. I can walk through it on request.

## Demo

https://github.com/user-attachments/assets/1940cd11-7476-4651-953f-40c1d972bcb3

JANU answers a typed message, asks before it remembers a preference, and uses it in the next answer once it is approved. The glowing orb shows what JANU is doing.

*This is the web chat with the local model selected. Some waiting is cut: the two answers took 14 and 3 seconds. The voice loop is not shown, and one clip does not prove that memory shaped the answer.*

[Read the case study](https://portfolio-nine-sepia-69.vercel.app/work/janu)

## How to use it

### Web chat

1. Open JANU and follow the short setup. Choose **Ollama** to keep the answers on your own computer.
2. Leave **Web** off, or switch it on if you want answers from the internet.
3. Type a message in **Chat**.
4. To let JANU remember things, open **Memory** and switch it on.
5. When you mention a preference, it appears under **To review**. Choose **Approve**, **Edit** or **Reject**.
6. JANU uses only the preferences you approved.

### Voice

1. Say **"hey jaanu"**.
2. Ask your question. The orb brightens while JANU listens, and it stops recording when you go quiet.
3. Listen to the reply, then ask a follow-up straight away without repeating the phrase.

## How it works

![JANU architecture, from the wake phrase to the spoken reply](architecture.png)

- **Speech to text:** faster-whisper, on the device
- **Answers:** a local model through Ollama (qwen3:8b)
- **Spoken reply:** Piper, on the device
- **Tools:** denied by default. Each call passes a permission check and is written to an audit log.
- **Clients:** a web app served from the same computer, and an Android app

## Results

- 813 automated tests passed on 1 January 2027.
- In one live voice test on 26 December 2026, speech to text took 0.42 seconds and the whole turn took 21.1 seconds. Speech output has been rewritten since then, and that live test has not been repeated yet.

## Limits

- The web chat uses a remote model unless you select the local one. Only the voice loop is local from end to end.
- You cannot interrupt JANU while it is speaking.
- The Android app builds and passes its tests, but it has not been tried on a phone.
- Access over the home network uses plain HTTP with a token, so keep it on a network you trust.

## Built with

Python, faster-whisper, Ollama, Piper, Silero VAD, Flutter

Made by [Giridhar B M](https://portfolio-nine-sepia-69.vercel.app)
