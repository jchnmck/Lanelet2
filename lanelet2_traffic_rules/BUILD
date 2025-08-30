load("@rules_cc//cc:defs.bzl", "cc_library", "cc_test")

cc_library(
    name = "lanelet2_traffic_rules",
    srcs = glob([
        "src/**/*.cpp",
    ]),
    hdrs = glob([
        "include/**/*.h",
    ]),
    includes = ["include"],
    visibility = ["//visibility:public"],
    deps = [
        "//lanelet2_core",
        "//lanelet2_projection",
    ],
)

cc_test(
    name = "lanelet2_traffic_rules_test",
    srcs = glob([
        "test/**/*.cpp",
    ]),
    deps = [
        ":lanelet2_traffic_rules",
        "@googletest//:gtest_main",
    ],
)
