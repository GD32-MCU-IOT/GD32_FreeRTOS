# =============================================================================
# CMakeLists.txt — 由 mcudeva 自动生成
#
#   [mcudeva:auto] 区：自动生成，重新生成 / 同步 .project.json 时会被整体覆盖，
#                      请勿直接修改（改动会丢失）。
#   [mcudeva:user] 区：用户自定义区，重新生成时原样保留，
#                      请把所有手写的 CMake 语句写在这些区域内。
#
# =============================================================================

# ==== [mcudeva:auto] BEGIN project (hash:1257feca) ====
cmake_minimum_required(VERSION 3.20)

project(GD32F207I_FreeRTOS C ASM)

set(LINKER_SCRIPT gd32f20xxK_flash.ld)
# ==== [mcudeva:auto] END project ====

# ---- [mcudeva:user] BEGIN prologue — 用户自定义区，重新生成时保留，可自由修改 ----
# 可在此设置前置变量 / option()，作用于后续所有自动区
# ---- [mcudeva:user] END prologue ----

# ==== [mcudeva:auto] BEGIN flags (hash:b1e73f49) ====
# 编译参数
set(MCU_FLAGS "-mcpu=cortex-m3 -mthumb")

set(CMAKE_C_FLAGS
    "${MCU_FLAGS} -fmessage-length=0 -fsigned-char -ffunction-sections -fdata-sections -std=gnu11"
    CACHE STRING "" FORCE)

set(CMAKE_ASM_FLAGS "${MCU_FLAGS} -x assembler-with-cpp" CACHE STRING "" FORCE)

# 各配置编译标志（按 CMAKE_BUILD_TYPE 自动叠加）
set(CMAKE_C_FLAGS_GD32F20X "-Os -g3" CACHE STRING "" FORCE)

set(CMAKE_EXE_LINKER_FLAGS
    "${MCU_FLAGS} \
     -T${LINKER_SCRIPT} \
     -Wl,--print-memory-usage \
     -Xlinker --gc-sections \
     -Wl,-Map=${PROJECT_NAME}.map \
     --specs=nano.specs \
     --specs=nosys.specs \
     -L${CMAKE_SOURCE_DIR}/../../../GD32F20x_Firmware_Library/CMSIS/GD/GD32F20x/Source/GCC/Ld \
     -Wl,--no-warn-rwx-segments"
    CACHE STRING "" FORCE)

if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE GD32F20X CACHE STRING "Build type" FORCE)
endif()

# ==== [mcudeva:auto] END flags ====

# ---- [mcudeva:user] BEGIN flags — 用户自定义区，重新生成时保留，可自由修改 ----
# 可在此追加编译/链接选项，例如 set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -Wall")
# ---- [mcudeva:user] END flags ----

# ==== [mcudeva:auto] BEGIN definitions (hash:bfb551d2) ====
# 预处理器宏定义
add_compile_definitions(
    GD32F20X_CL
    USE_STDPERIPH_DRIVER
    GD_ECLIPSE_GCC
)
# ==== [mcudeva:auto] END definitions ====

# ---- [mcudeva:user] BEGIN definitions — 用户自定义区，重新生成时保留，可自由修改 ----
# 可在此追加宏定义，例如 add_compile_definitions(MY_FLAG=1)
# ---- [mcudeva:user] END definitions ----

# ==== [mcudeva:auto] BEGIN includes (hash:36962bfa) ====
# 头文件路径
set(INC_DIRS
    ${CMAKE_SOURCE_DIR}/../../../GD32F20x_Firmware_Library/CMSIS/GD/GD32F20x/Include
    ${CMAKE_SOURCE_DIR}/../../../GD32F20x_Firmware_Library/CMSIS
    ${CMAKE_SOURCE_DIR}/../../../GD32F20x_Firmware_Library/GD32F20x_standard_peripheral/Include
    ${CMAKE_SOURCE_DIR}/..
    ${CMAKE_SOURCE_DIR}/../../Utilities
    ${CMAKE_SOURCE_DIR}/../../../../Middleware/Third_Party/FreeRTOS-Kernel-11.2.0/include
    ${CMAKE_SOURCE_DIR}/../../../../Middleware/Third_Party/FreeRTOS-Kernel-11.2.0/portable/GCC/ARM_CM3
)
# ==== [mcudeva:auto] END includes ====

# ---- [mcudeva:user] BEGIN includes — 用户自定义区，重新生成时保留，可自由修改 ----
# 可在此追加头文件路径，例如 list(APPEND INC_DIRS ${CMAKE_SOURCE_DIR}/my_inc)
# ---- [mcudeva:user] END includes ----

