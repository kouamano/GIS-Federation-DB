# システム設定の例
## 構成例 1
ローカルネットの他のマシンからpostgres☑️、Jupyterhub☑️、AIサーバ☑️にアクセスできる様にする。

MCPでAIとPostgresを連携させる☑️。

AIにjupyterhubを使わせて地理オブジェクトをplotさせる☑️（途中つまづくもユーザーの指摘により成功）。
```
<---                                     インターネット側: [OAI-PMH / URL-fetch]                                --->

                                                        ↑ 
                                                        ↓ 

|postgres      -設定 1.1|  |jupyterhub   -設定 1.2※|               
|linux         -設定 2                             |                 
|VirtualBox    -設定 3                             |    |llama.cpp   -設定 5.1|  |jupyterlab   -設定 5.2※|    |llama.cpp   -設定 7|
|mac 1         -設定 4                             |    |AIサーバ 1                              -設定 6  |    |AIサーバ 2   -設定 8|
|(169.254.6.201)                                   |    |(169.254.41.44)                                |    |(169.254.41.45)   |
    ↑                                                             ↑                                               ↑    
    ↓                                                             ↓                                               ↓    
<---------------------------------------------------プライベートネット (169.254../16)--------------------------------------------------->
    ↑
    ↓
|(169.254.6.200)      |
|container    -設定 9*|
|mac 2        -設定10*|
|(172.29.1.24)        |
    ↑
    ↓
<-----ローカルネット (172.17../16)----->
    ↑
    ↓
|PC            -設定11|


※jupyterサービスは本運用ではどちらか一つにする。
```
*:どちらかを選択する。

### 設定 1.1
すでに必要なDB・テーブル・ユーザーは作成済みである前提。

実際のDB操作については README.md を参照。


pg_hba.conf の設定: アクセス元のIPアドレスを許可する
```
  host    all             all             10.0.2.2/24            scram-sha-256 #ホストからのパスワードログインを許可
  host    all             all             169.254.6.200/16            scram-sha-256 #プライベートネットからのパスワードログインを許可
  host    all             all             172.17.185.71/16            scram-sha-256 #ローカルネットからのパスワードログインを許可
```

公開するDATABASEのTABLEに対してアクセスユーザーをGRANTする
  
DBに接続
```
  psql 01a1d2e2-5476-74e6-982b-6158fd9d9006
```
  
GRANT
```
  01a1d2e2-5476-74e6-982b-6158fd9d9006=# GRANT CONNECT ON DATABASE
    "01a1d2e2-5476-74e6-982b-6158fd9d9006"
  TO dbviewer;
  
  GRANT USAGE ON SCHEMA public TO dbviewer;
  
  GRANT SELECT ON TABLE
    public."01a1d331-836d-7551-8f15-bda257c9273c",
    public."01a23ae1-6564-75e4-9be8-a4c04caed95e"
  TO dbviewer;
  GRANT
  GRANT
  GRANT
```
  
他のDBも必要に応じてGRANTしていく
```
  gisfederation=# GRANT SELECT ON TABLE gisfederation TO dbviewer;
  GRANT
```

FW → 設定 2


### 設定 1.2
python3 nodejs npmをインストール。

npmの環境は ~/.local/
```
npm config set prefix ~/.local
```

jupyterhubのインストール：
```
mkdir -p /opt/jupyterhub
python3 -m venv /opt/jupyterhub
/opt/jupyterhub/bin/python -m pip install --upgrade pip
/opt/jupyterhub/bin/pip install \
    jupyterhub \
    jupyterlab
```

http-proxyのインストール：
```
npm install -g configurable-http-proxy
```

ひとまずの設定：linuxローカルユーザーでのログインとする

専用ユーザーの作成：
- id: jupyteruser
- pass: gisfederation
- 当該のjupyterインストールdirを上記ユーザーの所有にする
- ログイン禁止にする: /sbin/nologin だとjupyterの利用機能が制限されるので、sshのログインを禁止する

