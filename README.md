🐍 PythonAI: Neural Smart IDE

PythonAI is a cutting-edge, single-file web-based IDE designed to bridge the gap between static code editing and intelligent execution. Powered by the Gemini 2.5 Flash API, it treats AI not just as a chatbot, but as a Neural Interpreter that reasons through your code to find logical flaws, syntax errors, and provides instant, context-aware auto-fixes.

🌟 Why Neural Interpretation?

Traditional compilers are excellent at catching syntax errors (tokens), but they are blind to logical intent.

Feature

Standard Compiler

PythonAI (Neural)

Syntax Error Detection

✅

✅

Infinite Loop Prediction

❌

✅

Mathematical Logic Audit

❌

✅

Contextual Auto-Fix

❌

✅

Semantic Analysis

❌

✅

🚀 Key Features

🧠 Deep Logical Analysis

PythonAI identifies "silent bugs"—code that is syntactically correct but logically broken. For example, if you use a diameter formula where an area formula is required, the AI flags the discrepancy between your function name and the implementation.

🛠️ One-Click Neural Auto-Fix

Found an error? The AI FIX button doesn't just explain the mistake; it reconstructs your source code with the fix applied, maintaining your coding style and comments while ensuring logical soundness.

💻 Pro-Grade Editor

Integrated with the Monaco Editor—the same engine that powers VS Code.

Full syntax highlighting for Python.

Intelligent indentation and bracket matching.

Smooth performance with a desktop-class feel.

📊 Real-Time Diagnostics

A dedicated diagnostic panel separates Token Errors (syntax) from Logic Flaws, giving developers clear insights into why their code might be failing.

🔍 Variable State Tracking

The IDE captures and displays the final state of your variables after execution, allowing you to inspect data without cluttering your code with print() statements.

🛠️ Tech Stack

Frontend: HTML5, Tailwind CSS

Code Editor: Monaco Editor

AI Core: Google Gemini 2.5 Flash API

Icons: FontAwesome 6

⚙️ Setup & Deployment

PythonAI is designed as a single-file application, making it incredibly easy to deploy on GitHub Pages, Vercel, or Netlify.

Clone the repository:

git clone [https://github.com/your-username/python-ai-ide.git](https://github.com/your-username/python-ai-ide.git)


Configure API Key:

Locate the apiKey constant in index.html.

Add your Gemini API Key from the Google AI Studio.

Run:
Simply open index.html in any modern web browser.

🛡️ Security Note

The current version is a client-side implementation. For public deployment, it is recommended to:

Use Environment Variables for the API Key.

Restrict your API key to your specific domain via the Google Cloud Console.

📄 License

This project is licensed under the MIT License.
