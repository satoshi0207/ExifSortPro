# 同梱物のライセンス全文 / Full licence texts for bundled components

ExifSortPro の配布物（`.app` / `.dmg`）には、以下のソフトウェアが**改変せずに**
同梱されています。それぞれ自身のライセンスを保持しており、同梱によって
ExifSortPro のライセンスに置き換わることはありません。

ライセンス**全文**は `licenses/` に入っています。ExifSortPro 自身のライセンスは
[`LICENSE`](LICENSE) です。

ExifSortPro bundles the following software **unmodified**. Each retains its own
licence; bundling does not relicense any of it. Full texts live in `licenses/`;
ExifSortPro's own licence is [`LICENSE`](LICENSE).

| 同梱物 / Component | 適用するライセンス / Licence in force | 全文 / Full text |
|---|---|---|
| **Qt / PySide6 / shiboken6** (The Qt Company) | LGPL-3.0-only ※ | [`licenses/LGPL-3.0.txt`](licenses/LGPL-3.0.txt) + [`licenses/GPL-3.0.txt`](licenses/GPL-3.0.txt) |
| **ExifTool** (Phil Harvey) | Artistic License 1.0 ※ | [`licenses/Artistic-1.0.txt`](licenses/Artistic-1.0.txt) |
| **PyExifTool** (Kevin M / sylikc, Sven Marnach 他) | BSD 3-Clause ※ | [`licenses/PyExifTool-LICENSE.txt`](licenses/PyExifTool-LICENSE.txt) |
| **CPython** (Python Software Foundation) | PSF License | [`licenses/Python-PSF-LICENSE.txt`](licenses/Python-PSF-LICENSE.txt) |

※ いずれも複数ライセンスから選べる形で提供されており、上表は **ExifSortPro が
選択したもの**です。PySide6 は LGPL-3.0 / GPL-2.0 / GPL-3.0 の三択、ExifTool は
「Perl と同じ条件」＝ GPL（v1 以降のいずれか）または Artistic の二択、PyExifTool は
GPL-3.0+ または BSD の二択です。

※ Each of these is offered under a choice of licences; the table lists the arm
**ExifSortPro has chosen**.

## LGPL-3.0 について（Qt / PySide6）

LGPL-3.0 は GPL-3.0 を参照して成り立っているため、**2つの全文が必要**です。
両方を `licenses/` に置いてあります。

利用者は、同梱されている Qt を**自分でビルドしたものに差し替えられます**。
`.app` の中では、Qt は独立した framework として動的リンクされています。

```
ExifSortPro.app/Contents/Frameworks/PySide6/Qt/lib/*.framework
```

Qt および PySide6 のソースコードは、以下から入手できます。

- Qt for Python (PySide6 / shiboken6): <https://code.qt.io/pyside/>
- Qt: <https://download.qt.io/>

The bundled Qt can be replaced with your own build; it is dynamically linked as
separate frameworks at the path above. Sources for Qt and Qt for Python are
available at the URLs listed.

## ExifTool について

同梱している ExifTool は、`EXIFSORT_EXIFTOOL=/path/to/exiftool` で自分の
ビルドに差し替えられます。詳しくは
[`resources/exiftool/EXIFTOOL_LICENSE.txt`](resources/exiftool/EXIFTOOL_LICENSE.txt)
を見てください。ソースは <https://exiftool.org/> にあります。
