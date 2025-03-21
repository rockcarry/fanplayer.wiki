### 1. 流媒体播放自动重连功能如何实现
需要配置初始化参数：

    init_timeout   = 1000;
    auto_reconnect = 1000;

即可实现自动重连功能。

### 2. 开启硬件加速
win32 平台，需要配置初始化参数：

    video_thread_count = 1; 必须配置为 1 否则硬件解码无法工作
    vdev_render_type   = 1;
    video_hwaccel      = 1; 硬解 + 0-copy 渲染
    or
    video_hwaccel      = 2; 硬解 + swscale 渲染（可以支持播放时截屏，cpu 占用会高些）

注意：win32 平台需要 win7 及以上才支持 DXVA2 硬件加速解码，并且支持的编码方式跟具体的平台有关。

### 3. 以 tcp 方式播放 rtsp 视频流
修改 fanplayer.ini:
    rtsp_transport   = 2; // 0 - auto, 1 - udp, 2 - tcp