設定ファイル用dir：
```
mkdir -p /etc/jupyterhub
mkdir -p /var/lib/jupyterhub
```
内容:
- /etc/jupyterhub/jupyterhub_config.py
  ```
  c = get_config()
  
  # 全ネットワークインターフェースで待ち受ける
  c.JupyterHub.bind_url = 'http://0.0.0.0:8000'
  
  # Hub内部のデータベース
  c.JupyterHub.db_url = 'sqlite:////var/lib/jupyterhub/jupyterhub.sqlite'
  
  # Cookie secret
  c.JupyterHub.cookie_secret_file = '/var/lib/jupyterhub/cookie_secret'
  
  # 認証：Linux PAM
  # 認証に成功した既存Linuxユーザーを許可
  c.Authenticator.allow_all = True
  
  # Linuxユーザーの自動作成はしない
  c.LocalAuthenticator.create_system_users = False
  
  # 起動後のデフォルト画面
  c.Spawner.default_url = '/lab'
  ```

systemdへの登録:
- /etc/systemd/system/jupyterhub.service
  ```
  [Unit]
  Description=JupyterHub
  After=network.target
  
  [Service]
  Type=simple
  User=root
  WorkingDirectory=/var/lib/jupyterhub
  
  Environment="PATH=/opt/jupyterhub/bin:/usr/local/bin:/usr/bin:/bin"
  
  ExecStart=/opt/jupyterhub/bin/jupyterhub \
      -f /etc/jupyterhub/jupyterhub_config.py
  
  Restart=on-failure
  RestartSec=5
  
  [Install]
  WantedBy=multi-user.target
  ```
- reload
  ```
  systemctl daemon-reload
  systemctl enable jupyterhub
  systemctl start jupyterhub
  ```

FW → 設定 2

確認：
- ローカルのブラウザで確認 → ログインまで確認

api-tokenの発行：
- http://127.0.0.1:8000/hub/token にアクセス
- 「Token」ボタンをおすと発行画面に遷移する
  ```
  2bda7ef64281425895a31a4fcbbc2186
  ```

### 設定 2
- 外部へのport(5432)を開ける（postgres）
- 外部へのport(8000)を開ける（jupyterhub）
  ```
  firewall-cmd --permanent --add-port=8000/tcp
  firewall-cmd --reload
  ```

- jupyterhubの専用ユーザー
  ```
  name: jupyteruser
  pass: gisfederation
  ```

- jupyteruser をログイン禁止にする:
  
  sshd_config に AllowUsers ディレクティブがすでにあるのでなにもしない


- jupyteruserにクオータを設定する
  - quota on: fstabに加え、grubでも設定する必要がある
    ```
    grubby --update-kernel=ALL --args="rootflags=uquota"
    ```
    再起動する
  - quota設定
    ```
    # xfs_quota -x -c 'limit bsoft=4800m bhard=5g jupyteruser' /
    # xfs_quota -x -c 'limit bsoft=1800m bhard=2g jupyteruser' /home
    ```

### 設定 3
- ポートフォワードする: 5432 -> 54321（postgres）
- ポートフォワードする: 8000 -> 8000（jupyterhub）


### 設定 4
- 特に設定はない、mac 1からpostgresへのアクセスを確認する
  ```
  psql -U dbviewer -h 127.0.0.1 -d postgres -p 54321
  ```
- mac 1からlocalのjupyterhubへのアクセスを確認する: ブラウザで以下にアクセス（VBoxリブートなしでOK）
  ```
  127.0.0.1:8000
  ```

### 設定 5.1
#### llamaサーバ単体の起動
- 接続元を0.0.0.0で起動（デフォルトは127.0.0.1）
  ```
  llama-server -hf unsloth/Qwen3.6-35B-A3B-GGUF:Q4_K_M --host 0.0.0.0
  ```

