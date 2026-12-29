# Merged with official ABS kate PKGBUILD by João, 2024/03/26 (all respective contributors apply herein)
# Maintainer: João Figueiredo & chaotic-aur <islandc0der@chaotic.cx>
# Contributor: dr460nf1r3 <dr460nf1r3@garudalinux.org>
# Contributor: Felix Yan <felixonmars@archlinux.org>
# Contributor: Antonio Rojas <arojas@archlinux.org>
# Contributor: Andrea Scarpino <andrea@archlinux.org>

pkgname=kate-git
pkgver=27.03.70_r24609.g39a35a47de
pkgrel=1
arch=($CARCH)
license=(GPL-2.0-or-later LGPL-2.0-or-later)
pkgdesc='Advanced text editor'
groups=(kde-applications kde-utilities)
url='https://apps.kde.org/kate/'
depends=(gcc-libs glibc gpgmepp karchive kbookmarks kcolorscheme kcompletion kconfig kconfigwidgets kcoreaddons kcrash kdbusaddons kguiaddons ki18n kiconthemes kio knewstuff kparts kservice ktexteditor kuserfeedback kwidgetsaddons kwindowsystem kxmlgui qt6-base sh syntax-highlighting)
makedepends=(git extra-cmake-modules kdoctools qtkeychain-qt6)
conflicts=(${pkgname%-git} kwrite kwrite-git)
provides=(${pkgname%-git} kwrite kwrite-git)
replaces=(kwrite-git)
optdepends=('bash-language-server: Bash LSP support'
            'blueprint-compiler: GTK Blueprint LSP support'
            'clang: C and C++ LSP support'
            'dart: Dart LSP support'
            'dockerfile-language-server: Dockerfile LSP support'
            'git: git-blame plugin'
            'gleam: Gleam LSP support'
            'gopls: GO LSP support'
            'haskell-language-server: Haskell LSP support'
            'konsole: open a terminal in Kate'
            'julia: Julia LSP support'
            'lua-language-server: LUA LSP support'
            'marksman: Markdown LSP support'
            'python-lsp-server: Python LSP support'
            'qt6-declarative: RBQL plugin, QML LSP support'
            'qtkeychain-qt6: SQL plugin'
            'rust-analyzer: Rust LSP support'
            'shellcheck: Bash linting'
            'texlab: LaTeX LSP support'
            'tinymist: Typst LSP support'
            'ty: Python LSP support'
            'typescript-language-server: JavaScript LSP support'
            'vscode-css-languageserver: CSS LSP support'
            'vscode-html-languageserver: HTML LSP support'
            'vscode-json-languageserver: JSON LSP support'
            'vue-language-server: Vue LSP support'
            'yaml-language-server: YAML LSP support'
            'zls: Zig LSP support')
source=("git+https://github.com/KDE/${pkgname%-git}.git"
        0001-add-close-tabs-to-left-right-option.patch
        0002-jap-locale.patch)
sha256sums=('SKIP'
            'SKIP'
            'SKIP')

pkgver() {
  cd ${pkgname%-git}
  _major_ver="$(grep -m1 'set *(RELEASE_SERVICE_VERSION_MAJOR' CMakeLists.txt | cut -d '"' -f2)"
  _minor_ver="$(grep -m1 'set *(RELEASE_SERVICE_VERSION_MINOR' CMakeLists.txt | cut -d '"' -f2)"
  _micro_ver="$(grep -m1 'set *(RELEASE_SERVICE_VERSION_MICRO' CMakeLists.txt | cut -d '"' -f2)"
  echo "${_major_ver}.${_minor_ver}.${_micro_ver}_r$(git rev-list --count HEAD).g$(git rev-parse --short HEAD)"
}

prepare() {
  cd ${pkgname%-git}
  patch -Np1 -i ../0001-add-close-tabs-to-left-right-option.patch
  patch -Np1 -i ../0002-jap-locale.patch
}

build() {
  cmake -B build -S ${pkgname%-git} \
    -DBUILD_TESTING=OFF
  cmake --build build
}

package() {
  DESTDIR="$pkgdir" cmake --install build
}
