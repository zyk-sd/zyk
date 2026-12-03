# 游戏陪玩订单与评价平台（JavaEE 期末大作业 · H.3B）

> 选题：H.3B 游戏陪玩订单与评价 —— 陪玩账号 / 下单 / 接单 / 评价 / 结算
>
> 技术栈：Java 17+ · Spring Boot 3.5.6 · Spring MVC · Spring Data JPA · Hibernate · H2 数据库 · Thymeleaf · 原生 CSS/JS

---

## 一、项目简介

本项目是一个可直接运行的 Java Web 应用，包含登录、数据看板、陪玩账号管理、订单下单与接单、订单评价、平台结算等完整业务闭环。
数据库使用 H2 文件数据库，**不需要单独安装 MySQL**，第一次启动会自动创建表并写入演示数据。

功能与选题要求的对应关系：

| 选题要求 | 实现位置 |
| --- | --- |
| 陪玩账号 | `陪玩账号`页面：游戏、区服、段位、单价、在线状态、绑定陪玩师账号，支持增删改查 |
| 下单 | `订单中心`页面：玩家选择在线陪玩、填写时长与备注，自动按“单价 × 时长”计算金额 |
| 接单 | 陪玩师登录后在订单中心点击“接单”，订单状态变为“服务中” |
| 评价 | `评价管理`页面：玩家对已完成订单打 1~5 星并填写文字评价，一单只能评价一次 |
| 结算 | `结算管理`页面：管理员对已完成订单发起结算，平台抽成 10%，其余为陪玩收入 |
| 登录与数据查看 | 登录页 + Session 登录拦截器；所有页面按角色显示不同数据 |

---

## 二、演示账号

密码统一为 **123456**。

| 账号 | 密码 | 角色 | 能做什么 |
| --- | --- | --- | --- |
| `admin` | 123456 | 管理员 | 看全部数据、管理陪玩账号、处理结算、取消订单 |
| `player01` | 123456 | 玩家（小星） | 下单、查看自己的订单、评价订单 |
| `player02` | 123456 | 玩家（阿豪） | 同上 |
| `companion01` | 123456 | 陪玩师（夜风 / 王者荣耀） | 接单、完成订单、查看自己的评价与收入 |
| `companion02` | 123456 | 陪玩师（小鹿 / 英雄联盟） | 同上 |
| `companion03` | 123456 | 陪玩师（阿凯 / 和平精英） | 同上 |
| `companion04` | 123456 | 陪玩师（糖糖 / 永劫无间） | 同上 |

登录页提供“一键填充演示账号”的按钮，可直接点击体验不同角色。

---

## 三、运行环境

本机已确认可用的环境：

- JDK：24（项目按 Java 17 语法编译，JDK 17/21/24 均可运行）
- Maven：3.9.16
- IDE：IntelliJ IDEA 2025.2、VS Code
- 无需 MySQL，无需 Tomcat（Spring Boot 内置）

**首次运行需要联网下载 Maven 依赖**，之后可离线运行。

---

## 四、启动方式（三选一）

### 方式 1：双击 `start.bat`（最简单）

项目根目录下的 `start.bat` 会自动启动已打包好的 jar，并打开浏览器访问 <http://localhost:8080>。
如果 `target` 目录不存在，脚本会自动改用 Maven 启动。

### 方式 2：IntelliJ IDEA 2025.2（本机已配置完成）

本机的 IDEA 2025.2（`C:\Program Files\JetBrains\IntelliJ IDEA 2025.2`）已按下面配置好，
打开项目后直接按 **Shift + F10** 即可运行。

**已完成的配置**

| 项目 | 值 |
| --- | --- |
| 项目导入方式 | Maven（模块名 `game-companion-platform`，依赖已从 `C:\Users\ZYK18\.m2` 加载） |
| Project SDK | `24`（`E:\Java\Program Files\Java\jdk-24`，Oracle OpenJDK 24.0.2） |
| Project Language Level | `17`（与 `pom.xml` 的 `java.version=17` 一致） |
| 运行配置 | `GameCompanionApplication`（Application 类型，主类 `com.example.gamecompanion.GameCompanionApplication`，工作目录为项目根目录） |
| 编码 | UTF-8 |

**运行步骤**

