# Flutter

The same system in Dart. Read `system.md` first: the values here are its tokens.

Flutter's Material defaults are the opposite of this system on purpose: elevated cards, ripple splashes, 48px paddings, Roboto. Every one has to be turned off explicitly, which is what this file does. The button's capsule shape is the one thing it shares with Material; the white base, the 1px ink rule and the hard offset are what make it this system's button.

## 1. Tokens

```dart
import 'package:flutter/widgets.dart';

enum InkMode { carbon, paper, chalk }

@immutable
class InkTokens extends ThemeExtension<InkTokens> {
  const InkTokens({
    required this.mode,
    required this.paper,
    required this.paper2,
    required this.ink,
    required this.inkSoft,
    required this.inkMute,
    required this.rule,
    required this.rule2,
    required this.signal,
    required this.signalInk,
  });

  final InkMode mode;
  final Color paper;    // page background
  final Color paper2;   // raised surface, hover, wash
  final Color ink;      // foreground and the strongest fill
  final Color inkSoft;  // body copy
  final Color inkMute;  // meta, labels, disabled
  final Color rule;     // hairlines
  final Color rule2;    // borders that must read in daylight
  final Color signal;   // the one accent
  final Color signalInk; // text that sits on the signal

  // geometry
  static const double r = 4;      // inputs, chips
  static const double rBtn = 999; // buttons: capsule

  // the button's own pair: it does not flip with the theme
  static const Color btnBase = Color(0xFFFFFFFF);
  static const Color btnInk = Color(0xFF000000);
  static const double r2 = 8;
  static const double stamp = 3;
  static const double pad = 20;
  static const double gap = 16;
  static const double tap = 44;
  static const double rowH = 56;

  // motion
  static const Duration d1 = Duration(milliseconds: 120);
  static const Duration d2 = Duration(milliseconds: 180);
  static const Duration d3 = Duration(milliseconds: 260);
  static const Curve ease = Cubic(0.2, 0.8, 0.2, 1);
  static const Curve easeRoll = Cubic(0.6, 0, 0.2, 1);

  static const InkTokens paperTokens = InkTokens(
    mode: InkMode.paper,
    paper: Color(0xFFFFFFFF), paper2: Color(0xFFF5F3EF),
    ink: Color(0xFF000000), inkSoft: Color(0xFF333333), inkMute: Color(0xFF6B6B6B),
    rule: Color(0x24000000), rule2: Color(0x57000000),
    signal: Color(0xFFFF4A1C), signalInk: Color(0xFF000000),
  );

  static const InkTokens carbonTokens = InkTokens(
    mode: InkMode.carbon,
    paper: Color(0xFF000000), paper2: Color(0xFF0B0B0B),
    ink: Color(0xFFFFFFFF), inkSoft: Color(0xFFD6D6D6), inkMute: Color(0xFF8F8F8F),
    rule: Color(0x29FFFFFF), rule2: Color(0x6BFFFFFF),
    signal: Color(0xFFFF4A1C), signalInk: Color(0xFF000000),
  );

  static const InkTokens chalkTokens = InkTokens(
    mode: InkMode.chalk,
    paper: Color(0xFFF7F5F1), paper2: Color(0xFFEFECE5),
    ink: Color(0xFF14110E), inkSoft: Color(0xFF3A352F), inkMute: Color(0xFF6F685E),
    rule: Color(0x29140F0E), rule2: Color(0x5C140F0E),
    signal: Color(0xFFFF4A1C), signalInk: Color(0xFF000000),
  );

  static InkTokens of(InkMode m) => switch (m) {
        InkMode.carbon => carbonTokens,
        InkMode.chalk => chalkTokens,
        InkMode.paper => paperTokens,
      };

  @override
  InkTokens copyWith({InkMode? mode}) => InkTokens.of(mode ?? this.mode);

  @override
  InkTokens lerp(ThemeExtension<InkTokens>? other, double t) =>
      other is InkTokens && t > 0.5 ? other : this;
}

extension InkX on BuildContext {
  InkTokens get ink => Theme.of(this).extension<InkTokens>() ?? InkTokens.paperTokens;
}
```

