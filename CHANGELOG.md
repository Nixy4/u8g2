# 更新日志

## 0.1.5 (2026-12-14)

### 修复

- **ESP-IDF 6.x 构建失败**（[#1](https://github.com/Nixy4/u8g2/issues/1)）：
  `src/port/esp32_hw_i2c.c` 与 `src/port/esp32_hw_spi.c` 包含 `driver/gpio.h`，
  但 `CMakeLists.txt` 的依赖列表未声明 `esp_driver_gpio`。IDF 6.x 起该头文件不再经
  `driver` 传递，构建会报 `fatal error: driver/gpio.h: No such file or directory`。
  修复提交为 `b704c7f`，0.1.5 是首个包含该修复的发布版本。
- 已在 ESP-IDF v6.0.1（esp32c6）与 v5.5.4（esp32）上验证构建通过。

### 变更

- 最低 ESP-IDF 版本由 `>= 5.0` 更正为 `>= 5.3`：组件依赖的 `esp_driver_gpio`、
  `esp_driver_i2c`、`esp_driver_spi` 拆分组件自 IDF 5.3 起才存在。

## 0.1.4 (2026-03-06)

- 组件发布。
