# ✨ AI Auto-Complete Textbox

A premium, client-side AI-powered text suggestion engine built with **Transformers.js**. This application runs a Large Language Model (DistilGPT2) directly in your browser, ensuring privacy, speed, and offline capability once the model is cached.

![AI Demo](https://raw.githubusercontent.com/omkarpabe/auto-complete-textbox/master/screenshot.png) *(Note: Add a real screenshot after hosting)*

## 🚀 Key Features

- **Privacy-First**: All processing happens locally in your browser. No data ever leaves your device.
- **Real-Time Suggestions**: Context-aware text generation powered by ONNX Runtime.
- **Smart Interface**: "Tab-to-accept" functionality similar to modern IDEs and Gmail.
- **Zero Configuration**: No API keys, no backend server, and no complex setup required.
- **Live Statistics**: Real-time character and word counting.

## 🛠️ Technology Stack

- **Frontend**: Vanilla HTML5, CSS3 (Modern Flexbox/Grid).
- **AI Engine**: [Transformers.js](https://huggingface.co/docs/transformers.js/) by Hugging Face.
- **Model**: `Xenova/distilgpt2` (Quantized for web performance).

## 💻 How to Run Locally

### 1. Prerequisite
You need a local web server to run the project (due to browser security restrictions on `ES6 Modules`).

### 2. Quick Start Options

#### Option A: Using VS Code (Recommended)
1. Open this folder in **VS Code**.
2. Install the **Live Server** extension.
3. Right-click `aicomments.html` and select **"Open with Live Server"**.

#### Option B: Using Python
If you have Python installed, run this in your terminal:
```bash
python -m http.server 8000
```
Then open `http://localhost:8000/aicomments.html` in your browser.

#### Option C: Using Node.js (npx)
```bash
npx serve .
```

## 📂 Project Structure

- `aicomments.html`: The main entry point containing UI and AI logic.
- `.gitignore`: Configured to exclude model weights if downloaded locally.

## 📝 Usage Instructions

1. **Load**: Wait for the "✅ AI Model Ready" status (approx. 30-60s on first load).
2. **Type**: Start typing a sentence like *"I am going to"* or *"The weather today is"*.
3. **Wait**: Pause for 1 second to let the AI "think".
4. **Accept**: Press the **Tab** key or click the **Accept** button to insert the suggestion.

---
Built with ❤️ by [Omkar Pabe](https://github.com/omkarpabe)
