# mod_aliyun_tts 与 FreeSWITCH 交互流程

本文档描述了 `mod_aliyun_tts` 模块如何与 FreeSWITCH 核心进行交互，以实现文本到语音（TTS）的转换。

## 交互步骤

1.  **模块加载与注册**
    *   FreeSWITCH 启动时，会加载 `mod_aliyun_tts.so` 动态库。
    *   模块的 `mod_aliyun_tts_load` 函数会被调用，它会向 FreeSWITCH 注册一个名为 "aliyuntts" 的语音合成（TTS）接口。
    *   这个接口定义了一系列回调函数，如 `aliyuntts_speech_open`, `aliyuntts_speech_feed_tts`, `aliyuntts_speech_read_tts` 等，这些函数是模块与 FreeSWITCH 核心进行交互的桥梁。

2.  **从拨号方案发起 TTS 请求**
    *   当一个通话进入 FreeSWITCH，拨号方案（Dialplan）开始执行。
    *   在拨号方案中，您会使用 `<action application="speak" data="aliyuntts|aixia|你好，世界"/>` 这样的指令。
    *   FreeSWITCH 的 `speak` 应用会解析这个指令，识别出您想要使用的 TTS 引擎是 "aliyuntts"。

3.  **建立 TTS 会话 (`aliyuntts_speech_open`)**
    *   `speak` 应用会调用我们模块注册的 `aliyuntts_speech_open` 函数。
    *   这个函数会执行以下操作：
        *   初始化一个用于处理本次 TTS 请求的会话结构体。
        *   从配置文件 `aliyun_tts.conf.xml` 中读取阿里云 TTS 服务的地址、AppKey、AccessKey 等信息。
        *   使用 `libhv` 库与阿里云 TTS 服务器建立 WebSocket 连接。
        *   创建一个新的线程，专门用于处理后续的 TTS 任务。

4.  **发送文本进行合成 (`aliyuntts_speech_feed_tts`)**
    *   `speak` 应用会调用 `aliyuntts_speech_feed_tts` 函数，并将需要合成的文本（例如“你好，世界”）传递给它。
    *   模块会将这段文本放入一个队列中。
    *   在第 3 步中创建的那个专用线程会从队列中取出文本，构建一个 JSON 格式的请求，然后通过 WebSocket 连接发送给阿里云 TTS 服务器。

5.  **接收并缓冲音频数据**
    *   阿里云 TTS 服务器会将合成后的音频数据（WAV 格式）通过 WebSocket 连接陆续返回。
    *   模块的 WebSocket 客户端（由 `libhv` 提供支持）在收到数据后，会触发 `onmessage` 回调函数。
    *   在这个回调函数中，模块会将接收到的音频数据存入一个内部的缓冲区 (`audio_buffer`)。

6.  **读取音频数据 (`aliyuntts_speech_read_tts`)**
    *   FreeSWITCH 的核心音频引擎会周期性地调用 `aliyuntts_speech_read_tts` 函数，来获取要播放给用户的音频数据。
    *   这个函数会从内部的 `audio_buffer` 中读取数据。如果缓冲区是空的，它会等待，直到新的音频数据从阿里云到达。

7.  **关闭 TTS 会话 (`aliyuntts_speech_close`)**
    *   当 `speak` 应用执行完毕（例如，音频播放完成），它会调用 `aliyuntts_speech_close` 函数。
    *   这个函数会关闭 WebSocket 连接，并释放为本次 TTS 会话分配的所有资源。
