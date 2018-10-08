## 代码准备

下载：
https://github.com/madler/zlib/tree/v1.2.7  
https://github.com/winlibs/libpng  
https://sourceforge.net/projects/libjpeg-turbo/files/2.0.0/  

## 下载
安装 https://www.autodesk.com/developer-network/platform-technologies/fbx-sdk-2018-1-1

## 编译

打开libpng-libpng-1.6.34\projects\visualc71，配置64位，编译出LIB Release，得到两个 文件：  

libpng.lib  
zlib.lib  

## 配置环境
1. 创建文件夹3part
2. 创建文件夹3part\include
3. 创建文件夹3part\lib
4. 复制zlib的zconf.h,zlib.h 到3part\include
5. 复制libpng的png.h,pngconf.h,pngdebug.h,pnginfo.h,pnglibconf.h,pngpriv.h,pngstruct.h 到3part\include
6. 复制libjpeg的jconfig.h jerror.h jmorecfg.h jpeglib.h turbojpeg.h到3part\include
7. 复制上面编译的libpng.lib zlib.lib到3part\lib
8. 复制libjpeg的jpeg.lib到3part\lib
9. 配置cmake的CMAKE_INCLUDE_PATH到3part\include
10. 配置cmake的CMAKE_LIBRARY_PATH到3part\lib
11. 配置fbx
```sh
fbx_dir=F:/Program Files/Autodesk/FBX/FBX SDK/2018.1.1
fbx_include_dir=F:/Program Files/Autodesk/FBX/FBX SDK/2018.1.1/include
fbx_library=F:/Program Files/Autodesk/FBX/FBX SDK/2018.1.1/lib/2013/x64/release
fbx_library_debug=F:/Program Files/Autodesk/FBX/FBX SDK/2018.1.1lib/2013/x64/debug

```

## cmake configure & generate & openproject

