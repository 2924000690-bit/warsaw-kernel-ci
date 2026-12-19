# warsaw-kernel-ci（已归档）

这是 2026-12-16 建的临时公开 CI 镜像（当时 CI 需要公开仓库）。内容已并入
[warsaw-port-ci](https://github.com/2924000690-bit/warsaw-port-ci)：

- `patches/*.patch.gz.b64` → `patches-xnu/`
- `build-kernel-macos.yml`、`build-warsaw-drivers.yml` → 合并为 `build-kernel-macos.yml`
  （带 warsaw 驱动补丁，上传 artifact `xnu-12377-kernel`，并推 kernel-artifact 分支）
- `build-appleid-macos.yml` → 同名 workflow 迁入
- `publish-kernel.yml` 不再需要（内核 workflow 自己发布）

本仓库只读保留；`kernel-artifact` 分支里的旧产物（`kernel-36u.*`、
`kernel-warsaw-drivers-v2/v3.bin`）仍在原处。