# 合同延期状态恢复 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 修复合同批准延期后仍停留在待退租的问题，并安全恢复线上同类异常记录。

**Architecture:** 在合同变更审批事务内按统一锁顺序恢复合同与房源状态；在合同生命周期条件更新中复核业务日，关闭扫描与审批的并发窗口。代码部署后使用带前置校验的线上事务逐条修复已核实记录。

**Tech Stack:** NestJS、TypeScript、Prisma、MySQL、Jest、Docker Compose

**Spec:** `docs/superpowers/specs/2026-12-03-contract-extension-state-recovery-design.md`

## Global Constraints

- 不改变现有退租金额、审批、退款、作废和权限规则。
- 不删除或覆盖任何历史业务、财务和审计数据。
- 新增或修改行为必须先有会失败的自动化测试。
- 线上修复必须事务化、可审计，并在锁内二次校验全部安全条件。

## Review Focus

- 延期批准与生命周期任务交错执行时，合同不得按旧结束日期重新进入待退租。
- 延期审批等待并发事务的锁后，必须读取已提交的最新状态；已删除房源不得恢复。
- 已有任意非取消退租结算时，延期审批不得覆盖退租状态。
- 同房源已有另一份有效合同或房态已被其他流程改变时，状态不得被强制恢复。
- 上海业务日当天与未来日期的边界必须一致。
- 存量修复必须跳过在预检后发生状态变化的记录。

---

### Task 1: 延期审批状态联动

**Files:**
- Modify: `backend/src/contracts/contracts.service.ts`
- Test: `backend/src/contracts/contracts.service.spec.ts`

**Interfaces:**
- Consumes: `contractBusinessDay(now)`、`lockRoomAndTargetContract(tx, contractId)`
- Produces: `approveChange()` 在安全条件满足时原子恢复合同和房源状态并写审计

- [x] **Step 1: 写延期恢复、阻断条件和锁顺序的失败测试**
- [x] **Step 2: 运行合同服务专项测试，确认新测试因缺少状态联动而失败**
- [x] **Step 3: 最小实现统一锁顺序、延期恢复、安全校验、房态历史和操作日志**
- [x] **Step 4: 重跑合同服务专项测试并确认通过**
- [ ] **Step 5: 提交本任务改动**

### Task 2: 生命周期并发复核

**Files:**
- Modify: `backend/src/contracts/contract-lifecycle.service.ts`
- Test: `backend/src/contracts/contract-lifecycle.service.spec.ts`

**Interfaces:**
- Consumes: Task 1 更新后的合同结束日期
- Produces: `beginCheckout()` 锁内按同一上海业务日复核结束日期

- [x] **Step 1: 写“扫描后已延期不再进入待退租”的失败测试**
- [x] **Step 2: 运行生命周期专项测试，确认更新条件缺少结束日期时失败**
- [x] **Step 3: 将业务日传入状态转换，并在条件更新中增加 `endDate <= day`**
- [x] **Step 4: 重跑生命周期与合同服务专项测试并确认通过**
- [ ] **Step 5: 提交本任务改动**

### Task 3: 全量验证与独立审查

**Files:**
- Modify: `docs/superpowers/specs/2026-12-03-contract-extension-state-recovery-design.md`（仅在实现发生已记录裁决时）

**Interfaces:**
- Consumes: Task 1、Task 2 的完整分支
- Produces: 可合并、可部署的验证证据

- [x] **Step 1: 运行后端完整单元测试**
- [x] **Step 2: 运行后端 Lint、构建和 Prisma 校验**
- [x] **Step 3: 由独立审查代理检查设计、并发、事务、审计和测试覆盖**
- [x] **Step 4: 对重要发现按测试驱动方式完成一次修复并重跑完整验证**
- [ ] **Step 5: 提交验证或审查产生的必要改动**

### Task 4: 合并、部署与线上数据修复

**Files:**
- No repository file changes expected

**Interfaces:**
- Consumes: 已验证并合并到 `main` 的代码版本
- Produces: 线上代码修复和已复核异常合同的正确状态

- [ ] **Step 1: 合并修复分支到本地 `main` 并推送 GitHub**
- [ ] **Step 2: 部署线上服务并确认容器健康、版本正确**
- [ ] **Step 3: 对线上异常记录执行最终只读预检并保存数量与标识**
- [ ] **Step 4: 在单一受控事务中逐条二次校验、更新合同/房源、写历史与操作日志**
- [ ] **Step 5: 只读复核状态、历史、退租选择条件和服务日志**
