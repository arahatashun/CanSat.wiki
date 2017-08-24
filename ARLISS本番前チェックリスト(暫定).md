
1.GitHubのmasterから最新のコードをraspberry piのlocalに持ってくる.

```git pull origin master```

2.本番で使うコードの確認.

```shell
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

3./home/pi/cansatにsequence.txtがないか確認する.

```test -f sequence.txt```

もし存在すれば(返り値がTrueであれば)

```sudo rm sequence.txt```

4.raspiberry piの時計が更新されているか確認する.

```date```

5.自動起動設定の確認.

```sudo systemctl status rover.service```

で現在のstatusを確認.

```systemctl list-unit-files --type=service```

で今のserviceが有効か無効かを確認.

もしdisableになっていたら

```sudo systemctl enable rover.service```

でenableにする.

