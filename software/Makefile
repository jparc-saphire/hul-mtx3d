#!/usr/bin/make
# Control programs for the HUL MTX3D-E03E42 firmware.
#
# Needs hul-common-lib (https://github.com/spadi-alliance/hul-common-lib) installed;
# point HUL_COMMON_LIB at its install prefix (the directory holding include/ and lib64/).
#   make HUL_COMMON_LIB=/path/to/hul-common-lib/install

HUL_COMMON_LIB	?= /usr/local
hul_include	:= $(HUL_COMMON_LIB)/include
hul_libdir	:= $(firstword $(wildcard $(HUL_COMMON_LIB)/lib64 $(HUL_COMMON_LIB)/lib))

src_dir		:= src
include_dir	:= include
bin_dir		:= bin
build_dir	:= build

CXX		?= g++
CXXFLAGS	+= -Wall -g -O2 -MMD -std=c++17
CXXFLAGS	+= -I$(src_dir) -I$(include_dir) -I$(hul_include)
LDFLAGS		+= -L$(hul_libdir) -Wl,-rpath,$(hul_libdir)
LDLIBS		+= -lHulCore

mains		:= $(wildcard $(src_dir)/*_main.cc)
cores		:= $(filter-out $(mains),$(wildcard $(src_dir)/*.cc))
core_objs	:= $(cores:$(src_dir)/%.cc=$(build_dir)/%.o)
targets		:= $(mains:$(src_dir)/%_main.cc=$(bin_dir)/%)

.PHONY: all clean check-lib
.PRECIOUS: $(build_dir)/%.o

all: check-lib $(targets)

check-lib:
	@test -f $(hul_include)/FPGAModule.hh || \
	  { echo "hul-common-lib not found under HUL_COMMON_LIB=$(HUL_COMMON_LIB)"; exit 1; }

$(bin_dir)/%: $(build_dir)/%_main.o $(core_objs)
	@mkdir -p $(bin_dir)
	$(CXX) -o $@ $^ $(LDFLAGS) $(LDLIBS)

$(build_dir)/%.o: $(src_dir)/%.cc
	@mkdir -p $(build_dir)
	$(CXX) $(CXXFLAGS) -c -o $@ $<

clean:
	$(RM) -r $(bin_dir) $(build_dir)

-include $(wildcard $(build_dir)/*.d)