# ==== [mcudeva:auto] BEGIN sources (hash:736fd914) ====
# 源文件列表
set(SOURCES)
list(APPEND SOURCES
    "${CMAKE_SOURCE_DIR}/../gd32f20x_it.c"
    "${CMAKE_SOURCE_DIR}/../main.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32F20x_Firmware_Library/CMSIS/GD/GD32F20x/Source/system_gd32f20x.c"
    "${CMAKE_SOURCE_DIR}/../../Utilities/gd32f207i_eval.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32F20x_Firmware_Library/GD32F20x_standard_peripheral/Source/gd32f20x_exti.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32F20x_Firmware_Library/GD32F20x_standard_peripheral/Source/gd32f20x_gpio.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32F20x_Firmware_Library/GD32F20x_standard_peripheral/Source/gd32f20x_misc.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32F20x_Firmware_Library/GD32F20x_standard_peripheral/Source/gd32f20x_rcu.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32F20x_Firmware_Library/GD32F20x_standard_peripheral/Source/gd32f20x_usart.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32F20x_Firmware_Library/CMSIS/GD/GD32F20x/Source/GCC/startup_gd32f20x.S"
    "${CMAKE_SOURCE_DIR}/../../../GD32F20x_Firmware_Library/CMSIS/GD/GD32F20x/Source/GCC/newlib/syscalls.c"
    "${CMAKE_SOURCE_DIR}/../../../../Middleware/Third_Party/FreeRTOS-Kernel-11.2.0/croutine.c"
    "${CMAKE_SOURCE_DIR}/../../../../Middleware/Third_Party/FreeRTOS-Kernel-11.2.0/event_groups.c"
    "${CMAKE_SOURCE_DIR}/../../../../Middleware/Third_Party/FreeRTOS-Kernel-11.2.0/list.c"
    "${CMAKE_SOURCE_DIR}/../../../../Middleware/Third_Party/FreeRTOS-Kernel-11.2.0/queue.c"
    "${CMAKE_SOURCE_DIR}/../../../../Middleware/Third_Party/FreeRTOS-Kernel-11.2.0/stream_buffer.c"
    "${CMAKE_SOURCE_DIR}/../../../../Middleware/Third_Party/FreeRTOS-Kernel-11.2.0/tasks.c"
    "${CMAKE_SOURCE_DIR}/../../../../Middleware/Third_Party/FreeRTOS-Kernel-11.2.0/timers.c"
    "${CMAKE_SOURCE_DIR}/../../../../Middleware/Third_Party/FreeRTOS-Kernel-11.2.0/portable/MemMang/heap_4.c"
    "${CMAKE_SOURCE_DIR}/../../../../Middleware/Third_Party/FreeRTOS-Kernel-11.2.0/portable/GCC/ARM_CM3/port.c"
)

# ==== [mcudeva:auto] END sources ====

# ---- [mcudeva:user] BEGIN sources — 用户自定义区，重新生成时保留，可自由修改 ----
# 可在此增删源文件，例如 list(APPEND SOURCES ${CMAKE_SOURCE_DIR}/my/extra.c)
# ---- [mcudeva:user] END sources ----

# ==== [mcudeva:auto] BEGIN target (hash:57a9b457) ====
set(TARGET_ELF ${PROJECT_NAME}.elf)

add_executable(${TARGET_ELF}
    ${SOURCES}
)

target_include_directories(${TARGET_ELF} PRIVATE ${INC_DIRS})

# ==== [mcudeva:auto] END target ====

# ---- [mcudeva:user] BEGIN target — 用户自定义区，重新生成时保留，可自由修改 ----
# 可在此写 target_* 命令，例如 target_link_libraries(${TARGET_ELF} PRIVATE m)
# ---- [mcudeva:user] END target ----

# ==== [mcudeva:auto] BEGIN post-build (hash:7d6fc976) ====
# 构建后处理
set(TARGET_HEX ${PROJECT_NAME}.hex)
set(TARGET_BIN ${PROJECT_NAME}.bin)
set(TARGET_LST ${PROJECT_NAME}.lst)

add_custom_command(TARGET ${TARGET_ELF} POST_BUILD
    COMMAND ${CMAKE_OBJCOPY} -O ihex   $<TARGET_FILE:${TARGET_ELF}> ${TARGET_HEX}
    COMMAND ${CMAKE_OBJCOPY} -O binary $<TARGET_FILE:${TARGET_ELF}> ${TARGET_BIN}
    COMMAND ${CMAKE_OBJDUMP} --source --all-headers --demangle --line-numbers --wide
            $<TARGET_FILE:${TARGET_ELF}> > ${TARGET_LST}
    COMMAND ${CMAKE_SIZE} --format=berkeley $<TARGET_FILE:${TARGET_ELF}>
    COMMENT "Generating ${TARGET_HEX}, ${TARGET_BIN}, ${TARGET_LST}"
    BYPRODUCTS ${TARGET_HEX} ${TARGET_BIN} ${TARGET_LST}
)
# ==== [mcudeva:auto] END post-build ====

# ---- [mcudeva:user] BEGIN epilogue — 用户自定义区，重新生成时保留，可自由修改 ----
# 可在此追加自定义 target / include(user.cmake) 等收尾语句
# ---- [mcudeva:user] END epilogue ----
