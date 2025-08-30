load("@rules_cc//cc:defs.bzl", "cc_library", "cc_test")

cc_library(
    name = "lanelet2_io",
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
        "@boost.filesystem",
        "@boost.format",
        "@boost.system",
        "@boost.variant",
        "@eigen",
        "@pugixml",
    ],
)

cc_test(
    name = "lanelet2_io_test",
    srcs = ["test/TestSetup.h"] + glob([
        "test/**/*.cpp",
    ]),
    data = [
        "//lanelet2_maps",
    ],
    deps = [
        ":lanelet2_io",
        "@googletest//:gtest_main",
    ],
)
