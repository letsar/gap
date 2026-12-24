# gap

![Gaps growing and shrinking in a Column and a Row][banner]

[![Pub version](https://img.shields.io/pub/v/gap?color=2A9D8F)][pub] [![Likes](https://img.shields.io/pub/likes/gap?color=2A9D8F)][pub] [![Downloads](https://img.shields.io/pub/dm/gap?color=2A9D8F)][pub] [![Sponsor](https://img.shields.io/badge/sponsor-%E2%9D%A4-E76F51)][sponsor]

**Add space between widgets without thinking about the direction.** `Gap(16)` is 16 pixels high in a `Column` and 16 pixels wide in a `Row`.

| Without `gap` | With `gap` |
| --- | --- |
| `const SizedBox(height: 16)` in a `Column` | `const Gap(16)` |
| `const SizedBox(width: 16)` in a `Row` | `const Gap(16)` |
| `const SliverToBoxAdapter(child: SizedBox(height: 16))` | `const SliverGap(16)` |

Turn a `Row` into a `Column` and your spacing still works.

## Installation

```shell
flutter pub add gap
```

## Quick start

```dart
Column(
  children: const [
    Text('Title'),
    Gap(8),
    Text('Subtitle'),
    Gap(24),
    Text('Body'),
  ],
)
```

`Gap` works in a `Row`, a `Column`, a `Flex`, a `Wrap`, a `WidgetSpan` and in scrollable widgets such as `ListView`.

> If all your gaps are the same, the `spacing` parameter of `Row` and `Column` (Flutter 3.27 and later) is enough. `Gap` is for when they are not.

## Pick the right gap

| Widget | Use it for |
| --- | --- |
| `Gap` | A fixed space. |
| `MaxGap` | A space that shrinks when there is not enough room, instead of overflowing. |
| `SliverGap` | A fixed space between slivers, in a `CustomScrollView`. |
| `AnimatedGap` | A `Gap` that animates when its size or color changes. |
| `SliverAnimatedGap` | The same, between slivers. |

### A gap that shrinks

```dart
Row(
  children: const [
    Text('Left'),
    MaxGap(200), // 200 pixels at most, less if there is no room.
    Text('Right'),
  ],
)
```

### A gap between slivers

```dart
CustomScrollView(
  slivers: [
    SliverList.list(children: const [Text('First list')]),
    const SliverGap(32),
    SliverList.list(children: const [Text('Second list')]),
  ],
)
```

### A gap that animates

```dart
AnimatedGap(
  isExpanded ? 48 : 8,
  duration: const Duration(milliseconds: 300),
  curve: Curves.easeOut,
)
```

### A gap with a color

A gap is invisible by default. To color it, give it a size in the other direction with `crossAxisExtent`, or use `Gap.expand` to fill it:

```dart
Column(
  children: const [
    Text('Above'),
    Gap.expand(4, color: Colors.teal),
    Text('Below'),
  ],
)
```

See the [API reference][api] and the [example app][example] for more.

## Support this package

I'm [Romain](https://github.com/letsar), and I maintain this package in my free time. If it saves time for you or your company, you can [sponsor me on GitHub][sponsor] or [buy me a coffee][coffee]. It gives me more time to answer issues, review pull requests and keep up with new Flutter versions.

You may also like my other packages: [flutter_slidable](https://pub.dev/packages/flutter_slidable) (swipe actions for list items), [flutter_staggered_grid_view](https://pub.dev/packages/flutter_staggered_grid_view) (masonry, quilted and other grids), [flutter_sticky_header](https://pub.dev/packages/flutter_sticky_header) (sticky headers for slivers), [overflow_view](https://pub.dev/packages/overflow_view) (show what fits, count the rest).

## Contributing

Found a bug or missing a feature? [Open an issue][issues]. [Pull requests][pulls] are welcome too. The [changelog][changelog] lists what is new in each version.

<!-- Links -->
[banner]: https://raw.githubusercontent.com/letsar/gap/assets/banner.gif
[pub]: https://pub.dev/packages/gap
[api]: https://pub.dev/documentation/gap/latest/
[example]: https://github.com/letsar/gap/tree/master/example
[changelog]: https://github.com/letsar/gap/blob/master/CHANGELOG.md
[issues]: https://github.com/letsar/gap/issues
[pulls]: https://github.com/letsar/gap/pulls
[sponsor]: https://github.com/sponsors/letsar
[coffee]: https://www.buymeacoffee.com/romainrastel
