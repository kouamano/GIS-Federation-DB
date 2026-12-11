# システム設定の例
## 構成例 1
ローカルネットの他のマシンからpostgres、Jupyterhub、AIサーバにアクセスできる様にする。

MCPでAIとPostgresを連携させる。

AIにjupyterhubを使わせて地理オブジェクトをplotさせる。
```
<---                                     インターネット側: [OAI-PMH / URL-fetch]                                --->

                                                        ↑ 
                                                        ↓ 

|postgres      -設定 1.1|  |jupyterhub   -設定 1.2|               
|linux         -設定 2                           |                 
|VirtualBox    -設定 3                           |          |llama.cpp   -設定 5|           |llama.cpp   -設定 7|
|mac 1         -設定 4                           |          |AIサーバ 1   -設定 6|           |AIサーバ 2   -設定 8|
|(169.254.6.201)                                 |         |(169.254.41.44)    |          |(169.254.41.45)    |
    ↑                                                             ↑                                 ↑        
    ↓                                                             ↓                                 ↓           
<-----------------------------------------プライベートネット (169.254../16)----------------------------------------->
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
```
*:どちらかを選択する。

### 設定 1.1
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

ひとまずの設定：linuxユーザーでのログイン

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
- ローカルのブラウザで確認 → ログイン画面まで確認

### 設定 2
- 外部へのport(5432)を開ける（postgres）
- 外部へのport(8000)を開ける（jupyterhub）
  ```
  firewall-cmd --permanent --add-port=8000/tcp
  firewall-cmd --reload
  ```

### 設定 3
- ポートフォワードする: 5432 -> 54321（postgres）
- [未設定]ポートフォワードする: 8000 -> 8000（jupyterhub）


### 設定 4
- 特に設定はない、mac 1からpostgresへのアクセスを確認する
  ```
  psql -U dbviewer -h 127.0.0.1 -d postgres -p 54321
  ```

### 設定 5
#### llamaサーバ単体の起動
- 接続元を0.0.0.0で起動（デフォルトは127.0.0.1）
  ```
  llama-server -hf unsloth/Qwen3.6-35B-A3B-GGUF:Q4_K_M --host 0.0.0.0
  ```

#### MCPサーバ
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
  
  https://github.com/mpasternak/oai-pmh-mcp  をインストールする
    - uv をインストールする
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

単純URLフェッチ
- ビルドdir: /home/spark-user/mcp/mcp-server-fetch
- インストール:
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


#### llamaサーバー（+MCPサーバー）起動
MCP設定すると、api-keyを必須として要求される。
```
0.00.923.535 E srv  server_setup: security: server tools, MCP servers or MCP proxy are enabled on a non-loopback address without an API key
0.00.923.538 E srv  server_setup: set --api-key, bind to 127.0.0.1, or pass --allow-unauthenticated-tools on a trusted network
```

APIキーを設定して起動、これでMCPサーバーも起動しているはず。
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
          "DATABASE_URL": "postgresql://dbviewer:0sj!m0sj!m@169.254.6.201:54321/postgres"
        }
      },
      
      "gisfederation": {
        "command": "node",
        "args": [
          "/home/spark-user/mcp/postgresql/dist/index.js"
        ],
        "env": {
          "DATABASE_URL": "postgresql://dbviewer:0sj!m0sj!m@169.254.6.201:54321/gisfederation"
        }
      },
      
      "gbif": {
        "command": "node",
        "args": [
          "/home/spark-user/mcp/postgresql/dist/index.js"
        ],
        "env": {
          "DATABASE_URL": "postgresql://dbviewer:0sj!m0sj!m@169.254.6.201:54321/01a1d2e2-5476-74e6-982b-6158fd9d9006"
        }
      }
      
    }
  }
  ```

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
準備中

### 設定 8
準備中

### 設定 9 (ペンディング)
以下の設定は不十分であり、十全に機能しない。 → 設定 10

1. container インストール
   https://github.com/apple/container
2. container start （確認）
   ```
   container system start
   ```
3. 作業ディレクトリ
   ```
   mkdir -p container-app/tcp-relay
   ```
4. container-app/tcp-relay/dockerfile
   ``` 
   FROM alpine:latest
   
   RUN apk add --no-cache socat
   
   COPY relay.sh /relay.sh
   
   RUN chmod +x /relay.sh
   
   ENTRYPOINT ["/relay.sh"]
   ```
5. container-app/tcp-relay/relay.sh
   ```   
   #!/bin/sh
   
   SERVER1="169.254.6.201" #mac 1
   SERVER2="169.254.41.44" #AI
   
   # Server 1
   socat TCP-LISTEN:54321,reuseaddr,fork \
         TCP:${SERVER1}:54321 &
   
   # Server 2
   socat TCP-LISTEN:9931,reuseaddr,fork \
         TCP:${SERVER2}:9931 &
   
   wait
   ```
6. ビルド
   ```
   cd container-app/tcp-relay/ #dockerfileがあるディレクトリ
   container build -t tcp-relay .
   ```
7. コンテナ起動 container-app/tcp-relay/crun01.sh
   ```
   container run -d \
    --name tcp-relay \
    -p 0.0.0.0:54321:54321/tcp \
    -p 0.0.0.0:9931:9931/tcp \
    tcp-relay:latest
   ```


- 起動確認
  ```
  container ls
  tcp-relay  docker.io/library/tcp-relay:latest                   linux  arm64  running  192.168.64.3/24  4     1024 MB  2026-11-30T07:23:06Z
  ```

### 設定10 (こちらを選択する)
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

#### ロードバランスする


### 設定11
- 特に設定はない、mac 2を通してpostgresへの接続を確認する - OK
  ```
  psql -U dbviewer -h osamanoina -d postgres -p 54321
  ```
- mac 2を通してllama.cppに接続する - OK
  
  ブラウザで 'osamanoina:9931' に接続
