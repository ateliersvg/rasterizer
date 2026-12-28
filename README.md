<h1 align="center">
  <img src=".github/atelier-rasterizer.svg" alt="Atelier Rasterizer">
</h1>

<p align="center">Convert SVG to PNG from PHP with resvg or rsvg-convert.</p>

<p align="center">
  <img alt="PHP Version" src="https://img.shields.io/badge/PHP-8.3%2B-a86cf0?labelColor=14141c">
  <img alt="Version" src="https://img.shields.io/packagist/v/atelier/rasterizer?label=Version&labelColor=14141c&color=a86cf0">
  <img alt="Tests" src="https://img.shields.io/github/actions/workflow/status/ateliersvg/rasterizer/CI.yml?branch=main&label=Tests&labelColor=14141c&color=a86cf0">
  <img alt="PHPUnit" src="https://img.shields.io/badge/PHPUnit-12%20%7C%2013-a86cf0?labelColor=14141c">
  <img alt="PHPStan" src="https://img.shields.io/badge/PHPStan-max-a86cf0?labelColor=14141c">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-a86cf0?labelColor=14141c">
</p>

```php
use Atelier\Rasterizer\Rasterizer;
use Atelier\Rasterizer\Svg\SvgInput;

Rasterizer::create()
    ->rasterize(SvgInput::fromFile('card.svg'))
    ->save('card.png');
```

**[Adapters](#adapters) · [Resizing](#resizing) · [SVG input](#svg-input) ·
[PNG output](#png-output) · [Testing](#testing) · [Documentation](#documentation)**

## Installation

```bash
composer require atelier/rasterizer
```

Requires PHP 8.3 or later and either `resvg` or `rsvg-convert` on the host.

```bash
brew install resvg          # macOS
apt install librsvg2-bin    # Debian, Ubuntu
```

See [Installation](docs/installation.md) for other platforms.

## Adapters

`Rasterizer::create()` looks for `resvg` first, then `rsvg-convert`. Select an adapter
explicitly if the same binary should handle every render. Results can differ between engines.

| Adapter | Select explicitly | Background option | With both width and height |
|---|---|---|---|
| [resvg](docs/adapters/resvg.md) | `Rasterizer::resvg()` | `--background` | Uses the binary's sizing rules. The adapter ignores `keepAspectRatio`. |
| [rsvg-convert](docs/adapters/rsvg-convert.md) | `Rasterizer::rsvgConvert()` | `--background-color` | Passes `--keep-aspect-ratio` when `keepAspectRatio` is true (the default). |

Both adapters produce PNG. See [Adapters](docs/adapters/overview.md) to implement
another output format.

## Rendering

### Resizing

Resize the PNG to 1,200 pixels wide.

```php
use Atelier\Rasterizer\Bitmap\BitmapOptions;

Rasterizer::create()
    ->rasterize(SvgInput::fromFile('card.svg'), new BitmapOptions(width: 1200))
    ->save('card-large.png');
```

See [Options](docs/options.md) for scaling, background color and timeouts.

### SVG input

Pass SVG markup or a `Stringable` object directly. Use `SvgInput::fromFile()` for a
file path or `SvgInput::fromStream()` for an open PHP stream.

With `atelier/barcode` installed, you can also turn a QR code into a PNG.

```php
use Atelier\Barcode\QrCode;
use Atelier\Rasterizer\Rasterizer;

$svg = QrCode::create('https://ateliersvg.com')
    ->size(240)
    ->render();

Rasterizer::create()
    ->rasterize($svg)
    ->save('qr.png');
```

### PNG output

Use `save()` to write a file or read the PNG bytes from the `contents` property.
The result also reports the width, height, format and MIME type. Both adapters
clean up their temporary files after conversion.

## Testing

Use a test adapter to check how your application handles the bitmap result
without launching a binary. See [Testing](docs/testing.md).

## Documentation

- [Install a rendering engine](docs/installation.md)
- [Convert an SVG file or string](docs/usage.md)
- [Choose an adapter](docs/adapters/overview.md)
- [Set the output size and background](docs/options.md)
- [Test with a substitute adapter](docs/testing.md)

[Full documentation](https://ateliersvg.com/rasterizer/)

## Contributing

[Report a bug or suggest a feature](https://github.com/ateliersvg/rasterizer/issues/new)
or [open a pull request](https://github.com/ateliersvg/rasterizer/pulls).

Run the checks before submitting a change.

```bash
composer qa
```

Please add tests for your changes and update the documentation where needed.

## License

Atelier Rasterizer is released under the [MIT License](LICENSE).
