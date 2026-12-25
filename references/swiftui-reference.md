# SwiftUI 最小实现

令牌加最常用的组件，复制进一个共享文件后按项目改名。规则以 [SKILL.md](../SKILL.md) 和 [components.md](components.md) 为准，这里只是一种写法。

环境：iOS 17 起；`glassEffect` 需要用带 iOS 26 SDK 的 Xcode 编译。本片段从一个在用的实现里精简改名而来，精简后的版本没有编译过，接入后先编一次。

目录：令牌 · 页头 · 标题切换 · 点线与行 · 芯片与主按钮 · 操作层玻璃 · 组装示例

## 令牌

```swift
import SwiftUI

extension Color {
    init(inkHex hex: UInt32) {
        self.init(.sRGB,
                  red: Double((hex >> 16) & 0xFF) / 255,
                  green: Double((hex >> 8) & 0xFF) / 255,
                  blue: Double(hex & 0xFF) / 255)
    }
}

enum InkDot {
    /// 换品牌色只改这一行
    static let accent = Color(inkHex: 0x25D85C)

    static let paper = Color(inkHex: 0xFFFFFF)
    static let ink = Color(inkHex: 0x111111)
    static let mute = Color(inkHex: 0x9B9B9B)
    static let faint = Color(inkHex: 0xC6C6C6)
    static let fill = Color(inkHex: 0xF2F2F2)
    static let fillSoft = Color(inkHex: 0xF7F7F7)
    static let stroke = Color(inkHex: 0xE7E7E7)
    static let dot = Color(inkHex: 0xD6D6D6)
    static let night = Color(inkHex: 0x121212)
    static let nightMute = Color(inkHex: 0x7D7D7D)
    static let danger = Color(inkHex: 0xEC6253)

    static let page: CGFloat = 24
    static let rowGap: CGFloat = 12
    static let rowHeight: CGFloat = 56
    static let iconBox: CGFloat = 24
}
```

## 页头

```swift
/// 标题后的圆点：圆心在基线上方 16
struct InkTitleDot: View {
    var body: some View {
        Circle()
            .fill(InkDot.accent)
            .frame(width: 16, height: 16)
            .alignmentGuide(.firstTextBaseline) { $0[VerticalAlignment.center] + 16 }
            .accessibilityHidden(true)
    }
}

struct InkTitle: View {
    let text: String

    var body: some View {
        HStack(alignment: .firstTextBaseline, spacing: 8) {
            Text(text)
                .font(.system(size: 46, weight: .bold))
                .tracking(-1)
                .foregroundStyle(InkDot.ink)
                .lineLimit(1)
                .minimumScaleFactor(0.7)
                .accessibilityAddTraits(.isHeader)
            InkTitleDot()
        }
    }
}

/// 右上两行语境
struct InkHeaderMeta: View {
    let top: String
    let bottom: String

    var body: some View {
        VStack(alignment: .trailing, spacing: 1) {
            Text(top).foregroundStyle(InkDot.mute)
            Text(bottom).foregroundStyle(InkDot.mute.opacity(0.78))
        }
        .font(.system(size: 18, weight: .medium))
        .lineLimit(1)
        .padding(.top, 5)
        .accessibilityElement(children: .combine)
    }
}

/// 左边放 InkTitle 或 InkTitleSwitch，右边放 InkHeaderMeta 或一组圆钮（二选一）
struct InkScreenHeader<Title: View, Trailing: View>: View {
    @ViewBuilder var title: Title
    @ViewBuilder var trailing: Trailing

    var body: some View {
        HStack(alignment: .top, spacing: 12) {
            title
            Spacer(minLength: 0)
            trailing
        }
        .padding(.horizontal, InkDot.page)
    }
}
```

## 标题切换

词的顺序固定，圆点是同一个元素、只换位置，所以能滑过去。组件自己持有画面上的选中项，调用方怎么写回都不丢过渡。

