## MODIFIED Requirements

### Requirement: 工作区根目录是 Git 仓库

工作区 SHALL 保留 `algorithm-scheduling` 为根 Git 仓库，其 `origin` 为 `git@github.com:ZhangShen55/algorithm-scheduling.git`。四个平台服务、公共包和发布编排 SHALL 由该根仓库维护。七个算子 SHALL 在原目录位置作为独立仓库的 Git 子模块，由父仓库固定各自的提交。

#### Scenario: 检查仓库根和远端
- **WHEN** 开发者从根目录、平台服务目录或已初始化的算子目录查询 Git 根和远端
- **THEN** 平台服务解析到 `algorithm-scheduling`，算子解析到其独立仓库和对应远端

#### Scenario: 按发布提交检出
- **WHEN** 在干净目录检出父仓库的发布 SHA 并初始化子模块
- **THEN** 七个路径分别解析到该发布固定的提交，构建校验可以拒绝缺失、错误 SHA 或源码被修改的子模块