#### MCPサーバの設定
postgres用
- ビルドdir: /home/spark-user/mcp/postgresql
- サーバーのビルド:
  ```
  git clone https://github.com/vallaksa/postgresql-mcp.git .
  npm install
  npm run build
  ```
- サーバーの設定
  - /home/spark-user/mcp/config/mcp.json （共通設定ファイル）
    ```
    {
      "mcpServers": {
        "postgresql": {
          "command": "node",
          "args": [
            "/home/spark-user/mcp/postgresql/dist/index.js"
          ],
          "env": {
            "DATABASE_URL": "postgresql://dbviewer:<pgユーザーのパスワード>@169.254.6.201:54321/01a1d2e2-5476-74e6-982b-6158fd9d9006"
          }
        }
      }
    }
    ```

OAI-PMH用
- ビルドdir: /home/spark-user/mcp/oai-pmh-mcp
  
-  https://github.com/mpasternak/oai-pmh-mcp をインストールする
    - uv をインストールする: /home/spark-user/.local/ 配下
      ```
      npm config set prefix ~/.local
      ```
    - oai-pmh-mcp をインストールする
      ```
      uv tool install oai-pmh-mcp
      ```

- サーバーの設定: つぎの設定を共通ファイルに追加する
  ```
      "oai-pmh": { 
      "command": "/home/spark-user/.local/bin/uvx",
        "args":
          [
            "--refresh",
            "--with",
            "mcp>=1.2.0,<2.0.0",
            "oai-pmh-mcp"
          ]
     }
  ```