Use `context.ink.signal` instead of a hex value anywhere in a widget. A mode switch is then one `themeMode`, and no screen hardcodes a colour.

## 2. Fonts

`pubspec.yaml`:

```yaml
flutter:
  fonts:
    - family: Archivo
      fonts:
        - asset: assets/fonts/Archivo-Bold.ttf
          weight: 700
        - asset: assets/fonts/Archivo-ExtraBold.ttf
          weight: 800
    - family: InterTight
      fonts:
        - asset: assets/fonts/InterTight-Regular.ttf
        - asset: assets/fonts/InterTight-SemiBold.ttf
          weight: 600
    - family: JetBrainsMono
      fonts:
        - asset: assets/fonts/JetBrainsMono-Regular.ttf
        - asset: assets/fonts/JetBrainsMono-SemiBold.ttf
          weight: 600
```

All three are free (SIL Open Font License). Manrope is a valid swap for Inter Tight if the product already uses it.

## 3. ThemeData

```dart
ThemeData inkTheme(InkTokens t) {
  final base = t.mode == InkMode.carbon ? Brightness.dark : Brightness.light;
  final scheme = ColorScheme(
    brightness: base,
    primary: t.signal, onPrimary: t.signalInk,
    secondary: t.ink, onSecondary: t.paper,
    error: t.signal, onError: t.signalInk,
    surface: t.paper, onSurface: t.ink,
  );

  return ThemeData(
    useMaterial3: true,
    brightness: base,
    colorScheme: scheme,
    scaffoldBackgroundColor: t.paper,
    canvasColor: t.paper,
    fontFamily: 'InterTight',
    splashFactory: NoSplash.splashFactory,        // no ripple anywhere
    highlightColor: const Color(0x00000000),
    splashColor: const Color(0x00000000),
    dividerColor: t.rule,
    visualDensity: VisualDensity.standard,
    extensions: [t],
    textTheme: TextTheme(
      displayLarge: TextStyle(fontFamily: 'Archivo', fontWeight: FontWeight.w800, fontSize: 56, height: 1.0, letterSpacing: -1.96, color: t.ink),
      titleLarge: TextStyle(fontFamily: 'Archivo', fontWeight: FontWeight.w700, fontSize: 24, height: 1.15, letterSpacing: -0.48, color: t.ink),
      titleMedium: TextStyle(fontFamily: 'InterTight', fontWeight: FontWeight.w600, fontSize: 17, height: 1.3, color: t.ink),
      bodyMedium: TextStyle(fontFamily: 'InterTight', fontSize: 15, height: 1.5, color: t.ink),
      bodySmall: TextStyle(fontFamily: 'InterTight', fontSize: 13, height: 1.45, color: t.inkSoft),
      labelSmall: TextStyle(fontFamily: 'JetBrainsMono', fontWeight: FontWeight.w600, fontSize: 10, letterSpacing: 1.4, color: t.inkMute),
    ),
    cardTheme: CardThemeData(
      elevation: 0,
      color: t.paper,
      surfaceTintColor: const Color(0x00000000),
      margin: EdgeInsets.zero,
      shape: RoundedRectangleBorder(
        borderRadius: BorderRadius.circular(InkTokens.r2),
        side: BorderSide(color: t.ink, width: 1),
      ),
    ),
    appBarTheme: AppBarTheme(
      elevation: 0,
      scrolledUnderElevation: 0,
      backgroundColor: t.paper,
      surfaceTintColor: const Color(0x00000000),
      centerTitle: false,                          // left aligned, always
      titleTextStyle: TextStyle(fontFamily: 'Archivo', fontWeight: FontWeight.w700, fontSize: 24, letterSpacing: -0.48, color: t.ink),
      iconTheme: IconThemeData(color: t.ink),
    ),
    dividerTheme: DividerThemeData(color: t.rule, thickness: 1, space: 1),
  );
}
```

