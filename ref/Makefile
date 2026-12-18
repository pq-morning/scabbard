CC ?= /usr/bin/cc
CFLAGS += -std=c99 -Wall -Wextra -Wpedantic -O2
RM = /bin/rm

# Debug build with sanitizers: make DEBUG=1
ifeq ($(DEBUG),1)
  SANITIZE = -fsanitize=address -fsanitize=undefined -fsanitize=leak -g3 -O0
  ifneq (,$(findstring clang,$(shell $(CC) --version)))
    SANITIZE += -fsanitize=unsigned-integer-overflow
  endif
  CFLAGS += -Wuninitialized $(SANITIZE)
  LDFLAGS += $(SANITIZE)
endif

SOURCES = auxfunc.c cbd.c drng.c indcpa.c poly.c polyvec.c packing.c verify.c minal.c
HEADERS = api.h auxfunc.h cbd.h drng.h indcpa.h poly.h polyvec.h packing.h verify.h minal.h params.h
TESTSOURCES = test/cpucycles.c test/speed_print.c
TESTHEADERS = test/cpucycles.h test/speed_print.h

SOURCES128 = $(addprefix scabbard128/,$(SOURCES) KEM_scabbard128.c)
HEADERS128 = $(addprefix scabbard128/,$(HEADERS) KEM_scabbard128.h)
TESTSOURCES128 = $(addprefix scabbard128/,$(TESTSOURCES))
TESTHEADERS128 = $(addprefix scabbard128/,$(TESTHEADERS))

SOURCES256 = $(addprefix scabbard256/,$(SOURCES) KEM_scabbard256.c)
HEADERS256 = $(addprefix scabbard256/,$(HEADERS) KEM_scabbard256.h)
TESTSOURCES256 = $(addprefix scabbard256/,$(TESTSOURCES))
TESTHEADERS256 = $(addprefix scabbard256/,$(TESTHEADERS))

SOURCES512 = $(addprefix scabbard512/,$(SOURCES) KEM_scabbard512.c)
HEADERS512 = $(addprefix scabbard512/,$(HEADERS) KEM_scabbard512.h)
TESTSOURCES512 = $(addprefix scabbard512/,$(TESTSOURCES))
TESTHEADERS512 = $(addprefix scabbard512/,$(TESTHEADERS))
.PHONY: all speed genkat clean

all: speed genkat

speed: \
  scabbard128/test/test_speed128 \
  scabbard256/test/test_speed256 \
  scabbard512/test/test_speed512 \

genkat: \
  scabbard128/genKAT128 \
  scabbard256/genKAT256 \
  scabbard512/genKAT512 \


scabbard128/test/test_speed128: $(SOURCES128) $(HEADERS128) $(TESTSOURCES128) $(TESTHEADERS128) scabbard128/test/test_speed.c
	$(CC) $(CFLAGS) $(SOURCES128) $(TESTSOURCES128) scabbard128/test/test_speed.c -o $@ $(LDFLAGS)

scabbard256/test/test_speed256: $(SOURCES256) $(HEADERS256) $(TESTSOURCES256) $(TESTHEADERS256) scabbard256/test/test_speed.c
	$(CC) $(CFLAGS) $(SOURCES256) $(TESTSOURCES256) scabbard256/test/test_speed.c -o $@ $(LDFLAGS)

scabbard512/test/test_speed512: $(SOURCES512) $(HEADERS512) $(TESTSOURCES512) $(TESTHEADERS512) scabbard512/test/test_speed.c
	$(CC) $(CFLAGS) $(SOURCES512) $(TESTSOURCES512) scabbard512/test/test_speed.c -o $@ $(LDFLAGS)

scabbard128/genKAT128: $(SOURCES128) $(HEADERS128) scabbard128/KAT_KEM.c
	$(CC) $(CFLAGS) $(SOURCES128) scabbard128/KAT_KEM.c -o $@ $(LDFLAGS)

scabbard256/genKAT256: $(SOURCES256) $(HEADERS256) scabbard256/KAT_KEM.c
	$(CC) $(CFLAGS) $(SOURCES256) scabbard256/KAT_KEM.c -o $@ $(LDFLAGS)

scabbard512/genKAT512: $(SOURCES512) $(HEADERS512) scabbard512/KAT_KEM.c
	$(CC) $(CFLAGS) $(SOURCES512) scabbard512/KAT_KEM.c -o $@ $(LDFLAGS)

clean:
	-$(RM) -f *.gcno *.gcda *.lcov *.o *.so
	-$(RM) -f scabbard128/test/test_speed128
	-$(RM) -f scabbard256/test/test_speed256
	-$(RM) -f scabbard512/test/test_speed512
	-$(RM) -f scabbard128/genKAT128
	-$(RM) -f scabbard256/genKAT256
	-$(RM) -f scabbard512/genKAT512
	-$(RM) -rf output/
