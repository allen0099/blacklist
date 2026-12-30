# Changelog

## [0.3.1](https://github.com/allen0099/blacklist/compare/v0.3.0...v0.3.1) (2026-12-30)


### Bug Fixes

* **deps:** update module github.com/bmatcuk/doublestar/v4 to v4.10.9 ([#30](https://github.com/allen0099/blacklist/issues/30)) ([46f06ef](https://github.com/allen0099/blacklist/commit/46f06efbaed85c7f960d31416a17413254688157))

## [0.3.0](https://github.com/allen0099/blacklist/compare/v0.2.2...v0.3.0) (2026-12-28)


### Features

* **docker:** include curl in the image ([#28](https://github.com/allen0099/blacklist/issues/28)) ([5c8999e](https://github.com/allen0099/blacklist/commit/5c8999e01067a0e7c5a162a1077f6c1970e89f97))

## [0.2.2](https://github.com/allen0099/blacklist/compare/v0.2.1...v0.2.2) (2026-12-22)


### Bug Fixes

* **check:** fail when part of the tree cannot be read ([727bcb4](https://github.com/allen0099/blacklist/commit/727bcb48ef055f6c2fdd7d83ea2a9178485a347d))
* **cmd:** report errors writing the file list ([f871bed](https://github.com/allen0099/blacklist/commit/f871bede66df4f63fba2e19d9ab58cf1442f12ab))
* **deps:** update alpine docker tag to v3.25 ([#26](https://github.com/allen0099/blacklist/issues/26)) ([d6c3657](https://github.com/allen0099/blacklist/commit/d6c3657fecd1ca4b5b96c7f6db68325bb239f548))
* **deps:** update go toolchain directive to v1.27.4 ([#23](https://github.com/allen0099/blacklist/issues/23)) ([efc6c92](https://github.com/allen0099/blacklist/commit/efc6c9247f66cc6482d4b8207a20b46508d6f6cb))
* **deps:** update go toolchain directive to v1.27.5 ([#27](https://github.com/allen0099/blacklist/issues/27)) ([517965d](https://github.com/allen0099/blacklist/commit/517965d81fa727f27e2c33c054b030400adaa7ed))
* **deps:** update module github.com/bmatcuk/doublestar/v4 to v4.10.7 ([#25](https://github.com/allen0099/blacklist/issues/25)) ([4d5ba7c](https://github.com/allen0099/blacklist/commit/4d5ba7cdec1fd7db41351d1918a9cd07062e249d))
* **deps:** update module github.com/spf13/pflag to v1.1.0 ([ff5e6c6](https://github.com/allen0099/blacklist/commit/ff5e6c607a27cacc571d56f90a0e62ebfb65e7c8))
* **filter:** detect output directories that alias the source ([8f438fe](https://github.com/allen0099/blacklist/commit/8f438fee26c1e46765420fe6954e1f38e375e68e))
* **filter:** do not panic on pattern lines made of spaces ([20e07d7](https://github.com/allen0099/blacklist/commit/20e07d76820733532a6d68ed57e2c6975d35d2cc))
* **filter:** do not write through symlinked directories in the output ([cff6ba9](https://github.com/allen0099/blacklist/commit/cff6ba9fbf2dc2c9b1701c646591cf64d57965e0))
* **filter:** ignore a .gitignore that is not a regular file ([70816c8](https://github.com/allen0099/blacklist/commit/70816c8af26e15b0100a05e2c4f25f77d0134c7f))
* **filter:** ignore a UTF-8 BOM in pattern files ([b675755](https://github.com/allen0099/blacklist/commit/b675755e46d563ea41089f7ee37f6a3e184e2d35))
* **filter:** preserve directory permissions regardless of umask ([d989395](https://github.com/allen0099/blacklist/commit/d98939536275355de739e89b00f4daf98e4476cb))
* **filter:** skip special files when copying ([e4486c9](https://github.com/allen0099/blacklist/commit/e4486c9ab44f55ed2815b462d920e49cf995405c))
* **filter:** support POSIX character classes in patterns ([bf540a3](https://github.com/allen0099/blacklist/commit/bf540a33eeaa3ff33bc5955861b68d3079e981dc))
* **filter:** walk a source directory given as a symlink ([5e67f53](https://github.com/allen0099/blacklist/commit/5e67f53135d7bdbd4c30ea35188ce93f2ca3b7c4))

## [0.2.1](https://github.com/allen0099/blacklist/compare/v0.2.0...v0.2.1) (2026-10-28)


### Bug Fixes

* **filter:** match patterns exactly like git ([7682de9](https://github.com/allen0099/blacklist/commit/7682de918f05284dde337c13a4498afba71e9d43))

## [0.2.0](https://github.com/allen0099/blacklist/compare/v0.1.0...v0.2.0) (2026-10-28)


### ⚠ BREAKING CHANGES

* **cli:** stdout lists paths relative to the target directory instead of absolute paths, and omits directories (tar would otherwise recurse into them and pull excluded files back in).

### Features

* **cli:** accept patterns on the command line and pattern files on stdin ([1e8a504](https://github.com/allen0099/blacklist/commit/1e8a50460618ceaf67240fc6c41a2f818a7a8726))
* **cli:** add --check to fail when paths match exclusion rules ([3dc126b](https://github.com/allen0099/blacklist/commit/3dc126b409c89838ac2c8f6900eeb66dd08afdba))
* **cli:** add --explain to show which rule decided each path ([8759466](https://github.com/allen0099/blacklist/commit/8759466b6bcbde804f8f5f988e2950847d7ecb42))
* **cli:** add --use-gitignore to honour the tree's .gitignore files ([a8c8f69](https://github.com/allen0099/blacklist/commit/a8c8f694fe9943963a68822562f25bffd720dae6))
* **cli:** add --version flag ([54598a4](https://github.com/allen0099/blacklist/commit/54598a471648656ecc6ce4bc5dcf18826e73273e))
* **cli:** print included files relative to the directory, add -0 ([8950968](https://github.com/allen0099/blacklist/commit/895096874bacfd98f2775aeb98e36a27c74eea27))
* **filter:** preserve permissions and mtimes, add --preserve-symlinks ([045dc2a](https://github.com/allen0099/blacklist/commit/045dc2a0c86e8352ad86bf0f8dd4def6191534a7))


### Bug Fixes

* **cli:** let explicit --verbose/--quiet override environment variables ([9c385e0](https://github.com/allen0099/blacklist/commit/9c385e099d9e69d69a32a852d09ba7fe3ba0a03b))
* **deps:** update Go to 1.27, alpine to 3.24 and spf13/pflag to v1.0.10 ([e0777e6](https://github.com/allen0099/blacklist/commit/e0777e6bbb7912ce830c3c8e2bd1809473f577e9))
* **filter:** prevent self-copy data loss and honor protect inside excluded dirs ([9005479](https://github.com/allen0099/blacklist/commit/9005479948b0df64b6c3bc2ce2580a39d780f865))
