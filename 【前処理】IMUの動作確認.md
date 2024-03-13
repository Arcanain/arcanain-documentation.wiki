## IMUの動作確認手順（ROS2 Humble）
### (1) Build
[wit_node](https://github.com/fateshelled/wit_node)にアクセスし、**for Humble**内のコードを上から順に実行

### (2) Usage
- IMUをPCに接続後、以下のコマンドで確認<br>
`lsusb`  
　<br>
- アクセス制限の解除([dmesg のアクセス制限を外す方法](https://pyopyopyo.hatenablog.com/entry/2019/02/15/023159))<br>
/etc/sysctl.dに**dmesg.conf**ファイルを作成し、ファイル内に以下の内容を記述<br>
`kernel.dmesg_restrict=0`<br>
以下のコマンドを実行<br>
`sudo /sbin/sysctl --system`  
　<br>
- 不必要なパッケージの削除([/dev/ttyUSB0ができない原因](https://qiita.com/74th/items/f46bccd67b2ed6fc867f))<br>
`sudo apt remove brltty`<br>
`sudo udevadm control --reload`  
　<br>
- ポートの検索<br>
`dmesg | grep tty`   
　<br> 
- 動作確認<br>
`sudo chmod 666 /dev/ttyUSB0`  
`source ~/ros2_ws/install/setup.bash`  
`ros2 launch wit_node wit.launch.py`  
※rvizをしようする場合<br>
`ros2 launch wit_node wit_visualize.launch.py`