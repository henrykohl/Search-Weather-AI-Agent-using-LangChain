# Langchain Agent

A minimal LangChain-based agent project built for experimentation and learning. This repository demonstrates how to set up a Python environment, install dependencies, and run a simple agent-driven application using environment-based API keys.

## Features

- Simple LangChain agent scaffold
- Environment variable support via `.env`
- Example app entrypoints: `app.py`, `main.py`
- Notebook research work in `research/agent_demo.ipynb`

## Technology

- Python 3.11
- LangChain
- OpenAI API
- dotenv for environment configuration

## Architecture

This repository is organized as a small Python agent project:

- `app.py` - Primary application script for launching the agent logic.
- `main.py` - Secondary entrypoint, typically used for testing or demo execution.
- `requirements.txt` - Python dependencies required to run the project.
- `.env` - Local environment variables containing API keys.
- `research/agent_demo.ipynb` - Jupyter notebook for experimentation and development notes.

The application follows a simple architecture:

1. Load configuration from `.env`.
2. Initialize the agent and language model client.
3. Execute the agent workflow through `app.py` or `main.py`.

## Getting Started

### Prerequisites

- Python 3.11
- `conda` or any Python virtual environment manager

### Installation

```bash
conda create -n langagent python=3.11 -y
conda activate langagent
pip install -r requirements.txt
```

### Configuration

Create a `.env` file at the repository root and add your API keys:

```dotenv
OPENAI_API_KEY="your-openai-api-key"
TAVILY_API_KEY="your-tavily-api-key"
WEATHERSTACK_API_KEY="your-weatherstack-api-key"
```

> Do not commit your `.env` file or secret keys to source control.

### Run the Project

Use one of the Python entrypoints:

```bash
python app.py
```

or

```bash
python main.py
```

### Notebook Exploration

Open the research notebook for additional agent demos and experiments:

```bash
jupyter notebook research/agent_demo.ipynb
```

## Project Structure

```text
.
├── .env
├── README.md
├── app.py
├── main.py
├── requirements.txt
└── research/
    └── agent_demo.ipynb
```

## Contribution

Contributions are welcome. If you'd like to improve this repo, open an issue or submit a pull request with enhancements, bug fixes, or documentation improvements.

## License

This project is provided under an open source-friendly license. Add a license file if you want to publish this repository publicly.

---

# Lecture resource

* [Lecture Video](https://www.youtube.com/watch?v=i8zFcHHGXxI)

* Github Repository：[Search-Weather-AI-Agent-using-LangChain](https://github.com/entbappy/Search-Weather-AI-Agent-using-LangChain)

* Main Project Repository：[Complete-Agentic-AI-Course](https://github.com/henrykohl/Complete-Agentic-AI-Course)

# My notes

* `requirements.txt`

* `research/agent_demo.ipynb`

* (50:50) [hwchase17/react - LangSmith - LangChain](https://smith.langchain.com/hub/hwchase17/react)

* (53:52) Agent & Agent Executor(handles these three steps)
  1. Sends inputs and previous messages to the agent.
  2. Gets the next action from the agent.
  3. Executes that tool with provided input
  4. Adds the tool's observation back into the history.
  5. Loops again with updated history until the agent says the Final Answer.

* (1:02:55) 建立 `app.py` -- 之後改名為 `main.py`

* (1:05:10) [weatherstack](https://weatherstack.com)
  - 註冊一個帳號
  - 獲得 Weatherstack API key
  - 用瀏覽器開啟，注意，填入API key後，不需要`{}`，請去掉
    - [填入API key 與想要查詢的城市](https://api.weatherstack.com/current?access_key={WEATHERSTACK_API_KEY}&query={city}) (Lecture 使用舊版方式不能用了)
    - [填入API key 與 城市 Mumbai](https://api.apilayer.net/weatherstack/current?access_key={WEATHERSTACK_API_KEY}&query={Mumbai}) (2026/12 新版方式)
  - 

* 複製 `research/.env` 到 `.env`

* (1:12:17) 執行 
  ```bash
  python app.py
  ```
  
* 將 `app.py` 改名成 `main.py`

* 重新建立 `app.py`

* (1:16:20) 執行 `streamlit run app.py`
  - 開啟瀏覽器 (https://localhost:8000)
  - 輸入 "Find the capital of France and the current weather"

* (1:19:20) 開啟瀏覽器登入 [Render](render.com)

* (1:20:03) 建立 `.gitignore`

* Github 操作
  - Lecture demo 是現在 Windows 本機建立 python project
  - 再到 Github 建立 reposiotory
  - 執行 
    ```bash
    git clone https://github.com/entbappy/Search-Weather-AI-Agent-using-LangChain.git
    ```
  - 將生成的 `.git` 資料夾 複製到 python project 資料夾內
  - 執行
    ```bash
    git add . 
    git commit -m "updated"
    git push origin main
    ```
  
* (1:22:08) 再次進入 [Render](render.com)
  - 在 "Create a new Service" 中選 "New Web Servic"
  - 在 "Public Git Repository" 填入此 project git repository 的網址
    - "Build command"：
      - "pip install -r requirements.txt"
    - "Start command"：
      - "streamlit run app.py --server.port $PORT --server.address 0.0.0.0"
    - "Instance Type"：
      - "Free"
    - "Environment Variables"：
      - 新增 OPENAI_API_KEY 與 對應的值
      - 新增 TAVILY_API_KEY 與 對應的值
      - 新增 WEATHERSTACK_API_KEY 與 對應的值
    - 按下 **Deploy Web Service** (需要花一點時間)
    - 部署成功後，取得網址並實際測試
      - 服務上線後，在服務頁面頂部或左側資訊區會看到一組 *.onrender.com 的公開網址。
    - 用瀏覽器開啟那一個公開網址
      - 輸入問題 "Find the capital of Nepal and tell me the weather of that"

* 最後要注意一件很重要的事情，有兩個檔案，因為安全原因並沒有被存在 Github 中
  - 實做時要建立此兩檔案 `research/.env` 與 `.env`
  - 檔案內加入以下三個 key 與  對應值
    <pre>
    OPENAI_API_KEY = ""
    TAVILY_API_KEY = ""
    WEATHERSTACK_API_KEY = ""
    </pre>
  - 對應值存放處 [Project API key store](https://github.com/henrykohl/Security-Storage/)