CC ?= /usr/bin/cc
CFLAGS += -std=c99 -Wall -Wextra -Wpedantic -O3 -march=native -fomit-frame-pointer -Icommon
RM = /bin/rm

# Debug host build with sanitizers: make DEBUG=1
ifeq ($(DEBUG),1)
  SANITIZE = -fsanitize=address -fsanitize=undefined -fsanitize=leak -g3 -O0
  ifneq (,$(findstring clang,$(shell $(CC) --version)))
    SANITIZE += -fsanitize=unsigned-integer-overflow
  endif
  CFLAGS += -Wuninitialized $(SANITIZE)
  LDFLAGS += $(SANITIZE)
endif

# Cortex-M4 (STM32F4) toolchain and libopencm3
PREFIX ?= arm-none-eabi
ARMCC = $(PREFIX)-gcc
OBJCOPY = $(PREFIX)-objcopy
SIZE = $(PREFIX)-size
OPENCM3DIR ?= libopencm3
OPENCM3DIR := $(abspath $(OPENCM3DIR))
OPENCM3NAME = opencm3_stm32f4
OPENCM3FILE = $(OPENCM3DIR)/lib/lib$(OPENCM3NAME).a
COMMON_DIR = $(CURDIR)/common
LINKER_SCRIPT = $(CURDIR)/stm32f405x6.ld

# Assembly polynomial multiplication; set to empty for the C path,
# e.g. make board ASM_MUL512=mult_toom4_256_16.s
ASM_MUL128 ?= mult_notoom_64_16.s
ASM_MUL256 ?= mult_notoom_128_16.s
ASM_MUL512 ?= mult_notoom_256_16.s
SPEED_RUN_COUNT ?= 50

ARCH_FLAGS = -mthumb -mcpu=cortex-m4 -mfloat-abi=hard -mfpu=fpv4-sp-d16
BOARD_CFLAGS = -O3 -Wall -Wextra -Wimplicit-function-declaration \
  -Wredundant-decls -Wmissing-prototypes -Wstrict-prototypes \
  -Wundef -Wshadow -fno-common -ffunction-sections -fdata-sections \
  -fomit-frame-pointer -fstack-usage -DSTM32F4 -DRUN_COUNT=$(SPEED_RUN_COUNT) $(ARCH_FLAGS) \
  -I. -I$(COMMON_DIR) -I$(OPENCM3DIR)/include
BOARD_LDFLAGS = --static -Wl,--start-group -lc -lgcc -lnosys -Wl,--end-group \
  -T$(LINKER_SCRIPT) -nostartfiles -Wl,--gc-sections \
  $(ARCH_FLAGS) -L$(OPENCM3DIR)/lib -lm -l$(OPENCM3NAME)

SOURCES = auxfunc.c cbd.c crypto_kem.c drng.c indcpa.c packing.c poly.c minal.c poly_mul.c polyvec.c verify.c
HEADERS = api.h auxfunc.h cbd.h drng.h indcpa.h packing.h params.h poly.h minal.h poly_mul.h polyvec.h verify.h
TESTSOURCES = test/cpucycles.c test/speed_print.c
TESTHEADERS = test/cpucycles.h test/speed_print.h
COMMONSOURCES = common/randombytes.c
COMMONHEADERS = common/randombytes.h
BOARDSOURCES = $(COMMON_DIR)/randombytes.c $(COMMON_DIR)/hal-stm32f4.c $(COMMON_DIR)/syscalls.c
BOARDDEPS = common/randombytes.c common/randombytes.h common/hal-stm32f4.c common/hal.h common/syscalls.c \
  stm32f405x6.ld $(OPENCM3FILE)

