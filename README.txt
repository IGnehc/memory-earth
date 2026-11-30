回忆星球 Memory Earth V1.0

运行：将全部文件放在同一个目录。电脑上可运行 python -m http.server 8000，访问 http://localhost:8000。手机使用建议部署到 HTTPS GitHub Pages 等静态网站，不需要后端。
GitHub Pages：创建仓库，上传本目录内所有文件至仓库根目录，Settings > Pages > Deploy from a branch > main / (root)。打开生成的网址。iPhone Safari 分享 > 添加到主屏幕；Android Chrome 菜单 > 安装应用或添加到主屏幕。
使用：点亮城市，选择预设或输入城市、国家/地区、经纬度、日期及照片。城市相册可以编辑、追加旅行、删除照片。初始无示例数据。
存储：IndexedDB 保存原始照片 Blob 与旅行记录；不同浏览器、网址和设备不会自动同步。清理网站数据、卸载、系统回收空间均可能导致丢失。定期导出 JSON 到独立位置，导入会覆盖已有记录。大量原图导出可能受内存限制；HEIC 等格式能否预览取决于浏览器。
地图：本地 fallback.jpg 来自 Natural Earth 低分辨率公开地理数据；在线尝试加载 https://raw.githubusercontent.com/turban/webgl-earth/master/images/2_no_clouds_4k.jpg （Blue Marble 地球纹理，在线地址及实际加载未能在开发环境验证）。首次在线纹理加载可能无法被 Service Worker 缓存，后续在线加载成功后可缓存。未连接网络也可使用本地底图。外部纹理请求不含旅行照片或记录。
本版内置22个常用城市，其余城市可手动输入经纬度；没有全球城市搜索、EXIF 自动识别或云同步。
验证：已通过 Node JavaScript 语法检查，尚未进行真实手机及完整浏览器交互测试。