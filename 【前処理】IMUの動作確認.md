## IMUの動作確認手順（ROS2 Humble）
### (1) Build
[wit_node](https://github.com/fateshelled/wit_node)にアクセスし、**for Humble**内のコードを上から順に実行  
![Screenshot 2024-03-13 at 14 19 34](https://github.com/Arcanain/arcanain-documentation/assets/150788121/9bb59bbc-e3c6-4ff6-a458-58e321fa4631)
  
### (2) Usage
- IMUをPCに接続後、以下のコマンドで確認<br>
`lsusb`  
　<br>
- アクセス権限の付与
`sudo chmod 666 /dev/ttyUSB0`  
　<br>
**※下記のようなエラーが出た場合は(i)を実行 ** 
<img width="752" alt="Screenshot 2024-03-14 at 14 35 11" src="https://github.com/Arcanain/arcanain-documentation/assets/150788121/3569e7a0-c13c-4776-bfb3-5bee220ae182">  
<br>
- (i)アクセス制限の解除([dmesg のアクセス制限を外す方法](https://pyopyopyo.hatenablog.com/entry/2019/02/15/023159))<br>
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
<img width="930" alt="Screenshot 2024-03-13 at 15 28 52" src="https://github.com/Arcanain/arcanain-documentation/assets/150788121/4f4600dc-036b-4d1f-8096-87ac742a6ee9">
  
　<br> 
- 動作確認([wit_node](https://github.com/fateshelled/wit_node))<br> 
`source ~/ros2_ws/install/setup.bash`  
`ros2 launch wit_node wit.launch.py`  
※rvizをしようする場合<br>
`ros2 launch wit_node wit_visualize.launch.py`  
 <br>
IMUの動作がrviz上で反映されていることを確認   
<img width="1361" alt="Screenshot 2024-03-13 at 15 33 26" src="https://github.com/Arcanain/arcanain-documentation/assets/150788121/9ded8518-c0bb-493c-972c-f1e8afee3734">
