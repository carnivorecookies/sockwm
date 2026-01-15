include $(GNUSTEP_MAKEFILES)/common.make

CC = clang
GS_WITH_ARC = 1

TOOL_NAME = prog

prog_OBJC_FILES  = main.m
prog_OBJC_FILES := $(addprefix src/,$(prog_OBJC_FILES))

include $(GNUSTEP_MAKEFILES)/tool.make
