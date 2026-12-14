CROSS_COMPILE ?= aarch64-linux-gnu-
CC := $(CROSS_COMPILE)gcc

CFLAGS := -Wall -Wextra -O2
LDFLAGS := -Wl,-rpath,'$$ORIGIN'

.PHONY: all clean

all: libmessage.so hello

libmessage.so: message.o
	$(CC) -shared -Wl,-soname,$@ $< -o $@

message.o: message.c message.h
	$(CC) $(CFLAGS) -fPIC -c $< -o $@

main.o: main.c message.h
	$(CC) $(CFLAGS) -c $< -o $@

hello: main.o libmessage.so
	$(CC) $< -L. -lmessage $(LDFLAGS) -o $@

clean:
	rm -f hello libmessage.so main.o message.o
