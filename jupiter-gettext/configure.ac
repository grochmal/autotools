#                                               -*- Autoconf -*-
# Process this file with autoconf to produce a configure script.

AC_PREREQ([2.63])
AC_INIT([jupiter], [0.1], [jupiter-bugs@orion.org])
AC_COPYRIGHT
# subdirs is not needed, LT_CONFIG_LTDL_DIR already adds it
# AC_CONFIG_SUBDIRS([libltdl jupiter])
# AC_CONFIG_AUX_DIR([build-aux])
AC_CONFIG_HEADERS([config.h confguard.h])
AC_CONFIG_SRCDIR([src/main.c])
AC_CONFIG_AUX_DIR([libltdl/config])
AC_CONFIG_MACRO_DIR([m4])

# gettex won't work properly without it
AC_USE_SYSTEM_EXTENSIONS

# --build   is the machine the build is happening
# --host    is the machine on which the code will run
# --target  is only used when compiling a compiler or a debugger,
#           it is the machine code the compiled compiler will produce
#           or the machine code the compiler debugger will understand.
AC_CANONICAL_BUILD
AC_CANONICAL_HOST
# AC_CANONICAL_TARGET

# Checks for programs.
AC_PROG_CC
AM_PROG_CC_C_O
AM_PROG_AR
AC_PROG_CPP
# AC_PROG_RANLIB
AC_PROG_INSTALL

LT_PREREQ([2.2])
LT_INIT([dlopen])
LT_CONFIG_LTDL_DIR([libltdl])

# LTDL_INIT defines several AUTOMAKE vairables:
# AM_CPPFLAGS         = $(LTDLINCL)   # does not work with automake 1.11
# myprog_LDFLAGS      = -export-dynamic
# myprog_CPPFLAGS     = $(LTDLINCL)
# myprog_LDADD        = $(LIBLTDL) -dlopen self -dlopen foo1.la
# myprog_DEPENDENCIES = $(LTDLDEPS) foo1.la
LTDL_INIT([subproject installable])
# The -Wall is for automake not for the compiler
AM_INIT_AUTOMAKE([-Wall gnu])
AM_SILENT_RULES([no])
AM_MAINTAINER_MODE

AM_GNU_GETTEXT([external])
# always use 'external', the embedded version is configured like an ass
# AM_GNU_GETTEXT
AM_GNU_GETTEXT_VERSION([0.17])

# Here we start the actual configuration process

# Check for command-line options
AC_ARG_ENABLE([async-exec],
              [AS_HELP_STRING([--disable-async-exec],
                [disable async execution feature @<:@default: no@:>@])],
              [async_exec=${enableval}],
              [async_exec=yes])

# Checks for libraries.
have_pthread=no
if test xyes = "x${async_exec}"; then
  AX_PTHREAD([AC_DEFINE([HAVE_PTHREAD], [1],
                        [Define to 1 if you have pthread headers and libs])
              have_pthread=yes
              LIBS="$PTHREAD_LIBS $LIBS"
              CFLAGS="$CFLAGS $PTHREAD_CFLAGS"
              CC="$PTHREAD_CC"])

  if test xno = "x${have_pthread}"; then
    AC_WARN([
    ---------------------------------------
    Unable to find pthreads on this system.
    Building a single threaded version.
    ---------------------------------------])
    async_exec=no
  fi
fi

if test xyes = "x${async_exec}"; then
  AC_DEFINE([ASYNC_EXEC], 1, [async execution enabled])
fi

# Checks for header files.
AC_CHECK_HEADERS([stdlib.h])
AC_CHECK_HEADERS([locale.h], [have_locale=yes], [have_locale=no])
if test xno = "x${have_locale}"; then
  AC_WARN([
  --------------------------
  Could not find <locale.h>,
  disabling i18n support.
  --------------------------])
  USE_NLS=no
fi

# Checks for typedefs, structures, and compiler characteristics.
AC_TYPE_UINT32_T

# Checks for library functions.
# if we do not find the ltdl.h header we build our own libltdl
# AC_SEARCH_LIBS([lt_dlopen], [ltdl])

AM_CONDITIONAL([USE_EMBEDDED_LTDL], [test xyes = "x${with_included_ltdl}"])

AC_CONFIG_FILES([Makefile
                 common/Makefile
                 include/Makefile
                 libjup/Makefile
                 src/modules/hithere/Makefile
                 src/modules/goodbye/Makefile
                 po/Makefile.in
                 src/Makefile])
AC_OUTPUT

echo \
"-----------------------------------------------------------

${PACKAGE_NAME} Version ${PACKAGE_VERSION}

Prefix: '${prefix}'
Compiler: '${CC} ${CFLAGS} ${CPPFLAGS}'
Libraries linked: '${LIBS} ${LIBLTDL} ${LTLIBINTL}'

Package features:
  Async execution: ${async_exec}
  I18n: ${USE_NLS}

Libraries used:
  pthread: ${have_pthread}
  included ltdl: ${with_included_ltdl}

Now type make @<:@target@:>@
  where the optional <target> is:
    all      - build all binaries
    install  - install everything

------------------------------------------------------------"

