# --------------------------------------------------------------------------
#
#              //===//   //=====   //===//   //       //   //===//
#             //    //  //        //    //  //       //   //    //
#            //===//   //=====   //===//   //       //   //===<<
#           //   \\         //  //        //       //   //    //
#          //     \\  =====//  //        //=====  //   //===//   Version III
#
# ------------- An Efficient RSerPool Prototype Implementation -------------
#
# Copyright (C) 2002-2026 by Thomas Dreibholz
#
# This program is free software: you can redistribute it and/or modify
# it under the terms of the GNU General Public License as published by
# the Free Software Foundation, either version 3 of the License, or
# (at your option) any later version.
#
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
# GNU General Public License for more details.
#
# You should have received a copy of the GNU General Public License
# along with this program.  If not, see <http://www.gnu.org/licenses/>.
#
# Contact: thomas.dreibholz@gmail.com

CMAKE_MINIMUM_REQUIRED(VERSION 3.10)

SET(BUILD_MAJOR "3")
SET(BUILD_MINOR "5")
SET(BUILD_PATCH "11~rc0")
SET(BUILD_VERSION ${BUILD_MAJOR}.${BUILD_MINOR}.${BUILD_PATCH})
STRING(REGEX MATCH "^[0-9]+(\\.[0-9]+)?(\\.[0-9]+)?(\\.[0-9]+)?" CMAKE_COMPAT_VERSION "${BUILD_MAJOR}.${BUILD_MINOR}.${BUILD_PATCH}")
PROJECT(rsplib
        VERSION      "${CMAKE_COMPAT_VERSION}"
        LANGUAGES    C CXX
        HOMEPAGE_URL "https://www.nntb.no/~dreibh/rserpool")
SET(PROJECT_SOURCE_URL     "https://github.com/dreibh/rsplib")
SET(PROJECT_BUGTRACKER_URL "https://github.com/dreibh/rsplib/issues")
SET(PROJECT_COPYRIGHT      "Copyright (C) 2009-2026 by Thomas Dreibholz")



#############################################################################
#### CMAKE INCLUDES                                                      ####
#############################################################################

INCLUDE(CheckCCompilerFlag)
INCLUDE(CheckCSourceCompiles)
INCLUDE(CheckCSourceRuns)
INCLUDE(CheckFunctionExists)
INCLUDE(CheckCXXSourceCompiles)
INCLUDE(CheckIncludeFile)
INCLUDE(CheckStructHasMember)
INCLUDE(CheckSymbolExists)
INCLUDE(CheckTypeSize)
INCLUDE(FindPackageHandleStandardArgs)
INCLUDE(GNUInstallDirs)


#############################################################################
#### TESTING                                                             ####
#############################################################################

INCLUDE(CTest)


#############################################################################
#### PACKAGING                                                           ####
#############################################################################

SET(CPACK_SOURCE_GENERATOR "TXZ")
SET(CPACK_SOURCE_PACKAGE_FILE_NAME
    "${CMAKE_PROJECT_NAME}-${BUILD_MAJOR}.${BUILD_MINOR}.${BUILD_PATCH}")
SET(CPACK_SOURCE_IGNORE_FILES "\\\\.git;\\\\.swp$;~$;\\\\.\\\\#;/\\\\#")
LIST(APPEND CPACK_SOURCE_IGNORE_FILES "^${PROJECT_SOURCE_DIR}/${CMAKE_PROJECT_NAME}[_-]")
LIST(APPEND CPACK_SOURCE_IGNORE_FILES "\\\\.make$|\\\\.log$")
LIST(APPEND CPACK_SOURCE_IGNORE_FILES "/CMakeCache\\\\.txt$")
LIST(APPEND CPACK_SOURCE_IGNORE_FILES "/(CMakeFiles|CMakeScripts|_CPack_Packages)/")
LIST(APPEND CPACK_SOURCE_IGNORE_FILES "/LC_MESSAGES/|\\\\.pot$|\\\\.merged\\\\.po$|\\\\.g?mo$")
LIST(APPEND CPACK_SOURCE_IGNORE_FILES "/package-version\\\\.h$")
LIST(APPEND CPACK_SOURCE_IGNORE_FILES "/packaging\\\\.conf$")
LIST(APPEND CPACK_SOURCE_IGNORE_FILES "^${PROJECT_SOURCE_DIR}/(po.*/|src.*/|)Makefile$")
LIST(APPEND CPACK_SOURCE_IGNORE_FILES "/(cmake_install|CTestTestfile)\\\\.cmake$")
LIST(APPEND CPACK_SOURCE_IGNORE_FILES "^${PROJECT_SOURCE_DIR}/[^/]*\\\\.cmake$")
LIST(APPEND CPACK_SOURCE_IGNORE_FILES "^${PROJECT_SOURCE_DIR}/DartConfiguration\\\\.tcl$")
LIST(APPEND CPACK_SOURCE_IGNORE_FILES "^${PROJECT_SOURCE_DIR}/Testing/")
INCLUDE(CPack)

