set(graphengine_headers
    graphengine/cpuinfo.h
    graphengine/node.h
    graphengine/state.h
    graphengine/x86/cpuinfo_x86.h
    include/graphengine/filter.h
    include/graphengine/filter_validation.h
    include/graphengine/graph.h
    include/graphengine/namespace.h
    include/graphengine/types.h)

set(graphengine_sources
    graphengine/cpuinfo.cpp
    graphengine/graph.cpp
    graphengine/node.cpp
    graphengine/x86/cpuinfo_x86.cpp
    ${graphengine_headers})

add_library(graphengine STATIC ${graphengine_sources})

target_include_directories(graphengine PRIVATE
	include)