`scrolledUnderElevation: 0` and `surfaceTintColor: transparent` are not optional: Material 3 tints and lifts a scrolled app bar, and that shadow is the fastest way to lose the flat look.

## 4. StampedButton

The button from the button skill, in Flutter. Press moves it into its own offset.

```dart
class StampedButton extends StatefulWidget {
  const StampedButton({
    super.key,
    required this.label,
    this.onPressed,
    this.variant = StampedVariant.secondary,
    this.expand = false,
    this.busy = false,
    this.icon,
  });

  final String label;
  final VoidCallback? onPressed;
  final StampedVariant variant;
  final bool expand;
  final bool busy;
  final IconData? icon;

  @override
  State<StampedButton> createState() => _StampedButtonState();
}

enum StampedVariant { primary, secondary, ghost, ink }

class _StampedButtonState extends State<StampedButton> {
  bool _down = false;

  @override
  Widget build(BuildContext context) {
    final t = context.ink;
    final on = widget.onPressed != null && !widget.busy;
    final stamp = _down && on ? 0.0 : InkTokens.stamp;

    final (bg, fg, border, shadow) = switch (widget.variant) {
      StampedVariant.primary => (t.signal, t.signalInk, t.ink, t.ink),
      StampedVariant.ink => (InkTokens.btnInk, InkTokens.btnBase, t.ink, t.ink),
      StampedVariant.ghost => (const Color(0x00000000), t.ink, t.rule2, const Color(0x00000000)),
      StampedVariant.secondary => (InkTokens.btnBase, InkTokens.btnInk, InkTokens.btnInk, t.ink),
    };

    return Semantics(
      button: true,
      enabled: on,
      label: widget.label,
      child: GestureDetector(
        onTapDown: on ? (_) => setState(() => _down = true) : null,
        onTapUp: on ? (_) => setState(() => _down = false) : null,
        onTapCancel: on ? () => setState(() => _down = false) : null,
        onTap: on
            ? () {
                HapticFeedback.selectionClick();
                widget.onPressed!();
              }
            : null,
        child: AnimatedContainer(
          duration: InkTokens.d2,
          curve: InkTokens.ease,
          height: 44,
          width: widget.expand ? double.infinity : null,
          padding: const EdgeInsets.symmetric(horizontal: 18),
          transform: Matrix4.translationValues(
            _down ? InkTokens.stamp : 0,
            _down ? InkTokens.stamp : 0,
            0,
          ),
          decoration: BoxDecoration(
            color: bg,
            borderRadius: BorderRadius.circular(InkTokens.rBtn),
            border: Border.all(color: border, width: 1),
            boxShadow: stamp == 0
                ? null
                : [BoxShadow(color: shadow, offset: Offset(stamp, stamp), blurRadius: 0, spreadRadius: 0)],
          ),
          child: Opacity(
            opacity: on ? 1 : 0.38,
            child: Row(
              mainAxisSize: widget.expand ? MainAxisSize.max : MainAxisSize.min,
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                if (widget.icon != null) ...[Icon(widget.icon, size: 16, color: fg), const SizedBox(width: 8)],
                Text(
                  widget.busy ? '${widget.label}…' : widget.label,
                  style: TextStyle(fontFamily: 'InterTight', fontWeight: FontWeight.w600, fontSize: 14, color: fg),
                ),
              ],
            ),
          ),
        ),
      ),
    );
  }
}
```

Notes that matter:

- `blurRadius: 0` is the whole system. A `BoxShadow` with any blur is the Material look coming back.
- `NoSplash.splashFactory` in the theme plus a plain `GestureDetector` here means no ripple on top of the stamp.
- `Semantics(button: true, label: ...)` keeps the button readable when the label is replaced by a spinner or a tick.
- Height 44 with `GestureDetector` gives no built-in padding; do not shrink it to fit a row. Wrap in `SizedBox` if a layout demands more.
- Focus: wrap the whole app in `Shortcuts`/`Focus` and add `Focus`-driven `border: Border.all(color: t.signal, width: 2)` for keyboard and switch-control users on tablets.

