## config

### mac x64 平台 

1. 下载 electron-v39.0.0-darwin-x64 文件
    - wget -c https://registry.npmmirror.com/-/binary/electron/v39.0.0/electron-v39.0.0-darwin-x64.zip
2. 下载到 node_modules/electron/
    - 并 修改为 x64 文件名
3. 导出模块
  1. export ELECTRON_OVERRIDE_DIST_PATH=$PWD/node_modules/electron/x64/Electron.app/Contents/MacOS


** make 时 报错处理 **

4. 在 .npmrc 文件中添加 electron-mirror= https://registry.npmmirror.com/-/binary/electron/