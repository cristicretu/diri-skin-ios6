# iOS 6 for Diri

A skin for [Diri](https://github.com/cristicretu/diri) that looks like Messages on a 2012 iPad: linen behind glossy balloons, silver bars, a ruled list with blue selection, ON and OFF switches, and blue glass alerts.

![Diri with the iOS 6 skin](preview.png)

## Install

This needs a Diri with the iOS 6 materials ([diri#1757](https://github.com/cristicretu/diri/pull/1757)). Older versions refuse it.

```sh
diri --plugin add cristicretu/diri-skin-ios6
```

1. Allow it in Settings > Plugins.
2. Choose iOS 6 in Settings > Appearance > Skin.

It asks for no permissions and runs no code.

## Colors

The main colors were sampled from iOS 6 screenshots. Code uses the default Xcode theme from the same period. iOS 6 had no terminal, so those colors are picked from the same sources and darkened to stay readable.

## License

MIT
