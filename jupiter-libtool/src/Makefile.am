SUBDIRS = modules/hithere modules/goodbye

bin_PROGRAMS = jupiter
jupiter_SOURCES  = main.c module.h
jupiter_CPPFLAGS = -I$(top_srcdir)/include
jupiter_LDADD    = ../libjup/libjupiter.la

check_SCRIPTS = greptest.sh
TESTS = $(check_SCRIPTS)

greptest.sh:
	echo './jupiter | grep "Hello from .*jupiter!"' > greptest.sh
	chmod 750 greptest.sh

CLEANFILES = greptest.sh

