#------ project ------#
cmake_minimum_required (VERSION 3.21)

# Enable Hot Reload for MSVC compilers if supported.
if (POLICY CMP0141)
  cmake_policy(SET CMP0141 NEW)
  set(CMAKE_MSVC_DEBUG_INFORMATION_FORMAT "$<IF:$<AND:$<C_COMPILER_ID:MSVC>,$<CXX_COMPILER_ID:MSVC>>,$<$<CONFIG:Debug,RelWithDebInfo>:EditAndContinue>,$<$<CONFIG:Debug,RelWithDebInfo>:ProgramDatabase>>")
endif()

project ("AdventOfCode2026" LANGUAGES CXX C )
enable_testing()



#
# Warning flags object
#
add_library( AocWarnings INTERFACE )
target_compile_options( AocWarnings INTERFACE 
		# Windows compile options
	"$<$<CXX_COMPILER_ID:MSVC>:/W4;/permissive->"
		# Everything else
	"$<$<NOT:$<CXX_COMPILER_ID:MSVC>>:-Wall;-Wextra;-Wpedantic;-Wconversion>"
)


#
# Source file object - this must EXCLUDE main.cpp
#
file( GLOB_RECURSE SRC_FILES
	${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp
	${CMAKE_CURRENT_SOURCE_DIR}/src/*.hpp
	${CMAKE_CURRENT_SOURCE_DIR}/src/*.h
)

add_library( AocSrc ${SRC_FILES} )
target_include_directories( AocSrc PUBLIC src util )
target_compile_features( AocSrc PUBLIC cxx_std_23 )
target_link_libraries( AocSrc PRIVATE AocWarnings )

#
# Actual building
#
add_executable ( AdventOfCode2026 main.cpp )
target_link_libraries( AdventOfCode2026 PRIVATE AocSrc AocWarnings )
