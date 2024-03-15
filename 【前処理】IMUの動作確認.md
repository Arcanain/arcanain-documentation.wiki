## IMUの動作確認手順（ROS2 Humble）
### (1) Build
[wit_node](https://github.com/fateshelled/wit_node)にアクセスし、**for Humble**内のコードを上から順に実行 
![Screenshot 2024-03-13 at 14 19 34](https://github.com/Arcanain/arcanain-documentation/assets/150788121/9bb59bbc-e3c6-4ff6-a458-58e321fa4631)
  
### (2) Usage
- **IMUをPCに接続後、以下のコマンドで確認**  
`lsusb`  
  
- **ポートの検索**  
`dmesg | grep tty`  

◯ dmesgが使えない場合は(i)を実行  
<img width="594" alt="Screenshot 2024-03-15 at 14 06 07 1" src="https://github.com/Arcanain/arcanain-documentation/assets/150788121/c7788827-3da2-4abb-bf87-62904122f071">  
  
(i)：アクセス制限の解除([dmesgのアクセス制限を外す方法](https://pyopyopyo.hatenablog.com/entry/2019/02/15/023159))  
 /etc/sysctl.dに**dmesg.conf**ファイルを作成し、ファイル内に以下の内容を記述      
 `kernel.dmesg_restrict=0`  
 以下のコマンドを実行  
 `sudo /sbin/sysctl --system`  
  
◯ ポートに接続できない場合は(ii)を実行  <img width="920" alt="Screenshot 2024-03-14 at 14 42 30" src="https://github.com/Arcanain/arcanain-documentation/assets/150788121/d4a5ba60-ae3b-47c8-aa3a-d8a6f9516eab">
    
(ii)：brlttyというパッケージが妨害しているため、以下のコマンドを実行して削除([/dev/ttyUSB0ができない原因](https://qiita.com/74th/items/f46bccd67b2ed6fc867f))  
`sudo apt remove brltty`  
`sudo udevadm control --reload`  
  
(ii)の実行後、接続できていることがわかる<img width="927" alt="Screenshot 2024-03-14 at 14 42 48" src="https://github.com/Arcanain/arcanain-documentation/assets/150788121/48e865c4-d349-4860-938a-8f13ee04f6ed">  
  
- **IMUが接続されているttyUSB0にアクセス権限を付与**  
`sudo chmod 666 /dev/ttyUSB0`  
  
- **動作確認**([wit_node](https://github.com/fateshelled/wit_node))  
`source ~/ros2_ws/install/setup.bash`  
`ros2 launch wit_node wit.launch.py`  
※rvizをしようする場合  
`ros2 launch wit_node wit_visualize.launch.py`  
  
IMUの動作がrviz上で反映されていることを確認   
<img width="1361" alt="Screenshot 2024-03-13 at 15 33 26" src="https://github.com/Arcanain/arcanain-documentation/assets/150788121/9ded8518-c0bb-493c-972c-f1e8afee3734">
