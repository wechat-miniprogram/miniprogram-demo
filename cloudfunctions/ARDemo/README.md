# 三维识别与重建云服务

## 自动清理 3D Marker 原视频

上传组件将原视频写入 `miniprogram/config.js` 中 `envId` 指定的云环境，目录为 `3dmarker/videos/`。发布代码不会自动启用清理，需要在对应的 COS 存储桶中配置一次[生命周期规则](https://cloud.tencent.com/document/product/436/17031)。

1. 在云开发控制台的「云存储 → 文件管理」中核对存储桶和新上传的视频路径，进入该桶的「生命周期」配置。
2. 新增规则，选择「指定范围」，对象前缀填 `3dmarker/videos/`（保留末尾斜杠）。该目录只存放待清理的原视频。
3. 选择当前版本文件按最后修改时间到期删除。保留期应覆盖建模排队、处理和重试的最长耗时。如果确认 24 小时内不再需要原视频，可设置为 1 天。COS 定期扫描，实际删除时间可能晚于到期时间。
4. 确认前缀和保留期后启用规则。若桶开启了版本控制，还需按需配置历史版本过期，才能释放历史版本占用的空间。

旧文件 `3dmarker/arVideo*.mp4` 不在规则范围内。待旧版停止写入、相关任务结束后再单独清理。

## proto更新

### 依赖安装

```
// ARModel 下
tnpm install --save-dev @tencent/cloud-functions-tools@latest
```

### 基于 proto 文件生成脚本逻辑
```
// ARModel 下
npm run svrkit
```

## 服务更新

```
1. 安装 ARModel 下本地 npm 依赖

2. 云函数环境切为 test环境

3. ARModel 右键上传所有文件（由于有@tencent的子包）
```