```swift
struct InkTitleSwitch: View {
    let options: [String]
    @Binding var selection: Int
    @Environment(\.accessibilityReduceMotion) private var reduceMotion
    @State private var shown: Int

    private static let slide = Animation.spring(response: 0.35, dampingFraction: 0.85)
    private static let fade = Animation.easeInOut(duration: 0.2)

    init(options: [String], selection: Binding<Int>) {
        self.options = options
        self._selection = selection
        self._shown = State(initialValue: selection.wrappedValue)
    }

    private enum Element: Hashable {
        case word(Int)
        case dot
    }

    private var elements: [Element] {
        var elements = options.indices.map { Element.word($0) }
        if options.indices.contains(shown) { elements.insert(.dot, at: shown + 1) }
        return elements
    }

    var body: some View {
        HStack(alignment: .firstTextBaseline, spacing: 0) {
            ForEach(elements, id: \.self) { element in
                switch element {
                case .word(let index):
                    word(index).padding(.leading, index == 0 ? 0 : 18)
                case .dot:
                    InkTitleDot().padding(.leading, 6).zIndex(-1)
                }
            }
        }
        .fixedSize()  // 只用于两个短词
        .onChange(of: selection) { _, index in
            withAnimation(reduceMotion ? nil : Self.slide) { shown = index }
        }
    }

    private func word(_ index: Int) -> some View {
        Button {
            withAnimation(reduceMotion ? Self.fade : Self.slide) { selection = index }
        } label: {
            Text(options[index])
                .font(.system(size: 46, weight: .bold))
                .tracking(-1)
                .lineLimit(1)
                .foregroundStyle(index == shown ? InkDot.ink : InkDot.faint)
                .animation(reduceMotion ? Self.fade : Self.slide, value: shown)
                .contentShape(Rectangle())
        }
        .buttonStyle(.plain)
        .accessibilityAddTraits(index == selection ? [.isSelected, .isHeader] : [])
    }
}
```

## 点线与行

```swift
private struct InkHairline: Shape {
    func path(in rect: CGRect) -> Path {
        var path = Path()
        path.move(to: CGPoint(x: rect.minX + 0.75, y: rect.midY))
        path.addLine(to: CGPoint(x: rect.maxX, y: rect.midY))
        return path
    }
}

struct InkDottedDivider: View {
    var body: some View {
        InkHairline()
            .stroke(InkDot.dot,
                    style: StrokeStyle(lineWidth: 1.5, lineCap: .round, dash: [0, 7.5]))
            .frame(height: 1.5)
            .accessibilityHidden(true)
    }
}

/// 不带点击和分隔线，外层自己包 Button 并插入 InkDottedDivider
struct InkRow: View {
    var icon: String? = nil
    let title: String
    var detail: String? = nil          // 副行：长名称列表的状态放在这里开头
    var value: String? = nil           // 右端：值或定宽短信息
    var valueIsUserInput = false

    var body: some View {
        HStack(spacing: InkDot.rowGap) {
            if let icon {
                Image(systemName: icon)
                    .font(.system(size: 19, weight: .semibold))
                    .symbolRenderingMode(.monochrome)
                    .foregroundStyle(InkDot.faint)
                    .frame(width: InkDot.iconBox, alignment: .leading)
                    .accessibilityHidden(true)
            }
            VStack(alignment: .leading, spacing: 2) {
                Text(title)
                    .font(.system(size: 17, weight: .semibold))
                    .tracking(-0.2)
                    .foregroundStyle(InkDot.ink)
                if let detail {
                    Text(detail)
                        .font(.system(size: 14).monospacedDigit())
                        .foregroundStyle(InkDot.mute)
                }
            }
            .lineLimit(1)
            Spacer(minLength: 8)
            if let value {
                Text(value)
                    .font(.system(size: valueIsUserInput ? 17 : 15).monospacedDigit())
                    .foregroundStyle(valueIsUserInput ? InkDot.ink : InkDot.mute)
                    .lineLimit(1)
            }
        }
        .padding(.vertical, 8)
        .frame(maxWidth: .infinity, minHeight: InkDot.rowHeight, alignment: .leading)
        .contentShape(Rectangle())
    }
}
```

## 芯片与主按钮

