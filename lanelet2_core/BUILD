load("@rules_cc//cc:defs.bzl", "cc_library", "cc_test")

cc_library(
    name = "lanelet2_core",
    srcs = glob([
        "src/**/*.cpp",
    ]),
    hdrs = glob([
        "include/**/*.h",
    ]),
    includes = ["include"],
    visibility = ["//visibility:public"],
    deps = [
        "@boost.algorithm",
        "@boost.geometry",
        "@boost.units",
        "@boost.variant",
        "@eigen",
    ],
)

cc_test(
    name = "lanelet2_core_test",
    srcs = ["test/lanelet_map_test_case.h"] + glob([
        "test/**/*.cpp",
    ]),
    deps = [
        ":lanelet2_core",
        "@googletest//:gtest_main",
    ],
)
