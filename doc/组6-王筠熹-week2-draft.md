# Week2 实验报告
**GitHub仓库链接**
https://github.com/YunxiWang-coder/week2
## 1. 实验任务
本次实验主要完成以下任务：
+ 任务 1：Linux 基础命令练习
+ 任务 2：Python 基础编程练习
+ 任务 3：ROS1 安装验证
+ 任务 4：CATKIN 工作空间与功能包
+ 任务 5：Turtlesim 小乌龟基础
  

---
## 2. 实现过程
### 2.1 任务一步骤说明
**实验过程包含以下步骤**
1. 第一步：
   - 使用mkdir命令新建一个名为testdir的文件夹，使用touch命令新建一个名为a.txt的空白文件，ls命令查看创建结果
   - 使用mv命令将a.txt移动到testdir文件夹内，ls查看移动结果
   - 使用rm命令删除a.txt，使用rmdir命令删除testdir文件夹，ls查看删除结果
具体操作代码及运行截图如下
>操作代码

```
mkdir testdir
touch a.txt
ls
mv a.txt testdir/
ls
rm testdir/a.txt
rmdir testdir
ls
```
>运行截图
![](../imgs/任务1.1.jpg)
2. 第二步：
   - 先造几个带文字的文件方便搜索，具体操作代码如下：
   ```
   mkdir grep_demo
   echo "hello ros" > grep_demo/f1.txt
   echo "linux test" > grep_demo/f2.txt
   ```
   - `-n`显示匹配的行号；`-r`递归，搜整个文件夹里面所有文件
  具体操作代码及运行截图如下
  >操作代码

  ```
  grep -n "ros" grep_demo/f1.txt
  grep -r "ros" grep_demo
  ```
  >运行结果截图
  ![](../imgs/任务1.3.jpg)
3. 第三步：
   - 选一个简单的进行安装，比如 `tree`
   ```
   sudo apt update
   sudo apt install tree
   ```
   - 安装完成，验证是否装上，`dpkg -l` 命令列出已安装包，管道 `|` 交给 grep 过滤名字
   ```
   dpkg -l | grep tree
   ```
   - 出现对应的包信息就代表成功，如下图所示
  ![](../imgs/任务1.2.jpg)
4. 第四步：
   - 开一个后台进程当测试，比如 sleep,使用ps命令查看进程
   ```
   sleep 300 &
   ps aux | grep sleep
   ```
   - 找到 `sleep` 那一行的 PID（第二列数字），使用kill命令终止进程
   ```
   kill （这里填PID）
   ```
   - 再用 `ps aux | grep sleep` 确认进程消失，结果如下图所示
  ![](../imgs/任务1.4.jpg)

---
### 2.2 任务二步骤说明
**实验过程包含以下步骤**
1. 第一步：
   - 在 Week2 目录下新建 task2 文件夹。将下面两个脚本保存在该文件夹内，并在终端进入该文件夹后运行
   ```
   mkdir -p week2/task2
   cd week2/task2
   ```
   - 新建文件，用 `nano hello.py`打开编写，输入`print("Hello, Python!")`,保存后运行`python3 hello.py`，结果如下图所示
  ![](../imgs/任务2.1.jpg)
2. 第二步：
   - 使用`nano sum.py`创建sum.py文件并打开编写，输入下列内容。使用 input() 分两次读取输入，用 int() 将输入转换为整数，计算并输出两数之和
   ```
   a = int(input())
   b = int(input())
   print(a + b)
   ```
   - 保存后执行 `python3 sum.py`，分别运行两次：
  第一次依次输入 2 和 3，预期输出 5
  第二次依次输入 -2 和 5，预期输出 3
  运行结果如下图所示
  ![](../imgs/任务2.2.jpg)
