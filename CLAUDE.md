# test

## Architecture

React 18 admin application built on the Ki Admin theme — a Bootstrap 5 component library with 200+ reusable components, SCSS-based theming, and CSS custom property design tokens.

### Tech Stack
- **Framework**: React 18.2 (SPA, no SSR)
- **Language**: TypeScript 5.8
- **Bundler**: Vite 6.3 (dev server port 3000)
- **UI Framework**: Bootstrap 5.3 + react-bootstrap 2.10
- **Styling**: SCSS partials + CSS custom properties (no Tailwind, no CSS-in-JS)
- **Routing**: React Router v7 (lazy-loaded routes)
- **State**: React Context only (`ThemeContext`)
- **Charts**: ApexCharts + Chart.js
- **Icons**: Tabler, Phosphor, FontAwesome, Iconoir, Iconify (all available)
- **Tables**: datatables.net + List.js + custom DataTable component

### Directory Structure
```
src/
├── main.tsx                 # Entry point
├── App.tsx                  # ThemeProvider + BrowserRouter
├── assets/
│   ├── scss/
│   │   ├── style.scss       # Master import (~120 SCSS partials)
│   │   └── app/             # Individual SCSS partials
│   └── svg/                 # SVG sprite source files
├── components/
│   ├── layouts/             # Shell: MainLayout, Sidebar, Header, Footer
│   ├── common/              # Shared: DataTable, StyledAvatar
│   ├── ui-kits/             # Bootstrap primitives (cards, buttons, alerts, tabs, etc.)
│   ├── advancedui/          # Advanced UI (modals, draggable, tour, rating, etc.)
│   ├── dashboard/           # Dashboard widgets (ecommerce, project)
│   ├── apps/                # Full app modules (chat, email, e-shop, kanban, etc.)
│   ├── forms-elements/      # Form components (validation, file upload, select, etc.)
│   ├── table/               # Table components (DataTable, List.js)
│   ├── ready-to-use/        # Pre-built forms and tables for real-world use
│   └── widget/              # Metric/chart widget cards
├── contexts/
│   └── ThemeContext.tsx      # Global theme state (sidebar, layout, color, text size)
├── data/                    # Static/mock data per feature
├── pages/                   # Thin page containers (import components + data)
├── routes/
│   ├── AppRoutes.tsx         # All route definitions, lazy imports
│   └── routes.ts            # Route path constants
└── types/
```

## CRITICAL: Use Existing Components

**The #1 rule: NEVER rebuild what already exists in `src/components/`.** This project has 200+ pre-built components. Before writing any new component, search the existing inventory below. If a similar component exists, use it or extend it.

### How to find components
1. Check the inventory below for the category
2. Read the component file to understand its props
3. Import it directly by path (no barrel exports)
4. Pass data from `src/data/` or your own data

### How pages work
Pages are thin containers that compose components:
```tsx
// src/pages/your-feature/index.tsx
import { Container, Row, Col } from "react-bootstrap";
import Breadcrumb from "@/components/breadcrumb/Breadcrumb";
import YourFeatureCards from "@/components/your-feature/YourFeatureCards";

const YourFeaturePage = () => (
  <Container fluid className="p-0">
    <Breadcrumb title="Your Feature" path={["Dashboard", "Your Feature"]} />
    <Row>
      <Col><YourFeatureCards /></Col>
    </Row>
  </Container>
);
export default YourFeaturePage;
```

### How to add a new route
1. Add path constant to `src/routes/routes.ts`
2. Add lazy import + route to `src/routes/AppRoutes.tsx`
3. Add sidebar menu item to `src/data/sidebar/sidebar.ts`

## Component Inventory

### Layout Shell (`src/components/layouts/`)
| Component | File | Use for |
|---|---|---|
| MainLayout | `layouts/MainLayout.tsx` | Root shell: Sidebar + Header + main + Footer |
| Sidebar | `layouts/sidebar/Sidebar.tsx` | Navigation sidebar (vertical/horizontal) |
| MenuItem | `layouts/sidebar/MenuItem.tsx` | Recursive nav item (handles dropdowns) |
| SvgIcon | `layouts/sidebar/SvgIcon.tsx` | SVG sprite icon by `iconId` |
| Header | `layouts/header/Header.tsx` | Top header bar |
| HeaderDark | `layouts/header/HeaderDark.tsx` | Dark/light mode toggle |
| HeaderNotification | `layouts/header/HeaderNotification.tsx` | Notification dropdown |
| Footer | `layouts/Footer.tsx` | Page footer |
| Loader | `layouts/Loader.tsx` | Full-screen loading spinner |
| Customizer | `layouts/customizer/index.tsx` | Theme switcher offcanvas panel |

