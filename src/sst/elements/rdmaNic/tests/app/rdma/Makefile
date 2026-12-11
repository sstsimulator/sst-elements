# NOTE: The riscv64 binaries built here are checked into the repo and used
# directly by testsuite_default_rdmaNic.py, which does NOT rebuild them.
# The gold files in $(ARCH)/ (msg.out.gold in particular, which contains
# instruction and cycle statistics) match those exact binaries. If you rebuild
# them (new compiler, changed sources, etc.), you must regenerate the gold files
# from a fresh test run and commit the binaries and gold files together.
# The current binaries were built with riscv64-linux-musl-gcc (GCC) 11.2.1.
#
# -no-pie is required: toolchains configured with --enable-default-pie produce
# static-PIE executables linked at address 0, which the Vanadis loader cannot map.

# to amekf MIPS
# make ARCH=mipsel ADDR_TYPE=uint32_t PRIxBITS=PRIx32 PRIuBITS=PRIu32

ARCH ?= riscv64
ADDR_TYPE ?= uint64_t
PRIxBITS ?= PRIx64
PRIuBITS ?= PRIu64

AR=$(ARCH)-linux-musl-ar
CC=$(ARCH)-linux-musl-gcc

CFLAGS=-Iinclude -I../../.. -Wattributes -Wall -DADDR_TYPE=$(ADDR_TYPE)  -DPRIxBITS=$(PRIxBITS) -DPRIuBITS=$(PRIuBITS)
LIBS=-lrdma -L$(ARCH)

OBJS=$(ARCH)/base.o $(ARCH)/rdma.o

all: librdma.a write msg incast incast-v2 barrier
librdma.a: ${OBJS}
	$(AR) rcs $(ARCH)/librdma.a $^

$(ARCH)/rdma.o: src/rdma.c include/rdma.h ../../../rdmaNicHostInterface.h
	$(CC) $(CFLAGS) -c $< -o $@

$(ARCH)/base.o: src/base.c include/base.h ../../../rdmaNicHostInterface.h
	$(CC) $(CFLAGS) -c $< -o $@

msg: msg.c $(ARCH)/librdma.a
	$(CC) $(CFLAGS) -static -no-pie -o $(ARCH)/$@ $< $(LIBS)

write: write.c $(ARCH)/librdma.a
	$(CC) $(CFLAGS) -static -no-pie -o $(ARCH)/$@ $< $(LIBS)

incast: incast.c $(ARCH)/librdma.a
	$(CC) $(CFLAGS) -static -no-pie -o $(ARCH)/$@ $< $(LIBS)

incast-v2: incast-v2.c $(ARCH)/librdma.a
	$(CC) $(CFLAGS) -static -no-pie -o $(ARCH)/$@ $< $(LIBS)

barrier: barrier.c $(ARCH)/librdma.a
	$(CC) $(CFLAGS) -static -no-pie -o $(ARCH)/$@ $< $(LIBS)

clean:
	rm -f $(ARCH)/librdma.a ${OBJS} $(ARCH)/msg $(ARCH)/write $(ARCH)/incast $(ARCH)/incast-v2 $(ARCH)/barrier