---
### 2.3 任务三步骤说明
1. 第一步
   - 输入`roscore`判断电脑有没有装好 ROS Noetic,显示`command not found`说明未安装，如果未安装进行安装流程
   - **安装流程**
   安装基础工具
    ```
    sudo apt install curl gnupg
    ```
   导入 ROS 密钥
    ```
    sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
    ```
    添加清华 ROS 源
    ```
    sudo sh -c '. /etc/lsb-release && echo "deb http://mirrors.tuna.tsinghua.edu.cn/ros/ubuntu/ `lsb_release -cs` main" > /etc/apt/sources.list.d/ros-latest.list'
    ```
    更新列表
    ```
    sudo apt update
    ```
    安装 Noetic 完整版
    ```
    sudo apt install ros-noetic-desktop-full
    ```
    配置环境变量
    ```
    echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc
    source ~/.bashrc
    ```
    新开终端，输入`roscore`，能正常启动即为安装成功，如下图所示
    ![](../imgs/任务3.1.jpg)
2. 第二步：
   - 保持 `roscore` 终端不关，**新开一个终端**，输入`rosnode list`,会看到`/rosout`，
   - 输入`echo $ROS_DISTRO`，进行环境变量验证，输出应该是 `noetic`
  如下图所示
   ![](../imgs/任务3.3.jpg)
### 2.4 任务四步骤说明
#### 2.4.1 工作空间与编译
1. 第一步：
   新建终端，依次执行，运行结果如下图所示
   ```
   mkdir -p ~/catkin_ws/src
   cd ~/catkin_ws
   catkin_make
   ```
   ![](../imgs/任务4.1.jpg)
2. 第二步：
   编译完输入`source devel/setup.bash`刷新环境
#### 2.4.2 创建功能包 beginner_tutorials
1. 第一步：
   进入 src
   ```
   cd ~/catkin_ws/src
   catkin_create_pkg beginner_tutorials std_msgs rospy
   ```
2. 第二步：
   再回到根目录编译一次，输出结果如下图所示
   ```
   cd ~/catkin_ws
   catkin_make
   ```
   ![](../imgs/任务4.2.jpg)
#### 2.4.3 HelloWorld 节点
1. 第一步：
   新建文件夹script，使用cd命令进入script文件夹
   ```
   cd ~/catkin_ws/src/beginner_tutorials
   mkdir scripts
   cd scripts
   ```
2. 第二步：
   新建 `hello_ros.py`，在文件中输入以下内容并保存
   ```
   #!/usr/bin/env python3
   import rospy

   if __name__ == '__main__':
    rospy.init_node('hello_node')
    rospy.loginfo("Hello ROS!")
    ```
3. 第三步：
   保存之后，加执行权限
   ```
   chmod +x hello_ros.py
   ```
4. 第四步：
   编译、运行，最终结果如下图所示
   ![](../imgs/任务4.3.jpg)
#### 2.4.4 发布者与订阅者
1. 第一步：
   `cd ~/catkin_ws/src/beginner_tutorials/scripts`进入 scripts,新建`talker.py`，打开文件并输入以下内容
   ```
   #!/usr/bin/env python3
   import rospy
   from std_msgs.msg import String

   def talker():
       pub = rospy.Publisher('chatter', String, queue_size=10)
       rospy.init_node('talker', anonymous=True)
       rate = rospy.Rate(10)
       while not rospy.is_shutdown():
           msg = "hello world"
           rospy.loginfo(msg)
           pub.publish(msg)
           rate.sleep()

   if __name__ == '__main__':
    try:
        talker()
    except rospy.ROSInterruptException:
        pass
    ```
2. 新建`listener.py`，打开文件并输入以下内容
   ```
   #!/usr/bin/env python3
   import rospy
   from std_msgs.msg import String

   def callback(data):
       rospy.loginfo("I heard: %s" % data.data)

   def listener():
       rospy.init_node('listener', anonymous=True)
       rospy.Subscriber("chatter", String, callback)
       rospy.spin()

   if __name__ == '__main__':
       rospy.init_node('listener', anonymous=True)
       listener()
    ```
