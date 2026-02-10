# MVP Implementation Plan: Multi-vendor Car Rental Marketplace

This plan is tailored to the current repo structure and the existing Drizzle schema in `packages/db/src/drizzle/schema.ts`.

## 1) MVP Sitemap (tree)

```
/
├── (main)/
│   ├── page.tsx                          # Home
│   ├── search/                           # Listings + filters
│   ├── cars/
│   │   ├── page.tsx                      # Listings (optional alias to /search)
│   │   └── [slug]/page.tsx               # Car detail
│   ├── providers/
│   │   ├── page.tsx                      # Providers index
│   │   └── [slug]/page.tsx               # Provider detail
│   ├── brands/
│   │   ├── page.tsx                      # Brands index
│   │   └── [slug]/page.tsx               # Brand detail (preferred)
│   ├── body-types/
│   │   ├── page.tsx                      # Body types index
│   │   └── [slug]/page.tsx               # Body type detail
│   ├── about/
│   ├── terms/
│   ├── privacy/
│   └── contact/
├── (auth)/
│   ├── sign-in/
│   └── sign-up/
├── (account)/
│   └── profile/
├── (provider)/
│   ├── dashboard/
│   ├── settings/
│   └── cars/
│       ├── page.tsx                      # list/manage
│       ├── new/                          # create
│       └── [carId]/edit/                 # edit
├── (admin)/                              # stretch
│   ├── providers/
│   └── cars/
├── sitemap.ts
└── robots.ts
```

## 2) App Router routes list (dynamic segments)

**Public**
- `/`
- `/search`
- `/cars` (optional alias to `/search`)
- `/cars/[slug]`
- `/providers`
- `/providers/[slug]`
- `/brands`
- `/brands/[slug]`
- `/body-types`
- `/body-types/[slug]`
- `/about`
- `/terms`
- `/privacy`
- `/contact`

**Auth**
- `/sign-in`
- `/sign-up`

**Account**
- `/profile`

**Provider Dashboard (protected)**
- `/dashboard`
- `/dashboard/settings`
- `/dashboard/cars`
- `/dashboard/cars/new`
- `/dashboard/cars/[carId]/edit`

**Admin (stretch)**
- `/admin/providers`
- `/admin/cars`

**Metadata system**
- `/sitemap.xml` via `app/sitemap.ts`
- `/robots.txt` via `app/robots.ts`

## 3) Tasks breakdown (epics → tasks → subtasks)

### Epic A — Public Marketplace
- [ ] **Home page**
  - [ ] Layout + hero, search CTA, featured cars
  - [ ] Render featured providers/brands
  - [ ] Implement `HomeHero` + `FeaturedCars` components
- [ ] **Search/Listings**
  - [ ] Filters UI (provider, brand, body type, fuel, transmission, price range, date range)
  - [ ] Results list + pagination
  - [ ] Connect filters to `listCars` server action (with dayjs)
- [ ] **Car details**
  - [ ] Car detail page by slug
  - [ ] Provider info card + features list
  - [ ] Image gallery (Supabase URLs)
- [ ] **Providers**
  - [ ] Providers index
  - [ ] Provider detail page with car list
- [ ] **Brands**
  - [ ] Brands index
  - [ ] Brand detail (cars by brand)
- [ ] **Body types**
  - [ ] Body types index
  - [ ] Body type detail (cars by body type)
- [ ] **Static pages**
  - [ ] About, Terms, Privacy, Contact

### Epic B — Auth & Profile
- [ ] **Auth**
  - [ ] Sign-in / Sign-up with Supabase auth
  - [ ] Auth layout & redirects
- [ ] **Profile**
  - [ ] View/edit profile (profiles table)
  - [ ] Update avatar URL

### Epic C — Provider Dashboard (Vendor)
- [ ] **Dashboard overview**
  - [ ] Summary counts (cars, approved/pending)
- [ ] **Provider settings**
  - [ ] Edit provider profile
- [ ] **Cars management**
  - [ ] List cars with approval status
  - [ ] Create car form
  - [ ] Edit car form
  - [ ] Feature assignment (feature_categories → features)
  - [ ] Image upload to Supabase storage