1. 双击桌面/开始菜单的 IntelliJ IDEA 2025.2，打开项目文件夹 `GameCompanionPlatform`
   （已打开过的话会出现在欢迎页的最近项目里）。
2. 等待右下角 Maven 导入 / 索引进度条结束。
3. 右上角运行配置下拉框选择 **`GameCompanionApplication`**，点击绿色三角 ▶（或按 **Shift + F10**）。
4. 控制台出现 `Started GameCompanionApplication` 后，浏览器访问 <http://localhost:8080>，
   用 `admin / 123456` 登录。

**如果右侧 Maven 面板出现红色报错**

点击 Maven 面板左上角的 **Reload All Maven Projects**（刷新图标）重新导入即可。

**如果提示 “Project SDK is not defined”**

打开 **File → Project Structure → Project**，把 SDK 选为 `24`（即 `E:\Java\Program Files\Java\jdk-24`），
Language Level 选 **17**，点 OK。

### 方式 3：VS Code（本机已配置完成）

本机 VS Code 已按下面的步骤配置好，直接按 **第 3 步** 运行即可。

**1. 已安装的扩展**（`redhat.java`、`vscjava.vscode-java-debug`、`vscjava.vscode-maven`、`vscjava.vscode-java-dependency`、`vscjava.vscode-java-pack`）

**2. 已写入的配置**

- 全局 `settings.json`（`Ctrl + Shift + P` → `Preferences: Open User Settings (JSON)`）：

```json
{
  "java.configuration.runtimes": [
    { "name": "JavaSE-24", "path": "E:\\Java\\Program Files\\Java\\jdk-24", "default": true }
  ],
  "java.jdt.ls.java.home": "E:\\Java\\Program Files\\Java\\jdk-24",
  "maven.executable.path": "C:\\Users\\ZYK18\\apache-maven-3.9.16\\bin\\mvn.cmd",
  "java.configuration.updateBuildConfiguration": "automatic"
}
```

- 项目内 `.vscode/settings.json` 与 `.vscode/launch.json` 已随项目提供，
  `launch.json` 的启动项名为 **“启动游戏陪玩平台（GameCompanionApplication）”**。

**3. 运行**

1. 用 VS Code 打开文件夹 `GameCompanionPlatform`（**File → Open Folder**）。
2. 等右下角 Java 项目导入完成（状态栏显示 `Java: Ready`）。
3. 按 **F5**，选择 **“启动游戏陪玩平台（GameCompanionApplication）”**；
   或打开 `GameCompanionApplication.java` 点击 `main` 上方的 **Run**；
   也可以在终端执行 `mvn spring-boot:run`。
4. 终端出现 `Started GameCompanionApplication` 后，浏览器访问 <http://localhost:8080>。

**4. 如果 Java 插件报 “A bundle is already installed with the name org.objectweb.asm”**

这是 Java Test Runner 扩展与 Java 语言服务器自带的 ASM 版本重复导致的。
本机已执行 `code --uninstall-extension vscjava.vscode-java-test` 卸载该扩展，
**重启一次 VS Code**（关闭所有窗口后重新打开）即可彻底消失，不影响项目编译与运行。

### 方式 4：纯命令行

```bash
cd C:\Users\ZYK18\Desktop\GameCompanionPlatform
mvn spring-boot:run
```

或先打包再运行：

```bash
mvn -DskipTests package
java -jar target\game-companion-platform-1.0.0.jar
```

启动后浏览器访问 <http://localhost:8080>。

---

## 五、页面与操作说明

1. **登录页 `/login`**：账号密码登录；登录失败会提示“账号不存在 / 密码错误 / 账号被禁用”。
2. **数据看板 `/`**：
   - 陪玩账号数、在线数、玩家数；
   - 订单总数与各状态数量、完成流水；
   - 平均评分、最新订单、陪玩评分榜；
   - “我的数据”按角色展示：管理员看待结算与抽成，玩家看消费与待评价，陪玩师看接单与收入。
3. **陪玩账号 `/companions`**：所有角色可浏览；管理员可新增、编辑、上线/下线、删除（有订单或评价的账号不允许删除）。
4. **订单中心 `/orders`**：
   - 玩家：选择在线陪玩 → 填写时长 → 下单，页面实时显示预计金额；
   - 陪玩师：只看到分配给自己的订单，可“接单”“完成订单”；
   - 玩家：待接单状态下可取消订单；
   - 顶部标签可按状态筛选订单。
