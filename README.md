# Tom Riddle's Diary

An interactive, in-browser experience inspired by Tom Riddle's diary from the Harry Potter series. Open the diary, write in it, and receive responses from a fragment of Tom Riddle's soul.

This is powered entirely by a local LLM running in your browser via WebGPU. No API keys, no server, and your conversations with Tom never leave your device.

## How it works

- Single `index.html` file — no build step, no dependencies to install
- Uses [WebLLM](https://github.com/mlc-ai/web-llm) to run `Phi-3.5-mini` entirely in-browser
- Requires WebGPU — Chrome 113+ or Edge 113+
- Downloads ~2 GB on first visit, cached in IndexedDB thereafter

## Usage

Open `index.html` in Chrome or Edge. Wait for the model to load, click the diary to open it, and start writing.

## Disclaimer

This project is an unofficial fan creation and is not affiliated with, endorsed by, or connected to J.K. Rowling, Warner Bros. Entertainment, or any other rights holders of the Harry Potter franchise. Harry Potter and all related characters, names, and indicia are trademarks and copyrights of their respective owners. This project is made for personal, non-commercial use only.
