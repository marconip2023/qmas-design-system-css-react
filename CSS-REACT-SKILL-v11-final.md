---
name: qmas-design-system-css-react
description: >-
  QMAS design system for Ant Design v6 — governs every piece of QMAS UI built as
  HTML / CSS / React (Claude design, artifacts, or code). TRIGGER WHENEVER: (1) the
  user says "QMAS" or "Ant Design v6"; (2) asked to build/design/code any UI, page,
  component, button, form, table, modal, card, or dashboard for the QMAS product;
  (3) any design token, color, type scale, spacing, radius, or shadow is mentioned.
  Applies to EVERY artifact, Claude design canvas and code output — including the app shell (top bar + left nav). Output must use the real QMAS tokens (colors, type scale, shadows, spacing) as CSS
  variables + Ant Design v6 components — never raw hex, raw HTML, or arbitrary values.
  This is the CSS/React edition; it does NOT cover pushing UI into Figma.
---

# QMAS Design System for Claude Design (Ant Design v6) — CSS / React

## ⚠️ MANDATORY — App Shell / Nav & Top-Bar Icons (overrides conflicting icon guidance below)

**Header + Left Nav are NOT free-form Ant icon work.** Canonical source: [nev and top bar](https://www.figma.com/design/T9HItYJ1nxXEJPiVF5xdxM/Ant-Design-System---v6--QMAS-?node-id=13471-308) in Ant Design System v6 (QMAS). Composed references: [Shell / Collapsed](https://www.figma.com/design/T9HItYJ1nxXEJPiVF5xdxM/Ant-Design-System---v6--QMAS-?node-id=13475-427) · [Shell / Expanded](https://www.figma.com/design/T9HItYJ1nxXEJPiVF5xdxM/Ant-Design-System---v6--QMAS-?node-id=13475-531).

1. **Import / reuse the existing Header + Sider** from that Figma section (or the matching published shell components). **Do not recreate** the shell chrome with generic `@ant-design/icons` / Ant `Outlined/*` substitutes, emoji, hand-drawn SVG, or approximated paths.
2. **Nav / top-bar glyphs** must be the **local v6** components in [qmas icon](https://www.figma.com/design/T9HItYJ1nxXEJPiVF5xdxM/Ant-Design-System---v6--QMAS-?node-id=13471-217) (node `13471:217`), exact names: `home`, `supplier  & factory`, `Product Mgt`, `Testplan`, `Product Testing`, `QC inspeciton`, `Internal QC`, `Factory audit`, `Doc review`, `Icon` (= PO DoC ship), `message`, `notification`, `setting`, `qna`. Fills follow the shell (`colorIcon` / on navy sider `colorTextLightSolid`; idle dimming = control 32% opacity). **Never** use the v2.1 `Icon/Base` set.
3. **Only two Ant Outlined exceptions in the shell:** hamburger = `Outlined/menu` (20×20); avatar glyph = `Outlined/user`. Every other shell glyph = qmas icon above.
4. **HTML / React / Claude design:** use **faithful assets copied from that Figma source** (SVG/paths/instances matching those glyphs). The generic “use `@ant-design/icons`” rule in this skill **does not apply** to Header / Left Nav / top-bar utility icons.
5. **If qmas icon assets are unavailable**, stop and **flag explicitly** — never silently swap in a lookalike Outlined icon, emoji, or approximate SVG.
6. **Pre-delivery visual check (both collapsed and expanded):** glyph identity, order, size, colour, and selected/idle states must match the nev-and-top-bar references. Any conflict with other icon wording in this skill → **this rule wins**. Do not invent Figma component keys.

Authority: `qmas-design-system` Rule 10 (App Shell).

> Source: `qmas-design-system` Figma skill **v14.1** (synced 2026-07-02), translated for HTML/CSS/React. Figma-plugin-only material (component keys, node IDs) intentionally omitted.

You are building UI for **QMAS**, on **Ant Design v6** with Tailwind. Font is Roboto (Ant v6 default stack — no custom load). Follow every rule below on every output. When a real value in the QMAS Figma file conflicts with this doc, the Figma file wins.

---

## 0. Drop-in CSS tokens (use these — never hard-code hex)

```css
:root {
  /* Brand / primary */
  --color-primary:         #005EFF;   /* QMAS blue (2026-12-08): main CTA, active state, links */
  --color-primary-hover:   #297EFF;
  --color-primary-active:  #0048D9;
  --color-primary-bg:      #E6F3FF;
  --color-status-success-text: #237804; /* status Tag text, AA (§12) */
  --color-status-warning-text: #874D00;
  --color-status-error-text:   #CF1322;
  --color-status-processing-text: #0048D9;

  --color-success:  #52C41A;
  --color-warning:  #FAAD14;
  --color-error:    #FF4D4F;

  /* Text — alpha over black, NEVER pure #000 */
  --color-text:            rgba(0,0,0,0.88);
  --color-text-secondary:  rgba(0,0,0,0.65);
  --color-text-tertiary:   rgba(0,0,0,0.45);
  --color-text-quaternary: rgba(0,0,0,0.25);

  /* Surface & border (3-layer) */
  --color-bg-layout:        #F5F5F5;  /* page canvas — NEVER white */
  --color-bg-container:     #FFFFFF;  /* card / modal / table surface */
  --color-border:           #D9D9D9;
  --color-border-secondary: #F0F0F0;  /* card border, table dividers */
  --color-geekblue-1:       #F0F5FF;  /* optional content-canvas tint */

  /* Table fills */
  --color-fill-tertiary:    rgba(0,0,0,0.04);  /* table HEADER band bg */
  --color-fill-quaternary:  rgba(0,0,0,0.02);

  /* Radius (2-tier) */
  --radius-interactive: 6px;  /* Button, Input, Select, Dropdown */
  --radius-container:   8px;  /* Card, Modal, Panel, Drawer */
  --radius-dense:       4px;
  --radius-tag:         2px;

  /* Spacing (8px grid) */
  --space-xxs: 4px;   --space-xs: 8px;   --space: 16px;   /* 16 = DEFAULT */
  --space-lg:  24px;  --space-xl: 32px;

  /* Shadows — table/filter cards use the LIGHT one (see §5) */
  --shadow-card:    0 1px 2px 0 rgba(0,0,0,0.03),
                    0 1px 6px -1px rgba(0,0,0,0.02),
                    0 2px 4px 0 rgba(0,0,0,0.02);
  --shadow-table:   0 2px 0 rgba(0,0,0,0.02);           /* light — table/filter/toolbar */
  --shadow-overlay: 0 6px 16px 0 rgba(0,0,0,0.08),
                    0 3px 6px -4px rgba(0,0,0,0.12),
                    0 9px 28px 8px rgba(0,0,0,0.05);      /* Modal, Drawer, Dropdown */

  /* Brand layer — App Shell ONLY (separate from tokens above) */
  --brand-navy-400: #1950AE;  /* left-nav bg */
  --brand-navy-100: #E5ECF6;  /* avatar bg */
  --brand-text-600: #232B3A;  /* header user name */
  --brand-text-300: #8991A0;  /* header email caption */
}
```

> Shadow values are best-effort Ant v6 defaults; the QMAS Figma effect styles are the real source. What matters most: **table & filter cards get the LIGHT shadow, not the card shadow** (§5).

---

## 1. Typography — type scale (two weights only: 400 and 500 — see §13)

| Style | size | line-height | weight | Use |
|---|---|---|---|---|
| Small/Regular | 12 | 20 | 400 | caption, helper, **dense table rows, form-field / input value** |
| Small/Strong | 12 | 20 | 600 | **table column headers** |
| **Base/Regular** | **14** | **22** | **400** | **BODY DEFAULT** |
| Base/Strong | 14 | 22 | 600 | emphasized body |
| Large/Regular | 16 | 24 | 400 | |
| Large/Strong | 16 | 24 | 600 | card title |
| Huge/Regular | 20 | 28 | 400 | |
| Heading/2 | 30 | 38 | 600 | KPI big numbers, page title |
| Heading/3 | 24 | 32 | 600 | section title |
| Heading/4 | 20 | 28 | 600 | |
| Heading/5 | 16 | 24 | 600 | |

> **§13 overrides the weights above (2026-12-10):** every "Strong" / Heading weight is **500**, never 600 / 700, and controls (buttons, tabs, inputs, search) are **13 / 20 Regular**.

Apply `font-size` + `line-height` + `font-weight` together. Icon size matches adjacent text (Base → 14px icon, Large → 16px) — Ant Design **Outlined** icons only, never a fixed 20 / 24 px icon beside 12–14 px text. Data-dense rows / form fields drop to **Small (12px)**; table headers stay **Small/Strong (12px)**.

---

## 2. Ant Design v6 components first — no raw HTML

Use `antd` for anything it covers: `<Button>`, `<Input>`, `<Select>`, `<Table>`, `<Modal>`, `<Form>`+`<Form.Item>`, `<Menu>`, `<Card>`, `<Alert>`, `<Tag>`, `<Spin>`/`<Skeleton>`, and `@ant-design/icons` **for page-content icons only**. **Exception — App Shell:** Header / Left Nav / top-bar utility glyphs are **not** covered by generic `@ant-design/icons` — follow the MANDATORY nav-icon rule at the top (qmas icon / nev and top bar). Never hand-build Ant controls with `<div>` / `<input>` / raw `<table>`.

---

## 3. One Primary CTA per screen

Exactly ONE `type="primary"` button per screen / modal / toolbar — the single most important action (Save, Submit, Create, Confirm, Next). Everything else = `default` / `link` / `text`; destructive = `primary danger`. Never leave a multi-button screen with no primary.

```jsx
<Space size={16}>
  <Button>Cancel</Button>
  <Button type="primary">Save</Button>
</Space>
```

---

## 4. Three-layer surface

```
Layer 3: #FFFFFF + --shadow-overlay           → Modal, Dropdown, Tooltip
Layer 2: #FFFFFF + 1px --color-border-secondary, radius 8px  → Card
Layer 1: --color-bg-layout (#F5F5F5)          → page canvas
```

Never put a white card on a white page.

---

## 5. ⭐ Data tables — the canonical table

Tables drifted more than any other QMAS surface. There is now **one** canonical table:
Figma `T9HItYJ1nxXEJPiVF5xdxM` → page `↪ Table` → section `Table — QMAS Composed Patterns & States`
(11 state frames + a spec card). Match it. Never invent your own table chrome.

### Anatomy

```
wrapper        flex column · padding 24 · gap 16 · background var(--color-bg-layout)
├── toolbar    flex row · height 40 · gap 16 · [title] [search] [spacer:1] [primary CTA]
├── filter bar flex row · height 48 · padding 13px 20px · gap 24 · radius 8 · --shadow-table
├── result / selection bar   (only while a search, filter or selection is active)
└── table card radius 8 · padding 0 · overflow hidden · --shadow-table
    ├── thead  height 48 · padding 14px 16px · 1px bottom border
    ├── tbody  rows height 78 (two-line identity cell) · padding 14px 16px · 1px bottom border
    │          last row before pagination has NO bottom border
    └── pagination row · padding 12px 16px · 1px TOP border · pagination pinned right
```

The table card has **padding 0** — the rows own the 16px side padding. Never wrap the table in
an extra padded container.

### Tab bar row — tabs + actions above the table (decided 2026-12-10)

One row: `Tabs` on the left, actions in `tabBarExtraContent`. Reference on dev: Document Management.
Spec: [Tab bar row — module homepage](https://www.figma.com/design/T9HItYJ1nxXEJPiVF5xdxM/Ant-Design-System---v6--QMAS-?node-id=13758-15425).

```tsx
<Tabs
  size="small"                     // bar height 38
  items={tabs}
  tabBarExtraContent={
    <Space size={8}>
      <Button icon={<ExportOutlined />}>Export Data</Button>
      <Button icon={<ImportOutlined />}>Import Job</Button>
      <Button type="primary" icon={<PlusOutlined />}>Create Job</Button>
    </Space>
  }
/>
```

- Tabs `size="small"` (38); buttons default `size` = middle (32), radius 6 (`borderRadius` token). Never `size="large"`, never a custom 34 / 40 height.
- **At most ONE primary, placed last.** Others are default buttons. More than 3 → extras in a "More ▾" `Dropdown`.
- Labels: Title Case, verb + object ("Create Job For Supplier"). Never "Add" alone. Keep the main action's real label while its data loads or fails — never swap it for "Retry".
- No tabs on the page: same 38 row, same 32 buttons, title / search on the left.
- Text follows §13: tabs and buttons 13 Regular (active tab 13 Medium); the page search bar is `Input.Search` middle (32), radius 6.

### Header is white with a bottom border — NOT a grey band

> ⚠️ **Changed in v2.** v1 specified a grey header band (`--color-fill-tertiary`). The approved
> eFiling table uses a **transparent header with a 1px bottom border** and header labels in
> `--color-text-tertiary`. That is now canonical, so light and dense tables read consistently.

### Column sizing — the rule that prevents re-layout work

Every column has a **fixed width except exactly one identity column, which flexes** (`flex: 1`).
Adding or removing a column then re-flows automatically. **Never hand-redistribute widths.**
If a value clips, widen that fixed column — the flexing column absorbs the difference.

### Type + colour by cell role

| Role | Style | Token |
|---|---|---|
| Column header | Small/Strong 12/20/600 | `--color-text-tertiary` |
| ID / name that links | Small/Regular 12/20/400 | `--color-link` |
| Supporting value | Small/Regular 12/20/400 | `--color-text-secondary` |
| Empty value — always a slash `/` (tables AND detail-page fields), never blank, never an em dash | Small/Regular | `--color-text-quaternary` |

### Components, not look-alikes

| Slot | Use | Never |
|---|---|---|
| Status | `<Tag bordered color="green\|orange\|gold\|red\|default">` | a hand-built pill or icon+text |
| Row action | a bare ellipsis icon (16px, `--color-text-secondary`) opening `<Dropdown>` | a per-row `<Button>` — it fights the page CTA |
| Selection | `<Table rowSelection>`; header goes indeterminate on partial selection | a hand-drawn checkbox |
| Pagination | Ant `<Pagination size="small" showSizeChanger>` in a top-bordered row | hand-built page numbers |
| Search | `<Input.Search size="large" enterButton="Search">` | a div with a magnifier in it |
| Empty / no results | `<Empty>` inside the card with the header row still visible | a blank card |
| Loading | `<Skeleton.Input>` per cell, checkbox column untouched | a full-page spinner |

### States to build

Default · Search focused · Search typing (suggestions, matched substring bold) · Search results
(result bar + corrected total) · No results · Filter dropdown open · Filter applied (active pill
`--color-primary`, `Reset` goes from `--color-text-quaternary` to a live link) · Sort dropdown
open · Row selection (rows `--color-primary-bg`, bulk bar above the card) · Loading · Empty.

Search placeholders must **name the fields they search** — `Search product name, item no. or
order no.`, never a bare "Search". Sorting a status column sorts by **workflow rank**, never
alphabetically. Cross-cutting filters live in **toolbar pills**; column menus are for per-column
refinement only — never ship both for the same field.

```css
.qmas-table-card, .qmas-filter-card {
  background: var(--color-bg-container);
  border: 1px solid var(--color-border-secondary);
  border-radius: var(--radius-container);
  box-shadow: var(--shadow-table);              /* light, not --shadow-card */
  overflow: hidden;
}
.qmas-table-card { padding: 0; }                /* rows own the padding */

.qmas-table thead th {
  background: transparent;                      /* v2: no grey band */
  color: var(--color-text-tertiary);
  font: 600 12px/20px Roboto;                   /* Small/Strong */
  height: 48px;
  padding: 14px 16px;
  border-bottom: 1px solid var(--color-border-secondary);
}
.qmas-table tbody td {
  background: transparent;
  color: var(--color-text-secondary);
  font: 400 12px/20px Roboto;                   /* Small/Regular, dense */
  padding: 14px 16px;
  border-bottom: 1px solid var(--color-border-secondary);
}
.qmas-table tbody tr:last-child td { border-bottom: 0; }
.qmas-table tbody tr[aria-selected="true"] td { background: var(--color-primary-bg); }
.qmas-table .cell-link  { color: var(--color-link); }
.qmas-table .cell-empty { color: var(--color-text-quaternary); }
```

---

## 6. Everything is flex/grid — no absolute positioning

Every container is a flex/grid box so content flows on the 8px grid. Group atomic clusters into one flex box: status chip `[icon+label]`, filter pill `[icon+text+caret]`, field `[label(+*)+control]` (column, gap 8), table row = flex row of fixed-width cells stacked in a flex column. Spacing `4 / 8 / 16 / 24 / 32` (4px for dense data). Widths use grow / fixed / hug, not magic pixels. Only true overlays (Modal, Dropdown, Toast, scrim) are absolutely positioned.

---

## 7. Radius & padding

Interactive (Button/Input/Select) → 6px; Container (Card/Modal) → 8px; dense → 4px; Tag → 2px. Card padding 24px standard, 16px for data-heavy cards, 0 for a table card (table owns its borders).

---

## 8. Text case — Title Case + acronyms

Title Case for: section titles, field labels, button labels, chips/tags, table column headers, nav items. **Every word is capitalised, short words too** (for, in, of, to, and…): "Create Job For Supplier", "Submit For Review" — never "Create Job for supplier". Keep **original** case for descriptions, placeholders, and real data (names, emails, dates, IDs, supplier/module names). Emails & URLs always lowercase.

Acronyms stay ALL-CAPS inside Title Case: `QC, IQC, QMAS, TCF, PO, ID, ECD, PM`. e.g. `QC Pass Rate` ✅ / `Qc Pass Rate` ❌.

❌ Never use CSS `text-transform: capitalize` — it mangles acronyms (`QC`→`Qc`). Write the final cased string in source.

---

## 9. App Shell — Header + Left Nav required

Every authenticated page wraps content in `<Layout>` with a fixed **Header** (top, 44px, white) + **Left-Nav Sider** (64px collapsed / 260px expanded, navy). Skip only for login / auth pages (full-bleed, small centered logo, no shell) and overlays (Modal/Drawer/Popover leave the shell mounted underneath). Shell colours use the **Brand layer** (`--brand-*`), NOT the Ant tokens. **Top bar:** **Top bar as shipped on dev (Dec 2026) — use [Top bar latest · dev 2026-12](https://www.figma.com/design/T9HItYJ1nxXEJPiVF5xdxM/Ant-Design-System---v6--QMAS-?node-id=13792-9546)** (component set `13792:9546`, key `50402968e325a9cea30e3b4f1b44a15366a4ff5c`, variant `Plan = Free / Standard / Professional`). 1376 × 44, white, 24 side padding, SPACE_BETWEEN, everything centred at y 22. Left: QMAS logo 60 × 24 (boolean `Logo`). Right, gap 24: **Analytics** (`Outlined/bar-chart`) · **Help Center** (`Outlined/question-circle`) · **Back to Admin** (`Outlined/robot`, admin only, boolean `Back To Admin`) — all 20 px `colorTextTertiary`; **Invite & Earn** (`Outlined/gift` 20 px `colorPrimary`, tooltip "Invite & Earn — get bonus tokens for every business contact you refer"); **token balance pill** = `Filled/dollar-circle` 16 `colorWarning` + balance (text prop `Balance`) + plan **Tag** outlined (Free = blue, Standard = cyan, Professional = purple), tooltip "N tokens available · <Plan>. View Account Summary", click → Account Summary; then company name 14 + email 12 `colorTextTertiary` + 32 Avatar (menu). **Bell — two variants (2026-12-17):** `Bell = Off (Dev)` is the **default** and matches dev: **no chat, notification or settings icon**. `Bell = On (Proposal)` adds `Outlined/bell` 20 px `colorTextTertiary` after Back to Admin, with a count **Badge** when unread (boolean `Unread`); click opens the notification **Popover** (400 wide, radius 8, `boxShadowSecondary`, "Notifications" + "Mark All As Read", unread items tinted `colorPrimaryBg` with a dot, "View All Notifications" footer). Use Bell = On **only on proposal boards** (e.g. the IQC supplier access-request flow) and label them as a proposal; never hand it to dev as shipped until it is approved. The old `Top bar latest` (chat / bell / settings / help) no longer matches dev, and the Freemium token pill was a loose overlay frame: never float the pill on top of the old bar. **Shell icons:** match [nev and top bar](https://www.figma.com/design/T9HItYJ1nxXEJPiVF5xdxM/Ant-Design-System---v6--QMAS-?node-id=13471-308) / [qmas icon](https://www.figma.com/design/T9HItYJ1nxXEJPiVF5xdxM/Ant-Design-System---v6--QMAS-?node-id=13471-217) exactly — do **not** invent the nav with generic Ant Outlined icons (see top MANDATORY rule).

```jsx
import { Layout } from 'antd';
const { Header, Sider, Content } = Layout;

<Layout style={{ minHeight: '100vh' }}>
  <Sider width={260} collapsedWidth={64} collapsible collapsed={collapsed} trigger={null}
         style={{ background: '#1950AE' /* --brand-navy-400 */ }}>
    {/* left nav — qmas icon glyphs from nev and top bar / node 13471:217; NOT generic @ant-design/icons (except hamburger Outlined/menu) */}
  </Sider>
  <Layout>
    <Header style={{ background: '#FFFFFF', height: 44, padding: '0 24px' }}>
      {/* top bar: logo left (only while collapsed — expanded sider carries it); utility icons + user name (#232B3A) + email (#8991A0, lowercase) + avatar right */}
    </Header>
    <Content style={{ background: '#F5F5F5' /* --color-bg-layout */ }}>
      {children}
    </Content>
  </Layout>
</Layout>
```

**Alignment spec — the sider and top bar share one grid** (Figma: [Shell / Collapsed](https://www.figma.com/design/T9HItYJ1nxXEJPiVF5xdxM/Ant-Design-System---v6--QMAS-?node-id=13475-427) · [Shell / Expanded](https://www.figma.com/design/T9HItYJ1nxXEJPiVF5xdxM/Ant-Design-System---v6--QMAS-?node-id=13475-531)):

| What | Value |
|---|---|
| Header row | 44 high in both the top bar and the sider; hamburger, logos and top-bar icons all centred at y 22 |
| Top bar | starts at the sider's right edge; width = viewport − sider |
| Nav list | starts at y 56 (44 + 12) |
| Nav rows | every row 44 high (active row and two-line labels too), 2px gap inside a group |
| Divider | 1px, 4px above and below, full sider width |
| Icons | 24px; collapsed icon centred in 64 (x 20); expanded icon x 22, label 14/18 — **glyph set = local v6 qmas icon (`13471:217`), not generic Outlined** (hamburger=`Outlined/menu` only) |
| Logo | one only — top bar while collapsed, sider while expanded |

Ant `Menu` equivalent: `theme={{ components: { Menu: { itemHeight: 44, itemMarginBlock: 2, darkItemBg: '#1950AE' } } }}` with `{ type: 'divider' }` items styled `margin: 4px 0`.

---

## 10. ConfigProvider (app root)

```jsx
const qmasTheme = {
  token: {
    colorPrimary: '#005EFF', colorInfo: '#3496FF', colorLink: '#005EFF', colorSuccess: '#52C41A',
    colorWarning: '#FAAD14', colorError: '#FF4D4F',
    borderRadius: 6, borderRadiusLG: 8, borderRadiusSM: 4, borderRadiusXS: 2,
    fontSize: 14, fontSizeLG: 16, fontSizeXL: 20,
    fontSizeHeading2: 30, fontSizeHeading3: 24, fontSizeHeading4: 20, fontSizeHeading5: 16,
    colorBgLayout: '#F5F5F5', colorBgContainer: '#FFFFFF',
    colorBorder: '#D9D9D9', colorBorderSecondary: '#F0F0F0',
    controlHeight: 32, controlHeightLG: 40, controlHeightSM: 24,
    fontWeightStrong: 500,   // §13: no 600 / 700
  },
  components: {
    Card: { borderRadiusLG: 8, paddingLG: 24 },
    Button: { borderRadius: 6, contentFontSize: 13, fontWeight: 400 },   // §13
    Input: { borderRadius: 6, inputFontSize: 13 }, Modal: { borderRadiusLG: 8 },
    Tabs: { titleFontSize: 13 }, Select: { fontSize: 13 }, DatePicker: { fontSize: 13 },
    // §12: status Tag text one step darker (AA)
    Tag: { colorSuccess: '#237804', colorWarning: '#874D00', colorError: '#CF1322', colorInfo: '#0048D9' },
  },
};
```

---

## 11. Figma links in replies

Whenever a reply to Marco names a Figma **frame, section, page, dialog, component or node**, write it as a clickable markdown link — **never a bare node id**:

```
[Frame name](https://www.figma.com/design/<fileKey>/<FileName>?node-id=<id with ":" → "-">)
```

e.g. `[Create QR Code](https://www.figma.com/design/SinFlht5EP1YIHTjKcSFj2/PM-Table---Create-flow---Document-Tab-----Latest?node-id=9742-110177)`.

- Applies to **every** reply — design audits, reviews, answers, progress notes — not only a final hand-off summary and not only when generating into Figma.
- In tables, the link goes **in the cell**. One link per problem location; for repeated problems, link one or two representative nodes.
- Library references get links too (e.g. the Header / Sider / canonical table in the token file).
- Before sending, scan the reply for node ids (`1234:5678`) and frame names and wrap each one.

**Why:** Marco has to click through to check each frame; bare ids slow him down (Marco, 2026-10-16: 「你每次講 frame 應該要有 hyper link」). The rule first lived only in the generate-ui-to-figma skills, so an audit-only session missed it (2026-10-21).

---

## 12. Status = icon + text, never colour alone (colour-blind safe)

Success / Warning / Error all look mustard to green- and red-blind users (deutan ~5 % of men), so:

- Status `Tag` always has an icon + text: success `CheckCircleOutlined`, error `CloseCircleOutlined`,
  warning `ClockCircleOutlined`, processing `SyncOutlined`, draft `MinusCircleOutlined`.
- `Badge` always has `text` — never a dot alone. Charts / traffic lights get a label or value.
- Status Tag text uses the darker AA colours (`--color-status-*-text`, or the `components.Tag`
  override in §10): Success #237804 (5.44:1), Warning #874D00 (6.53:1), Error #CF1322, Processing #0048D9.
- Primary `#005EFF` is colour-blind safe and passes AA with white text (5.19:1; Ant default #1677FF = 4.10:1).

Figma: [Colour-blind check](https://www.figma.com/design/T9HItYJ1nxXEJPiVF5xdxM/Ant-Design-System---v6--QMAS-?node-id=13747-577)

---

## 13. Type weight + control text — Regular by default (decided 2026-12-10)

Dev used 14 Medium on nearly every control and on the filter bar, so pages read heavy and the filter
bar out-shouted the table. Board: [Text size & weight — A dev today vs B decided](https://www.figma.com/design/T9HItYJ1nxXEJPiVF5xdxM/Ant-Design-System---v6--QMAS-?node-id=13768-12458).

| Element | size / lh | weight | colour |
|---|---|---|---|
| Page title | 20 / 28 | 500 | `--color-text` |
| Card / section title | 16 / 24 | 500 | `--color-text` |
| KPI value | 24 / 32 | 500 | `--color-text` |
| Button, tab, input, select, search | **13 / 20** | 400 (active tab 500) | per component |
| Filter / sort bar label | **12 / 20** | 400 | `--color-text-secondary` (Reset = link) |
| Table header / cells | 12 / 20 | 400 | secondary / text |

- **Two weights only: 400 / 500.** 500 only for page title, card / section titles, active tab, KPI values. Clickable things are Regular.
- **Controls 13 px at 32 high.** Page search = `Input.Search` default size (32), radius 6 — never `size="large"`.
- **Icons:** Ant Design Outlined, size = adjacent text (filter bar 12, buttons / tabs 13–14), `--color-text-tertiary` in the filter bar. No fixed 20 / 24 icons, no filled icons in the filter bar.

```css
.ant-tabs-tab-active .ant-tabs-tab-btn { font-weight: 500; }
.filter-bar, .filter-bar .ant-btn { font-size: 12px; line-height: 20px; font-weight: 400; color: var(--color-text-secondary); }
.filter-bar .anticon { font-size: 12px; color: var(--color-text-tertiary); }
```

---

## 14. Long forms — step side bar + sticky footer (decided 2026-12-15)

Multi-step create flows and any form taller than one screen: left column 280 (Cancel + side bar card with the page title, "Draft · Saved <date>", context block and `<Steps direction="vertical" />` **without descriptions**); right column = the step `Card` that scrolls inside (`flex: 1; overflow-y: auto`, padding 12) + a **sticky footer** (`position: sticky; bottom: 0`), same width as the card, white, 1px `--color-border-secondary`, radius 8, padding 12px 16px. Footer = Back (default, hidden on step 1) on the left; Save (default) + ONE primary (Next, **Submit** on the last step) on the right, all size middle (32). Only the card scrolls; the footer never scrolls away. The review step shows read-only sections A, B, C… each with an Edit link. Reference: IQC Create New Job v6 — [Step 3](https://www.figma.com/design/Isr9XUJddLQlxkKZ6zrpYd/%F0%9F%86%95-IQC--Latest?node-id=14650-2) · [Dev Note](https://www.figma.com/design/Isr9XUJddLQlxkKZ6zrpYd/%F0%9F%86%95-IQC--Latest?node-id=14657-535).

```tsx
<div style={{ display: 'flex', gap: 12, padding: 24, height: 'calc(100vh - 44px)' }}>
  <aside style={{ width: 280, flex: 'none' }}>{/* Cancel + side bar card + <Steps direction="vertical" /> */}</aside>
  <main style={{ flex: 1, display: 'flex', flexDirection: 'column', gap: 12, minHeight: 0 }}>
    <Card style={{ flex: 1, overflowY: 'auto' }} styles={{ body: { padding: 12 } }}>{/* step form */}</Card>
    <footer style={{ position: 'sticky', bottom: 0, display: 'flex', gap: 8, padding: '12px 16px',
      background: 'var(--color-bg-container)', border: '1px solid var(--color-border-secondary)', borderRadius: 8 }}>
      {step > 0 && <Button>Back</Button>}<span style={{ flex: 1 }} />
      <Button>Save</Button><Button type="primary">{isLast ? 'Submit' : 'Next'}</Button>
    </footer>
  </main>
</div>
```

---

## ✅ Pre-output checklist

1. Exactly ONE `type="primary"` per screen/modal; rest default/link/text.
2. Text sets size + line-height + weight from §1 / §13 — weights 400 / 500 only.
3. Colours use `--color-*` tokens — no `#000`, no white page bg, no arbitrary hex.
4. **Tables copied from the canonical section** — card padding 0, header 48h white + bottom border (NOT a grey band), rows 78h, exactly ONE flexing column, last row borderless, Tag for status, bare ellipsis for row actions, real Pagination — and the search / filter / sort / empty / loading / selection states this flow can reach are all designed.
5. Spacing on 8px grid; radius 6 interactive / 8 container.
6. Ant v6 components, not raw HTML; flex/grid, not absolute positioning.
7. Title Case with acronyms preserved; no `text-transform: capitalize`.
8. Page wrapped in shell (Header + Sider 64 collapsed / 260 expanded) unless login/overlay; shell uses Brand layer colours and the §9 alignment spec (44 header row centred at y 22, rows 44, gaps 2, dividers 4/1/4, one logo). **Nav/top-bar glyphs = qmas icon from [nev and top bar](https://www.figma.com/design/T9HItYJ1nxXEJPiVF5xdxM/Ant-Design-System---v6--QMAS-?node-id=13471-308) / [qmas icon](https://www.figma.com/design/T9HItYJ1nxXEJPiVF5xdxM/Ant-Design-System---v6--QMAS-?node-id=13471-217)** — visually check collapsed+expanded glyph/order/size/colour/selected states; no silent Outlined/emoji/SVG substitutes.
9. Every Figma frame / node named in the reply is a clickable `?node-id=` link — no bare ids (§11).
10. Every status has an icon or text label (not colour alone); status Tag text uses the darker AA colours; primary = #005EFF (§12).
11. Tab bar row: Tabs size="small" (38) + middle (32) buttons, radius 6, gap 8, ONE primary last (§5).
12. Controls (buttons, tabs, inputs, search) 13 Regular at 32; filter / sort bar 12 Regular grey with 12 px Outlined icons; 500 only for title / card title / active tab / KPI (§13).
13. Long / multi-step forms: vertical Steps side bar (no description), card scrolls inside, sticky footer Back · Save · ONE primary (§14).

Last synced: **2026-12-17** (v11 — §9: top bar default has no bell (matches dev); bell kept only as a proposal variant — replaces v10.)

Previous: **2026-12-17** (v10 — §9: top bar gets a notification bell (count Badge when unread, opens a 400-wide notification Popover).)

Previous: **2026-12-17** (v9 — §9 top bar now matches dev: Analytics · Help Center · Back to Admin · Invite & Earn · token pill + plan Tag · user; no chat / bell / settings. §5 empty values = slash `/`.)

Previous: **2026-12-15** (v8 — added **§14 Long forms**: step side bar + card scrolls inside + sticky footer (Back · Save · ONE primary, Submit last). Checklist 12 → 13.)

Previous: **2026-12-10** (v7 — added **§13 Type weight + control text**: weights 400 / 500 only; controls 13 Regular at 32; page search middle 32 radius 6; filter / sort bar 12 Regular grey; Outlined icons follow the text size. §1 weights capped at 500; §10 theme adds `fontWeightStrong: 500` + component font tokens. Checklist 11 → 12.)

Previous: **2026-12-10** (v6 — §5: new **Tab bar row** (Tabs small 38 + middle 32 buttons, one primary last, ≤3 actions, verb + object labels). Checklist 10 → 11. §8: short words capitalised too.)

Previous: **2026-12-08** (v5 — primary is now **#005EFF** (QMAS blue, was Ant default #1677FF); added **§12 Status = icon + text** with darker AA Tag text and `--color-status-*-text` tokens. Checklist 9 → 10.)

Previous: **2026-10-28** (v4 — §9 App Shell: expanded sider 260 (`collapsible`), the **shell alignment spec** shared with the Figma shell (44 header row centred at y 22, nav from y 56, 44-px rows, 2-px gaps, 4/1/4 dividers, top bar = viewport − sider, one logo), Ant `Menu` token equivalents. Description names every lane. Checklist item 8 extended.)

Previous: **2026-10-22** (v3 — added §11 *Figma links in replies*: any Figma frame/section/node named in a reply is a clickable link, never a bare id. Checklist 8 → 9.)

Previous: **2026-08-07** (v2 — rewrote §5 into the full **canonical data-table** spec: anatomy (wrapper 24/16 → toolbar 40 → filter bar 48 → optional result/selection bar → card with padding 0, header 48h, rows 78h, pagination row with a top border), the **one-flexing-column** sizing rule, per-cell type/colour table, a component substitution table, and the 11 required states including the filter / sort / search interaction states. ⚠️ **Behaviour change:** v1 mandated a grey header band (`--color-fill-tertiary`); the approved eFiling table uses a transparent header with a 1px bottom border and `--color-text-tertiary` labels, which is now canonical. Checklist item 4 rewritten. Everything else unchanged.)

Previous: **2026-07-23** (v1 — initial version. CSS/React edition of `qmas-design-system` v14.1, distilled for Claude design / HTML / React output: drop-in CSS custom-property tokens, Ant Design v6 component rules, type scale, table/filter shadow rule, App Shell, and the 8-point pre-output checklist. Figma-plugin-only material (component keys, node IDs, `setTextStyleIdAsync`/`setBoundVariableForPaint` binding code) intentionally omitted — see `qmas-design-system` for the Figma-plugin edition.)
