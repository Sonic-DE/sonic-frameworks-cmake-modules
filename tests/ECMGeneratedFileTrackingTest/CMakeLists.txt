# SPDX-FileCopyrightText: 2026 SonicDE Contributors
#
# SPDX-License-Identifier: BSD-3-Clause

cmake_minimum_required(VERSION 3.20)
project(ECMGeneratedFileTrackingFixture LANGUAGES NONE)

set(CMAKE_MODULE_PATH "${ECM_MODULE_DIR}")
include("${ECM_MODULE_DIR}/ecm_generated_file_tracking.cmake")
_ecm_enable_generated_file_tracking()

option(WITH_LOGGING "Declare a Qt logging category" ON)
option(WITH_DROP_HEADER "Generate a forwarding header that will later be dropped" ON)

include(ECMSetupVersion)
ecm_setup_version(1.2.3
    VARIABLE_PREFIX FIXTURE
    VERSION_HEADER "${CMAKE_CURRENT_BINARY_DIR}/keep_version.h"
)

if(WITH_LOGGING)
    include(ECMQtDeclareLoggingCategory)
    ecm_qt_declare_logging_category(
        _log_srcs
        HEADER "sub/stale_log.h"
        IDENTIFIER "STALE_LOG"
        CATEGORY_NAME "org.sonicde.test.stale"
    )
endif()

include(ECMGenerateHeaders)
set(_headers Keep)
if(WITH_DROP_HEADER)
    list(APPEND _headers Drop)
endif()
ecm_generate_headers(
    Fixture_HEADERS
    HEADER_NAMES ${_headers}
    OUTPUT_DIR "${CMAKE_CURRENT_BINARY_DIR}/inc"
)
