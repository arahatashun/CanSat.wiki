# まずinstall
```shell
sudo apt-get install watchdog
```
# watchdog.serviceの編集
```shell
sudo nano  /lib/systemd/system/watchdog.service
```
[Install]の下に下記を追加して、保存後、ファイルを閉じます。
```shell
WantedBy=multi-user.targe
```
# 自動起動設定を行います。
```shell
sudo update-rc.d watchdog enable
```

# カーネルモジュールの読み込み
```shell
sudo nano /etc/modules
```