SOURCES128 = $(addprefix scabbard128/,$(SOURCES) KEM_scabbard128.c)
HEADERS128 = $(addprefix scabbard128/,$(HEADERS) KEM_scabbard128.h)
TESTSOURCES128 = $(addprefix scabbard128/,$(TESTSOURCES))
TESTHEADERS128 = $(addprefix scabbard128/,$(TESTHEADERS))
BOARDKEM128 = $(SOURCES) KEM_scabbard128.c $(ASM_MUL128)
BOARDFLAGS128 = -DSCABBARD_USE_ASM_MUL=$(if $(ASM_MUL128),1,0)

SOURCES256 = $(addprefix scabbard256/,$(SOURCES) KEM_scabbard256.c)
HEADERS256 = $(addprefix scabbard256/,$(HEADERS) KEM_scabbard256.h)
TESTSOURCES256 = $(addprefix scabbard256/,$(TESTSOURCES))
TESTHEADERS256 = $(addprefix scabbard256/,$(TESTHEADERS))
BOARDKEM256 = $(SOURCES) KEM_scabbard256.c $(ASM_MUL256)
BOARDFLAGS256 = -DSCABBARD_USE_ASM_MUL=$(if $(ASM_MUL256),1,0)

SOURCES512 = $(addprefix scabbard512/,$(SOURCES) KEM_scabbard512.c)
HEADERS512 = $(addprefix scabbard512/,$(HEADERS) KEM_scabbard512.h)
TESTSOURCES512 = $(addprefix scabbard512/,$(TESTSOURCES))
TESTHEADERS512 = $(addprefix scabbard512/,$(TESTHEADERS))
BOARDKEM512 = $(SOURCES) KEM_scabbard512.c $(ASM_MUL512)
BOARDFLAGS512 = -DSCABBARD_USE_ASM_MUL=$(if $(ASM_MUL512),1,0)

.PHONY: all speed genkat board board-test board-speed board-stack clean

# Host builds (no assembly multiplication)
all: speed genkat

speed: \
  scabbard128/test/test_speed128 \
  scabbard256/test/test_speed256 \
  scabbard512/test/test_speed512 \

genkat: \
  scabbard128/genKAT128 \
  scabbard256/genKAT256 \
  scabbard512/genKAT512 \

# Cortex-M4 builds
board: board-test board-speed board-stack

board-test: \
  scabbard128/board_test128.bin \
  scabbard256/board_test256.bin \
  scabbard512/board_test512.bin \

board-speed: \
  scabbard128/board_speed128.bin \
  scabbard256/board_speed256.bin \
  scabbard512/board_speed512.bin \

board-stack: \
  scabbard128/board_stack128.bin \
  scabbard256/board_stack256.bin \
  scabbard512/board_stack512.bin \


scabbard128/test/test_speed128: $(SOURCES128) $(HEADERS128) $(COMMONSOURCES) $(COMMONHEADERS) $(TESTSOURCES128) $(TESTHEADERS128) scabbard128/test/test_speed.c
	$(CC) $(CFLAGS) -Iscabbard128 $(SOURCES128) $(COMMONSOURCES) $(TESTSOURCES128) scabbard128/test/test_speed.c -o $@ $(LDFLAGS)

scabbard256/test/test_speed256: $(SOURCES256) $(HEADERS256) $(COMMONSOURCES) $(COMMONHEADERS) $(TESTSOURCES256) $(TESTHEADERS256) scabbard256/test/test_speed.c
	$(CC) $(CFLAGS) -Iscabbard256 $(SOURCES256) $(COMMONSOURCES) $(TESTSOURCES256) scabbard256/test/test_speed.c -o $@ $(LDFLAGS)

scabbard512/test/test_speed512: $(SOURCES512) $(HEADERS512) $(COMMONSOURCES) $(COMMONHEADERS) $(TESTSOURCES512) $(TESTHEADERS512) scabbard512/test/test_speed.c
	$(CC) $(CFLAGS) -Iscabbard512 $(SOURCES512) $(COMMONSOURCES) $(TESTSOURCES512) scabbard512/test/test_speed.c -o $@ $(LDFLAGS)

