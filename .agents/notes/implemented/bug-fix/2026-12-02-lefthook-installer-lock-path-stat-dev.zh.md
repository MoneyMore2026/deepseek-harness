# Agent Note：Lefthook 安装器锁不再比较路径 stat 的 dev

Status: implemented

[English](2026-12-02-lefthook-installer-lock-path-stat-dev.md) | 中文

## 问题

Windows 上的每次 `pnpm install` 都在根 postinstall 失败。Lefthook 安装器（[fast local Git hooks](../../archived/process/2026-07-22-fast-local-git-hooks.md)）通过仓库级锁（[worktree-local Lefthook installation](../process/2026-07-27-worktree-local-lefthook.zh.md)）序列化迁移与钩子写入，锁文件位于 `.git/dsh-lefthook-install.lock`，并在发布锁与释放锁两个时点都验证归属：把打开句柄的 `fstatSync` 与路径的 `lstatSync` 比较，要求 `dev` 与 `ino` 都相等。libuv 在 Windows 上给句柄 stat 填卷序列号，却给路径 stat 填 0，于是每次尝试该比较都失败；刚获取的锁被遗弃，之后的每次安装都会看到一个属于死进程的锁，并要求手动删除后才继续。

## 决策

锁身份由文件索引加锁记录内容构成。发布时校验与释放时比较只要求 `ino` 相等和记录内容完全相等（获取时写入的 pid 与 UUID），不再比较 `dev`。两份路径 stat 之间的比较——死主与初始化中两条路径——保留 `dev` 检查，因为那里的两侧都来自 `lstatSync`，取值一致。被替换的锁文件仍会被发现：重建会改变文件索引或记录内容；索引连同内容一起被复用的残余风险，与原检查完全相同，本就由记录检查兜住。

## 备选方案

- **把 `dev` 相等包进 `process.platform === 'win32'` 条件。** POSIX 上保留卷检查，但把不变量钉在 libuv 的分平台报告值上——恰恰就是那个发生分歧的值——下一个平台怪癖会再次打开同一个失败。索引加记录内容已经能在句柄对路径这组比较中标识文件。
- **只在两侧都非零时比较 `dev`。** 在 libuv 提供卷号的地方保留跨卷检查，但让契约取决于哪个 stat 来源恰好填了字段，任何调用点都无法陈述这个条件。
- **获取时改用路径 stat。** 两份路径 stat 的 `dev` 可以干净比较，但检查不再钉住被独占创建的那个 inode：锁若在两次路径 stat 之间被替换，acquire 会放过它；句柄 stat 正是把 release 绑到被创建文件上的东西。

## 影响

Windows 检出可以跑通根 postinstall，不再遗留锁文件。对更早构建遗弃的锁，死主手动恢复路径保持不变，因为仅凭内容无法区分死主与活主。`DSH_TEST_LEFTHOOK_LOCK_PATH_STAT_DEV` 加入现有的 `DSH_TEST_*` 安装器测试钩子，任何平台都能在测试里复现 Windows 路径 stat 的形状。

## 测试

安装器 spec 运行一次路径 stat 携带外来 `dev` 的安装：必须获取锁、装好钩子并释放锁。死锁手动恢复与并发安装的既有测试未改动且依然通过。