### Epic D — Admin (Stretch)
- [ ] **Approvals**
  - [ ] Approve/reject providers
  - [ ] Approve/reject cars with rejection_reason and audit fields

## 4) File/folder plan (exact paths + component folder names)

> All component folders follow:
> ```
> ComponentName/
> ├── component-name.tsx
> ├── component-name.chunks.tsx
> ├── component-name.server.ts
> ├── component-name.lib.ts
> ├── component-name.dto.ts
> └── component-name.types.ts
> ```

**App Router**
- `apps/web/app/(main)/page.tsx`
- `apps/web/app/(main)/search/page.tsx`
- `apps/web/app/(main)/cars/page.tsx`
- `apps/web/app/(main)/cars/[slug]/page.tsx`
- `apps/web/app/(main)/providers/page.tsx`
- `apps/web/app/(main)/providers/[slug]/page.tsx`
- `apps/web/app/(main)/brands/page.tsx`
- `apps/web/app/(main)/brands/[slug]/page.tsx`
- `apps/web/app/(main)/body-types/page.tsx`
- `apps/web/app/(main)/body-types/[slug]/page.tsx`
- `apps/web/app/(main)/about/page.tsx`
- `apps/web/app/(main)/terms/page.tsx`
- `apps/web/app/(main)/privacy/page.tsx`
- `apps/web/app/(main)/contact/page.tsx`

**Auth**
- `apps/web/app/(auth)/sign-in/page.tsx`
- `apps/web/app/(auth)/sign-up/page.tsx`

**Account**
- `apps/web/app/(account)/profile/page.tsx`

**Provider**
- `apps/web/app/(provider)/dashboard/page.tsx`
- `apps/web/app/(provider)/dashboard/settings/page.tsx`
- `apps/web/app/(provider)/dashboard/cars/page.tsx`
- `apps/web/app/(provider)/dashboard/cars/new/page.tsx`
- `apps/web/app/(provider)/dashboard/cars/[carId]/edit/page.tsx`

**Admin (stretch)**
- `apps/web/app/(admin)/admin/providers/page.tsx`
- `apps/web/app/(admin)/admin/cars/page.tsx`

**Actions (`/actions/*`)**
- `apps/web/actions/cars.ts` (extend existing)
- `apps/web/actions/providers.ts`
- `apps/web/actions/brands.ts`
- `apps/web/actions/body-types.ts`
- `apps/web/actions/features.ts`
- `apps/web/actions/profile.ts`
- `apps/web/actions/uploads.ts`
- `apps/web/actions/admin.ts` (stretch)

**Component folders (sample set)**
- `apps/web/components/HomeHero/`
- `apps/web/components/FeaturedCars/`
- `apps/web/components/SearchFilters/`
- `apps/web/components/CarCard/`
- `apps/web/components/CarDetails/`
- `apps/web/components/ProviderCard/`
- `apps/web/components/ProviderDetail/`
- `apps/web/components/BrandGrid/`
- `apps/web/components/BodyTypeGrid/`
- `apps/web/components/AuthForm/`
- `apps/web/components/ProfileForm/`
- `apps/web/components/ProviderSettingsForm/`
- `apps/web/components/CarForm/`
- `apps/web/components/CarFeaturePicker/`
- `apps/web/components/ImageUploader/`
- `apps/web/components/DashboardStats/`
- `apps/web/components/AdminApprovalList/` (stretch)

## 5) Page-by-page plan (components, actions, queries, metadata)

Each page lists **components**, **server actions**, **Drizzle queries**, and **metadata fields** (via `generateMetadata`).

### Home (`/(main)/page.tsx`)
- **Components**: `HomeHero`, `FeaturedCars`, `ProviderCard`, `BrandGrid`
- **Server actions**: `listCars({ limit: 8, approvalStatus: "approved", availability: "available" })`, `listProviders()`, `listBrands()`
- **Drizzle**:
  - `db.query.cars.findMany({ where: approved & available, with: { model: { brand } }, limit })`
  - `db.query.providers.findMany({ where: active })`
  - `db.query.brands.findMany({ where: active })`