5. **评价管理 `/reviews`**：玩家对已完成且未评价的订单打 1~5 星；陪玩师查看自己收到的评价；页面包含评分分布图。
6. **结算管理 `/settlements`**：管理员对已完成订单点击“立即结算”，系统自动计算：
   - 平台抽成 = 订单金额 × 10%
   - 陪玩收入 = 订单金额 − 平台抽成
   陪玩师可查看自己的结算记录和累计收入。

业务流程建议按以下顺序体验：

```
admin 登录 → 查看陪玩账号
player01 登录 → 订单中心下单
companion01 登录 → 接单 → 完成订单
player01 登录 → 评价管理提交评价
admin 登录 → 结算管理发起结算
```

---

## 六、接口（JSON，登录后可在浏览器直接访问）

| 地址 | 说明 |
| --- | --- |
| `http://localhost:8080/api/stats` | 平台统计数据 |
| `http://localhost:8080/api/companions` | 陪玩账号列表 |
| `http://localhost:8080/api/orders` | 订单列表（含是否评价 / 是否结算） |

> 这些接口同样受登录拦截器保护，需先在浏览器登录。

---

## 七、数据库

- 数据库文件：项目根目录 `data/game_companion.mv.db`
- 控制台：<http://localhost:8080/h2-console>
  - JDBC URL：`jdbc:h2:file:./data/game_companion`
  - 用户名：`sa`，密码留空
- 重置演示数据：停止项目 → 删除 `data` 文件夹 → 重新启动，系统会自动重建并写入示例数据。

---

## 八、项目结构

```
GameCompanionPlatform
├─ pom.xml                                  Maven 依赖配置
├─ start.bat                                一键启动脚本
├─ data/                                    H2 数据库文件（自动生成）
└─ src/main
   ├─ java/com/example/gamecompanion
   │  ├─ GameCompanionApplication.java      启动类
   │  ├─ config
   │  │  ├─ LoginInterceptor.java           登录拦截器
   │  │  └─ WebConfig.java                  注册拦截器、放行静态资源
   │  ├─ controller
   │  │  ├─ AuthController.java             登录 / 退出
   │  │  ├─ DashboardController.java        数据看板统计
   │  │  ├─ CompanionController.java        陪玩账号增删改查
   │  │  ├─ OrderController.java            下单 / 接单 / 完成 / 取消
   │  │  ├─ ReviewController.java           评价
   │  │  ├─ SettlementController.java       结算
   │  │  └─ ApiController.java              JSON 接口
   │  ├─ dto/CompanionCard.java             页面展示对象
   │  ├─ model                           实体与枚举
   │  │  ├─ User.java / Role.java
   │  │  ├─ Companion.java
   │  │  ├─ GameOrder.java / OrderStatus.java
   │  │  ├─ Review.java
   │  │  └─ Settlement.java
   │  ├─ repository                       JPA 数据访问接口
   │  └─ service
   │     ├─ CompanionStatsService.java      评分 / 订单统计
   │     ├─ SettlementService.java          结算规则（10% 抽成）
   │     └─ DataInitializer.java            演示数据初始化
   └─ resources
      ├─ application.properties              端口、数据库、模板配置
      ├─ templates                          登录 / 看板 / 陪玩 / 订单 / 评价 / 结算页面
      └─ static/css/style.css               页面样式
```

---

## 九、常见问题

1. **端口被占用（Port 8080 was already in use）**
   修改 `src/main/resources/application.properties` 中的 `server.port=8080` 为其他端口（如 8090），重启后访问新端口。

2. **IDEA 无法识别项目 / 依赖飘红**
   右键 `pom.xml` → **Maven → Reload project**；或在终端执行 `mvn -DskipTests package` 后再刷新。

3. **VS Code 无法运行 Java**
   确认已安装 “Extension Pack for Java”，并在设置中配置 JDK 路径（见方式 3）。

4. **页面中文乱码**
   项目所有文件均为 UTF-8；如控制台输出乱码，仅影响控制台显示，不影响网页。IDEA 可设置 **File Encodings → UTF-8**。

5. **想重新演示一遍**
   停止项目，删除项目根目录下的 `data` 文件夹，再启动即可恢复初始示例数据。
