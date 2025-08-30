load("@rules_cc//cc:defs.bzl", "cc_library", "cc_test")

cc_library(
    name = "lanelet2_projection",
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
        "@eigen",
        "@geographiclib",
    ],
)

cc_test(
    name = "lanelet2_projection_test",
    srcs = glob([
        "test/**/*.cpp",
    ]),
    deps = [
        ":lanelet2_projection",
        "@googletest//:gtest_main",
    ],
)