ADD_CUSTOM_TARGET(dist COMMAND ${CMAKE_MAKE_PROGRAM} clean package_source)


#############################################################################
#### UNINSTALL                                                           ####
#############################################################################

IF(NOT TARGET uninstall)
   CONFIGURE_FILE(
      "${CMAKE_CURRENT_SOURCE_DIR}/cmake/cmake-uninstall.cmake.in"
      "${CMAKE_CURRENT_BINARY_DIR}/cmake-uninstall.cmake"
      @ONLY)

   ADD_CUSTOM_TARGET(uninstall
      COMMAND ${CMAKE_COMMAND} -P ${CMAKE_CURRENT_BINARY_DIR}/cmake-uninstall.cmake)
ENDIF()


#############################################################################
#### OS-DEPENDENT                                                        ####
#############################################################################

IF (CMAKE_SYSTEM_NAME MATCHES "Linux")
   MESSAGE(STATUS "${CMAKE_SYSTEM_NAME} supported")
ELSEIF (CMAKE_SYSTEM_NAME MATCHES "FreeBSD")
   MESSAGE(STATUS "${CMAKE_SYSTEM_NAME} supported")
ELSEIF (CMAKE_SYSTEM_NAME MATCHES "NetBSD")
   MESSAGE(STATUS "${CMAKE_SYSTEM_NAME} supported")
   IF(NOT DEFINED CMAKE_INSTALL_RPATH_USE_LINK_PATH)
      SET(CMAKE_INSTALL_RPATH_USE_LINK_PATH ON)
   ENDIF()
   SET(CMAKE_INSTALL_RPATH "${CMAKE_INSTALL_FULL_LIBDIR}")
# ELSEIF (CMAKE_SYSTEM_NAME MATCHES "OpenBSD")
   # OpenBSD does not support SCTP!
