# wslc_compose_study1

## 概要

* WSL コンテナーの Compose 対応がまだ数か月はかかるらしい（2026年12月時点）のでサードパーティの Compose を導入する

wslc-compose（サードパーティ）    
https://github.com/bacarndiaye/wslc-compose  

Compose support in WSLc  
https://github.com/microsoft/WSL/issues/40948  
> 具体的な時期はお伝えできませんが、おそらく数か月後になるでしょう

## 詳細

### uv インストール（任意）

```sh
winget install --id astral-sh.uv -e
```

### wslc-compose のインストール

```sh
uv tool install "wslc-compose==0.7.2"
```

```sh
> wslc-compose --version
wslc-compose 0.7.2
```

### wslc-compose の実行

```sh
wslc-compose up
```

http://localhost:8080


```sh
> wslc ps       
コンテナー ID       イメージ           コマンド                     作成済み      状態                  ポート                      名前
98e299351c51   nginx:latest   "/docker-entrypoint.…"   約 1 分前    Up About a minute   127.0.0.1:8080->80/tcp   wslc_compose_study1…
```

```sh
wslc-compose exec nginx bash
```

```sh
> wslc-compose exec nginx bash
root@98e299351c51:/# 
```

```sh
apt update
apt install nano
cd /usr/share/nginx/html
```

```
root@98e299351c51:/usr/share/nginx/html# ls
50x.html  index.html
```

```sh
nano index.html
```


