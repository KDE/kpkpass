# SPDX-FileCopyrightText: 2018 Volker Krause <vkrause@kde.org>
# SPDX-FileCopyrightText: 2019-2026 Laurent Montel <montel@kde.org>
# SPDX-License-Identifier: BSD-3-Clause

set(KDE_INSTALL_INCLUDEDIR_PIM ${KDE_INSTALL_INCLUDEDIR}/KPim6)
add_library(KPim6PkPass)
add_library(KPim6::PkPass ALIAS KPim6PkPass)

qt_extract_metatypes(KPim6PkPass OUTPUT_FILES METATYPES_FILE)
get_filename_component(METATYPES_FILE_NAME ${METATYPES_FILE} NAME)
target_sources(KPim6PkPass INTERFACE $<INSTALL_INTERFACE:${KDE_INSTALL_QTMETATYPESDIR}/${METATYPES_FILE_NAME}>)

target_sources(
    KPim6PkPass
    PRIVATE
        barcode.cpp
        boardingpass.cpp
        field.cpp
        location.cpp
        pass.cpp
        pass.h
        pass_p.h
        passes.cpp
        seat.cpp
        location.h
        field.h
        boardingpass.h
        barcode.h
)

ecm_qt_declare_logging_category(KPim6PkPass
        HEADER logging.h
        IDENTIFIER KPkPass::Log
        CATEGORY_NAME org.kde.pkpass
        DESCRIPTION "KPkPass" EXPORT KPKPASS
)

ecm_generate_export_header(KPim6PkPass
    BASE_NAME KPkPass
    VERSION ${KPKPASS_VERSION}
    DEPRECATED_BASE_VERSION 0
    USE_VERSION_HEADER \"kpkpass_version.h\"
)

set_target_properties(
    KPim6PkPass
    PROPERTIES
        VERSION
            ${KPKPASS_VERSION}
        SOVERSION
            ${KPKPASS_SOVERSION}
        EXPORT_NAME
            PkPass
)
target_include_directories(KPim6PkPass INTERFACE "$<INSTALL_INTERFACE:${KDE_INSTALL_INCLUDEDIR_PIM}>")
target_link_libraries(KPim6PkPass PUBLIC Qt::Gui PRIVATE KF6::Archive)

if(COMPILE_WITH_UNITY_CMAKE_SUPPORT)
    set_target_properties(
        KPim6PkPass
        PROPERTIES
            UNITY_BUILD
                ON
    )
endif()

ecm_generate_headers(KPkPass_HEADERS
    HEADER_NAMES
        Barcode
        BoardingPass
        Field
        Location
        Pass
        Passes
        Seat
    REQUIRED_HEADERS KPkPass_HEADERS
)

install(TARGETS KPim6PkPass EXPORT KPim6PkPassTargets ${KDE_INSTALL_TARGETS_DEFAULT_ARGS})
install(
    FILES
        ${KPkPass_HEADERS}
        ${CMAKE_CURRENT_BINARY_DIR}/kpkpass_export.h
        ${CMAKE_BINARY_DIR}/src/kpkpass_version.h
    DESTINATION ${KDE_INSTALL_INCLUDEDIR_PIM}/KPkPass
)
if(KDE_INSTALL_QTMETATYPESDIR) # since 6.27
    install(FILES ${METATYPES_FILE} DESTINATION ${KDE_INSTALL_QTMETATYPESDIR})
endif()

if(NOT ANDROID)
    if(SharedMimeInfo_VERSION_STRING VERSION_LESS 2.2)
        install(FILES application-vnd-apple-pkpass.xml DESTINATION ${KDE_INSTALL_MIMEDIR})
        update_xdg_mimetypes(${KDE_INSTALL_MIMEDIR})
    endif()
    if(SharedMimeInfo_VERSION_STRING VERSION_LESS 2.5)
        install(FILES application-vnd-apple-pkpasses.xml DESTINATION ${KDE_INSTALL_MIMEDIR})
        update_xdg_mimetypes(${KDE_INSTALL_MIMEDIR})
    endif()
endif()

ecm_qt_install_logging_categories(EXPORT KPKPASS FILE org_kde_kpkpass.categories DESTINATION ${KDE_INSTALL_LOGGINGCATEGORIESDIR})

add_subdirectory(quick)
set(KPkPass_qdoc_HEADERS ${KPkPass_HEADERS})
list(FILTER KPkPass_qdoc_HEADERS INCLUDE REGEX "\\.h$")
ecm_generate_qdoc(KPim6PkPass pkpass.qdocconf
    HEADERS
        ${KPkPass_qdoc_HEADERS}
        pkpass_qdocmoduleheader.h
)
