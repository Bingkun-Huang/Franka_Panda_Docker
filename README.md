# Franka ROS + Docker（“小主机/开发容器”工作流）

这份 README 目标：  
- 你在 **宿主机 VSCode** 里编辑 `franka_ros` 源码（以及你自己的包）。  
- 容器像一台“小主机”一样常驻运行，你随时 `exec` 进去 **编译/roslaunch**。  
- 机器人、ROS、RViz 这些都能跑（必要时 RViz 放到宿主机跑）。

---

## 1. Dockerfile 和 docker-compose.yml 分别负责什么？

### Dockerfile（镜像 = “系统镜像/小主机的操作系统”）
Dockerfile 决定镜像里有哪些东西：
- 基础系统 + ROS Noetic
- 编译工具链（cmake/gcc/…）
- libfranka（要和 Panda 系统版本匹配）
- 常用依赖（rosdep 安装等）

> Dockerfile 的产物是一个 **image**（镜像），相当于“装好系统、装好依赖”的小电脑固件。

### docker-compose.yml（容器 = “开几台小主机 + 怎么连线”）
docker-compose.yml 决定：
- 起哪些容器（服务）：`roscore`、`dev` …
- 网络怎么连（你用 `network_mode: host`，容器和宿主机共用网络）
- 端口/权限/设备（你用了 `privileged: true`）
- **挂载 volumes**（把宿主机代码挂到容器里）
- 容器启动后跑什么命令（`command:`）

> compose 的产物是 **running containers**（正在运行的小主机）。

---

## 2. 你的目录结构（推荐）

在宿主机项目目录（例如 `~/franka_ros/`）里建议这样放：

```text
franka_ros/
├── .docker/
│   └── Dockerfile
├── docker-compose.yml
└── ws/
    └── src/
        ├── franka_ros/        # 你要编辑的源码（宿主机 VSCode 打开这里）
        └── realm/             # 你自己的包（可选）
```

你 compose 里这句很关键：

```yaml
- ./ws/src:/catkin_ws/src:rw
```

意思是：  
**宿主机的 `./ws/src` 变成容器里的 `/catkin_ws/src`**。  
所以你在宿主机 VSCode 改 `ws/src/franka_ros/...`，容器里立刻能看到改动。

---

## 3. 一次性设置（最常见的坑：docker 权限）

你之前报错：

> `permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock`

原因：`/var/run/docker.sock` 属于 `root:docker`，你当前用户不在 `docker` 组（或新开的终端还没“刷新组权限”）。

### 3.1 只需要加一次 docker 组（不是每开一个 terminal 都加）
```bash
sudo usermod -aG docker $USER
```

然后 **必须**让“当前会话”获得新组权限（任选一个）：

**方案 A（推荐）**：重新登录（logout/login）或重启  
**方案 B（不想重登）**：在当前终端执行  
```bash
newgrp docker
```

验证：
```bash
id -nG | tr ' ' '\n' | grep -n docker
ls -l /var/run/docker.sock
docker ps
```

> 如果你新开一个 terminal 又不行，通常是你没 logout/login，或者没在那个 terminal 执行 `newgrp docker`。  
> 一旦你完成了 logout/login，之后新开终端都不需要重复设置。

---

## 4. 日常使用命令（最常用的）

> 下面假设你在 `~/franka_ros/` 目录（包含 docker-compose.yml）。

### 4.1 设置机器人 IP（每次开新终端建议都 export 一下）
```bash
export FCI_IP=192.168.3.108
```

### 4.2 启动（后台运行）并构建镜像
```bash
docker compose up -d --build
```

### 4.3 看容器状态 / 日志
```bash
docker compose ps
docker compose logs -f dev
docker compose logs -f roscore
```

### 4.4 进入容器命令行（你要的“像小主机一样进去操作”）
```bash
docker compose exec dev bash
```

进去之后你就像在“另一台小电脑”里一样干活了。

### 4.5 在容器里编译（每次改完源码后）
```bash
cd /catkin_ws
source /opt/ros/noetic/setup.bash
catkin_make -DCMAKE_BUILD_TYPE=Release
source /catkin_ws/devel/setup.bash
```

### 4.6 启动 controller（在容器里跑）
> roscore 已经由 `roscore` 服务在后台跑着（同一台 host 网络里）。

```bash
source /catkin_ws/devel/setup.bash
roslaunch franka_example_controllers cartesian_impedance_example_controller_no_marker.launch \
  robot:=panda robot_ip:=${FCI_IP} load_gripper:=True
```

### 4.7 关闭全部容器
```bash
docker compose down
```

