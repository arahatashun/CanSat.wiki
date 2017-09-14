0.朝Gerlachにて、Sealevel　pressureの調整を行う

sea level.outはベースキャンプで標高1191mで調整する
その後bme280.cのMEAN_SEA_LEVEL_PRESSUREを書き換える

1.GitHubのmasterから最新のコードをraspberry piのlocalに持ってくる.

```git pull origin master```

2.I2C系とGPSのチェック.

```shell
sudo i2cdetect 1
```

でI2C系の接続チェック.

```shell
cat /dev/ttyS0
```

```shell
cd test_program
make gps
sudo ./gps.out
```

でgpsのチェック.

```shell
cd test_program
make bme280
sudo ./bme280.out
```

で気圧センサーのチェック.(単調増加、単調減少していないことを確認)

3.本番で使うコードの確認.

```shell
flight.cのタイムアウト
地磁気のオフセット
ゴール座標
PIパラメーター
偏角
```

本番で使う全てのコードをコンパイルする.

```shell
make flight.out
make forward.out
make ground_compass.out
make goal.out
```

4./home/pi/cansatにsequence.txtがないか確認する.

```test -f sequence.txt```

もし存在すれば(返り値がTrueであれば)

```sudo rm sequence.txt```

5.raspberry piの時計が更新されているか確認する.

```date```

万が一wifiが繋がらずに,時計を無理やり変える必要がある場合(ないはず)
```shell
sudo date -s "02/08 14:11 2017"
```
で変えられるが,その後一切ntpサーバーなどの時計と同期してはいけないので最終手段.

6.自動起動設定の確認.

```sudo systemctl status rover.service```

で現在のstatusを確認.

```systemctl list-unit-files --type=service```

で今のserviceが有効か無効かを確認.

もしdisableになっていたら

```sudo systemctl enable rover.service```

でenableにする.

7. tmuxの確認
```shell
tmux detach
```