# =============================================================================
# CMakeLists.txt — 由 mcudeva 自动生成
#
#   [mcudeva:auto] 区：自动生成，重新生成 / 同步 .project.json 时会被整体覆盖，
#                      请勿直接修改（改动会丢失）。
#   [mcudeva:user] 区：用户自定义区，重新生成时原样保留，
#                      请把所有手写的 CMake 语句写在这些区域内。
#
# =============================================================================

# ==== [mcudeva:auto] BEGIN project (hash:4e2db76e) ====
cmake_minimum_required(VERSION 3.20)

project(GD32H77DI_EVAL C ASM)

set(LINKER_SCRIPT gd32h77x_78x_xW_flash.ld)
# ==== [mcudeva:auto] END project ====

# ---- [mcudeva:user] BEGIN prologue — 用户自定义区，重新生成时保留，可自由修改 ----
# 可在此设置前置变量 / option()，作用于后续所有自动区
# ---- [mcudeva:user] END prologue ----

# ==== [mcudeva:auto] BEGIN flags (hash:f2590cf7) ====
# 编译参数
set(MCU_FLAGS "-mcpu=cortex-m7 -mthumb -mfloat-abi=softfp -mfpu=fpv5-d16")

set(CMAKE_C_FLAGS
    "${MCU_FLAGS} -fmessage-length=0 -fsigned-char -ffunction-sections -fdata-sections -std=gnu11"
    CACHE STRING "" FORCE)

set(CMAKE_ASM_FLAGS "${MCU_FLAGS} -x assembler-with-cpp" CACHE STRING "" FORCE)

# 各配置编译标志（按 CMAKE_BUILD_TYPE 自动叠加）
set(CMAKE_C_FLAGS_GD32H77DI_EVAL "-Os -g3" CACHE STRING "" FORCE)

set(CMAKE_EXE_LINKER_FLAGS
    "${MCU_FLAGS} \
     -T${LINKER_SCRIPT} \
     -Wl,--print-memory-usage \
     -Xlinker --gc-sections \
     -Wl,-Map=${PROJECT_NAME}.map \
     --specs=nano.specs \
     --specs=nosys.specs \
     -L${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/CMSIS/GD/GD32H77x_78x/Source/GCC/Ld \
     -Wl,--no-warn-rwx-segments"
    CACHE STRING "" FORCE)

if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE GD32H77DI_EVAL CACHE STRING "Build type" FORCE)
endif()

# ==== [mcudeva:auto] END flags ====

# ---- [mcudeva:user] BEGIN flags — 用户自定义区，重新生成时保留，可自由修改 ----
# 可在此追加编译/链接选项，例如 set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -Wall")
# ---- [mcudeva:user] END flags ----

# ==== [mcudeva:auto] BEGIN definitions (hash:1301dd01) ====
# 预处理器宏定义
add_compile_definitions(
    USE_STDPERIPH_DRIVER
    GD32H77DXW
    FW_DEBUG_ERR_REPORT
)
# ==== [mcudeva:auto] END definitions ====

# ---- [mcudeva:user] BEGIN definitions — 用户自定义区，重新生成时保留，可自由修改 ----
# 可在此追加宏定义，例如 add_compile_definitions(MY_FLAG=1)
# ---- [mcudeva:user] END definitions ----

# ==== [mcudeva:auto] BEGIN includes (hash:d5d141ec) ====
# 头文件路径
set(INC_DIRS
    ${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/CMSIS/GD/GD32H77x_78x/Include
    ${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/CMSIS
    ${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Include
    ${CMAKE_SOURCE_DIR}/..
    ${CMAKE_SOURCE_DIR}/../../Utilities
    ${CMAKE_SOURCE_DIR}/../../../../Middleware/Third_Party/FreeRTOS-Kernel-11.2.0/include
    ${CMAKE_SOURCE_DIR}/../../../../Middleware/Third_Party/FreeRTOS-Kernel-11.2.0/portable/GCC/ARM_CM4F
)
# ==== [mcudeva:auto] END includes ====

# ---- [mcudeva:user] BEGIN includes — 用户自定义区，重新生成时保留，可自由修改 ----
# 可在此追加头文件路径，例如 list(APPEND INC_DIRS ${CMAKE_SOURCE_DIR}/my_inc)
# ---- [mcudeva:user] END includes ----

# ==== [mcudeva:auto] BEGIN sources (hash:6b029eb1) ====
# 源文件列表
set(SOURCES)
list(APPEND SOURCES
    "${CMAKE_SOURCE_DIR}/../../../../Middleware/Third_Party/FreeRTOS-Kernel-11.2.0/croutine.c"
    "${CMAKE_SOURCE_DIR}/../../../../Middleware/Third_Party/FreeRTOS-Kernel-11.2.0/event_groups.c"
    "${CMAKE_SOURCE_DIR}/../../../../Middleware/Third_Party/FreeRTOS-Kernel-11.2.0/portable/MemMang/heap_4.c"
    "${CMAKE_SOURCE_DIR}/../../../../Middleware/Third_Party/FreeRTOS-Kernel-11.2.0/list.c"
    "${CMAKE_SOURCE_DIR}/../../../../Middleware/Third_Party/FreeRTOS-Kernel-11.2.0/queue.c"
    "${CMAKE_SOURCE_DIR}/../../../../Middleware/Third_Party/FreeRTOS-Kernel-11.2.0/stream_buffer.c"
    "${CMAKE_SOURCE_DIR}/../../../../Middleware/Third_Party/FreeRTOS-Kernel-11.2.0/tasks.c"
    "${CMAKE_SOURCE_DIR}/../../../../Middleware/Third_Party/FreeRTOS-Kernel-11.2.0/timers.c"
    "${CMAKE_SOURCE_DIR}/../../../../Middleware/Third_Party/FreeRTOS-Kernel-11.2.0/portable/GCC/ARM_CM4F/port.c"
    "${CMAKE_SOURCE_DIR}/../gd32h77x_78x_it.c"
    "${CMAKE_SOURCE_DIR}/../main.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/CMSIS/GD/GD32H77x_78x/Source/gd32h77x_78x_err_report.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/CMSIS/GD/GD32H77x_78x/Source/system_gd32h77x_78x.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_adc.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_can.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_cau.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_cau_aes.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_cmp.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_cpdm.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_crc.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_ctc.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_dac.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_dbg.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_dci.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_dma.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_dsi.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_edim_afmt.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_edim_biss.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_edim_endat.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_edim_hdsl.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_edim_tfmt.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_edout.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_enet.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_esc.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_exmc.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_exti.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_fac.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_fft.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_fwdgt.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_gpio.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_gpsi.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_hau.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_hau_sha_md5.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_hpdf.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_hwsem.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_i2c.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_ipa.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_lpdts.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_mdio.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_mdma.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_misc.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_nvmc.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_ospi.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_ospim.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_pkcau.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_pmu.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_rameccmu.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_rcu.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_rdcm.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_rspdif.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_rtc.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_rtdec.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_sai.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_sdio.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_spi.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_syscfg.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_timer.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_tli.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_tmu.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_trigsel.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_trng.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_usart.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_vref.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/GD32H77x_78x_standard_peripheral/Source/gd32h77x_78x_wwdgt.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/CMSIS/GD/GD32H77x_78x/Source/GCC/startup_gd32h77x_78x.S"
    "${CMAKE_SOURCE_DIR}/../../Utilities/gd32h77di_eval.c"
    "${CMAKE_SOURCE_DIR}/../../../GD32H77x_78x_Firmware_Library/CMSIS/GD/GD32H77x_78x/Source/GCC/newlib/syscalls.c"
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