ELSEIF (CMAKE_SYSTEM_NAME MATCHES "SunOS")
   MESSAGE(STATUS "${CMAKE_SYSTEM_NAME} supported")
   ADD_DEFINITIONS(-DSOLARIS)
   SET(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -D_XOPEN_SOURCE=600 -D__EXTENSIONS__")
   SET(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -D__EXTENSIONS__")
# ELSEIF (CMAKE_SYSTEM_NAME MATCHES "GNU")
   # GNU Hurd does not support SCTP!
# ELSEIF (CMAKE_SYSTEM_NAME MATCHES "Darwin")
   # Darwin does not support SCTP!
ELSE()
   MESSAGE(FATAL_ERROR "${CMAKE_SYSTEM_NAME} not supported (yet?)")
ENDIF()


#############################################################################
#### CHECK STRUCT MEMBERS                                                ####
#############################################################################

CHECK_STRUCT_HAS_MEMBER("struct sockaddr" "sa_len" "sys/types.h;sys/socket.h" HAVE_SA_LEN)
IF (HAVE_SA_LEN)
   MESSAGE(STATUS "HAVE_SA_LEN")
   ADD_DEFINITIONS(-DHAVE_SA_LEN)
ENDIF()

CHECK_STRUCT_HAS_MEMBER("struct sockaddr_in" "sin_len" "sys/types.h;netinet/in.h" HAVE_SIN_LEN)
IF (HAVE_SIN_LEN)
   MESSAGE(STATUS "HAVE_SIN_LEN")
   ADD_DEFINITIONS(-DHAVE_SIN_LEN)
ENDIF()

CHECK_STRUCT_HAS_MEMBER("struct sockaddr_in6" "sin6_len" "sys/types.h;netinet/in.h" HAVE_SIN6_LEN)
IF (HAVE_SIN6_LEN)
   MESSAGE(STATUS "HAVE_SIN6_LEN")
   ADD_DEFINITIONS(-DHAVE_SIN6_LEN)
ENDIF()

CHECK_STRUCT_HAS_MEMBER("struct sockaddr_storage" "ss_len" "sys/types.h;sys/socket.h" HAVE_SS_LEN)
IF (HAVE_SS_LEN)
   MESSAGE(STATUS "HAVE_SS_LEN")
   ADD_DEFINITIONS(-DHAVE_SS_LEN)
ENDIF()


#############################################################################
#### CHECK OPTIONS                                                       ####
#############################################################################

# Maximum logging level
SET(MAX_LOGLEVEL "9" CACHE STRING "Maximum logging level")
ADD_DEFINITIONS(-DMAX_LOGLEVEL=${MAX_LOGLEVEL})

# Registrar statistics
OPTION(ENABLE_REGISTRAR_STATISTICS "Enable Registrar statistics" ON)
IF (ENABLE_REGISTRAR_STATISTICS)
   ADD_DEFINITIONS(-DENABLE_REGISTRAR_STATISTICS)
ENDIF()

# Handlespace Management verification
OPTION(ENABLE_HSMGTVERIFY   "Enable handlespace management verification" OFF)
IF(ENABLE_HSMGTVERIFY)
   ADD_DEFINITIONS(-DVERIFY)
ENDIF()

# Registrar statistics
OPTION(ENABLE_CSP           "Enable CSP"                        ON)
IF (ENABLE_CSP)
   ADD_DEFINITIONS(-DENABLE_CSP)
ENDIF()

# Qt programs
OPTION(WITH_QT              "Include Qt programs"               ON)

# # KDE programs
OPTION(WITH_KDE             "Include KDE programs"              OFF)

# Kernel SCTP
OPTION(USE_KERNEL_SCTP      "Use Kernel SCTP"                   ON)

# Test programs
OPTION(WITH_TEST_PROGRAMS   "Build test programs"               OFF)

# Icons and logo files
OPTION(WITH_ICONS           "Build RSPLIB icons and logo files" ON)


# Handlespace management storage implementation
ADD_DEFINITIONS(-DINCLUDE_SIMPLEREDBLACKTREE -DUSE_SIMPLEREDBLACKTREE)


#############################################################################
#### REQUIREMENTS                                                        ####
#############################################################################

# ====== Valgrind ===========================================================
CHECK_INCLUDE_FILE("valgrind/memcheck.h" HAVE_VALGRIND_MEMCHECK_H)
IF(HAVE_VALGRIND_MEMCHECK_H)
   ADD_DEFINITIONS(-DHAVE_VALGRIND_MEMCHECK_H)
ENDIF()


# ====== Threads ============================================================
FIND_PACKAGE(Threads REQUIRED)


# ====== Qt =================================================================
IF (WITH_QT OR WITH_KDE)
   FIND_PROGRAM(QMAKE NAMES qmake6 qmake-qt6 qmake5 qmake-qt5 qmake PATHS /usr/lib/qt/*/bin)
   IF (QMAKE)
      EXECUTE_PROCESS(
         COMMAND "${QMAKE}" -query QT_INSTALL_LIBS
         OUTPUT_VARIABLE QT_INSTALL_LIBS
         OUTPUT_STRIP_TRAILING_WHITESPACE
      )
      LIST(APPEND CMAKE_PREFIX_PATH "${QT_INSTALL_LIBS}/cmake")
   ENDIF()

   SET(CMAKE_AUTOMOC ON)
   FIND_PACKAGE(Qt6 COMPONENTS Core Network Widgets Xml)
   IF (NOT Qt6_FOUND)
      # Try Qt5 instead:
      FIND_PACKAGE(Qt5 COMPONENTS Core Network Widgets Xml)
   ENDIF()
   IF ((NOT Qt6_FOUND) AND (NOT Qt5_FOUND))
      MESSAGE(FATAL_ERROR
              "Cannot find Qt! Try:\n"
              " * Ubuntu/Debian: sudo apt install -y qt6-base-dev\n"
              " * Fedora:        sudo dnf install -y qt6-qtbase-devel\n"
              " * OpenSUSE:      sudo zypper install -y qt6-base-devel\n"
              " * Alpine:        sudo apk add qt6-qtbase-dev\n"
              " * FreeBSD:       sudo pkg install -y qt6-base\n"
              " * NetBSD:        sudo pkgin -y install qt6-qtbase\n"
              " * OpenBSD:       sudo pkg_add qt6-qtbase\n"
              " * Solaris:       sudo pkg install library/qt6 print/cups\n"
              " * Apple:         brew install qt")
   ELSEIF (Qt6_FOUND)
      SET(QT_FOUND TRUE)
      SET(QT_VERSION_MAJOR ${Qt6_VERSION_MAJOR})
   ELSEIF (Qt5_FOUND)
      SET(QT_FOUND TRUE)
      SET(QT_VERSION_MAJOR ${Qt5_VERSION_MAJOR})
   ENDIF()
   MESSAGE("Using Qt version ${QT_VERSION_MAJOR}!")

   FIND_PROGRAM(LRELEASE
                NAMES lrelease-qt${QT_VERSION_MAJOR}
                      lrelease${QT_VERSION_MAJOR}
                      lrelease
                NAMES_PER_DIR
                HINTS ${QT_BIN_DIR}
                      /usr/pkg/qt${QT_VERSION_MAJOR}/bin
                      /usr/local/lib/qt${QT_VERSION_MAJOR}/bin
                      /usr/lib64/qt${QT_VERSION_MAJOR}/bin
                      /usr/lib/qt${QT_VERSION_MAJOR}/bin)
   IF (LRELEASE)
      MESSAGE("LRelease found: ${LRELEASE}!")
   ELSE()
      MESSAGE(FATAL_ERROR
              "Cannot find Qt Linguist's LRelease tool! Try:\n"
              " * Ubuntu/Debian: sudo apt install -y qt6-l10n-tools\n"
              " * Fedora:        sudo dnf install -y qt6-linguist\n"
              " * OpenSUSE:      sudo zypper install -y qt6-linguist-devel\n"
              " * Alpine:        sudo apk add qt6-qttools\n"
              " * FreeBSD:       sudo pkg install -y qt6-tools\n"
              " * NetBSD:        sudo pkgin -y install qt6-qttools\n"
              " * OpenBSD:       sudo pkg_add qt6-qttools\n"
              " * Solaris:       sudo pkg install library/qt6\n"
              " * Apple:         brew install qt")
   ENDIF()
ENDIF()


# # ====== KDE ================================================================
# IF (WITH_KDE)
#    # Needed:
#    # KDE5: libkf5coreaddons-dev libkf5xmlgui-dev
#    # KDE6: libkf6coreaddons-dev libkf6xmlgui-dev
#
#    FIND_PACKAGE(ECM "1.0.0" NO_MODULE REQUIRED)
#    SET(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH} ${ECM_MODULE_PATH} ${ECM_KDE_MODULE_DIR})
#
#    INCLUDE(KDEInstallDirs)
#    INCLUDE(KDECMakeSettings)
#    INCLUDE(KDECompilerSettings NO_POLICY_SCOPE)
#    INCLUDE(KDEFrameworkCompilerSettings NO_POLICY_SCOPE)
#
#    FIND_PACKAGE(KF${QT_VERSION_MAJOR} "${QT_VERSION_MAJOR}.0.0" REQUIRED COMPONENTS CoreAddons WidgetsAddons)
# ENDIF()


# ====== SCTP ===============================================================
IF (USE_KERNEL_SCTP)
   ADD_DEFINITIONS(-DHAVE_KERNEL_SCTP)

   # ------ Kernel SCTP -----------------------------------------------------
   CHECK_INCLUDE_FILE(netinet/sctp.h HAVE_NETINET_SCTP_H)
   IF (HAVE_NETINET_SCTP_H)
      SET(SCTP_INCLUDE "netinet/sctp.h")
      ADD_DEFINITIONS(-DHAVE_SCTP -DHAVE_NETINET_SCTP_H)
   ENDIF()

   # ------ Linux LK-SCTP / Solaris SCTP libraries --------------------------
   IF (CMAKE_SYSTEM_NAME MATCHES "Linux")
      MESSAGE(STATUS "${CMAKE_SYSTEM_NAME} supported")
      FIND_LIBRARY(SCTP_LIBRARY sctp)
      FIND_PATH(SCTP_INCLUDE_DIR NAMES netinet/sctp.h)
      IF (SCTP_LIBRARY AND SCTP_INCLUDE_DIR)
         SET(CMAKE_REQUIRED_LIBRARIES ${CMAKE_REQUIRED_LIBRARIES} ${SCTP_LIBRARY})
         MESSAGE(STATUS "LK-SCTP library found:")
         MESSAGE(STATUS " SCTP_LIBRARY:     ${SCTP_LIBRARY}")
         MESSAGE(STATUS " SCTP_INCLUDE_DIR: ${SCTP_INCLUDE_DIR}")
      ELSE()
         MESSAGE(FATAL_ERROR
               "Cannot find Linux Kernel SCTP library! Try:\n"
               " * Ubuntu/Debian: sudo apt install -y libsctp-dev\n"
               " * Fedora:        sudo dnf install -y lksctp-tools-devel\n"
               " * OpenSUSE:      sudo zypper install -y lksctp-tools-devel\n"
               " * Alpine:        sudo apk add lksctp-tools-dev\n")
      ENDIF()
   ELSEIF (CMAKE_SYSTEM_NAME MATCHES "SunOS")
      FIND_LIBRARY(SOLARIS_SCTP_LIBRARY   NAMES sctp)
      FIND_LIBRARY(SOLARIS_SOCKET_LIBRARY NAMES socket)
      FIND_LIBRARY(SOLARIS_NSL_LIBRARY    NAMES nsl)
      FIND_PATH(SCTP_INCLUDE_DIR NAMES netinet/sctp.h)
      IF (SOLARIS_SCTP_LIBRARY AND SOLARIS_SOCKET_LIBRARY AND SOLARIS_NSL_LIBRARY AND SCTP_INCLUDE_DIR)
         SET(SCTP_LIBRARY ${SOLARIS_SCTP_LIBRARY} ${SOLARIS_SOCKET_LIBRARY} ${SOLARIS_NSL_LIBRARY})
         SET(CMAKE_REQUIRED_LIBRARIES ${CMAKE_REQUIRED_LIBRARIES} ${SCTP_LIBRARY})
         MESSAGE(STATUS "Solaris SCTP library found:")
         MESSAGE(STATUS " SCTP_LIBRARY:     ${SCTP_LIBRARY}")
         MESSAGE(STATUS " SCTP_INCLUDE_DIR: ${SCTP_INCLUDE_DIR}")
      ELSE()
         MESSAGE(FATAL_ERROR "Cannot find Solaris Kernel SCTP/socket libraries!")
      ENDIF()
   ENDIF()

ELSE()
   # ====== SCTPLIB User-Space SCTP =========================================
   CHECK_INCLUDE_FILE(sctp.h HAVE_SCTPLIB_SCTP_H)
   FIND_LIBRARY(SCTPLIB_LIB sctplib)
   IF (NOT HAVE_SCTPLIB_SCTP_H OR NOT SCTPLIB_LIB)
      MESSAGE(FATAL_ERROR "sctplib not found - libsctplib installed?")
   ENDIF()
   MESSAGE(STATUS "sctplib found: ${SCTPLIB_LIB}")

   CHECK_INCLUDE_FILE(sctp.h HAVE_SCTPSOCKET_SCTP_H)
   FIND_LIBRARY(SCTPSOCKET_LIB sctpsocket)
   IF (NOT HAVE_SCTPSOCKET_SCTP_H OR NOT SCTPSOCKET_LIB)
      MESSAGE(FATAL_ERROR "sctpsocket not found - libsctpsocket installed?")
   ENDIF()
   MESSAGE(STATUS "sctpsocket found: ${SCTPSOCKET_LIB}")

   FIND_PACKAGE(PkgConfig)
   PKG_CHECK_MODULES(GLIB glib-2.0)
   IF (NOT ${GLIB_LIBS})
      MESSAGE(FATAL_ERROR "glib not found - glib-2.0 installed?")
   ENDIF()
   MESSAGE(STATUS "glib found: ${GLIB_LIBRARIES}")

   SET(SCTP_LIB ${SCTPSOCKET_LIB} ${SCTPLIB_LIB} ${GLIB_LIBRARIES})
   SET(CMAKE_REQUIRED_LIBRARIES ${CMAKE_REQUIRED_LIBRARIES} ${SCTPSOCKET_LIB} ${SCTPLIB_LIB} ${GLIB_LIBRARIES})
ENDIF()


# ====== Graphics tools for icons and logo ==================================
IF (WITH_ICONS)
   MESSAGE("Building with icons (WITH_ICONS=${WITH_ICONS})")

   # ------ Ghostscript -----------------------------------------------------
   FIND_PROGRAM(GS gs HINTS /bin /usr/bin /usr/local/bin /usr/pkg/bin)
   IF (GS)
      EXECUTE_PROCESS(COMMAND ${GS} -version
                      OUTPUT_VARIABLE GS_OUTPUT
                      ERROR_QUIET OUTPUT_STRIP_TRAILING_WHITESPACE)
      STRING(REGEX MATCH "([0-9]+\\.[0-9]+\\.[0-9]+|[0-9]+\\.[0-9]+)" GS_VERSION "${GS_OUTPUT}")
      MESSAGE(STATUS "Ghostscript found: ${GS} (version ${GS_VERSION})")
   ELSE()
      MESSAGE(FATAL_ERROR
              "Cannot find Ghostscript! Try:\n"
              " * Ubuntu/Debian: sudo apt install -y ghostscript\n"
              " * Fedora:        sudo dnf install -y ghostscript\n"
              " * OpenSUSE:      sudo zypper install -y ghostscript\n"
              " * Alpine:        sudo apk add ghostscript\n"
              " * FreeBSD:       sudo pkg install -y ghostscript10\n"
              " * NetBSD:        sudo pkgin -y install ghostscript\n"
              " * OpenBSD:       sudo pkg_add ghostscript\n"
              " * Solaris:       sudo pkg install ghostscript gnu-gs-fonts-std gnu-gs-fonts-other dejavu\n"
              " * Apple:         brew install ghostscript\n"
              "If desktop icons are not required, they can be disabled by setting WITH_ICONS=OFF (add -DWITH_ICONS=OFF to CMake options)!")
   ENDIF()

   # ------ GraphicsMagick or ImageMagick -----------------------------------
   FIND_PROGRAM(GM gm magick HINTS /bin /usr/bin /usr/local/bin /usr/pkg/bin)
   IF (GM)
      EXECUTE_PROCESS(COMMAND ${GM} -version | head -n1
                      OUTPUT_VARIABLE GM_OUTPUT
                      ERROR_QUIET OUTPUT_STRIP_TRAILING_WHITESPACE)
      STRING(REGEX MATCH "([0-9]+\\.[0-9]+\\.[0-9]+|[0-9]+\\.[0-9]+)" GM_VERSION "${GM_OUTPUT}")
      MESSAGE(STATUS "GraphicsMagick found: ${GM} (version ${GM_VERSION})")
   ELSE()
      MESSAGE(FATAL_ERROR
              "Cannot find GraphicsMagick! Try:\n"
              " * Ubuntu/Debian: sudo apt install -y graphicsmagick\n"
              " * Fedora:        sudo dnf install -y GraphicsMagick\n"
              " * OpenSUSE:      sudo zypper install -y GraphicsMagick\n"
              " * Alpine:        sudo apk add graphicsmagick\n"
              " * FreeBSD:       sudo pkg install -y GraphicsMagick\n"
              " * NetBSD:        sudo pkgin -y install GraphicsMagick\n"
              " * OpenBSD:       sudo pkg_add GraphicsMagick\n"
              " * Solaris:       sudo pkg install graphicsmagick\n"
              " * Apple:         brew install graphicsmagick\n"
              "If desktop icons are not required, they can be disabled by setting WITH_ICONS=OFF (add -DWITH_ICONS=OFF to CMake options)!")
   ENDIF()

   # ------ PDF to SVG Conversion (pdf2svg, mutool, or Inkscape) ------------
   FIND_PROGRAM(PDF2SVG  pdf2svg  HINTS /bin /usr/bin /usr/local/bin /usr/pkg/bin)
   FIND_PROGRAM(MUTOOL   mutool   HINTS /bin /usr/bin /usr/local/bin /usr/pkg/bin)
   FIND_PROGRAM(INKSCAPE inkscape HINTS /bin /usr/bin /usr/local/bin /usr/pkg/bin)
   IF (PDF2SVG)
      MESSAGE(STATUS "PDF2SVG found: ${PDF2SVG}")
   ENDIF()
   IF (MUTOOL)
      EXECUTE_PROCESS(COMMAND ${MUTOOL} -v
                      ERROR_VARIABLE  MUTOOL_OUTPUT
                      OUTPUT_VARIABLE MUTOOL_OUTPUT
                      OUTPUT_STRIP_TRAILING_WHITESPACE)
      STRING(REGEX MATCH "([0-9]+\\.[0-9]+\\.[0-9]+|[0-9]+\\.[0-9]+)" MUTOOL_VERSION "${MUTOOL_OUTPUT}")
      MESSAGE(STATUS "MuPDF mutool found: ${MUTOOL} (version ${MUTOOL_VERSION})")
   ENDIF()
   IF (INKSCAPE)
      EXECUTE_PROCESS(COMMAND ${INKSCAPE} --version
                      ERROR_VARIABLE  INKSCAPE_OUTPUT
                      OUTPUT_VARIABLE INKSCAPE_OUTPUT
                      OUTPUT_STRIP_TRAILING_WHITESPACE)
      STRING(REGEX MATCH "([0-9]+\\.[0-9]+\\.[0-9]+|[0-9]+\\.[0-9]+)" INKSCAPE_VERSION "${INKSCAPE_OUTPUT}")
      MESSAGE(STATUS "Inkscape found: ${INKSCAPE} (version ${INKSCAPE_VERSION})")
   ENDIF()
   IF ((NOT PDF2SVG) AND (NOT MUTOOL) AND (NOT INKSCAPE))
      MESSAGE(FATAL_ERROR
              "Cannot find Inkscape! Try:\n"
              " * Ubuntu/Debian: sudo apt install -y inkscape\n"
              " * Fedora:        sudo dnf install -y inkscape\n"
              " * OpenSUSE:      sudo zypper install -y inkscape\n"
              " * Alpine:        sudo apk add inkscape font-dejavu\n"
              " * FreeBSD:       sudo pkg install -y inkscape\n"
              " * NetBSD:        sudo pkgin -y install inkscape\n"
              " * OpenBSD:       sudo pkg_add inkscape\n"
              " * Solaris:       sudo pkg install inkscape\n"
              " * Apple:         brew install inkscape\n"
              "If desktop icons are not required, they can be disabled by setting WITH_ICONS=OFF (add -DWITH_ICONS=OFF to CMake options)!")
   ENDIF()

ELSE()
   MESSAGE("Building without icons (WITH_ICONS=${WITH_ICONS})")
ENDIF()


# ====== Functions ==========================================================
CHECK_FUNCTION_EXISTS(sctp_send HAVE_SCTP_SEND)
IF (HAVE_SCTP_SEND)
   ADD_DEFINITIONS(-DHAVE_SCTP_SEND)
ENDIF()

CHECK_FUNCTION_EXISTS(sctp_sendx HAVE_SCTP_SENDX)
IF (HAVE_SCTP_SENDX)
   ADD_DEFINITIONS(-DHAVE_SCTP_SENDX)
ENDIF()

CHECK_FUNCTION_EXISTS(sctp_sendv HAVE_SCTP_SENDV)
IF (HAVE_SCTP_SENDV)
   ADD_DEFINITIONS(-DHAVE_SCTP_SENDV)
ENDIF()

CHECK_FUNCTION_EXISTS(sctp_sendmsg HAVE_SCTP_SENDMSG)
IF (HAVE_SCTP_SENDMSG)
   ADD_DEFINITIONS(-DHAVE_SCTP_SENDMSG)
ENDIF()

CHECK_FUNCTION_EXISTS(sctp_connectx HAVE_SCTP_CONNECTX)
IF (HAVE_SCTP_CONNECTX)
   ADD_DEFINITIONS(-DHAVE_SCTP_CONNECTX)
ENDIF()

IF (USE_KERNEL_SCTP)
   CHECK_SYMBOL_EXISTS(SCTP_DELAYED_SACK "netinet/sctp.h" HAVE_SCTP_DELAYED_SACK)
   CHECK_STRUCT_HAS_MEMBER("struct sctp_paddrparams" "spp_flags" "sys/types.h;sys/socket.h;netinet/in.h;netinet/sctp.h" HAVE_SPP_FLAGS)
ELSE()
   CHECK_SYMBOL_EXISTS(SCTP_DELAYED_SACK "sctp.h" HAVE_SCTP_DELAYED_SACK)
   SET(HAVE_SPP_FLAGS TRUE)
ENDIF()
IF (HAVE_SCTP_DELAYED_SACK)
   ADD_DEFINITIONS(-DHAVE_SCTP_DELAYED_SACK)
ENDIF()
IF (HAVE_SPP_FLAGS)
   ADD_DEFINITIONS(-DHAVE_SPP_FLAGS)
ENDIF()

ADD_DEFINITIONS(-D_LARGEFILE_SOURCE=1 -D_FILE_OFFSET_BITS=64)


# ====== libbz2 =============================================================
FIND_LIBRARY(BZ2_LIBRARY NAMES bz2)
FIND_PATH(BZ2_INCLUDE_DIR NAMES bzlib.h)
IF (BZ2_LIBRARY AND BZ2_INCLUDE_DIR)
   MESSAGE(STATUS "BZip2 library found:")
   MESSAGE(STATUS " BZ2_LIBRARY:     ${BZ2_LIBRARY}")
   MESSAGE(STATUS " BZ2_INCLUDE_DIR: ${BZ2_INCLUDE_DIR}")
ELSE()
   MESSAGE(FATAL_ERROR
           "Cannot find BZip2 library! Try:\n"
           " * Ubuntu/Debian: sudo apt install -y libbz2-dev\n"
           " * Fedora:        sudo dnf install -y bzip2-devel\n"
           " * SuSE:          sudo zypper install -y libbz2-devel\n"
           " * Alpine:        sudo apk add bzip2-dev\n"
           " * FreeBSD:       sudo pkg install -y bzip2\n"
           " * NetBSD:        (should be installed by default)\n"
           " * OpenBSD:       (should be installed by default)\n"
           " * Apple:         brew install bzip2")
ENDIF()


# ====== IEEE Floating-Point ================================================
CHECK_C_SOURCE_RUNS("
#include <stdio.h>

union DoubleIntUnion
{
   double             Double;
   unsigned long long Integer;
};

int main (int argc, char** argv)
{
   union DoubleIntUnion value;

   value.Double = 0.0;
   if(value.Integer != 0ULL) {
      return(1);
   }
   value.Double = 1000.5;
   if(value.Integer != 0x408f440000000000ULL) {
      return(1);
   }
   value.Double = -1000.5;
   if(value.Integer != 0xc08f440000000000ULL) {
      return(1);
   }

   return(0);
}"
USES_IEEEFP_FP)

IF (USES_IEEEFP_FP)
   ADD_DEFINITIONS(-DHAVE_IEEE_FP)
ENDIF()


# ====== Atomic =============================================================
# Based on: https://stackoverflow.com/questions/69281559/cmake-library-order-in-cmake-required-libraries-to-test-a-minimal-program-while
SET(ATOMIC_TEST_CODE "
#include <stdatomic.h>
#include <stdint.h>

void main()
{
   volatile _Atomic uint32_t a;
   volatile _Atomic uint64_t b;
   a = 1;
   b = 2;
}
")
CHECK_C_SOURCE_COMPILES("${ATOMIC_TEST_CODE}" atomic_test)
IF (atomic_test)
   MESSAGE("No need for libatomic!")
   SET(ATOMIC_LIB "")
ELSE()
   MESSAGE("Searching for libatomic!")
   FIND_LIBRARY(ATOMIC_LIB
                REQUIRED
                NAMES libatomic.so.1
                      libatomic.so
                HINTS /usr/local/lib64
                      /usr/local/lib
                      /usr/lib64
                      /usr/lib
                      /opt/local/lib64
                      /opt/local/lib
                      /lib64
                      /lib)
   IF (ATOMIC_LIB)
      GET_FILENAME_COMPONENT(atomic_lib_dir ${ATOMIC_LIB} DIRECTORY)
      CMAKE_PUSH_CHECK_STATE()
      SET(CMAKE_REQUIRED_LIBRARIES "-L${atomic_lib_dir} -latomic")
      CHECK_C_SOURCE_COMPILES("${ATOMIC_TEST_CODE}" atomic_test_with_library)
      CMAKE_POP_CHECK_STATE()
      IF(NOT atomic_test_with_library)
         MESSAGE(FATAL_ERROR "stdatomic compilation failed, even with libatomic!")
      ENDIF()
      MESSAGE("Using ${ATOMIC_LIB}!")
   ENDIF()
ENDIF()


#############################################################################
#### SOURCE DIRECTORIES                                                  ####
#############################################################################

ADD_SUBDIRECTORY(src)
ADD_SUBDIRECTORY(docs)