```swift
extension View {
    /// 未选：默认。选中：isSelected。动作芯片：isAction。
    func inkChip(isSelected: Bool = false, isAction: Bool = false) -> some View {
        let shape = RoundedRectangle(cornerRadius: 14, style: .continuous)
        let weight: Font.Weight = isSelected ? .semibold : (isAction ? .medium : .regular)
        return self
            .font(.system(size: 15, weight: weight))
            .foregroundStyle(isSelected || isAction ? InkDot.ink : InkDot.mute)
            .lineLimit(1)
            .padding(.horizontal, 14)
            .frame(minHeight: 40)
            .background(isSelected ? InkDot.fill : InkDot.paper, in: shape)
            .overlay(shape.strokeBorder(isSelected ? Color.clear : InkDot.stroke, lineWidth: 1))
            .contentShape(Rectangle().inset(by: -2))
    }
}

struct InkPrimaryButtonStyle: ButtonStyle {
    func makeBody(configuration: Configuration) -> some View {
        Content(configuration: configuration)
    }

    private struct Content: View {
        let configuration: ButtonStyleConfiguration
        @Environment(\.isEnabled) private var isEnabled

        var body: some View {
            configuration.label
                .font(.system(size: 17, weight: .semibold))
                .foregroundStyle(isEnabled ? Color.white : InkDot.faint)
                .lineLimit(1)
                .padding(.horizontal, 16)
                .frame(maxWidth: .infinity, minHeight: 56)
                .background(isEnabled ? InkDot.ink : InkDot.fill,
                            in: RoundedRectangle(cornerRadius: 20, style: .continuous))
                .contentShape(Rectangle())
                .opacity(configuration.isPressed ? 0.82 : 1)
                .scaleEffect(configuration.isPressed ? 0.98 : 1)
                .animation(.easeOut(duration: 0.15), value: configuration.isPressed)
        }
    }
}
```

## 操作层玻璃

```swift
extension View {
    /// 只给浮在内容之上的控件。onMedia：压在照片上。
    @ViewBuilder
    func inkGlass<S: Shape>(in shape: S, onMedia: Bool = false) -> some View {
        if #available(iOS 26.0, *) {
            glassEffect(.regular.interactive(), in: shape)
                .background(Color.white.opacity(onMedia ? 0.3 : 0), in: shape)
        } else {
            background(InkDot.fill, in: shape)
        }
    }
}

/// 导航级 44，照片上 36。外层包 Button 或 Menu 并给无障碍名称
struct InkCircleIconLabel: View {
    let systemName: String
    var onMedia = false

    var body: some View {
        let diameter: CGFloat = onMedia ? 36 : 44
        Image(systemName: systemName)
            .font(.system(size: onMedia ? 13 : 17, weight: .semibold))
            .foregroundStyle(InkDot.ink)
            .frame(width: diameter, height: diameter)
            .inkGlass(in: Circle(), onMedia: onMedia)
            .contentShape(Circle().inset(by: onMedia ? -4 : 0))
    }
}
```

深色面上的圆钮这里没写：用深色外观的玻璃加白图标，做完在深色面上截图看。

## 组装示例

```swift
struct InkListScreen: View {
    @State private var tab = 0

    var body: some View {
        ScrollView {
            VStack(alignment: .leading, spacing: 12) {
                InkScreenHeader {
                    InkTitleSwitch(options: ["清单", "归档"], selection: $tab)
                } trailing: {
                    InkHeaderMeta(top: "星期五", bottom: "3 项")
                }

                VStack(spacing: 0) {
                    InkDottedDivider()
                    ForEach(["整理书架", "给植物浇水", "寄出明信片"], id: \.self) { name in
                        Button {} label: {
                            InkRow(icon: "circle.fill", title: name, value: "09:00")
                        }
                        .buttonStyle(.plain)
                        InkDottedDivider()
                    }
                }
                .padding(.horizontal, InkDot.page)
            }
        }
        .background(InkDot.paper)
        .tint(InkDot.ink)
    }
}
```

抽屉：在 sheet 内容最外层加 `.presentationCornerRadius(40)`、`.presentationDragIndicator(.visible)`、`.presentationBackground(InkDot.paper)`。
