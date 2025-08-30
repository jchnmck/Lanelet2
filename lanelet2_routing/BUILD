load("@rules_cc//cc:defs.bzl", "cc_library", "cc_test")

cc_library(
    name = "lanelet2_routing",
    srcs = glob([
        "src/**/*.cpp",
    ]),
    hdrs = glob([
        "include/**/*.h",
    ]),
    includes = [
        "include",
        "include/lanelet2_routing",
    ],
    visibility = ["//visibility:public"],
    deps = [
        "//lanelet2_core",
        "//lanelet2_matching",
        "//lanelet2_traffic_rules",
        "@boost.graph",
    ],
)

cc_test(
    name = "lanelet2_routing_test",
    srcs = ["test/test_routing_map.h"] + glob([
        "test/**/*.cpp",
    ]),
    deps = [
        ":lanelet2_routing",
        "@googletest//:gtest_main",
    ],
)