opensearch ( https://github.com/opensearch-project/opensearch-mcp-server-py )
- ビルドdir: /home/spark-user/mcp/opensearch
- opensearch-mcp-server-py インストール: 既存の仮想環境 llm （コマンド: alm）で作業
  ```
  $ alm
  $ pip install opensearch-mcp-server-py
  ```
- 一旦 uvx で opensearch-mcp-server-py　を実行する（キャッシュ登録する、そうしないとllama-serverでタイムアウト）
  ```
  $ uvx opensearch-mcp-server-py
  ```
- サーバーの設定: つぎの設定を共通ファイルに追加する
  ```
  "opensearch": {
    "command": "/home/spark-user/.local/bin/uvx",
    "args": ["opensearch-mcp-server-py"]
  }
  ```


単純URLフェッチ（1）（GETのみ）
- ビルドdir: /home/spark-user/mcp/mcp-server-fetch
- mcp-server-fetch インストール:
  - uvをインストールする（既出）
  - mcp-server-fetch をインストールする
    ```
    uv tool install mcp-server-fetch
    ```

- サーバーの設定: つぎの設定を共通ファイルに追加する
  ```
  "fetch": {
    "command": "/home/spark-user/.local/bin/uvx",
      "args": [
        "mcp-server-fetch"
      ]
  }
  ```


単純URLフェッチ（2）（POST/PUT/PATCH/DELETE も可能らしい）
- ビルドdir: /home/spark-user/mcp/mcp-server-requests
- mcp-server-requests インストール
  https://github.com/coucya/mcp-server-requests に従う。

- サーバーの設定: つぎの設定を共通ファイルに追加する
  ```
  "mcp-server-requests": {
    "command": "python",
    "args": [
      "-m",
      "mcp_server_requests"
    ]
  }
  ```

#### llamaサーバー（+MCPサーバー）起動
MCP設定すると、api-keyを必須として要求される。
```
0.00.923.535 E srv  server_setup: security: server tools, MCP servers or MCP proxy are enabled on a non-loopback address without an API key
0.00.923.538 E srv  server_setup: set --api-key, bind to 127.0.0.1, or pass --allow-unauthenticated-tools on a trusted network
```

pythonの仮想環境 llm (起動コマンド: alm) でAPIキーを設定して起動、これでMCPサーバーも起動しているはず。
```
./build/bin/llama-server -hf unsloth/Qwen3.6-35B-A3B-GGUF:Q4_K_M --host 0.0.0.0 --mcp-servers-config /home/spark-user/mcp/config/mcp.json.3 --api-key "098496FC-30B1-49EA-85A2-5BE1C294589E"
```

MCPサーバー（UI）の確認
```
接続しているDBのテーブル一覧を表示してください。
```
```
接続しているデータベースには、以下の3つのテーブルがあります。

01a1d331-836d-7551-8f15-bda257c9273c
01a23ae1-6564-75e4-9be8-a4c04caed95e
spatial_ref_sys
```
OK。

ただし、（Qwen3.6の場合？）複数のDBを切り替えて使うには工夫が必要。 https://github.com/kouamano/GIS-Federation-DB/issues/6 

MCPのツールとして複数のDBが使えることを認識させるため、 https://github.com/kouamano/GIS-Federation-DB/issues/6 のように段階的に会話を構築する必要がある。

以下は上記会話に対応する設定例
- /home/spark-user/mcp/config/mcp.json.3
  ```
  {
    "mcpServers": {
    
      "postgresql": {
        "command": "node",
        "args": [
          "/home/spark-user/mcp/postgresql/dist/index.js"
        ],
        "env": {
          "DATABASE_URL": "postgresql://dbviewer:<パスワード>@169.254.6.201:54321/postgres"
        }
      },
      
      "gisfederation": {
        "command": "node",
        "args": [
          "/home/spark-user/mcp/postgresql/dist/index.js"
        ],
        "env": {
          "DATABASE_URL": "postgresql://dbviewer:<パスワード>@169.254.6.201:54321/gisfederation"
        }
      },
      
      "gbif": {
        "command": "node",
        "args": [
          "/home/spark-user/mcp/postgresql/dist/index.js"
        ],
        "env": {
          "DATABASE_URL": "postgresql://dbviewer:<パスワード>@169.254.6.201:54321/01a1d2e2-5476-74e6-982b-6158fd9d9006"
        }
      }
      
    }
  }
  ```


#### --webui-config
--webui-config-file の指定で挙動を指示できるらしい。

webui-configを試す:
```
./build/bin/llama-server -hf unsloth/Qwen3.6-35B-A3B-GGUF:Q4_K_M --host 0.0.0.0 --mcp-servers-config /home/spark-user/mcp/config/mcp.json.7  --webui-config-file /home/spark-user/llm-setting/ui-config_inf.json --api-key 098496FC-30B1-49EA-85A2-5BE1C294589E
```
内容を変更するとメッセージが変わることがあるので、効いてはいるらしいが確実に有効な指示方法はわからい。

### 設定 5.2 (使用停止)
Jupyterのもう一つの候補

1. DGX Dashboard から、llama.cppと同じユーザーでjupyterlabをstartさせる
2. ディレクトリ設定を考案中


### 設定 6
- AIサーバからpostgresへのアクセスを確認する
  ```
  psql -h 169.254.6.201 -U dbviewer -d postgres -p 54321
  ```

- AIサービス用に外部からのアクセスを許可する（9個）
  ```
  ufw allow 9931:9939/tcp
  ```


### 設定 7
#### llama-server単体の起動
```
./build/bin/llama-server -hf unsloth/Qwen3-Coder-Next-GGUF:UD-Q4_K_XL --host 0.0.0.0
```



### 設定 8


### 設定 9 （使用停止）
1. container インストール
   https://github.com/apple/container
2. container start （確認）
   ```
   container system start
   container list
   ID  IMAGE  OS  ARCH  STATE  IP  CPUS  MEMORY  STARTED
   （空）
   ```

#### ロードバランスする



### 設定10
パケットフィルターをかける（pfctl）

- フィルターファイルに以下を設定:
  
  /etc/pf.anchors/osamanoina
  ```
  pass in quick on en18 proto tcp from any to any port { 22, 80, 8000, 8080, 443, 54321, 9931, 19931 }
  ```

- フィルターをONにする
  ```
  pfctl -ef /etc/pf.anchors/osamanoina
  ```
  

#### ロードバランスしない （それぞれを異なるAIとして使う）
- mac 2 から mac 1 のpostgresへのアクセスを確認する - OK
  ```
  psql -U dbviewer -h mac1 -d postgres -p 54321
  ```
- socatでソケットを中継する（一般ユーザーでOK）
  - bin/net/scat-pg (pgsql)
    ```
    socat -d -d \
    TCP-LISTEN:54321,bind=172.29.1.24,reuseaddr,fork \
    TCP:169.254.6.201:54321
    ```

  - bin/net/scat-ai (llama.cpp)
    ```
    socat -d -d \
    TCP-LISTEN:9931,bind=172.29.1.24,reuseaddr,fork \
    TCP:169.254.41.44:9931
    ```

  - bin/net/scat-ai2 (llama.cpp)
    ```
    socat -d -d \
    TCP-LISTEN:19931,bind=172.29.1.24,reuseaddr,fork \
    TCP:169.254.41.45:9931
    ```
  
  - bin/net/scat-jh (jupyterhub)
    ```
    socat -d -d \
    TCP-LISTEN:8000,bind=172.29.1.24,reuseaddr,fork \
    TCP:169.254.6.201:8000
    ```

### 設定11
- 特に設定はない、mac 2を通してpostgresへの接続を確認する - OK
  ```
  psql -U dbviewer -h osamanoina -d postgres -p 54321
  ```

- mac 2を通してjupyterhubに接続する - OK

  ブラウザで 'osamanoina:8000' に接続

- mac 2を通してllama.cppに接続する - OK
  
  ブラウザで 'osamanoina:9931' に接続

- AIサーバからjupyterhubにアクセスしてnotebookを作成できるか試す - OK
  
  jupyterのmcpを試すも( https://github.com/datalayer/jupyter-mcp-server ; https://github.com/datalayer/jupyter-mcp-tools )、成功しない。
  urlフェッチ(POST/GET)でAIにトライさせると、効率が悪いものの成功する。なお、この場合 tokenを利用する必要がある。
  プロンプト例については prompt-example.md を参照。


# Appendix
余裕があれば以下をやってみる。


## llama.cpp UIのメッセージ改変

さらに、下の様に考えていたが、jupyternoteにAIサービスを埋め込み、紹介ページはサービス案内だけにする。

---

下方の様に考えていたが、ページを作って\<iframe\>で読み込むほうが簡単。

index.html
```
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8"></meta>
</head>
<body>
<H1>Kadai GIS Federation Service</H1>
<h2>Available services</h2>
Database<br>
<ul>
<li>gbif-fish : GBIF魚類データベース/提供元:本村浩之</li>
</ul>

<br>Use API Key:098496FC-30B1-49EA-85A2-5BE1C294589E to connect AI.<br>

<iframe src="http://172.29.1.24:9931" width="800" height="800"></iframe>
</body>
</html>
```

サーバースタート

python環境に入り、
```
python3 -m http.server 8080 --bind 0.0.0.0
```

最初の許可を求められるのが面倒なら以下を行っておく
```
sudo /usr/libexec/ApplicationFirewall/socketfilterfw \
  --add "$(which python3)"

sudo /usr/libexec/ApplicationFirewall/socketfilterfw \
  --unblockapp "$(which python3)"
```

なお、同じページでiframeによりjupyterhubへも案内することを試みたが、frame-ancesteors 'none' と、iframeを拒否する設定。

jupyterhubの設定変更が必要。reverse-proxyを用いても同じ設定変更が必要。

---

ユーザーへのメッセージを変更するにはソースコードを書き換え再ビルドするしかなさそうである。

そのメッセージは

./ui/apps/chat/src/lib/components/app/chat/ChatScreen/ChatScreenGreeting.svelte (v1.1.0)

にあるが、直接の cmake 対象でなく、別途 npm (>=20)でビルドする必要があるらしい。
その後、さらに cmake する必要がある。

## neo4j連携
