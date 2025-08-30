load("@rules_cc//cc:defs.bzl", "cc_library", "cc_test")

cc_library(
    name = "lanelet2_validation",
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
        "//lanelet2_io",
        "//lanelet2_routing",
        "//lanelet2_traffic_rules",
        "@boost.program_options",
    ],
)

cc_test(
    name = "lanelet2_validation_test",
    srcs = glob([
        "test/**/*.cpp",
    ]),
    data = ["//lanelet2_maps"],
    deps = [
        ":lanelet2_validation",
        "@googletest//:gtest_main",
    ],
)
