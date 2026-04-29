网站上传目录说明

本目录可直接作为静态网站目录上传。

目录结构：
- index.html
- assets/

上传方式：
1. 将整个 site-upload 目录中的所有文件上传到网站目标目录
2. 保持 index.html 和 assets 文件夹的相对位置不变
3. 上传后通过对应网址访问 index.html

示例：
如果你把本目录内容上传到：
/www/wwwroot/example.com/xian2030/

那么访问地址通常是：
https://你的域名/xian2030/

注意事项：
1. 不要只上传 index.html，assets 图片目录也必须一起上传
2. 如果放在二级目录，直接访问该目录即可，index.html 会自动作为首页
3. 如果服务器开启了缓存，替换文件后可能需要强制刷新页面

当前页面名称：
一封来自西安2030年的明信片
