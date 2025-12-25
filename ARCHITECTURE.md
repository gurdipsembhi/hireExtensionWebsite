# Horizon Theme Architecture Documentation

## Theme Identity

- **Theme Name**: Horizon
- **Version**: 3.1.0
- **Author**: Shopify
- **Type**: Modern Shopify 2.0 theme using Liquid templates, ES6 modules, and Web Components

## Core Architecture Patterns

### 1. Component-Based Architecture

The theme uses a modern component system built on:

- **Base Class**: `Component` extends `DeclarativeShadowElement` ([assets/component.js](assets/component.js))
- **Shadow DOM**: Uses declarative shadow DOM for encapsulation
- **Ref System**: Automatic reference management to child elements via `ref` attributes
- **Lifecycle**: `connectedCallback`, `updatedCallback`, `disconnectedCallback` hooks

### 2. JavaScript Module System

- ES6 modules with `import/export`
- Modules organized in [assets/](assets/) directory
- Key modules:
  - `component.js` - Base component class
  - `critical.js` - Core utilities (DeclarativeShadowElement, ResizeNotifier, OverflowList)
  - `utilities.js` - Helper functions
  - `events.js` - Custom event classes (VariantSelectedEvent, CartUpdateEvent, etc.)
  - `section-renderer.js` - Section Rendering API integration

### 3. Template System Hierarchy

```
layout/theme.liquid (Main Layout)
  ├── sections/header-group (Header sections)
  ├── content_for_layout (Dynamic page content)
  └── sections/footer-group (Footer sections)
```

## Directory Structure

### `/layout`

- **theme.liquid**: Main HTML wrapper, includes meta tags, stylesheets, scripts
- Uses `{% sections 'header-group' %}` and `{% sections 'footer-group' %}` for section groups
- Implements view transition blocking for smooth page transitions
- Conditional quick-add modal rendering

### `/sections` (38 files)

Major page-level sections including:

- **Navigation**: `header.liquid`, `header-announcements.liquid`
- **Content**: `hero.liquid`, `slideshow.liquid`, `media-with-content.liquid`
- **Product**: `product-list.liquid`, `featured-product.liquid`, `product-recommendations.liquid`
- **Collection**: `collection-list.liquid`, `main-collection.liquid`
- **Cart**: `main-cart.liquid`
- **Blog**: `main-blog.liquid`, `featured-blog-posts.liquid`
- **Utility**: `section.liquid`, `_blocks.liquid` (generic containers)

### `/snippets` (111 files)

Reusable template components:

- **Product**: `product-card.liquid`, `product-media.liquid`, `product-price.liquid`
- **Cart**: `cart-drawer.liquid`, `cart-icon-component.liquid`, `cart-products.liquid`
- **Header**: `header-menu.liquid`, `header-drawer.liquid`, `header-actions.liquid`
- **Forms**: `contact-form.liquid`, `localization-form.liquid`
- **UI Elements**: `button.liquid`, `icon.liquid`, `image.liquid`, `text.liquid`

### `/blocks` (90 files)

Block-level components that can be added to sections:

- **Product**: `_product-card.liquid`, `_product-card-gallery.liquid`, `variant-picker.liquid`
- **Content**: `_heading.liquid`, `_text.liquid`, `_media.liquid`, `_content.liquid`
- **Layout**: `group.liquid`, `_divider.liquid`, `spacer.liquid`
- **Commerce**: `buy-buttons.liquid`, `add-to-cart.liquid`, `price.liquid`, `quantity.liquid`

### `/templates` (13 files)

Page templates in JSON format (Shopify 2.0 pattern):

- `index.json`, `product.json`, `collection.json`, `blog.json`, `cart.json`
- Each template references sections with their settings

### `/assets`

- **JavaScript**: 80+ ES6 module files
  - Component classes: `product-card.js`, `cart-drawer.js`, `header.js`, `media-gallery.js`
  - Feature modules: `predictive-search.js`, `facets.js`, `quick-add.js`
  - Utilities: `utilities.js`, `performance.js`, `view-transitions.js`
- **CSS**: `base.css` (main stylesheet), `overflow-list.css`
- **SVG Icons**: 30+ icon files
- **TypeScript Definitions**: `global.d.ts`, `jsconfig.json`

### `/config`

- **settings_schema.json**: Theme customization options (2,288 lines)
  - Color schemes with semantic roles
  - Typography system (body, heading, subheading, accent fonts)
  - Component styling (buttons, inputs, badges, swatches)
  - Layout options (page width, animations, cart type)
- **settings_data.json**: Current theme settings and color scheme definitions

### `/locales`

- 30+ language files with translations
- Separate schema files for theme editor translations

## Key Features & Patterns

### 1. Color Scheme System

- Semantic color roles (background, foreground, primary, border, etc.)
- Multiple color schemes defined in settings
- Dynamic CSS variables via `color-schemes.liquid` snippet
- Color scheme selection per section

### 2. Typography System

- Font picker integration with Shopify's font library
- Typographic scale (H1-H6, paragraph)
- Responsive font sizing
- Line height and letter spacing controls
- Text case options (uppercase/normal)

