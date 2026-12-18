CC ?= /usr/bin/cc
CFLAGS += -std=c99 -Wall -Wextra -Wpedantic -D__AVX2 -mavx2 -O3 -march=x86-64 \
  -mtune=native -fomit-frame-pointer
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

SOURCES = auxfunc.c cbd.c drng.c indcpa.c poly.c polyvec.c packing.c verify.c minal.c round.S
HEADERS = api.h auxfunc.h cbd.h drng.h indcpa.h poly.h polyvec.h packing.h verify.h minal.h params.h

SOURCES128 = $(addprefix scabbard128/,$(SOURCES) KEM_scabbard128.c)
HEADERS128 = $(addprefix scabbard128/,$(HEADERS) KEM_scabbard128.h)

SOURCES256 = $(addprefix scabbard256/,$(SOURCES) KEM_scabbard256.c)
HEADERS256 = $(addprefix scabbard256/,$(HEADERS) KEM_scabbard256.h)

SOURCES512 = $(addprefix scabbard512/,$(SOURCES) KEM_scabbard512.c)
HEADERS512 = $(addprefix scabbard512/,$(HEADERS) KEM_scabbard512.h)

.PHONY: all speed genkat clean

all: speed genkat

# test_avx.c includes cpucycles.c directly
speed: \
  scabbard128/test_avx128 \
  scabbard256/test_avx256 \
  scabbard512/test_avx512 \

genkat: \
  scabbard128/genKAT128 \
  scabbard256/genKAT256 \
  scabbard512/genKAT512 \


scabbard128/test_avx128: $(SOURCES128) $(HEADERS128) scabbard128/cpucycles.c scabbard128/cpucycles.h scabbard128/test_avx.c
	$(CC) $(CFLAGS) $(SOURCES128) scabbard128/test_avx.c -o $@ $(LDFLAGS)

scabbard256/test_avx256: $(SOURCES256) $(HEADERS256) scabbard256/cpucycles.c scabbard256/cpucycles.h scabbard256/test_avx.c
	$(CC) $(CFLAGS) $(SOURCES256) scabbard256/test_avx.c -o $@ $(LDFLAGS)

scabbard512/test_avx512: $(SOURCES512) $(HEADERS512) scabbard512/cpucycles.c scabbard512/cpucycles.h scabbard512/test_avx.c
	$(CC) $(CFLAGS) $(SOURCES512) scabbard512/test_avx.c -o $@ $(LDFLAGS)

scabbard128/genKAT128: $(SOURCES128) $(HEADERS128) scabbard128/KAT_KEM.c
	$(CC) $(CFLAGS) $(SOURCES128) scabbard128/KAT_KEM.c -o $@ $(LDFLAGS)

scabbard256/genKAT256: $(SOURCES256) $(HEADERS256) scabbard256/KAT_KEM.c
	$(CC) $(CFLAGS) $(SOURCES256) scabbard256/KAT_KEM.c -o $@ $(LDFLAGS)

scabbard512/genKAT512: $(SOURCES512) $(HEADERS512) scabbard512/KAT_KEM.c
	$(CC) $(CFLAGS) $(SOURCES512) scabbard512/KAT_KEM.c -o $@ $(LDFLAGS)

clean:
	-$(RM) -f *.gcno *.gcda *.lcov *.o *.so
	-$(RM) -f scabbard128/test_avx128
	-$(RM) -f scabbard256/test_avx256
	-$(RM) -f scabbard512/test_avx512
	-$(RM) -f scabbard128/genKAT128
	-$(RM) -f scabbard256/genKAT256
	-$(RM) -f scabbard512/genKAT512
	-$(RM) -rf output/