## 5. Small widgets

```dart
/// The label-and-rule device. Use it for every section break.
class SectionRule extends StatelessWidget {
  const SectionRule(this.label, {super.key});
  final String label;

  @override
  Widget build(BuildContext context) {
    final t = context.ink;
    return Padding(
      padding: const EdgeInsets.only(top: 32, bottom: 12),
      child: Row(
        children: [
          Text(label.toUpperCase(), style: TextStyle(fontFamily: 'JetBrainsMono', fontWeight: FontWeight.w600, fontSize: 10, letterSpacing: 1.4, color: t.inkMute)),
          const SizedBox(width: 12),
          Expanded(child: Container(height: 1, color: t.rule)),
        ],
      ),
    );
  }
}

/// Hairline list row: name left, mono meta right, rule underneath.
class InkRow extends StatelessWidget {
  const InkRow({super.key, required this.title, this.meta, this.onTap, this.leading});
  final String title;
  final String? meta;
  final VoidCallback? onTap;
  final Widget? leading;

  @override
  Widget build(BuildContext context) {
    final t = context.ink;
    return InkWell(
      onTap: onTap,
      splashFactory: NoSplash.splashFactory,
      highlightColor: const Color(0x00000000),
      child: Container(
        constraints: const BoxConstraints(minHeight: InkTokens.rowH),
        padding: const EdgeInsets.symmetric(vertical: 10),
        decoration: BoxDecoration(border: Border(bottom: BorderSide(color: t.rule, width: 1))),
        child: Row(
          children: [
            if (leading != null) ...[leading!, const SizedBox(width: 12)],
            Expanded(child: Text(title, maxLines: 1, overflow: TextOverflow.ellipsis, style: TextStyle(fontFamily: 'InterTight', fontWeight: FontWeight.w600, fontSize: 15, color: t.ink))),
            if (meta != null) Text(meta!, style: TextStyle(fontFamily: 'JetBrainsMono', fontSize: 11, letterSpacing: 0.6, color: t.inkMute)),
          ],
        ),
      ),
    );
  }
}

/// Hero number with a mono unit.
class HeroNumber extends StatelessWidget {
  const HeroNumber({super.key, required this.value, required this.unit});
  final String value;
  final String unit;

  @override
  Widget build(BuildContext context) {
    final t = context.ink;
    return Row(
      crossAxisAlignment: CrossAxisAlignment.baseline,
      textBaseline: TextBaseline.alphabetic,
      children: [
        Text(value, style: TextStyle(fontFamily: 'Archivo', fontWeight: FontWeight.w800, fontSize: 56, height: 0.92, letterSpacing: -2.5, color: t.ink, fontFeatures: const [FontFeature.tabularFigures()])),
        const SizedBox(width: 8),
        Text(unit.toUpperCase(), style: TextStyle(fontFamily: 'JetBrainsMono', fontSize: 11, letterSpacing: 0.6, color: t.inkMute)),
      ],
    );
  }
}
```

Field:

```dart
InputDecoration inkField(InkTokens t, {String? hint, String? error}) => InputDecoration(
      isDense: true,
      filled: true,
      fillColor: t.paper,
      hintText: hint,
      errorText: error,
      contentPadding: const EdgeInsets.symmetric(horizontal: 14, vertical: 12),
      hintStyle: TextStyle(fontFamily: 'InterTight', fontSize: 15, color: t.inkMute),
      errorStyle: TextStyle(fontFamily: 'JetBrainsMono', fontSize: 11, color: t.signal),
      enabledBorder: OutlineInputBorder(borderRadius: BorderRadius.circular(InkTokens.r), borderSide: BorderSide(color: t.rule2, width: 1)),
      focusedBorder: OutlineInputBorder(borderRadius: BorderRadius.circular(InkTokens.r), borderSide: BorderSide(color: t.ink, width: 2)),
      errorBorder: OutlineInputBorder(borderRadius: BorderRadius.circular(InkTokens.r), borderSide: BorderSide(color: t.signal, width: 1)),
      focusedErrorBorder: OutlineInputBorder(borderRadius: BorderRadius.circular(InkTokens.r), borderSide: BorderSide(color: t.signal, width: 2)),
    );
```