scabbard128/genKAT128: $(SOURCES128) $(HEADERS128) $(COMMONSOURCES) $(COMMONHEADERS) scabbard128/KAT_KEM.c
	$(CC) $(CFLAGS) -Iscabbard128 $(SOURCES128) $(COMMONSOURCES) scabbard128/KAT_KEM.c -o $@ $(LDFLAGS)

scabbard256/genKAT256: $(SOURCES256) $(HEADERS256) $(COMMONSOURCES) $(COMMONHEADERS) scabbard256/KAT_KEM.c
	$(CC) $(CFLAGS) -Iscabbard256 $(SOURCES256) $(COMMONSOURCES) scabbard256/KAT_KEM.c -o $@ $(LDFLAGS)

scabbard512/genKAT512: $(SOURCES512) $(HEADERS512) $(COMMONSOURCES) $(COMMONHEADERS) scabbard512/KAT_KEM.c
	$(CC) $(CFLAGS) -Iscabbard512 $(SOURCES512) $(COMMONSOURCES) scabbard512/KAT_KEM.c -o $@ $(LDFLAGS)

# The board builds run inside each parameter-set directory, so that the
# -fstack-usage .su files of different parameter sets do not overwrite each other.
scabbard128/board_%128.elf: $(SOURCES128) $(HEADERS128) $(addprefix scabbard128/,$(ASM_MUL128)) scabbard128/board_%.c $(BOARDDEPS)
	cd scabbard128 && $(ARMCC) $(BOARD_CFLAGS) $(BOARDFLAGS128) $(BOARDKEM128) board_$*.c $(BOARDSOURCES) -o $(notdir $@) $(BOARD_LDFLAGS)
	$(SIZE) $@

scabbard256/board_%256.elf: $(SOURCES256) $(HEADERS256) $(addprefix scabbard256/,$(ASM_MUL256)) scabbard256/board_%.c $(BOARDDEPS)
	cd scabbard256 && $(ARMCC) $(BOARD_CFLAGS) $(BOARDFLAGS256) $(BOARDKEM256) board_$*.c $(BOARDSOURCES) -o $(notdir $@) $(BOARD_LDFLAGS)
	$(SIZE) $@

scabbard512/board_%512.elf: $(SOURCES512) $(HEADERS512) $(addprefix scabbard512/,$(ASM_MUL512)) scabbard512/board_%.c $(BOARDDEPS)
	cd scabbard512 && $(ARMCC) $(BOARD_CFLAGS) $(BOARDFLAGS512) $(BOARDKEM512) board_$*.c $(BOARDSOURCES) -o $(notdir $@) $(BOARD_LDFLAGS)
	$(SIZE) $@

%.bin: %.elf
	$(OBJCOPY) -Obinary $< $@

.PRECIOUS: scabbard128/board_%128.elf scabbard256/board_%256.elf scabbard512/board_%512.elf

$(OPENCM3FILE):
	mkdir -p .pyshim
	ln -sf /usr/bin/python3 .pyshim/python
	PATH="$(CURDIR)/.pyshim:$$PATH" $(MAKE) -C $(OPENCM3DIR)

clean:
	-$(RM) -f *.gcno *.gcda *.lcov *.o *.so
	-$(RM) -f scabbard128/test/test_speed128
	-$(RM) -f scabbard256/test/test_speed256
	-$(RM) -f scabbard512/test/test_speed512
	-$(RM) -f scabbard128/genKAT128
	-$(RM) -f scabbard256/genKAT256
	-$(RM) -f scabbard512/genKAT512
	-$(RM) -f scabbard128/*.elf scabbard128/*.bin scabbard128/*.su
	-$(RM) -f scabbard256/*.elf scabbard256/*.bin scabbard256/*.su
	-$(RM) -f scabbard512/*.elf scabbard512/*.bin scabbard512/*.su
	-$(RM) -rf output/ .pyshim/
