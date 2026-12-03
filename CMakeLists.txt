#### setup
### project
## cmake
cmake_minimum_required(VERSION 3.31.6)

## project
project(sayshellneovim LANGUAGES NONE)



### execute
## find_program
find_program(_gs_exec_yq NAMES "yq" REQUIRED)
find_program(_gs_exec_tar NAMES "tar" REQUIRED)


## set
set(_gs_exec_yq "${_gs_exec_yq}" "-r")
set(_gs_exec_tar "${_gs_exec_tar}" "--strip-components=1" "-xf")



### environment
## prefix
if(CMAKE_INSTALL_PREFIX_INITIALIZED_TO_DEFAULT)
        set(CMAKE_INSTALL_PREFIX "/" CACHE PATH "Prefix Path" FORCE)
endif()



### default
## function
function(_gf_default _ls_variable _ls_key)
        execute_process(
                COMMAND ${_gs_exec_yq} "${_ls_key}" "Default.yml"
                OUTPUT_VARIABLE _ls_default
                OUTPUT_STRIP_TRAILING_WHITESPACE
                WORKING_DIRECTORY "${CMAKE_SOURCE_DIR}"
                COMMAND_ERROR_IS_FATAL ANY
        )

        message(STATUS "${_ls_default}")

        set("${_gs_variable}" "${_ls_default}" PARENT_SCOPE)
endfunction()


## _gf_default
_gf_default("_gs_default_id" ".id")
_gf_default("_gs_default_name" ".name")
_gf_default("_gs_default_title" ".title")
_gf_default("_gs_default_author" ".author")
_gf_default("_gs_default_version" ".version")



### download
## include
include(ExternalProject)


## function
function(_gf_download _ls_url _ls_hash _ls_dir _ls_file _ls_variable)
        get_filename_component(
                _ls_realdir "${_ls_dir}" ABSOLUTE
                BASE_DIR "${CMAKE_CURRENT_BINARY_DIR}"
        )

        file(MAKE_DIRECTORY "${_ls_realdir}")

        set(_ls_path "${_ls_realdir}/${_ls_file}")

        string(MD5 "_ls_id" "${_ls_url}+${_ls_path}")
        set(_ls_target "_gs_download_${_ls_id}")

        ExternalProject_Add("${_ls_target}"
                URL "${_ls_url}"
                URL_HASH "${_ls_hash}"

                DOWNLOAD_DIR "${_ls_realdir}"
                DOWNLOAD_NAME "${_ls_file}"

                DOWNLOAD_NO_EXTRACT TRUE

                CONFINGURE_COMMAND ""
                BUILD_COMMAND ""
                TEST_COMMAND ""
                INSTALL_COMMAND ""
        )

        set("${_ls_variable}" "${_ls_path}" PARENT_SCOPE)

        message(STATUS "Download:${_ls_target}")
endfunction()