### Common (`src/components/common/`)
| Component | File | Use for |
|---|---|---|
| CustomDataTable | `common/CustomDataTable.tsx` | Full-featured typed DataTable (pagination, search, actions) |
| DataTable | `common/DataTable.tsx` | Lightweight generic HTML table |
| StyledAvatar | `common/StyledComponent.tsx` | Avatar (image/icon/text, sizes xs-xl) |

### UI Kit Primitives (`src/components/ui-kits/`)
| Category | Path | Components |
|---|---|---|
| Accordions | `ui-kits/accordions/` | Simple, Icon, Outline, Nested |
| Alerts | `ui-kits/alert/` | Basic, Light, Outline, Border, Content, Custom, LiveAlert, WithIcon |
| Avatars | `ui-kits/avatar/` | Images, Color, Light, Outline, Radius, Tooltip |
| Badges | `ui-kits/badges/` | Basic, Icon, Radius |
| Buttons | `ui-kits/buttons/` | Basic/Outline/Light, Block/Size/Radius, ButtonGroup, SmartButton |
| Cards | `ui-kits/cards/` | Basic, Style, Tab, Variant |
| Dropdowns | `ui-kits/dropdown/` | Basic, Color, DropUp, Light, Outline, Solid |
| Lists | `ui-kits/lists/` | Basic, Custom, Variants |
| Notifications | `ui-kits/notifications/` | Toast defaults, Toast variants |
| Tabs | `ui-kits/tabs/` | Basic, Background, Bottom, Image, Justify, Light, Outline, Vertical, VerticalRight |
| Wrapper | `ui-kits/wrapper/` | ContentOverlay, CustomWrapper |

### Advanced UI (`src/components/advancedui/`)
| Category | Path | Components |
|---|---|---|
| Animation | `advancedui/animation/` | CSS animation demos |
| Count Up | `advancedui/count-up/` | Animated counter |
| Draggable | `advancedui/draggable/` | DraggableList, DraggableCard, DraggableGrid, Clonic, Handle, NestedSortable |
| Offcanvas | `advancedui/offcanvas-toggle/` | LiveDemo, Backdrop, Placement, Scrolling |
| Rating | `advancedui/rating/` | Horizontal, Pill, Bar, Reversed, Square |
| Scrollspy | `advancedui/scrollpy/` | Nav, Anchors, Group, Nested |
| Tour | `advancedui/tour/` | Step-by-step guided tour |

### App Modules (`src/components/apps/`)
| App | Path | Key Components |
|---|---|---|
| Calendar | `apps/calender/` | CalendarPage, CalendarCard (FullCalendar) |
| Chat | `apps/chat/` | ChatPage, ChatContainer, ChatContent, ChatLeftData |
| E-Shop | `apps/e-shop/` | Cart, Checkout (5-step wizard), Product, ProductDetails, Orders, Wishlist |
| Email | `apps/email-page/` | EmailPage, EmailBoard, EmailSidebar, ReadEmailPage |
| File Manager | `apps/file-manager/` | FilemanagerPage, FileManagerSidebar, FileCommonCard, FolderCommonCard |
| Kanban | `apps/kanban-board/` | KanbanBoardPage, KanbanBoardCard |
| Blog | `apps/blog/` | BlogPage, BlogDetailsPage |
| Profile | `apps/profile/` | ProfilePage, ProfileCard, AboutMe, FriendsCard |
| Settings | `apps/setting/` | SettingPage, SettingProfile, SecurityCard, NotificationSettings |
| Projects | `apps/projects-page/` | ProjectsPage, ProjectDetailPage |
| Tickets | `apps/ticket-page/` | TicketPage, TicketDetails |
| Todo | `apps/todo/` | TodoPage, ToDoTable |
| Timeline | `apps/timeline/` | TimeLine1, TimeLine2, TimeLine3 |
| Pricing | `apps/pricing/` | PricingCard, SimplePricingCard, ComparePricing |
| FAQ | `apps/faq/` | FaqPage |
| Gallery | `apps/gallery/` | GalleryPage, GalleryLightbox |

### Forms (`src/components/forms-elements/`)
| Category | Path | Components |
|---|---|---|
| Validation | `forms-elements/form-validation/` | Default, Custom, Supported, Tooltips |
| File Upload | `forms-elements/file-upload/` | Basic, Light, Solid, Circle, FilePond |
| Select | `forms-elements/select2/` | Basic, MultiSelect |
| Touch Spin | `forms-elements/touch-spin/` | Numeric spinner |
| Default Forms | `forms-elements/default-forms/` | Vertical, Horizontal, Grid, Gutter |

