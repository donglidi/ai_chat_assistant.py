# ai_chat_assistant.py
基于通义千问API的pythonAI聊天助手
# AI 智能聊天助手

一个基于大语言模型的对话系统，支持多轮对话、对话历史管理和持久化存储。

## 项目特点

- 🔥 **简单易用**：代码结构清晰，适合初学者理解和修改
- 💬 **多轮对话**：支持连续对话，AI能理解上下文
- 💾 **历史保存**：可将对话历史保存为JSON文件
- 🛡️ **异常处理**：完善的错误处理机制
- ⚡ **轻量级**：仅需依赖requests库

## 安装依赖

```bash
pip install -r requirements.txt
```

## 快速开始

1. 打开 `ai_chat_assistant.py` 文件
2. 修改 `main()` 函数中的 `API_KEY` 为你的实际API密钥
3. 根据需要修改 `MODEL_NAME`（如：gpt-3.5-turbo, gpt-4等）
4. 运行程序：

```bash
python ai_chat_assistant.py
```

## 使用说明

运行程序后，你可以：

- 直接输入消息与AI对话
- 输入 `clear` 清空对话历史
- 输入 `save` 保存当前对话到文件
- 输入 `quit` 退出程序

## 代码结构

```
AIChatAssistant (类)
├── __init__()          # 初始化助手
├── send_message()      # 发送消息获取回复
├── clear_history()     # 清空对话历史
├── save_conversation() # 保存对话到文件
└── get_conversation_length()  # 获取对话长度
```

## 技术要点

1. **面向对象编程**：使用类封装对话逻辑
2. **API调用**：使用requests库进行HTTP请求
3. **上下文管理**：维护对话历史列表
4. **JSON序列化**：实现数据的持久化存储
5. **异常处理**：保证程序稳定性

## 支持的API服务商

- OpenAI
- 智谱AI（需修改API_URL）
- 通义千问（需修改API_URL）
- 其他兼容OpenAI接口的服务商

## 扩展建议

- 添加语音输入/输出功能
- 实现GUI界面（使用PyQt或Tkinter）
- 添加流式输出效果
- 支持多个模型切换
- 添加对话历史可视化界面

## 作者

董莉

## 许可证

MIT License
