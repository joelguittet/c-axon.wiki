# Yocto recipe example

The following Yocto recipe `axon_2.0.3.bb` can be used to build and install axon on an embedded device. It depends of [amp](https://github.com/joelguittet/c-amp/wiki/Yocto-recipe-example) recipe. It also depends of cjson recipe.

```
DESCRIPTION = "Message-oriented socket library in C"
AUTHOR = "Joel Guittet"
HOMEPAGE = "https://github.com/joelguittet/c-axon"
SECTION = "libs"
LICENSE = "MIT"
LIC_FILES_CHKSUM = "file://LICENSE;md5=f08e46338b66766438fb52779c96853b"

inherit cmake pkgconfig

PR = "r1"

S = "${WORKDIR}/git"

# Dependencies
DEPENDS_${PN} = "cjson amp"
RDEPENDS_${PN} += "cjson amp"
do_compile[depends] = "cjson:do_populate_sysroot amp:do_populate_sysroot"

# Flags
CFLAGS += " -I${STAGING_DIR_TARGET}/usr/include/cjson/"
CXXFLAGS += " -I${STAGING_DIR_TARGET}/usr/include/cjson/"

# Sources
SRC_URI = " \
    git://github.com/joelguittet/c-axon.git;tag=${PV}-${PR} \
"

BBCLASSEXTEND = "native nativesdk"
```