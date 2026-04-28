---
title: Mix System
tags: [payment, clearing, reconciliation, complex-channels]
---

# Mix System (Mix系统)

The Mix System is a specialized payment processing module that consolidates business logic for complex payment channels and profit-sharing transfers. It separates complex channel business logic from communication front-end systems (payment system, development platform, bank gateway) into a dedicated module focused on domain operations.

<div class="zh-trans">Mix系统是一个专门化的支付处理模块，整合了复杂支付渠道的业务逻辑和转账分润业务。它将复杂渠道的业务逻辑从通信前置系统（支付系统、开发平台、银行网关）中分离出来，形成一个专注于领域操作的独立模块。</div>

## System Responsibilities

### Two Core Responsibilities

1. **Complex Payment Channel Business Products**
   - Branch payment (网点支付)
   - Stored value card/Voucher card (代金卡)
   - Cash on Delivery (COD)
   - MotoPay

2. **Transfer Profit-Sharing Business** (moved from payment layer)

<div class="zh-trans">### 两大核心职责

1. **复杂支付渠道业务产品**
   - 网点支付
   - 代金卡
   - COD（货到付款）
   - MotoPay

2. **转账分润业务**（从支付层划入）
</div>

### Rationale for Mix System

**Problem**: Complex payment channel business logic was scattered across multiple systems:
- Payment system
- Development platform
- Bank gateway

**Issue**: These systems are positioned as **communication front-ends** and should not contain business logic.

**Solution**: Consolidate all complex channel business logic into the dedicated Mix System.

<div class="zh-trans">### Mix系统存在的原因

**问题**：复杂支付渠道的业务逻辑分散在多个系统中：
- 支付系统
- 开发平台
- 银行网关

**问题**：这些系统的定位是**通信前置**，不应包含业务逻辑。

**解决方案**：将所有复杂渠道的业务逻辑统一迁移到专用的Mix系统。
</div>

## Clearing Entity General Model

### Channel Types

Payment institution internal channels are categorized into several types:

<div class="zh-trans">### 渠道类型

支付机构内部渠道划分为以下几类：
</div>

*(Detailed channel types to be added based on specific implementation)*

### Bank Card Types

<div class="zh-trans">### 银行卡类型
</div>

*(Detailed bank card types to be added based on specific implementation)*

### Clearing Types

<div class="zh-trans">### 清算类型
</div>

*(Detailed clearing types to be added based on specific implementation)*

### Clearing Command Status

<div class="zh-trans">### 清算指令的状态
</div>

#### Communication Status (File-based Status)

<div class="zh-trans">#### 清算指令的通信状态（文件类状态）
</div>

*(Communication status values to be added based on specific implementation)*

#### Command Status

<div class="zh-trans">#### 指令类状态
</div>

*(Command status values to be added based on specific implementation)*

### Batch Command Sending Modes

Batch commands have two implementation modes:

1. **File-based**: Generate file for settlement staff to download and submit manually
2. **Direct API**: Send commands in batches or individually through bank interaction interface

<div class="zh-trans">
### 批量指令发送模式

批量的指令有两种发送的实现模式：

1. **文件落地模式**：落地为文件供结算人工下载，人工发送提交
2. **直连模式**：直接通过和银行交互的接口批量或者单笔发送出去
</div>

## Core Business Logic

The system enforces strict business rules for clearing file processing:

### Recharge File Validation

1. **Total count validation**:
   ```
   Recharge file command count = Recharge clearing file processing result count
   ```

2. **Per-command validation**:
   ```
   Each command amount and status in recharge file = Each command amount and status in recharge clearing file processing result
   ```

### Recharge Return File Validation

1. **Total count validation**:
   ```
   Recharge return file command count = Recharge return clearing file processing result count
   ```

2. **Per-command validation**:
   ```
   Each command amount and status in recharge return file = Each command amount and status in recharge return clearing file processing result
   ```

<div class="zh-trans">
## 核心业务逻辑

系统对清算文件处理执行严格的业务规则：

### 充值文件验证

1. **总笔数验证**：
   ```
   充值文件内清算指令总笔数 = 充值清算文件处理结果总笔数
   ```

2. **单笔验证**：
   ```
   充值文件内每笔清算指令金额和状态 = 充值清算文件处理结果内每笔清算指令金额和状态
   ```

### 充退文件验证

1. **总笔数验证**：
   ```
   充退文件内清算指令总笔数 = 充退清算文件处理结果的总笔数
   ```

2. **单笔验证**：
   ```
   充退文件内每笔清算指令金额和状态 = 充退清算文件处理结果内每笔清算指令金额和状态
   ```
</div>

## Business Boundary Analysis

### Clearing File Processing

#### Recharge Return File Acquisition

Two methods for obtaining recharge return files:

**Method 1: Manual Download**
1. Staff manually downloads from bank online banking system
2. Saves to local hard drive
3. Uploads through work platform upload function

**Method 2: Automated Retrieval** (Primary Focus)
- Triggered by staff or system (scheduled or regular intervals)
- System communication front-end interacts with bank server
- Retrieves return file automatically

<div class="zh-trans">
### 清算文件处理

#### 充值回导文件获取

两种获取充值回导文件的方式：

