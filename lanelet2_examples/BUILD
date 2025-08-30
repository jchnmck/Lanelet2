load("@rules_cc//cc:defs.bzl", "cc_binary", "cc_library")

cc_library(
    name = "helpers",
    hdrs = ["include/lanelet2_examples/internal/ExampleHelpers.h"],
    includes = ["include"],
)

cc_binary(
    name = "dealing_with_lanelet_primitives",
    srcs = ["src/01_dealing_with_lanelet_primitives/main.cpp"],
    deps = [
        ":helpers",
        "//lanelet2_core",
    ],
)

cc_binary(
    name = "regulatory_elements",
    srcs = ["src/02_regulatory_elements/main.cpp"],
    deps = [
        ":helpers",
        "//lanelet2_core",
    ],
)

cc_binary(
    name = "lanelet_map",
    srcs = ["src/03_lanelet_map/main.cpp"],
    deps = [
        ":helpers",
        "//lanelet2_core",
    ],
)

cc_binary(
    name = "reading_and_writing",
    srcs = ["src/04_reading_and_writing/main.cpp"],
    data = ["//lanelet2_maps"],
    deps = [
        ":helpers",
        "//lanelet2_core",
        "//lanelet2_io",
        "//lanelet2_projection",
    ],
)

cc_binary(
    name = "traffic_rules",
    srcs = ["src/05_traffic_rules/main.cpp"],
    deps = [
        ":helpers",
        "//lanelet2_core",
        "//lanelet2_traffic_rules",
    ],
)

cc_binary(
    name = "routing",
    srcs = ["src/06_routing/main.cpp"],
    data = ["//lanelet2_maps"],
    deps = [
        ":helpers",
        "//lanelet2_core",
        "//lanelet2_routing",
    ],
)

cc_binary(
    name = "matching",
    srcs = ["src/07_matching/main.cpp"],
    data = ["//lanelet2_maps"],
    deps = [
        ":helpers",
        "//lanelet2_core",
        "//lanelet2_matching",
    ],
)
