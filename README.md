# JANU

A voice assistant that listens, thinks and speaks on your own computer. Web search, memory and tools are all switched off until you allow them.

> **This repository holds the demo and documentation.** The source code is private. I can walk through it on request.

## Demo

https://github.com/user-attachments/assets/a27b5868-c904-4410-9f65-e65561af6391

JANU starts with memory and web access off, notices a preference in a chat, and saves it only after it is approved.

*This is the web chat with the local model selected. Waiting is cut: the two answers took 9.7 and 2.5 seconds. The voice loop is not shown.*

[Read the case study](https://portfolio-nine-sepia-69.vercel.app/work/janu)

## How to use it

### Web chat

1. Open JANU and follow the short setup. Choose **Ollama** to keep the answers on your own computer.
2. Leave **Web retrieval** off, or switch it on if you want answers from the internet.
3. Type a message in **Chat**.
4. To let JANU remember things, open **Memory** and switch it on.
5. When you mention a preference, it appears under **Pending**. Choose **Approve**, **Edit** or **Reject**.
6. JANU uses only the preferences you approved.

### Voice

1. Say **"hey jaanu"**.
2. Ask your question. JANU stops recording when you go quiet.
3. Listen to the reply, then ask a follow-up straight away without repeating the phrase.

## How it works

![JANU architecture, from the wake phrase to the spoken reply](architecture.png)

- **Speech to text:** faster-whisper, on the device
- **Answers:** a local model through Ollama (qwen3:8b)
- **Spoken reply:** Piper, on the device
- **Tools:** denied by default. Each call passes a permission check and is written to an audit log.
- **Clients:** a web app served from the same computer, and an Android app

## Results

- 811 automated tests passed on 30 December 2026.
- In one live voice test on 26 December 2026, speech to text took 0.42 seconds and the whole turn took 21.1 seconds. Speech output has been rewritten since then, and that live test has not been repeated yet.

## Limits

- The web chat uses a remote model unless you select the local one. Only the voice loop is local from end to end.
- You cannot interrupt JANU while it is speaking.
- The Android app builds and passes its tests, but it has not been tried on a phone.
- Access over the home network uses plain HTTP with a token, so keep it on a network you trust.

## Built with

Python, faster-whisper, Ollama, Piper, Silero VAD, Flutter

Made by [Giridhar B M](https://portfolio-nine-sepia-69.vercel.app)