- **Metadata**: `title`, `description`, `openGraph: { title, description, images }`, `alternates`, `robots`

### Search (`/(main)/search/page.tsx`)
- **Components**: `SearchFilters`, `CarCard`, `Pagination`
- **Server actions**: `listCars(filters)`
- **Drizzle**:
  - `cars` join `models` + `brands` + `providers`
  - filter by provider/brand/body type/fuel/transmission/price
  - availability filter using `available_from` & `available_until` with dayjs
- **Metadata**: `title`, `description`, `openGraph`, `robots`

### Cars list (`/(main)/cars/page.tsx`) *(optional alias to /search)*
- Same as search, or redirect to `/search`.

### Car detail (`/(main)/cars/[slug]/page.tsx`)
- **Components**: `CarDetails`, `CarFeaturePicker` (read-only), `ProviderCard`
- **Server actions**: `getCarBySlug(slug)`, `getCarFeatures(carId)`
- **Drizzle**:
  - `db.query.cars.findFirst({ where: slug, with: { model: { brand }, provider, carFeatures: { feature, category } } })`
- **Metadata**: dynamic `title` (`{car.model.brand.name} {car.model.name}`), `description`, `openGraph` with primary image, `alternates: canonical`, `robots`

### Providers index (`/(main)/providers/page.tsx`)
- **Components**: `ProviderCard`
- **Server actions**: `listProviders()`
- **Drizzle**: `db.query.providers.findMany({ where: active })`
- **Metadata**: `title`, `description`, `openGraph`

### Provider detail (`/(main)/providers/[slug]/page.tsx`)
- **Components**: `ProviderDetail`, `CarCard`
- **Server actions**: `getProviderBySlug(slug)`, `listCars({ providerId })`
- **Drizzle**:
  - `db.query.providers.findFirst({ where: slug })`
  - `db.query.cars.findMany({ where: providerId & approved & active, with: { model: { brand } } })`
- **Metadata**: dynamic title/description, OG

### Brands index (`/(main)/brands/page.tsx`)
- **Components**: `BrandGrid`
- **Actions**: `listBrands()`
- **Drizzle**: `db.query.brands.findMany({ where: isActive })`
- **Metadata**: title/description/OG

### Brand detail (`/(main)/brands/[slug]/page.tsx`)
- **Components**: `BrandGrid` header, `CarCard`
- **Actions**: `getBrandBySlug(slug)`, `listCars({ brandId })`
- **Drizzle**:
  - `db.query.brands.findFirst({ where: slug })`
  - `db.query.cars.findMany({ where: model.brandId, with: { model } })`
- **Metadata**: dynamic title/description/OG

### Body types index (`/(main)/body-types/page.tsx`)
- **Components**: `BodyTypeGrid`
- **Actions**: `listBodyTypes()`
- **Drizzle**: `db.query.bodyTypes.findMany({ where: isActive })`
- **Metadata**: title/description/OG

### Body type detail (`/(main)/body-types/[slug]/page.tsx`)
- **Components**: `BodyTypeGrid` header, `CarCard`
- **Actions**: `getBodyTypeBySlug(slug)`, `listCars({ bodyTypeId })`
- **Drizzle**:
  - `db.query.bodyTypes.findFirst({ where: slug })`
  - `db.query.cars.findMany({ where: model.bodyTypeId })`
- **Metadata**: dynamic title/description/OG

### Static pages (`about`, `terms`, `privacy`, `contact`)
- **Components**: `StaticPageContent`
- **Actions**: none (static content)
- **Metadata**: title/description/OG

### Auth (`/sign-in`, `/sign-up`)
- **Components**: `AuthForm`
- **Actions**: Supabase client auth on client (or server action wrapper if needed)
- **Metadata**: title/description/OG (noindex optional)
- **Note**: redirect if already authed

