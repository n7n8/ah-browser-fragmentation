```mermaid
flowchart TD
    Start([开始更新<br>Google Webview]) --> CheckGP{{能否使用<br>Google Play?}}

    CheckGP -- 否 / 不可用 --> dAPK[下载新版 APK] --> CheckOS{{是否为<br>MIUI/HyperOS?}}  
    CheckGP -- 是 / 优先 --> GP[Google Play 商店更新]
    
    CheckOS -- 否 / 原生或其他系统 --> APK[APK 直接安装]
    CheckOS -- 是 / 小米系统 --> MIUI[MIUI/HyperOS<br>特殊处理]
    
    GP & APK & MIUI --> End([安装完成])

    %% 样式美化
    style GP fill:#e8f5e9,stroke:#4caf50,stroke-width:2px,color:#1b5e20
    style APK fill:#e3f2fd,stroke:#2196f3,stroke-width:2px,color:#0d47a1
    style dAPK fill:#e3f2fd,stroke:#2196f3,stroke-width:2px,color:#0d47a1
    style MIUI fill:#fff3e0,stroke:#ff9800,stroke-width:2px,color:#e65100
```
