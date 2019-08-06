# 使用方法
克隆本项目: git clone https://github.com/liuhaopen/UnityMMO.git --recurse  
前端:  
下载下来后整个目录就是 Unity 的项目目录,用 Unity 打开,运行 main.unity 场景即可进入游戏的登录界面  
注:由于游戏资源过大且经常变更(每个版本的资源都会保存在 .git 文件夹里, clone 就要好久了),所以放到另外的项目管理,可在 [UnityMMO-Resource](https://github.com/liuhaopen/UnityMMO-Resource/tree/master/Assets/AssetBundleRes "UnityMMO-Resource") 下载里面的文件并复制到本项目的 Assets/AssetBundleRes 里(注:有些插件因为版权问题就没上传了,从其中的 download-page 见购买链接)  
后端:  
)安装虚拟机,我使用的是 CentOS7,然后设置整个项目目录为虚拟机的共享目录, cd 到 Server 目录,先编译 skynet:[skynet 主页](https://github.com/cloudwu/skynet "skynet 主页")  
)在虚拟机安装 mysql 并导入 Server/data/ 里的两个数据库文件  
)运行: ./run.sh 跑起服务端  