### Profile (`/(account)/profile`)
- **Components**: `ProfileForm`, `ImageUploader`
- **Actions**: `getProfile`, `upsertProfile`
- **Drizzle**: `db.select().from(profiles).where(id = auth.uid())`
- **Metadata**: title/description/OG (noindex recommended)

### Provider Dashboard (`/(provider)/dashboard`)
- **Components**: `DashboardStats`, `CarCard` (summary)
- **Actions**: `listCars({ providerId })`
- **Drizzle**: `cars` count by approval_status
- **Metadata**: title/description (noindex)

### Provider Settings (`/(provider)/dashboard/settings`)
- **Components**: `ProviderSettingsForm`
- **Actions**: `getProviderByUser`, `upsertProvider`
- **Drizzle**:
  - `providers` filtered by `owner_id` (if available in schema) or via relation to profiles
- **Metadata**: title/description (noindex)

### Provider Cars List (`/(provider)/dashboard/cars`)
- **Components**: `CarCard`, `CarStatusBadge`
- **Actions**: `listCars({ providerId })`
- **Drizzle**: same as above
- **Metadata**: title/description (noindex)

### Provider Car Create/Edit
- **Components**: `CarForm`, `CarFeaturePicker`, `ImageUploader`
- **Actions**: `createCar`, `updateCar`, `setCarFeatures`, `listBrands`, `listBodyTypes`, `listFeaturesByCategory`
- **Drizzle**: `cars` insert/update, `car_features` upsert
- **Metadata**: title/description (noindex)

### Admin (stretch)
- **Components**: `AdminApprovalList`
- **Actions**: `approveCar`, `rejectCar`, `approveProvider`, `rejectProvider`
- **Drizzle**: update approval fields + audit fields
- **Metadata**: title/description (noindex)

## 6) Server actions (DTOs, output shapes, Drizzle pseudo-query)

All actions live in `/apps/web/actions/*` and follow:
```ts
export type ActionResult<T> =
  | { success: true; data: T }
  | { success: false; error: string };
```

### `listCars(filters)`
**DTO (Zod)**
```ts
z.object({
  providerId: z.string().uuid().optional(),
  brandId: z.string().uuid().optional(),
  bodyTypeId: z.string().uuid().optional(),
  fuelType: z.enum(["petrol","diesel","electric","hybrid","plug_in_hybrid"]).optional(),
  transmissionType: z.enum(["automatic","manual","cvt","semi_automatic"]).optional(),
  minPrice: z.number().optional(),
  maxPrice: z.number().optional(),
  availableFrom: z.string().optional(),
  availableUntil: z.string().optional(),
  limit: z.number().optional(),
  offset: z.number().optional(),
})
```
**Output**: `ActionResult<{ items: CarWithDetails[]; total: number }>`
**Drizzle pseudo-query**
```
select cars
join models -> brands
join providers
where approval_status = 'approved'
  and status = 'active'
  and availability = 'available'
  and (brandId/bodyTypeId/fuel/transmission filters)
  and (price filters)
  and (dayjs range: available_from <= requestedFrom && available_until >= requestedUntil)
order by created_at desc
limit/offset
```

### `getCarBySlug(slug)`
**DTO**: `z.object({ slug: z.string().min(1) })`
**Output**: `ActionResult<CarDetail | null>`
**Drizzle**:
```
db.query.cars.findFirst({
  where: eq(cars.slug, slug),
  with: { model: { brand }, provider, carFeatures: { feature: { category } } }
})
```

### `listProviders()`
**DTO**: `z.object({})`
**Output**: `ActionResult<Provider[]>`
**Drizzle**: `db.query.providers.findMany({ where: status = "active" })`

### `getProviderBySlug(slug)`
**DTO**: `z.object({ slug: z.string().min(1) })`
**Output**: `ActionResult<ProviderWithCars>`
**Drizzle**:
```
provider = db.query.providers.findFirst({ where: eq(slug) })
cars = db.query.cars.findMany({ where: providerId & approved & active })
```

### `listBrands()`
**DTO**: `z.object({})`
**Output**: `ActionResult<Brand[]>`
**Drizzle**: `db.query.brands.findMany({ where: isActive })`

