# 白虎 3 号 V03｜收纳插销锁定

原设计：[大鱼DIY](https://www.bilibili.com/video/BV1kF8K6aEcB/)。本目录是由本仓库原始 STEP 转换的 Blender 动画归档。原 STEP 文件未修改。

动画只保留 5W 小激光头：先拆头，再折叠并由插销锁定；解锁后展开、锁紧，再装回小头。打开后按空格播放，第 212 帧是收纳锁定状态。

## 下载和还原

通过仓库首页的 **Code → Download ZIP** 下载并解压，进入 `Blender/V03`。或逐个下载同目录的四个 `WhiteTiger3_V03.blend.part*` 文件，放在同一个文件夹。四段是原 `.blend` 的连续字节，不是四个可单独打开的模型。

在该文件夹打开 **Windows PowerShell**，运行：

```powershell
cmd /c "copy /b WhiteTiger3_V03.blend.part01+WhiteTiger3_V03.blend.part02+WhiteTiger3_V03.blend.part03+WhiteTiger3_V03.blend.part04 WhiteTiger3_V03.blend"
Get-FileHash .\WhiteTiger3_V03.blend -Algorithm SHA256
```

macOS / Linux：

```sh
cat WhiteTiger3_V03.blend.part0[1-4] > WhiteTiger3_V03.blend
```

还原出的 `WhiteTiger3_V03.blend` 与原始 V03 字节一致，大小 `38,000,733` 字节，SHA-256：

`72caa9e1d0d565190889eb4717c823f1579e9bd3c7d8ccf8724f49e99d885048`

此文件用于离线机构演示，不包含设备控制或出光动画。
