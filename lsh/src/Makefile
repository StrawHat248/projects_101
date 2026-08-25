CC = gcc
CFLAGS = -Wall -Wextra

# Check if DEBUG=1 was passed in the command line
ifeq ($(DEBUG), 1)
    CFLAGS += -g -O0 -DDEBUG
    BUILD_MODE = DEBUG
else
    CFLAGS += -O2 -DNDEBUG
    BUILD_MODE = RELEASE
endif

TARGET = lsh
SRCS = main.c
OBJS = $(SRCS:.c=.o)

all: info $(TARGET)

info:
	@echo "Building in $(BUILD_MODE) mode with CFLAGS='$(CFLAGS)'"

$(TARGET): $(OBJS)
	$(CC) $(CFLAGS) -o $@ $^

%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

clean:
	rm -f $(OBJS) $(TARGET)

.PHONY: all info clean
