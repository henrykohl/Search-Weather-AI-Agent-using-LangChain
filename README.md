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
  1. Thought
  2. Action
  3. Observation

  <img src="Images/AgentAgentExt.jpg" width=80%>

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
  - 先複製 `main.py` 的內容
  - 新增 streamlit 介面內容
    ```python
    st.set_page_config(
        page_title="Agentic AI Assistant", # 瀏覽器分頁標籤上顯示的標題文字。
        page_icon="🤖",                    # 分頁標籤旁邊的小圖示（Favicon）。
        layout="centered"      # 讓網頁內容集中顯示在畫面中央（其他選項如 "wide" 寬版面）。            
    )
    ```
      - 設定瀏覽器分頁與整體版面的外觀（通常必須放在整個 Streamlit 腳本的最上方）：
    ```python
    st.title("🤖 Agentic AI Assistant")
    st.markdown("Search + Weather AI Agent using LangChain")
    ```
      - st.title(...) 用來畫出網頁的主標題
      - st.markdown(...) 用來顯示副標題或說明文字。
    ```python
    user_query = st.text_input(
        "Enter your query:",
        placeholder="Example: ..." # 是輸入框空白時顯示的灰色提示字。
    ) # 在畫面上畫出一個單行文字輸入框，並把使用者輸入的文字存進變數 user_query；

    if st.button("Run Agent"): # 畫出一個寫著 "Run Agent" 的按鈕。
    ```
    - 在 Streamlit 的運作機制中，按下按鈕會觸發整份 Python 腳本從頭重新執行一次，並在這一次執行中讓 st.button(...) 回傳 True，進而執行縮排裡面的邏輯。
    ```python
    if user_query:
    ```
    - 先確認 user_query 不是空字串。
    ```python
      with st.spinner("Agent is thinking..."):
    ```
    - 因為 Agent 在背後可能會跑好幾輪工具呼叫（搜尋、查天氣、LLM 推理），需要花幾秒鐘。
    - st.spinner 會在 with 區塊執行期間顯示一個轉圈圈的讀取動畫與提示文字，讓使用者知道系統正在運作、沒有當機。
    ```python
        try:
          response = agent_executor.invoke({
            "input": user_query
          })
    ```
    - 這是前端介面與後端 AI 的橋樑！它把使用者在網頁輸入的問題包成字典 {"input": user_query}，正式交給 agent_executor 啟動前面提到的 5 步驟工作迴圈。
    ```python
          st.success("Response Generated") # 顯示綠色成功提示條。
          st.markdown("## Final Response") # 用 Markdown 語法印出二級標題。
          st.write(response["output"])     # 取出 agent_executor 整理好的最終答案，渲染在網頁上。
    ``` 
    - 等迴圈跑完拿到回傳字典 response 後，才執行三個步驟
    ```python
        except Exception as e:
          st.error(f"Error: {str(e)}")
    ```
      - 如果執行過程發生 API 逾時、金鑰錯誤、網路斷線等例外狀況，except 會接住錯誤並用紅色錯誤框 st.error(...) 顯示出來，避免整個網頁直接崩潰噴出難懂的 Traceback。
    ```python
    else:
      st.warning("Please enter a query")
    ```
      - 如果使用者什麼都沒打就按按鈕，就會跳出黃色警告框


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