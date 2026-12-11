Java 开发行动规则 (java-action-rules)
一套给 AI 用的 Java 后端强制编码约束。写、审、重构 Spring Boot + MyBatis-Plus + JDK 17 代码之前先加载，让生成的代码直接对齐团队约定，而不是事后返工。
Version
License
Author
规则全文见 SKILL.md，本文件只做索引和速查。规则冲突时以用户指令为准。
这是什么
老工程师脑子里那些"不用想就该这么写"的规矩——注入用构造器、Controller 不能直连 Mapper、批量不许写 for 循环、状态必须走枚举、改完必须真编译——散在口头和代码评审里，AI 每次生成代码都容易漏。
这个技能把它们写成一份每次都能读到的清单，覆盖行为准则、包引用、分层、DTO/VO、枚举、事务、批处理、Mapper.xml、分页、唯一性、Excel、微服务、日志并发、编译验证，以及支付宝 AI 按量付费（402）的完整接入协议。定位是强制约束，不是编码建议。
何时加载
- 新建或修改 Java 后端接口、Service / ServiceImpl、Mapper、DTO / VO / Entity；
- 做代码审查、重构、补字段；
- 接入「支付宝 AI 付 / 按量付费 / 402 收款 / 智能体付费调用 API」；
- 用 shop-builder 生成后端时，作为其 references/java-action-rules.md 的同源全局约束配套使用。
规则总览（16 章）
章
管什么
最硬的一条
一 行为准则
怎么干活
变更后先测试验证，再宣称「完成 / 通过」
二 包引用与 JDK
类路径、兼容性
JDK 17 禁 javax.*，一律 jakarta.*；禁 import *
三 注解与注入
容器注入
@RequiredArgsConstructor + private final，禁 @Autowired / @Resource
四 分层规范
Controller → Service → Mapper
禁 @RequestMapping，注解写全路径且前缀 /private；业务只写 ServiceImpl
五 DTO / VO / Entity
数据对象
返回前端禁直接 Entity，必须转 VO；字段注释写含义 + 取值范围
六 枚举
固定取值
状态 / 类型 / 选项强制 enum，禁字符串常量散落
七 事务
写操作
非查询方法必须 @Transactional，显式 rollbackFor / noRollbackFor
八 批处理
批量读写
禁 for / while / do-while 操作数据库，一律批处理
九 Mapper 与 xml
SQL 与注释
SQL 写功能 / 参数 / 返回值注释；复杂查询须提示索引失效与优化
十 分页
查询条件
初始条件不用 Id，优先编码 / 名称 / 状态 / 类型 / 创建时间区间
十一 唯一性
创建与更新
名称不允许重复优先，编码次之（如 RecordNoUtils）
十二 Excel
导入导出
导入 > 1000 条、导出 > 100 条必须批处理，并给出定时器 / 多线程方案
十三 微服务与第三方
跨系统调用
微服务禁 @RequestBody；跨服务与第三方接口放 api 模块或独立包
十四 日志与并发
横切与锁
日志走 AOP 注解切面；并发创建 / 更新 / 删除优先 Redis 原子锁
十五 代码质量与验证
骨架与补字段
补字段同步 9 类；写完跑 mvn -pl compile 真编译
十六 支付宝 AI 付
402 协议
probe → pay → complete → ack 闭环，订单落库 + 唯一约束 + 事务
高频踩坑速查
// 错：类级 @RequestMapping + 路径分散
@RequestMapping("/order")
public class OrderController { ... }

// 对：注解上写全路径，前缀 /private
@PostMapping("/private/order/create")
public Response<Void> create(@RequestBody OrderCreateDTO dto) { ... }
- 注入用 @Autowired / @Resource → 换成 @RequiredArgsConstructor + private final
- 参数超过 2 个字段还用 Map / HttpRequest 接 → 建 DTO（继承 BaseDTO）
- 查询直接返回 Entity → 转 VO；两个对象赋值用 BeanUtils.copyProperties()
- 状态写成 "1" / "2" 字符串 → 定义枚举类
- 批量插入写 for 循环 → saveBatch / updateBatchById
- 时间字段裸奔 → LocalDateTime 加 @JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss")
- 基本类型 long / int / boolean → 用包装类
- 付费订单放内存 Map → 必须 MyBatis-Plus 落库 + 唯一约束 + 事务
402 按量付费生命周期
阶段
服务端动作
协议要素
probe
无 Payment-Proof 时返回 402，并先持久化本地订单
Payment-Needed 头（Base64URL 账单，含 protocol / method 两层）
pay
智能体凭账单拉起支付，服务端不参与
沙箱 api_mock_service_id；生产用真实 serviceId
complete
携带凭证重试 → 验付 → 交付资源
alipay.aipay.agent.payment.verify，校验 active、金额、out_trade_no、resource_id
ack
履约回执后标记订单完成
alipay.aipay.agent.fulfillment.confirm；失败允许同一凭证重试
依赖：com.alipay.sdk:alipay-sdk-java:4.40.0.ALL。签名 RSA2（私钥 PKCS#8），私钥禁止进前端、日志、公共仓库。沙箱网关 https://openapi-sandbox.dl.alipaydev.com/gateway.do，生产 https://openapi.alipay.com/gateway.do。
使用方式
1. 在 WorkBuddy 中加载 java-action-rules 技能；
2. 执行 Java 后端任务前，通读 SKILL.md 中对应章节（第 3、4、5、8、15 章最常被触发）；
3. 写完执行 mvn -pl compile，有报错先修完再交付；
4. 与 shop-builder 的 references/java-action-rules.md 同源，两者不一致时以本技能全文为准。
目录结构
java-action-rules/
├── SKILL.md        # 规则全文（权威来源）
├── LICENSE         # MIT 许可证全文
├── README.md       # 中文说明与速查（本文件）
└── README-EN.md    # English overview & quick reference
许可证
MIT © 2026 xiaoxiongmiaomiao
本技能采用 MIT 许可：可自由使用、修改、分发及商用，只需在副本中保留版权声明与许可声明。全文见 LICENSE。