3. 第三步：
   给权限，输入`chmod +x talker.py listener.py`
4. 第四步：
   修改 `CMakeLists.txt`，在末尾加上以下内容，修改后如图所示
   ```
   catkin_install_python(PROGRAMS
   scripts/hello_ros.py
   scripts/talker.py
   scripts/listener.py
   DESTINATION ${CATKIN_PACKAGE_BIN_DESTINATION}
   )
   ```
   ![](../imgs/任务5.5.jpg)
5. 第五步
   准备两个终端：
   - 终端 1：`rosrun beginner_tutorials talker.py`
   - 终端 2：`rosrun beginner_tutorials listener.py`
  终端1会持续打印`hello world`,终端2输出 `I heard: hello world`，如下图所示
  ![](../imgs/任务4.4.jpg)
  ![](../imgs/任务4.5.jpg)
  再新开第四个终端`rqt_graph`，运行后结果如图所示
  ![](../imgs/任务4.6.jpg)
6. 第六步：
   修改 `listener.py`，删掉 `anonymous=True`
   将原来的`rospy.init_node('listener', anonymous=True)`改成`rospy.init_node('listener')`,保存，重新 运行`catkin_make` + `source devel/setup.bash`
   先启动第一个 listener，再启动第二个 listener：
   - 第二个启动时，**第一个 listener 节点会被自动踢掉、退出**。
   - 原因：节点名字固定，ROS 不允许同名节点同时存在。
### 2.5 任务五步骤说明
#### 2.5.1 键盘控制
1. 第一步：
   新建两个终端：
   - 终端1（启动乌龟仿真窗口）：`rosrun turtlesim turtlesim_node`
   - 终端2（键盘控制）：`rosrun turtlesim turtle_teleop_key`
2. 第二步：
   鼠标点一下终端2窗口，再按方向键，乌龟开始运动，如下图所示
    ![](../imgs/任务5.1.jpg)
#### 2.5.2 查看话题并从终端控制小乌龟
1. 第一步：
   新开终端，查看话题列表`rostopic list`
2. 第二步：
   查看速度话题信息`rostopic info /turtle1/cmd_vel`
   消息类型为`geometry_msgs/Twist`
3. 第三步：
   发指令，让乌龟往前走
   - `-r 2`：每秒发 2 次
   - `Ctrl + C` 停止发送
   ```
   rostopic pub -r 2 /turtle1/cmd_vel geometry_msgs/Twist '{linear: {x: 1.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}'
   ```
   运行轨迹如下图所示
   ![](../imgs/任务5.4.jpg)
#### 2.5.3用 Python 程序控制小乌龟画圆
1. 第一步：
在 `beginner_tutorials/scripts` 新建 `draw_circle.py`，在新建文件中输入：
   ```
   #!/usr/bin/env python3
   import rospy
   from geometry_msgs.msg import Twist

   def draw_circle():
       rospy.init_node("draw_circle")
       pub = rospy.Publisher("/turtle1/cmd_vel", Twist, queue_size=10)
       rate = rospy.Rate(10)
       vel = Twist()
       # 线速度向前、角速度旋转，就会画圆
       vel.linear.x = 2.0
       vel.angular.z = 2.0

       while not rospy.is_shutdown():
           pub.publish(vel)
           rate.sleep()

   if __name__ == '__main__':
       try:
           draw_circle()
       except rospy.ROSInterruptException:
           pass
   ```
2. 第二步：
   给此文件执行权限：
   ```
   chmod +x ~/catkin_ws/src/beginner_tutorials/scripts/draw_circle.py
   ```
3. 第三步：
   去 `CMakeLists.txt` 里把 `draw_circle.py` 加到 `catkin_install_python` 列表，再编译
   ```
   cd ~/catkin_ws
   catkin_make
   source devel/setup.bash
   ```
