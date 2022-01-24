add to .bashrc from ~ directory

```
source /home/<yur-username-here>/AA_GOLF/ws_golfsmart/devel/setup.bash
cd /home/<your-username-here>/AA_GOLF/ws_golfsmart
alias sim_init="roslaunch golf_smart t1_initialize.launch"
alias robo_analyze="roslaunch golf_smart t2_analysis.launch"
alias robo_swing="roslaunch golf_smart t1_swing.launch"
alias home="cd ~"
alias robo_init="roslaunch golf_smart t1_intialize.launch sim:=false robot_ip:=10.10.10.###"
alias robo_enable="rosservice call robot_enable"
```