### `listBodyTypes()`
**DTO**: `z.object({})`
**Output**: `ActionResult<BodyType[]>`
**Drizzle**: `db.query.bodyTypes.findMany({ where: isActive })`

### `listFeaturesByCategory()`
**DTO**: `z.object({})`
**Output**: `ActionResult<{ category: FeatureCategory; features: Feature[] }[]>`
**Drizzle**:
```
db.query.featureCategories.findMany({
  with: { features: true },
  where: isActive
})
```

### `getCarFeatures(carId)`
**DTO**: `z.object({ carId: z.string().uuid() })`
**Output**: `ActionResult<Feature[]>`
**Drizzle**:
```
db.query.carFeatures.findMany({
  where: eq(carFeatures.carId, carId),
  with: { feature: { category } }
})
```

### `upsertProvider()`
**DTO**: `z.object({ id?, name, slug, description?, logoUrl?, contactEmail?, phone?, address?, ... })`
**Output**: `ActionResult<Provider>`
**Drizzle**:
```
db.insert(providers).values(dto).onConflictDoUpdate({ target: providers.id, set: dto })
```

### `createCar()`
**DTO**: `z.object({ providerId, modelId, slug, year, dailyRate?, ... })`
**Output**: `ActionResult<Car>`
**Drizzle**:
```
db.insert(cars).values({ ...dto, approvalStatus: "pending" }).returning()
```

### `updateCar()`
**DTO**: `z.object({ id, ...fields })`
**Output**: `ActionResult<Car>`
**Drizzle**:
```
db.update(cars).set(dto).where(eq(cars.id, dto.id)).returning()
```

### `setCarFeatures(carId, featureIds[])`
**DTO**:
```ts
z.object({
  carId: z.string().uuid(),
  featureIds: z.array(z.string().uuid())
})
```
**Output**: `ActionResult<{ carId: string; featureIds: string[] }>`
**Drizzle**:
```
db.delete(carFeatures).where(eq(carFeatures.carId, carId))
db.insert(carFeatures).values(featureIds.map(id => ({ carId, featureId: id })))
```

### `uploadImages` (client -> Supabase storage, then DB)
**DTO**: `z.object({ carId: z.string().uuid(), imageUrls: z.array(z.string().url()) })`
**Output**: `ActionResult<{ primaryImageUrl: string; images: string[] }>`
**Drizzle**:
```
db.update(cars).set({ primaryImageUrl, images }).where(eq(cars.id, carId))
```

### Admin (stretch)
- `approveCar({ carId, approvedBy })` → set `approvalStatus = "approved"`, `approvedAt`, `approvedBy`
- `rejectCar({ carId, rejectionReason, approvedBy })`
- `approveProvider({ providerId, approvedBy })`
- `rejectProvider({ providerId, rejectionReason, approvedBy })`

## 7) SEO & metadata strategy

- **Global defaults** in `app/layout.tsx`:
  - `metadataBase`, `title.template`, `description`, `openGraph: { type: "website", siteName, images }`
- **Per-page `generateMetadata`**:
  - Use car/provider/brand/body type names for dynamic title/description
  - `openGraph.images` from car primary image or provider logo
  - `alternates.canonical` for detail pages
  - `robots: { index: false }` for private routes (`/dashboard`, `/profile`, `/admin`)
- **Sitemap** via `app/sitemap.ts`:
  - Include static routes + dynamic routes (cars, providers, brands, body types)
  - Fetch slugs via server actions (drizzle)
- **Robots** via `app/robots.ts`:
  - Allow public, disallow `/dashboard`, `/profile`, `/admin`, `/sign-in`, `/sign-up`

## 8) Real rental flow missing tables (out of MVP scope)

To support **real bookings/payments**, add:
- `bookings` (car_id, renter_id, start/end, status)
- `availability_blocks` (car_id, start/end, reason)
- `payments` (booking_id, provider_id, amount, status, method)
- `pricing_rules` (seasonal, weekend, long-term discounts)
- `pickup_dropoff_locations`
- `reviews_ratings`
- `verification_documents` (license, ID)
