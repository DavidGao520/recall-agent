# Recall 🧠

AI agent that summarizes and recalls your iMessage chat history.

## Quick Start (Photon / iMessage 部分)

### 前置条件
- macOS
- Node.js >= 18 或 Bun >= 1.0
- iMessage 已登录

### Step 1: Full Disk Access
```
System Settings → Privacy & Security → Full Disk Access → "+" → 加你的终端
```

### Step 2: 安装
```bash
cd recall-agent
npm install
cp .env.example .env
# 编辑 .env，填入你的手机号 (MY_PHONE)
```

### Step 3: 逐步测试
```bash
# 1. 能不能读消息？
npm run test:imessage

# 2. 能不能发消息？(先填 .env 里的 MY_PHONE)
npm run test:send

# 3. 能不能实时监听？(跑起来后在 iMessage 里发消息看终端)
npm run test:watch
```

### Step 4: 跑 agent
```bash
npm start
# 在任意 iMessage 对话里发 "recall"
```

## 项目结构
```
src/
  index.ts       ← iMessage 监听 + 触发 + 发送 (David)
  ai-stub.ts     ← AI 接口 stub，队友替换成 MiniMax (队友)
test/
  test-read.ts   ← 测读消息
  test-send.ts   ← 测发消息
  test-watch.ts  ← 测实时监听 + trigger 检测
```

## 分工
- **David**: Photon iMessage pipeline (index.ts + tests)
- **Anthony**: MiniMax AI integration (ai-stub.ts → ai.ts) + TRAE IDE
