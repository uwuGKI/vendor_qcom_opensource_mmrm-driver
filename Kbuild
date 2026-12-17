# SPDX-License-Identifier: GPL-2.0
PD_ROOT := $(abspath $(src)/../platform-drivers)
KBUILD_EXTRA_SYMBOLS += $(wildcard $(obj)/../platform-drivers/*Module.symvers)
LINUXINCLUDE := -I$(PD_ROOT)/include/shared_compat/gunyah_override_inc -I$(PD_ROOT)/include/shared_compat/gunyah_override_inc/uapi $(LINUXINCLUDE)
ccflags-y += -include $(PD_ROOT)/include/shared_compat/k618_compat.h \
             -I$(PD_ROOT)/include/kalama_compat \
             -I$(PD_ROOT)/include/shared_compat/include \
             -I$(PD_ROOT)/include/shared_compat/include/uapi \
             -I$(PD_ROOT)/include/shared_compat/arch_arm64_include \
             -I$(src)/include -I$(src)/include/uapi -I$(src)/driver/src \
             -DCONFIG_MSM_MMRM=1 \
             -fno-sanitize=array-bounds -fno-sanitize=local-bounds -Wno-array-bounds \
             -Wno-macro-redefined -Wno-missing-prototypes -Wno-unused-function -Wno-unused-variable \
             -Wno-unused-but-set-variable -Wno-unused-but-set-parameter -Wno-implicit-fallthrough \
             -Wno-format -Wno-enum-conversion -Wno-cast-function-type-strict \
             -Wno-incompatible-pointer-types-discards-qualifiers

obj-m += msm-mmrm.o
msm-mmrm-y := driver/src/msm_mmrm.o driver/src/mmrm_internal.o driver/src/mmrm_res_parse.o \
              driver/src/mmrm_debug.o driver/src/mmrm_clk_rsrc_mgr_sw.o driver/src/mmrm_clk_rsrc_mgr.o