4. 第四步：
   运行代码`rosrun beginner_tutorials draw_circle.py`，最终结果如图所示：
   ![](../imgs/任务5.3.jpg)

## 3. 遇到的问题与解决方法
### 3.1. Linux 基础命令部分
1. `grep -rn` 使用时报错，搜索不到内容

- 现象：执行 grep 命令没有输出关键字匹配结果。
- 原因：路径写错；不理解`‑r`递归遍历子目录、`‑n`显示行号参数含义；文件编码问题。
- 解决：确认执行命令的工作目录，`‑r`代表递归向下查找所有子文件，`‑n`用来打印匹配内容所在行号；核对文件路径。
2. apt/dpkg 软件安装验证失败

- 现象：dpkg‑l 查询看不到刚安装的软件。
- 原因：apt 命令没有加 sudo 权限；包名搜索关键词不准确。
- 解决：安装软件必须加上 sudo 获取管理员权限；`dpkg -l | grep`后使用简短关键字模糊检索包名。
### 3.2. Python 脚本开发问题

1. 运行 py 脚本提示语法错误、输入数字求和结果异常

- 现象：输入数字相加得到字符串拼接结果，如`2+3`输出`23`。
- 原因：没有使用`int()`把 input 读取到的字符串转为整型。
- 解决：对 input 获取的输入做 int 强制类型转换，再进行算术运算。

2. 直接双击 py 文件无法运行，只能终端执行

- 原因：py 是脚本文件，需要 python3 解释器执行，双击不会调用解释器；文件缺少可执行权限。
- 解决：在终端使用`python3 xxx.py`运行；如需直接执行，添加执行权限`chmod +x`，并且在脚本首行添加 shebang 声明。
### 3.3. ROS Noetic 安装与环境变量

1. 打开新终端 roscore 找不到命令

- 现象：当前终端可以正常使用 roscore，新开终端提示命令不存在。
- 原因：没有把 ROS 环境配置写入`~/.bashrc`，新终端不会自动 source ROS 环境。
- 解决：执行`echo "source /opt/ros/noetic/setup.bash" >> ~/.bashrc`，执行`source ~/.bashrc`刷新环境。

2. rosdep 初始化失败，网络报错

- 现象：rosdep init/update 网络超时、连接失败。
- 原因：官方源访问不稳定。
- 解决：更换国内 rosdep 源镜像完成初始化。

### 3.4. Catkin 工作空间、功能包与话题通信

1. catkin_make 编译报错

- 现象：catkin_make 编译失败，找不到依赖包。
- 原因：创建功能包时没有添加完整依赖（rospy、std_msgs 等）；功能包放在 catkin_ws 外面；文件夹名字含有中文、空格。
- 解决：创建功能包补齐依赖；代码必须放在 catkin_ws/src 目录；路径全部使用英文。

2. Python 节点运行报错：ImportError，或者节点不启动

- 现象：rosrun 找不到脚本，运行节点直接闪退。
- 原因：①scripts 目录下 py 脚本**没有执行权限**，忘记`chmod +x xxx.py`；②脚本首行 shebang 写错，Noetic 必须指定`#!/usr/bin/env python3`；③CMakeLists 没有配置`catkin_install_python`安装规则；④新开终端没有 source 工作空间`source devel/setup.bash`。
- 解决：给 py 脚本增加可执行权限；修正文件头部解释器声明；补全 CMakeLists 配置；每次打开新终端先 source 工作空间。

3. talker、listener 通信异常，收不到话题消息

- 现象：talker 正常打印输出，listener 收不到 chatter 话题。
- 原因：roscore 未启动；终端没有 source 环境；节点重名冲突（anonymous=True 参数）；话题名称书写大小写错误。

> 
> 拓展现象：listener 不写`anonymous=True`，启动第二个 listener 节点，第一个 listener 节点会被关闭，因为两个节点使用完全相同节点名称，ROS 不允许重名节点，后启动节点会把旧节点踢掉。

