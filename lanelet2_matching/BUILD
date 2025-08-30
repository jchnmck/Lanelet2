load("@rules_cc//cc:defs.bzl", "cc_library", "cc_test")

cc_library(
    name = "lanelet2_matching",
    srcs = glob([
        "src/**/*.cpp",
    ]),
    hdrs = glob([
        "include/**/*.h",
    ]),
    includes = [
        "include",
        "include/lanelet2_matching",
    ],
    visibility = ["//visibility:public"],
    deps = [
        "//lanelet2_core",
        "//lanelet2_traffic_rules",
        "@eigen",
    ],
)

cc_test(
    name = "lanelet2_matching_test",
    srcs = glob([
        "test/**/*.cpp",
    ]),
    deps = [
        ":lanelet2_matching",
        "@googletest//:gtest_main",
    ],
)
