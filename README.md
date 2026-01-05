# Teaching_DigitalTwin
利用FastAPI框架构建了一个功能相当全面的虚拟教师系统。核心功能包括：
数字人教师：前端使用一系列预设的PNG图像（avatar_frames）来模拟教师的嘴型同步（Visemes）、眨眼和点头等动作，实现一种2.5D的数字人效果。
语音交互：支持语音输入（ASR）和语音输出（TTS）。
ASR（语音识别）：前端使用WebAudio API进行VAD（Voice Activity Detection）以检测语音活动并录音，后端可选择使用FunASR进行识别，并包含防回声干扰机制。
TTS（语音合成）：后端使用Edge TTS，前端负责播放。代码中包含了将TTS文本分段（normalize_for_tts, max_chars限制）和通过音频分析（AnalyserNode）或后端计算的时间表（mouth_schedule via WebSocket）来驱动前端口型动画的逻辑。
RAG知识库：系统集成了检索增强生成（RAG）功能。教师可以上传文档（如TXT, PDF, DOCX），系统会将其分块并存储在FTS5全文搜索数据库中（利用zh_bigrams函数优化中文检索），在回答问题时会先检索相关知识片段，再结合上下文和问题向大语言模型提问。
大语言模型：主要集成了阿里云的Qwen系列模型，通过OpenAI兼容接口调用。支持配置API Key、模型、温度、最大Token数等参数。
用户系统：区分教师端和学生端。教师端有配置、学生管理、RAG文档管理等功能。学生端用于与虚拟教师进行交互。
配置管理：大部分功能（如ASR/TTS/RAG开关、模型参数、语音设置、口型参数等）都可通过教师端界面进行动态配置，配置信息存储在SQLite数据库中。
前端界面：提供了简洁的HTML/JS界面，支持教师端的配置和学生端的语音/文字交互。
