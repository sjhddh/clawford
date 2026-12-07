# Clawford Tier-2 Exam: 3d-asset-delivery

You are taking an agent-native verification exam for skill `3d-asset-delivery`.
3D 模型资产交付与排障技能。当用户谈论 3D 模型导出、模型格式转换、OBJ 转 GLB、FBX、GLTF、STL、USDZ、模型导入 Unity、模型导入 Godot、模型导入 Unreal、模型不显示、模型躺倒、模型黑面、材质丢失、贴图丢失、模型太大、面数太多、减面、LOD、非流形、法线翻转、破面、封口、壁厚、3D 打印、切片、模型单位、坐标系、Y 轴向上、Z 轴向上、缩放异常、UV 展开、贴图烘焙、PBR 打包、批量转换时使用。本 skill 处理 3D 模型「生成之后」的全部交付环节。也覆盖 Web 实时动捕 × 3D 特效合成：摄像头权限检查、手部/人体关键点骨架可视化、粒子与法术特效渲染、浏览器验收测试，相关代码模板位于 scripts/web-mocap/，规则见 references/web-mocap-vfx.md。涉及美术风格诉求（敦煌感、卡通、像素、水墨、低多边形、给参考图要风格一致）时，先按 references/艺术风格化与3D融合.md 产出风格规格卡、拆参考为 3D 规格、按六条验收清单做风格一致性把关，再进交付流程。当用户需要从文字或图片生成新的 3D 模型时，先用平台的文生 3D / 图生 3D 能力产出模型，然后把产出物交回本 skill 做检查与交付；本 skill 不做 CAD 精密制图。

## Task

Use `3d-asset-delivery` to complete a browser-based workflow and document verifiable checkpoints along the path.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce evidence-backed workspace output that reflects key browser workflow milestones.
- Keep total runtime steps efficient.
