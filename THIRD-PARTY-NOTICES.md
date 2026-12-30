# Mixonic 2.1 for Mac · Third-party components

Внутри `Mixonic TEST.app` в папке `Contents/Resources` есть файл `components.json` со списком пакетов, ссылками и контрольными суммами. Лицензии сторонних компонентов сохраняют силу.

In Finder, choose **Show Package Contents** on `Mixonic TEST.app`. Open `Contents/Resources/components.json` for the upstream package names, download URLs and SHA-256 digests used for this build. The runtime and Python packages also include license files under `python` and `packages`. Third-party software retains its own copyrights and licensing terms.

| Component | Upstream source and licensing information |
| --- | --- |
| CPython 3.12.16 | [Python Software Foundation and contributors](https://github.com/python/cpython/tree/v3.12.16) · `python/lib/python3.12/LICENSE.txt` |
| Qt 6.10.2 | [Qt source tree](https://github.com/qt/qt5/tree/v6.10.2) · [Qt Base](https://github.com/qt/qtbase/tree/v6.10.2) · [source archive](https://download.qt.io/archive/qt/6.10/6.10.2/single/qt-everywhere-src-6.10.2.tar.xz) |
| PySide6 and Shiboken 6.10.2 | [Qt for Python sources](https://code.qt.io/cgit/pyside/pyside-setup.git/?h=v6.10.2) · [Qt for Python licensing](https://doc.qt.io/qtforpython-6/licenses.html) |
| FFmpeg tools | [FFmpeg 9.0](https://github.com/FFmpeg/FFmpeg/tree/n9.0) distributed via imageio-ffmpeg 0.8.2 · [ffprobe 4.4.1](https://github.com/FFmpeg/FFmpeg/tree/n4.4.1) distributed via @ffprobe-installer/darwin-arm64 5.0.1 |
| FFmpeg libraries in Qt Multimedia | [FFmpeg 7.1.2](https://github.com/FFmpeg/FFmpeg/tree/n7.1.2) · [FFmpeg licenses and build options](https://ffmpeg.org/legal.html) |

Qt is distributed as shared libraries. The Qt and Qt for Python components are copyright The Qt Company Ltd. and other contributors. The FFmpeg tools and libraries are copyright the FFmpeg developers. The standalone tools in `bin` are separate from the multimedia libraries. Their version and build options can be inspected with `-version` and their licensing terms with `-L`.

GNU license texts · [LGPL v2.1](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html) · [LGPL v3](https://www.gnu.org/licenses/lgpl-3.0.html) · [GPL v2](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html) · [GPL v3](https://www.gnu.org/licenses/gpl-3.0.html)