### Tables (`src/components/table/`)
| Component | Path | Use for |
|---|---|---|
| DataTable | `table/data-table/DataTable.tsx` | datatables.net integration |
| ButtonsDatatable | `table/data-table/ButtonsDatatable.tsx` | DataTable with export buttons |
| TablesLists | `table/list-js/TablesLists.tsx` | List.js sortable/filterable |

### Ready-to-Use (`src/components/ready-to-use/`)
| Category | Components |
|---|---|
| Form Wizards | NumberWizard, IconWizards, VerticalNumberWizard, VerticalIconWizards |
| Wizard Step Sets | Account/Business/Payment wizards, Booking/Checkout/Financial wizards |
| Real-World Forms | Appointment, ClientRegistration, Departments, Payment, Student |
| Real-World Tables | Job, Patients, Payment, Students, Ticket |

### Dashboard Widgets (`src/components/dashboard/`, `src/components/widget/`)
| Component | Use for |
|---|---|
| EcommerceCards, ProductsCards, SalesCards | E-commerce dashboard metrics |
| ProjectTopCards, ProjectOverview, ProjectOtherCards | Project dashboard metrics |
| TotalEarningCard, TotalRevenueCard, YearlyEarningCard | Revenue/earning charts |
| ProfitOverviewCard, SaleOfferCard, AiCommerceCard | Various metric widgets |

## Theme System

### CSS Custom Properties (tokens in `src/assets/scss/app/_variables.scss`)

**Colors** (RGB tuples — use as `rgba(var(--primary), 1)`):
`--primary`, `--secondary`, `--success`, `--danger`, `--warning`, `--info`, `--light`, `--dark`

**Typography**: `--font-size: 14px`, `--h1-font-size` through `--h6-font-size`, `--font-rubik`

**Layout**: `--sidebar-width: 18rem`, `--semi-nav: 5rem`, `--app-border-radius: 0.6rem`

**Color presets** (body classes): `.default`, `.gold`, `.warm`, `.happy`, `.nature`, `.cold`, `.hot`

**Text sizes** (`body[text="..."]`): `small-text`, `medium-text`, `large-text`

**Dark mode**: `body[data-theme="dark"]` — overrides `--white`, `--black`, `--bodybg-color`, borders, shadows

### ThemeContext options
```typescript
sidebarOption: "vertical-sidebar" | "horizontal-sidebar" | "dark-sidebar"
layoutOption:  "ltr" | "rtl" | "box-layout"
colorOption:   "default" | "gold" | "warm" | "happy" | "nature" | "cold" | "hot"
textOption:    "small-text" | "medium-text" | "large-text"
```
Access via `useTheme()` hook.

## Conventions

- **Files/dirs**: kebab-case (`product-details/`, `BasicCards.tsx`)
- **Components**: PascalCase (`EcommerceCards`, `StyledAvatar`)
- **No barrel exports**: import each component directly by path
- **Data-driven rendering**: static data in `src/data/`, imported by components
- **Bootstrap classes first**: use `d-flex`, `gap-2`, `text-primary`, `mb-3` etc.
- **SCSS for custom styles**: add partials to `src/assets/scss/app/`, import in `style.scss`
- **Conventional commits**: `feat:`, `fix:`, `refactor:`, `test:`, `chore:`
- **Branch naming**: `{persona}/{issue-number}-{description}`

## Patterns

- **Page = thin container**: pages import components + data, wrap in Container/Row/Col
- **All routes lazy-loaded**: use `React.lazy()` in `AppRoutes.tsx`
- **Protected routes inside MainLayout**: auth/error pages render without shell
- **SVG sprites**: use `<SvgIcon iconId="name" />` from `layouts/sidebar/SvgIcon.tsx`
- **Inline code preview**: UI kit pages use PrismJS for collapsible code blocks
- **Theme switching**: class-based via CSS custom properties on `<body>`

## Anti-Patterns

- **NEVER rebuild existing components** — search the inventory first
- **NEVER use inline styles** — use Bootstrap classes or SCSS
- **NEVER hardcode colors** — use CSS custom properties (`var(--primary-color)`)
- **NEVER import Bootstrap CSS directly in components** — it's global in App.tsx
- **NEVER use CSS modules** — the project uses global SCSS
- **NEVER add new icon libraries** — 5 are already available
- **NEVER put business logic in pages** — pages are thin; logic goes in components

## Agent Instructions

- Read this file before starting any task
- **Search existing components** before creating new ones
- Run `eslint .` and `tsc -b && vite build` before creating a PR
- Reference issue number in commits: `feat: add invoice page (#42)`
- Stay within the task's file_scope
- New pages must be added to `routes.ts`, `AppRoutes.tsx`, and `sidebar.ts`
- New SCSS partials must be `@use`'d in `style.scss`
