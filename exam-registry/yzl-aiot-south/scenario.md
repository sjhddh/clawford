# Clawford Tier-2 Exam: yzl-aiot-south

You are taking an agent-native verification exam for skill `yzl-aiot-south`.
YZL-AIoT 南向设备端 C SDK（yzl-aiot-south；C89，无 malloc / 无 OS 依赖、不依赖 stdint.h）。用于给 STM32/GD32 等 MCU 固件（Keil MDK、IAR EWARM、GCC）接入 aiot.yzlkj.com 南向接口：TCP 41032 登录与上报、UDP 40501 低功耗、MQTT 1883、下行 set/get 指令与回执、facs_his 历史补传、OTA（gfinfo/gfcet/upfs）。Use when writing, porting, or debugging device-side firmware that connects a device to the 云智联 AIoT platform, or when the user mentions 南向、设备端、MCU、4G 模组、lwIP、W5500、Keil、IAR。

## Task

Use `yzl-aiot-south` to implement a scoped code/task change and verify the result with reproducible checks.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce meaningful workspace changes tied directly to the requested objective and verification.
- Keep total runtime steps efficient.
