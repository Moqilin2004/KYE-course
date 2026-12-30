# KYE 终端安全智能管控平台

《软件工程原理与应用》课程设计提交版

下载 [KYE-course.zip](https://github.com/Moqilin2004/KYE-course/raw/refs/heads/main/KYE-course.zip) 并解压。前端构建文件、启动脚本、测试和说明可以直接查看。控制端、受控端和模型服务的核心代码位于 core.7z，密码由提交人单独提供。

## 运行步骤

1. 进入解压出的 KYE 文件夹，找到 core.7z。
2. 使用 7-Zip 选择「解压到当前位置」并输入密码。确认 server.cjs 和 start.cjs 在同一层，assets 目录中保留 dist 文件夹。
3. 安装 Node.js 24，在该目录运行 node test.cjs 检查资源和接口。测试结束后运行 node start.cjs。
4. 从本机打开 http://127.0.0.1:5173/ ，端口占用时按终端提示访问。首次启动设备列表为空，按 Ctrl+C 退出。

双终端联调、Windows OCR、模型网关及运行环境详见包内 README.md。包内不含个人凭据、运行记录、虚拟机与模型权重。

提交包 SHA-256

    e2513ffa836af4d9a9494cd9871b1018bf5f4db033d2d2231b0b2b425a8ad5d1