### 3. Section Rendering API Integration

- `section-renderer.js` handles dynamic section updates
- Morphing DOM updates for smooth transitions
- Caching for performance
- Abort controllers for request management

### 4. View Transitions API

- `view-transitions.js` manages page transitions
- Product card to product page transitions
- Respects `prefers-reduced-motion`
- Custom transition types per page

### 5. Component Features

**Product Card** ([assets/product-card.js](assets/product-card.js)):

- Variant swatch selection
- Quick add functionality
- Image hover effects
- Badge display (sale, sold out)

**Cart System**:

- Drawer or page mode
- Real-time updates via Cart API
- Discount code support
- Local pickup integration

**Header** ([assets/header.js](assets/header.js)):

- Sticky header (always or scroll-up)
- Transparent header option
- Mobile drawer navigation
- Overflow list for menu items

**Facets/Filtering** ([assets/facets.js](assets/facets.js)):

- Price range filters
- Multiple facet types
- URL state management
- Sorting options

### 6. Performance Optimizations

- Critical CSS inline loading
- Lazy loading with `requestIdleCallback`
- Deferred media loading
- Image optimization with responsive sizes
- Section caching

## Data Flow

### Template Rendering Flow

```
theme.liquid → Sections → Blocks → Snippets → HTML Output
```

### JavaScript Component Lifecycle

```
Component Class → connectedCallback → refs initialization → 
MutationObserver setup → Event listeners → Updated on DOM changes
```

### Cart Updates

```
Cart Action → Cart API Call → CartUpdateEvent → 
Component Listeners → UI Update
```

## Design System

### Spacing System

- Consistent padding/margin via `spacing-style.liquid`
- Gap utilities via `gap-style.liquid`
- Responsive spacing adjustments

### Layout System

- Page width options (narrow, normal, wide)
- Section width controls
- Grid systems (flexbox/grid)
- Responsive breakpoints

### Animation System

- Page transitions (configurable)
- Card hover effects (lift, scale, subtle-zoom)
- Add to cart animations
- View transition API integration

## Customization Points

1. **Theme Settings**: 2,288 lines of configurable options
2. **Color Schemes**: Multiple predefined schemes with semantic roles
3. **Typography**: Full control over fonts, sizes, spacing
4. **Component Styling**: Buttons, inputs, badges, swatches
5. **Layout Options**: Section widths, spacing, alignment

## Modern Shopify Features

- Section Groups (header-group, footer-group)
- Block System with `content_for 'block'`
- App Blocks support (`@app` block types)
- Theme App Extensions support
- Section Rendering API
- Predictive Search
- Online Store 2.0 compliance

## Key JavaScript Components

### Base Components

- **Component** ([assets/component.js](assets/component.js)): Base class for all components with ref management and lifecycle hooks
- **DeclarativeShadowElement** ([assets/critical.js](assets/critical.js)): Foundation for shadow DOM components

### Feature Components

- **ProductCard** ([assets/product-card.js](assets/product-card.js)): Product display with variant selection
- **CartDrawer** ([assets/cart-drawer.js](assets/cart-drawer.js)): Slide-out cart interface
- **HeaderComponent** ([assets/header.js](assets/header.js)): Site navigation and header functionality
- **MediaGallery** ([assets/media-gallery.js](assets/media-gallery.js)): Product image gallery with zoom
- **VariantPicker** ([assets/variant-picker.js](assets/variant-picker.js)): Product variant selection UI
- **FacetsFormComponent** ([assets/facets.js](assets/facets.js)): Collection filtering system
- **PredictiveSearchComponent** ([assets/predictive-search.js](assets/predictive-search.js)): Search autocomplete

### Utility Components

- **DialogComponent** ([assets/dialog.js](assets/dialog.js)): Modal dialog base class
- **SectionRenderer** ([assets/section-renderer.js](assets/section-renderer.js)): Dynamic section updates
- **PaginatedList** ([assets/paginated-list.js](assets/paginated-list.js)): List pagination handler

## Event System

Custom events defined in [assets/events.js](assets/events.js):

- `VariantSelectedEvent`: Fired when product variant is selected
- `CartUpdateEvent`: Fired when cart is updated
- `CartAddEvent`: Fired when item is added to cart
- `CartErrorEvent`: Fired on cart errors
- `FilterUpdateEvent`: Fired when filters are updated
- `DialogOpenEvent` / `DialogCloseEvent`: Modal state changes

## Development Notes

### Module Import System

The theme uses import maps defined in [snippets/scripts.liquid](snippets/scripts.liquid) to organize module imports with `@theme/` namespace.

### Performance Considerations

- Critical JavaScript is loaded blocking render
- Non-critical modules use `requestIdleCallback` for lazy loading
- Section HTML is cached to reduce server requests
- View transitions use morphing for smooth updates

### Browser Support

- Uses modern web APIs (Shadow DOM, Custom Elements, ES6 Modules)
- Progressive enhancement approach
- Respects `prefers-reduced-motion` for accessibility

