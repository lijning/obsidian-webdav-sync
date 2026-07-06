Obsidian WebDAV Sync (hesprs/obsidian-webdav-sync) 代码 Review — 修复清单

【P0 数据一致性】
[ ] #1 two-way.decider.function.ts:430 REMOTE_FILE_PULL 分支恒空转
    - 守卫写反:应 `if (remote.isDir) return`(现为 !remote.isDir,永远提前 return)
    - 操作体误用 createMkdirLocalTask(建文件夹),应为 createRemoveLocalTask + createPullTask
    - 影响:本地文件夹↔远端文件类型互换时静默失败,数据不一致

【P1 高优先级】
[ ] #2 api-limiter.ts / index.ts onload 未初始化限流器
    - maxConcurrency 默认 Infinity,仅设置面板 onChange 才赋值
    - 后果:未手动改设置的用户首次同步并发无上限,易触发 429/503/风控
    - 修:onload 加载 settings 后显式赋 maxConcurrency / minInterval,并处理 enabled=false 回退
[ ] #3 index.ts:154 btoa 编码凭证
    - 非 ASCII 用户名/密码(中文/emoji/重音)抛 InvalidCharacterError,同步崩溃
    - 修:先 TextEncoder UTF-8 编码再 base64
[ ] #4 pull.task.ts:52 Range 分块下载未校验 206
    - 服务器忽略 Range 时返回 200+完整体,拼接后得到损坏文件
    - 修:校验 206 / Content-Range,不支持则回退整文件下载
[ ] #5 sync/index.ts:414 executeWithRetry 无重试次数上限
    - while(true) 持续 503 会导致同步永不结束;与 retryWebDAVCall(3 次上限)不一致
    - ensureRemoteBaseDirReady:297 同类无上限循环
    - 修:加最大重试次数,与 retryWebDAVCall 对齐
[ ] #6 is-retryable-error.ts:1 401 被列为可重试
    - 凭证错误盲目重试 3×5s,掩盖"密码填错"真实原因
    - 修:移出重试集合(除非支持 token 刷新)

【P2 健壮性】
[ ] #7 sync-scheduler.service.ts:107 执行期间文件变更被直接丢弃
    - 修:执行期打 dirty 标记,结束后自动补触发一次同步
[ ] #8 is-changed.ts:41 文件夹变更检测只认"新增子项",不认"删除子项"
    - 修:补充 record→currentStats 反向比对
[ ] #9 is-same-time.ts:11 mtime 严格 === 比对
    - pull 写本地时 ctime=remote.mtime-1000,确认 record 存的是修改后 mtime,避免下轮误判重传
    - 建议加单测:pull 后立即再 decide 应产出零任务

【结论】最优先:#1(数据不一致)、#2(并发失控)、#3(非 ASCII 密码崩溃)