**方式1：人工下载**
1. 人工去银行网银系统下载
2. 保存到本地硬盘
3. 通过工作平台上传功能上传

**方式2：自动获取**（主要方式）
- 人工或系统触发（系统自动触发为固定时间点或有规律的时间段）
- 系统通信前置与银行服务器交互
- 自动获取回导文件
</div>

#### Recharge Return File Parsing

**Key design principle**: Store parsing script content in database and read from database instead of files.

**Benefits**:
- Easier management
- Easier updates
- Version control

**Requirement**: Each file parsing script and file template must be carefully developed and tested.

<div class="zh-trans">
#### 充值回导文件解析

**关键设计原则**：将解析脚本内容保存到数据库，直接从数据库读取，而不是从文件读取。

**优势**：
- 便于管理
- 便于更新
- 版本控制

**要求**：每个文件解析脚本和文件模板都需要仔细开发和测试。
</div>

#### Recharge Return File Import

After parsing, data objects are stored in database.

**Key fields for recharge**:
- Recharge order number (充值订单号)
- Recharge amount (充值金额)

<div class="zh-trans">
#### 充值回导文件导入

文件解析完成后，将数据对象存储到数据库中。

**充值关键字段**：
- 充值订单号
- 充值金额
</div>

#### Recharge Return File Reconciliation

**Trigger methods**:
1. Manual trigger
2. Scheduled system trigger (fixed time points or regular intervals)
3. Immediate trigger after import

**Implementation**:
- System provides API for work platform or internal calls
- Uses scheduled task system to convert real-time operations into asynchronous guaranteed operations
- Leverages system's scheduled query/reservation functionality

<div class="zh-trans">
#### 充值回导文件对账

**触发方式**：
1. 人工触发
2. 系统定时触发（固定时间点或有规律的时间段）
3. 导入后立即触发

**实现方式**：
- 系统提供接口供工作平台调用或系统内部调用
- 配置为定时执行任务，将实时操作转为异步确保执行
- 使用系统的定时预约功能
</div>

## Bank Communication Front-End

### Core Responsibilities

1. **Instruction signing** for online banking
2. **Signature verification**
3. **Message service fee** integration with clearing core
4. **Reconciliation file retrieval** integration

<div class="zh-trans">## 银行通信前置

### 核心职责

1. 网银指令签名
2. 校验签名
3. 报文服务费与清算核心对接
4. 获取对账文件对接
</div>

## Clearing Command Processing

### Clearing Result Status

<div class="zh-trans">### 指令的清算结果状态
</div>

*(Detailed clearing result status values to be added)*

### Communication Status (File-based)

<div class="zh-trans">### 清算指令的通信状态（文件类状态）
</div>

*(Detailed communication status values to be added)*

### Command Status

<div class="zh-trans">### 指令类状态
</div>

*(Detailed command status values to be added)*

### Batch Command Sending

Two implementation modes (same as Clearing Entity General Model):

1. **File-based**: Generate file for manual download and submission
2. **Direct API**: Send through bank interaction interface in batches or individually

<div class="zh-trans">### 批量指令发送

两种实现模式（同清算实体通用模型）：

1. **文件落地模式**：落地为文件供结算人工下载，人工发送提交
2. **直连模式**：直接通过和银行交互的接口批量或者单笔发送出去
</div>

## Internal Service Management

### Command Processing Sequence

The system uses sequence diagrams to model command processing workflows.

<div class="zh-trans">## 内部服务管理

### 指令处理时序

系统使用时序图建模指令处理工作流。
</div>

## System Boundary Analysis

Based on business analysis, products are categorized into three types:

### 1. Direct Connection Mode (直连模式)

Direct real-time connection with payment channels.

<div class="zh-trans">### 1. 直连模式

与支付渠道直接实时连接。
</div>

### 2. Online Banking Asynchronous Mode (网银异步模式)

Asynchronous processing through online banking systems.

<div class="zh-trans">### 2. 网银异步模式

通过网银系统进行异步处理。
</div>

### 3. Other Personalized Modes (其它个性化模式)

Custom implementations for specific business requirements.

<div class="zh-trans">### 3. 其它个性化模式

针对特定业务需求的定制实现。
</div>

## Architecture Views

### Logical View

<div class="zh-trans">### 逻辑视图
</div>

*(Logical architecture diagram to be added)*

### Deployment View

<div class="zh-trans">### 部署视图
</div>

*(Deployment architecture diagram to be added)*

## Related Links

- [[payment-industry/concepts/fund-settlement-compliance|Fund Settlement Compliance (资金结算合规)]] — regulatory requirements
- [[payment-industry/concepts/payment-architecture|Payment Architecture (支付系统架构)]] — overall system design
- [[payment-industry/concepts/payment-gateway|Payment Gateway (支付网关)]] — API gateway design
- [[payment-industry/concepts/reconciliation-center|Reconciliation Center (对账中心)]] — clearing and reconciliation
- [[payment-industry/concepts/clearing-system|Clearing System (清分系统)]] — clearing and settlement
- [[payment-industry/concepts/accounting-system|Accounting System (账务系统)]] — accounting and reconciliation
- [[payment-industry/sources/mix-system-clearing-command-processing|Source: Mix System Clearing Command Processing Design]]
