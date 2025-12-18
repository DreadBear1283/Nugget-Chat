# iOS-Style Dark Mode Chat Application - Design Guidelines

## Design Approach & Framework

**Selected System:** Apple Human Interface Guidelines (iOS/macOS) with dark mode prioritization

**Rationale:** The user explicitly requested iOS-type design with dark mode. This utility-focused messaging application benefits from Apple's refined patterns for communication apps (Messages, FaceTime), emphasizing clarity, efficiency, and elegant simplicity.

**Core Principles:**
- Depth through layering and translucency
- Subtle shadows and blurs for visual hierarchy
- Minimal, purposeful animations
- Content-first design with generous whitespace
- Glass morphism effects for modals and overlays

## Typography System

**Font Family:** SF Pro Display (via CDN or system font stack)
```
Primary: -apple-system, BlinkMacSystemFont, 'SF Pro Display', 'Segoe UI', sans-serif
Monospace: 'SF Mono', Monaco, monospace (for codes)
```

**Type Scale:**
- Hero/Empty States: text-4xl (36px) font-semibold
- Screen Titles: text-2xl (24px) font-bold
- Section Headers: text-lg (18px) font-semibold
- Message Text: text-base (16px) font-normal
- Metadata (timestamps, online status): text-sm (14px) font-medium
- Labels/Captions: text-xs (12px) font-medium

**Line Height:** Use relaxed leading (leading-relaxed) for message content, normal for UI elements

## Layout & Spacing System

**Spacing Primitives:** Use Tailwind units of **2, 3, 4, 6, 8, 12, 16** for consistent rhythm
- Micro spacing: p-2, m-2 (8px) - between related elements
- Standard spacing: p-4, gap-4 (16px) - component internal padding
- Section spacing: p-6, py-8 (24px, 32px) - between distinct sections
- Large spacing: p-12, py-16 (48px, 64px) - major layout divisions

**Application Structure:**
Three-column layout for desktop, adaptive for mobile:
1. **Sidebar Left (w-72):** Server/channel list with search at top
2. **Middle Column (w-80 on desktop, full on mobile):** Active conversations/users list
3. **Main Content (flex-1):** Active chat thread with message input

**Viewport Behavior:**
- Desktop: Three-column layout, fixed sidebars, scrollable content areas
- Tablet: Two-column (collapsible sidebar), main content
- Mobile: Single column with slide-out navigation

## Component Library

### Navigation & Structure

**Server Sidebar:**
- Fixed left panel with translucent background
- Search bar at top (h-10, rounded-lg)
- Scrollable server list with visual separation between public/private
- Each server item: h-12, px-4, rounded-lg hover states
- "+" button for creating/joining servers (fixed at bottom)
- Active server indicator: subtle border-l-4

**Conversation List (Middle Panel):**
- Search/filter bar at top
- List items: h-16, px-4, with avatar (w-10 h-10 rounded-full)
- Online status dot (w-3 h-3 rounded-full, positioned absolute)
- Unread badge (rounded-full px-2 text-xs) on right
- Last message preview (text-sm truncate)

**Chat Header:**
- Fixed top bar: h-14, px-6
- Recipient name/server title (text-lg font-semibold)
- Online status indicator beside name
- Options menu (three dots) on right

### Messaging Components

**Message Bubbles:**
- Sender messages: rounded-2xl rounded-tr-md, max-w-md ml-auto
- Received messages: rounded-2xl rounded-tl-md, max-w-md mr-auto
- Padding: px-4 py-3
- Spacing between messages: space-y-2
- Timestamp: text-xs, mt-1, aligned to message side

**Message Input Area:**
- Fixed bottom bar: h-16, px-4
- Input field: rounded-full, h-10, px-4, flex-1
- Send button: w-10 h-10 rounded-full (icon only)
- Attachment button: w-8 h-8 (optional, left of input)

### Modals & Overlays

**Username Setup Modal (First Visit):**
- Centered overlay with glass morphism backdrop-blur-xl
- Modal card: max-w-md, rounded-2xl, p-8
- Title: text-2xl font-bold, mb-6
- Input field: h-12, rounded-lg, mb-4
- Primary button: h-12, w-full, rounded-lg

**Private Server Code Entry:**
- Similar modal treatment
- Code input: monospace font, letter-spacing-widest, text-center
- Visual feedback for valid/invalid codes

**Server Creation Modal:**
- Two-step wizard: Server name → Public/Private selection
- If private: Auto-generate shareable code display
- Code display: monospace, text-lg, selectable text, copy button

### Interactive Elements

**Buttons:**
- Primary: h-10 px-6 rounded-full font-semibold
- Secondary: h-10 px-6 rounded-lg font-medium with border
- Icon-only: w-10 h-10 rounded-full flex items-center justify-center
- All buttons: no hover/active states specified (handled by component)

**List Items:**
- Standard height: h-12 or h-16 depending on content density
- Hover: subtle background shift
- Active/Selected: border-l-4 indicator
- Rounded corners: rounded-lg

**Status Indicators:**
- Online: w-3 h-3 rounded-full (positioned with absolute/relative)
- Typing indicator: Three dots animation in message area
- Unread badge: rounded-full px-2 min-w-5 h-5 text-xs

## Icons

**Icon Library:** SF Symbols via Heroicons (closest web equivalent)
- Navigation: outline variant, w-6 h-6
- Actions: solid variant, w-5 h-5
- Status: mini variant, w-4 h-4

**Key Icons:**
- Servers: server, hashtag, lock (private), globe (public)
- Actions: plus, paper-airplane (send), paperclip, ellipsis-horizontal
- Status: wifi (online), clock (away)
- Navigation: chevron-left, magnifying-glass

## Images & Visual Assets

**User Avatars:**
- Default: Gradient circles with initials (first letter of username)
- Size variants: w-10 h-10 (lists), w-12 h-12 (chat headers), w-16 h-16 (profiles)
- Always: rounded-full with subtle border

**Empty States:**
- Centered illustrations: max-w-xs mx-auto
- Supporting text: text-center text-base
- Call-to-action button below
- Use simple line art or iconography (not photography)

**Server Icons:**
- Circular or rounded-square (rounded-lg) at w-10 h-10
- Generated gradient backgrounds if no custom icon

## Animations

**Minimal, Purposeful Motion:**
- Message send: Subtle slide-up fade-in (duration-200)
- Modal entry: Scale from 95% to 100% with fade (duration-300)
- Sidebar toggle: Slide transition (duration-200)
- Typing indicator: Gentle pulse animation
- Online status: Fade transition on change

**No Animations:**
- Button hovers (handled by component)
- Scroll-triggered effects
- Complex page transitions

## Accessibility & Responsiveness

**Touch Targets:** Minimum h-10 (40px) for all interactive elements
**Focus States:** Visible ring-2 ring-offset-2 on keyboard navigation
**Contrast:** Ensure text meets WCAG AA standards in dark mode
**Breakpoints:**
- Mobile: < 768px (single column)
- Tablet: 768px - 1024px (two column)
- Desktop: > 1024px (three column)

This design system creates a cohesive, modern iOS-style dark mode chat experience with clarity, hierarchy, and refined interactions throughout.