---

## 5. “我们现在是用 host 挂载的代码吗？”

是的——只要你 compose 里有：

```yaml
- ./ws/src:/catkin_ws/src:rw
```

那么容器看到的 `/catkin_ws/src` 就是你宿主机的 `./ws/src`。  
也就是说：  
- 宿主机 VSCode 编辑 → 容器立刻同步
- 容器里 `catkin_make` 编译的就是宿主机这份源码

---

## 6. 你问的：compose up 会不会“直接运行 controller”？

取决于 `command:` 写了什么：

- 如果你在某个 service 里写：
  ```yaml
  command: /bin/bash -lc ". /catkin_ws/devel/setup.bash && roslaunch ..."
  ```
  那么 `docker compose up` 会一启动容器就执行 roslaunch（像自动开机自启）。

- 你现在的 `dev` service 用的是：
  ```yaml
  command: bash -lc "sleep infinity"
  ```
  这就是“常驻小主机模式”：
  - `compose up` 只是把 dev 容器挂起来
  - 你需要 `docker compose exec dev bash` 进去手动 `roslaunch`

---

## 7. 如何“拖动末端”（Cartesian Impedance）

你现在用的是 `*_no_marker.launch`，一般它会把 RViz 的 interactive marker 去掉。  
“拖动末端”常见有两种方式：

### 7.1 用 RViz interactive marker（最直观）
1) 确保 RViz 能正常显示（建议 **RViz 在宿主机跑**，控制器在容器跑）
2) 启动带 marker 的 launch（不是 no_marker 那个）

在容器里：
```bash
source /catkin_ws/devel/setup.bash
roslaunch franka_example_controllers cartesian_impedance_example_controller.launch \
  robot:=panda robot_ip:=${FCI_IP} load_gripper:=True
```

然后在 RViz 里拖动 marker，即可改变末端的 equilibrium pose（控制器的目标位姿）。

> 你之前容器里 RViz 报 `could not connect to display` 很正常：  
> 最省事做法是 **RViz 在宿主机跑**（容器只跑控制器/ros节点）。

宿主机跑 RViz（同一个 ROS master）：
```bash
rviz
```

### 7.2 不用 RViz，直接发布目标位姿（命令行方式）
很多版本的 cartesian impedance 示例会订阅一个“目标位姿/平衡位姿”的 topic（例如 `equilibrium_pose` 之类）。
你可以：
```bash
rostopic list | grep -i equilibrium
rostopic info /<找到的topic名>
```

然后用 `rostopic pub` 发布 PoseStamped（示例）：
```bash
rostopic pub -1 /<你的topic> geometry_msgs/PoseStamped \
"header:
  frame_id: 'panda_link0'
pose:
  position: {x: 0.4, y: 0.0, z: 0.4}
  orientation: {x: 0.0, y: 1.0, z: 0.0, w: 0.0}"
```

---

## 8. 常见报错速查

### 8.1 Docker socket permission denied
- 只加一次组：`sudo usermod -aG docker $USER`
- 然后 **logout/login** 或 `newgrp docker`

### 8.2 `libfranka: Incompatible library version`
- 说明 **libfranka 版本和 Panda 服务器版本不匹配**  
- 你已经确认 Panda 是 **4.2.1**，所以要选对 compatibility 表对应的 libfranka/franka_ros 版本。

### 8.3 `Move command rejected: ... ("User stopped")`
- 这是机器人在 Desk 里处于 **User stopped / 未使能** 状态  
- 在 Desk 上解除 stop、使能、进入 FCI/外部控制模式后再试。

### 8.4 容器里 RViz / rqt 报 X11 / xcb
- 推荐：**GUI 工具（RViz、rqt）在宿主机跑**，容器只跑控制器和 ros 节点  
- 这样最稳、最少坑。

---

## 9. 你最常用的一套“标准流程”（推荐背下来）

```bash
# 1) 宿主机：进入项目目录
cd ~/franka_ros

# 2) 宿主机：设置 robot IP
export FCI_IP=192.168.3.108

# 3) 宿主机：启动小主机容器
docker compose up -d --build

# 4) 宿主机：进入容器
docker compose exec dev bash

# 5) 容器：编译
cd /catkin_ws
source /opt/ros/noetic/setup.bash
catkin_make -DCMAKE_BUILD_TYPE=Release
source /catkin_ws/devel/setup.bash

# 6) 容器：跑控制器
roslaunch franka_example_controllers cartesian_impedance_example_controller_no_marker.launch \
  robot:=panda robot_ip:=${FCI_IP} load_gripper:=True
```