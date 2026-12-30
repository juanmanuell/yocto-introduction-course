# Cross-compiled executable + shared library for AArch64 Linux.
#
# Select the toolchain with CROSS_COMPILE, e.g.:
#   export CROSS_COMPILE=aarch64-linux-      # Bootlin toolchain
#   export CROSS_COMPILE=aarch64-linux-gnu-  # Ubuntu/Debian gcc-aarch64-linux-gnu
# The prefix is taken from the environment (or the make command line).
# If it is not set, the host compiler is used.

CROSS_COMPILE ?=
CC := $(CROSS_COMPILE)gcc

CFLAGS  ?= -O2 -Wall -Wextra
LDFLAGS ?=

LIB_NAME := message
LIB      := lib$(LIB_NAME).so
APP      := hello

# Runtime search path: look for the library next to the executable.
# '$$ORIGIN' reaches the linker as the literal string $ORIGIN.
RPATH := -Wl,-rpath,'$$ORIGIN'

LIB_OBJ := message.o
APP_OBJ := main.o
DEPS    := $(LIB_OBJ:.o=.d) $(APP_OBJ:.o=.d)

.PHONY: all clean

all: $(APP) $(LIB)

# Library object: position-independent code (-fPIC) is required so the code
# can be loaded at any address. -MMD -MP track header dependencies.
$(LIB_OBJ): message.c message.h
	$(CC) $(CFLAGS) -fPIC -MMD -MP -c $< -o $@

# Shared library.
$(LIB): $(LIB_OBJ)
	$(CC) $(LDFLAGS) -shared -Wl,-soname,$(LIB) -o $@ $^

# Application object.
$(APP_OBJ): main.c message.h
	$(CC) $(CFLAGS) -MMD -MP -c $< -o $@

# Application: linked against the library by name (-lmessage), searching
# the current directory at link time (-L.).
$(APP): $(APP_OBJ) $(LIB)
	$(CC) $(LDFLAGS) -o $@ $(APP_OBJ) -L. -l$(LIB_NAME) $(RPATH)

clean:
	rm -f $(APP) $(LIB) $(LIB_OBJ) $(APP_OBJ) $(DEPS)

-include $(DEPS)
