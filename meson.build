# Meson build for bzip2 1.0.8: static libbz2 only.
# No bzip2/bzip2recover programs, no tests, no docs. No dependencies besides libc.
#
# Mirrors upstream's Makefile target `libbz2.a`: the same 7 sources and the
# same flags (-D_FILE_OFFSET_BITS=64); only -Winline is left out.

project('bzip2', 'c',
          version : '1.0.8',
          license : 'bzip2-1.0.6',
    meson_version : '>=0.62.0',
  default_options : ['c_std=gnu99']
)

libbz2_sources = files(
  'blocksort.c',
  'huffman.c',
  'crctable.c',
  'randtable.c',
  'compress.c',
  'decompress.c',
  'bzlib.c',
)

libbz2 = static_library('bz2', libbz2_sources,
  c_args: ['-D_FILE_OFFSET_BITS=64'],
  override_options: ['warning_level=1', 'werror=false'],
  install: false,
)

# Consumers only see bzlib.h (not bzlib_private.h or the sources)
subdir('meson/public')

bzip2_dep = declare_dependency(
  link_with: libbz2,
  include_directories: bzip2_public_inc,
  version: meson.project_version(),
)
meson.override_dependency('bzip2', bzip2_dep)