The label goes above the field in a mono `Text`, never as `labelText` inside the decoration: the floating Material label is the look this system is trying to avoid.

## 6. The twelve effects in Flutter

| Effect | Flutter approach | Watch out for |
|---|---|---|
| Magnetic | `Listener(onPointerMove)` → `Matrix4.translationValues` on an `AnimatedContainer`; offset the `BoxShadow` by the same vector | Clamp to 8px; ignore when `MediaQuery.disableAnimationsOf(context)` |
| Ink Flood | `ClipRRect` + `AnimatedAlign(alignment: Alignment.bottomCenter → center, heightFactor: 0 → 1)` over the label stack | Colour the label with the animated value, or it inverts too early |
| Stamp | `_down` state, `transform` + shadow offset, `--stamp` 6 | Do not also scale; the travel is the feedback |
| Collapse | `AnimatedContainer(width: 148 → 44)` with `AnimatedSwitcher` for the label and the plus | Keep the `Semantics` label; the text is gone |
| Lift | `AnimatedContainer` transform `Offset(-2,-2)` and shadow `7` on hover/press | Desktop only; on touch use press |
| Crop Marks | `CustomPainter` drawing four L-shaped paths outside the box | Paint outside bounds: `clipBehavior: Clip.none` |
| Flip | `AnimatedSwitcher` with `SlideTransition` (offset `Offset(0,1)` → zero) | Give the switcher a fixed-height `SizedBox` or the row jumps |
| Sweep | `AnimationController` + `CustomPaint` with a `skewX` transform, started on `onTapDown` | Clip with `ClipRRect`; stop and reset the controller on tap |
| Split | `AnimatedContainer` translate on two `Text`s with a 1px divider that scales | Two-word labels only |
| Underscore | `AnimatedContainer(height: 1)` with `Alignment` from the tap position, `width: 0 → full` | Set alignment from the local position, not the global one |
| Ledger | `TweenAnimationBuilder<double>` 0 → 1 driving a `FractionallySizedBox(widthFactor:)` and a `Timer.periodic` for the percentages | Cancel the timer in `dispose` |
| Confirm | `CustomPainter` with `PathMetric.extractPath(0, len * t)` for the drawn tick | Compute the metric once, not per frame |

Two shared rules:

- `MediaQuery.disableAnimationsOf(context)` (or `MediaQuery.of(context).disableAnimations`) replaces `prefers-reduced-motion`. Check it once per widget, not per frame.
- Anything driven by a controller must `dispose()` it, and any `Timer` must be cancelled, or the widget leaks on every screen change.

## 7. Pitfalls in this system

- `Card` with default theme shows a shadow: set `elevation: 0` and a border, or do not use `Card` at all.
- `ElevatedButton` and `FilledButton` bring elevation and ripple. Use `StampedButton` instead of restyling them.
- `ListTile` has a 56px default height and its own padding; build rows with `InkRow`.
- `Divider` adds space. Use `Border(bottom:)` on the row container for a true hairline.
- `TextField` with `filled: true` and no `border` shows Material's underline. Set all four `OutlineInputBorder` states.
- Text scaling: never fix a `Row` height around a `Text`. Let `Text` wrap or set `maxLines` with `overflow`.
- `SafeArea` at the root, plus `env(safe-area-inset-bottom)` equivalent: `MediaQuery.paddingOf(context).bottom` for bottom bars.
- `MediaQuery` `textScaler` above 1.3 will break any row with a fixed width and a mono label. Test at 1.3 before shipping.
