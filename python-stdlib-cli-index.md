# Python 標準函式庫 CLI 模組清單

整理自 [Modules command-line interface (CLI)](https://docs.python.org/3/library/cmdline.html)。

- 文件版本：Python 3.14.3
- 整理日期：2026-04-01
- 用途：先快速瀏覽有哪些標準函式庫模組可直接從命令列使用，之後再挑適合深入做範例的主題。
- 分類標準：以「一般 Python 開發者平常會不會手動在終端機使用」來區分，不等於模組本身的重要性。

## 日常常用

| module name | 主要用途（一句話） | 連結 |
| --- | --- | --- |
| `base64` | 在終端機做 Base64、Base32、Base85 等資料編解碼。 | [docs](https://docs.python.org/3/library/base64.html#module-base64) |
| `calendar` | 快速列印月曆、年曆與日期格式。 | [docs](https://docs.python.org/3/library/calendar.html#calendar-cli) |
| `filecmp` | 比對檔案或資料夾是否相同。 | [docs](https://docs.python.org/3/library/filecmp.html#module-filecmp) |
| `gzip` | 壓縮或解壓 `.gz` 檔案。 | [docs](https://docs.python.org/3/library/gzip.html#gzip-cli) |
| `http.server` | 在本機快速開一個簡單的靜態 HTTP 伺服器。 | [docs](https://docs.python.org/3/library/http.server.html#http-server-cli) |
| `json` | 驗證、格式化並美化輸出的 JSON。 | [docs](https://docs.python.org/3/library/json.html#json-commandline) |
| `mimetypes` | 依副檔名推測檔案的 MIME 類型。 | [docs](https://docs.python.org/3/library/mimetypes.html#mimetypes-cli) |
| `pydoc` | 在終端機查 Python 文件，或啟動簡易文件伺服器。 | [docs](https://docs.python.org/3/library/pydoc.html#module-pydoc) |
| `sqlite3` | 進入 SQLite 命令列介面查詢或操作資料庫。 | [docs](https://docs.python.org/3/library/sqlite3.html#sqlite3-cli) |
| `tarfile` | 建立、列出、測試或解開 tar 封存檔。 | [docs](https://docs.python.org/3/library/tarfile.html#tarfile-commandline) |
| `timeit` | 量測小段 Python 程式碼的執行時間。 | [docs](https://docs.python.org/3/library/timeit.html#timeit-command-line-interface) |
| `unittest` | 從命令列執行單元測試。 | [docs](https://docs.python.org/3/library/unittest.html#unittest-command-line-interface) |
| `uuid` | 產生各種版本的 UUID。 | [docs](https://docs.python.org/3/library/uuid.html#uuid-cli) |
| `venv` | 建立 Python 虛擬環境。 | [docs](https://docs.python.org/3/library/venv.html#venv-cli) |
| `webbrowser` | 從命令列開啟網址或檔案到預設瀏覽器。 | [docs](https://docs.python.org/3/library/webbrowser.html#webbrowser-cli) |
| `zipfile` | 建立、列出、測試或解開 ZIP 壓縮檔。 | [docs](https://docs.python.org/3/library/zipfile.html#zipfile-commandline) |

## 偶爾有用

| module name | 主要用途（一句話） | 連結 |
| --- | --- | --- |
| `ast` | 用來剖析、顯示或驗證 Python 抽象語法樹（AST）結構。 | [docs](https://docs.python.org/3/library/ast.html#ast-cli) |
| `asyncio` | 啟動 `asyncio` 的互動式環境，方便測試非同步程式碼。 | [docs](https://docs.python.org/3/library/asyncio.html#asyncio-cli) |
| `cProfile` | 用 C 實作的 Python 程式效能分析工具，通常比 `profile` 更快。 | [docs](https://docs.python.org/3/library/profile.html#module-cProfile) |
| `code` | 啟動簡易版的 Python 互動式直譯器。 | [docs](https://docs.python.org/3/library/code.html#module-code) |
| `dis` | 反組譯 Python 位元組碼，查看實際執行的指令內容。 | [docs](https://docs.python.org/3/library/dis.html#dis-cli) |
| `doctest` | 執行文件字串中的範例測試，確認說明和程式行為一致。 | [docs](https://docs.python.org/3/library/doctest.html#doctest-cli) |
| `ensurepip` | 在目前 Python 環境安裝或更新 `pip`。 | [docs](https://docs.python.org/3/library/ensurepip.html#ensurepip-cli) |
| `fileinput` | 從命令列一次讀多個檔案或標準輸入做逐行處理。 | [docs](https://docs.python.org/3/library/fileinput.html#module-fileinput) |
| `inspect` | 從命令列查看模組、類別或物件的原始碼與資訊。 | [docs](https://docs.python.org/3/library/inspect.html#inspect-module-cli) |
| `pdb` | 啟動 Python 互動式除錯器。 | [docs](https://docs.python.org/3/library/pdb.html#pdb-cli) |
| `pickle` | 讀取、檢視或處理 pickle 序列化資料。 | [docs](https://docs.python.org/3/library/pickle.html#pickle-cli) |
| `platform` | 顯示作業系統、硬體與 Python 執行平台資訊。 | [docs](https://docs.python.org/3/library/platform.html#platform-cli) |
| `profile` | 純 Python 版的程式效能分析工具，適合學習 profiling 流程。 | [docs](https://docs.python.org/3/library/profile.html#profile-cli) |
| `pstats` | 讀取並整理 profiling 結果報表。 | [docs](https://docs.python.org/3/library/profile.html#module-pstats) |
| `random` | 從命令列產生隨機數值或做簡單抽樣。 | [docs](https://docs.python.org/3/library/random.html#random-cli) |
| `runpy` | 用模組名稱或檔案路徑執行 Python 程式。 | [docs](https://docs.python.org/3/library/runpy.html#module-runpy) |
| `site` | 顯示 Python 安裝位置與 `sys.path` 等站台設定。 | [docs](https://docs.python.org/3/library/site.html#site-commandline) |
| `sysconfig` | 顯示 Python 建置與安裝設定，例如 include/lib 路徑。 | [docs](https://docs.python.org/3/library/sysconfig.html#sysconfig-cli) |
| `tabnanny` | 檢查程式碼是否有 Tab 和空白混用造成的縮排歧義。 | [docs](https://docs.python.org/3/library/tabnanny.html#module-tabnanny) |
| `trace` | 追蹤程式執行流程、函式呼叫與覆蓋率。 | [docs](https://docs.python.org/3/library/trace.html#trace-cli) |
| `zipapp` | 把 Python 應用程式打包成可執行的 `.pyz` 檔。 | [docs](https://docs.python.org/3/library/zipapp.html#zipapp-command-line-interface) |

## 偏冷門可先略過

| module name | 主要用途（一句話） | 連結 |
| --- | --- | --- |
| `compileall` | 批次把 `.py` 檔編譯成 `.pyc` 位元組碼。 | [docs](https://docs.python.org/3/library/compileall.html#compileall-cli) |
| `encodings.rot_13` | 用 ROT13 規則做簡單文字轉換。 | [docs](https://docs.python.org/3/library/codecs.html#text-transforms) |
| `ftplib` | 提供簡單的 FTP 命令列客戶端功能。 | [docs](https://docs.python.org/3/library/ftplib.html#module-ftplib) |
| `idlelib` | 啟動 IDLE 圖形化 Python 開發環境。 | [docs](https://docs.python.org/3/library/idle.html#idlelib-cli) |
| `pickletools` | 反組譯並分析 pickle 資料內容。 | [docs](https://docs.python.org/3/library/pickletools.html#pickletools-cli) |
| `poplib` | 提供簡單的 POP3 郵件收信客戶端功能。 | [docs](https://docs.python.org/3/library/poplib.html#module-poplib) |
| `py_compile` | 將單一 `.py` 檔編譯成 `.pyc`。 | [docs](https://docs.python.org/3/library/py_compile.html#py-compile-cli) |
| `pyclbr` | 分析 Python 原始碼中的類別與函式定義結構。 | [docs](https://docs.python.org/3/library/pyclbr.html#module-pyclbr) |
| `quopri` | 編解碼 quoted-printable 文字內容，常見於電子郵件。 | [docs](https://docs.python.org/3/library/quopri.html#module-quopri) |
| `symtable` | 檢查 Python 原始碼的符號表資訊，幫助理解變數作用域。 | [docs](https://docs.python.org/3/library/symtable.html#symtable-cli) |
| `this` | 印出「The Zen of Python」，屬於 Python 哲學彩蛋。 | [docs](https://docs.python.org/3/library/cmdline.html) |
| `tokenize` | 將 Python 原始碼切成 token，方便做分析或除錯。 | [docs](https://docs.python.org/3/library/tokenize.html#tokenize-cli) |
| `turtledemo` | 啟動 `turtle` 圖形模組的示範程式集。 | [docs](https://docs.python.org/3/library/turtle.html#module-turtledemo) |

## 備註

- `encodings.rot_13` 在官方 CLI 清單中有列出，但沒有獨立模組頁，這裡先連到 `codecs` 的相關說明。
- `this` 在官方 CLI 清單中有列出，但官方文件沒有獨立頁面，這裡先連回總清單頁。