- 解决：保证 roscore 运行；核对话题名称；需要多实例节点时开启`anonymous=True`生成随机节点名。

### 3.5. Turtlesim 小乌龟仿真问题

1.rostopic pub 发布指令，乌龟一动不动

- 现象：命令执行无报错，但小乌龟不运动。
- 原因：消息格式写错；话题名称错误；turtlesim_node 节点没有正常运行。
- 解决：确认`/turtle1/cmd_vel`话题，消息类型为`geometry_msgs/Twist`，检查 linear、angular 字段书写。

2. Python 写画圆程序，乌龟原地旋转或者直线跑，画不出圆形

- 现象：只转不前进，或者只前进不转弯。
- 原因：`linear.x`线速度与`angular.z`角速度其中一项为 0；rospy.Rate 休眠频率设置不合理，消息发布循环没有持续执行。
- 解决：线速度、角速度同时设置非零数值；保证循环内部 rate.sleep () 生效，节点不提前退出。

3. 键盘遥控 turtle_teleop_key 方向键无反应

- 现象：仿真窗口乌龟不动，终端无报错。
- 原因：当前焦点不在 teleop_key 终端窗口，焦点在小乌龟仿真窗口。
- 解决：鼠标点击运行 turtle_teleop_key 的终端，保持该终端处于激活状态，再按方向键。

## 4. 心得感悟

本周实验从 Linux 命令行操作入手，逐步过渡 Python 脚本编程，再到 ROS Noetic 完整入门，让我对 ROS 的整体架构有了初步认识。过去习惯图形化界面操作，而 Linux 大量工作依赖终端命令，刚开始经常出现路径错误、忘记加 sudo 权限等低级问题，慢慢理解了权限、环境变量对于 Linux 系统的重要性。环境变量 PATH、source 命令不再是书本抽象概念，而是实际开发中每次新开终端都要面对的配置。

ROS 的学习和普通写 Python 脚本有很大区别，不是单纯写业务逻辑，要理解**节点、话题、消息、发布订阅**整套通信机制。踩过很多典型坑：忘记给 py 脚本加执行权限、没有 source 工作空间、节点重名冲突，这些问题代码本身没有语法报错，但节点就是无法正常通信。这让我明白 ROS 调试不能只看代码文本，要结合`rostopic list`、`rosnode list`、rqt_graph 工具观察节点、话题状态，从系统层面排查故障，而不是只盯着脚本本身。

catkin 工作空间、功能包、CMakeLists 配置也加深了我对 ROS 工程结构的理解，代码不是随便存放，要遵守固定目录规范，scripts、src、include 各司其职。turtlesim 小乌龟实验非常直观，通过键盘控制、命令行话题发布、Python 节点三种不同方式控制同一仿真对象，让我切实体会到 ROS “节点通过话题解耦” 的设计思想：控制程序和仿真程序相互独立，只通过标准化消息完成交互。

实验中也发现很多细节对 ROS 运行至关重要：Noetic 环境 Python 必须使用 python3 解释器；anonymous 参数影响节点命名；queue_size 代表消息缓存大小；launch 文件可以批量启动多个节点，命名空间可以实现多实例隔离。很多教程只是给出操作步骤，真正动手才明白每个参数背后的意义。

同时也体会到调试工具的价值：rqt_graph 可视化节点话题关系，帮助快速定位发布订阅链路是否连通；rostopic、rosnode 系列命令是排查通信故障的重要手段。遇到问题不再盲目复制粘贴网络代码，而是学会先观察现象，使用 ROS 自带工具定位故障来源。

本次实验搭建起 ROS 基础开发流程，掌握 Linux 终端、Python 脚本、ROS 话题通信、仿真工具的基础使用，为后续机器人仿真、自动驾驶相关的 ROS 项目打下基础。后续还需要继续熟练 ROS 各类命令，加深对消息、服务、参数服务器等更多通信机制的学习。






















    
  


















