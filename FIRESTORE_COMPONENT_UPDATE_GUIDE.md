# Frontend Component Update Guide (v3.1)

## Quick Start: Using New Firestore Hooks

All components should be updated to use the new Firestore hooks instead of legacy endpoints.

---

## 1. Dashboard Component Update

### Before (Legacy)
```typescript
// OLD: Multiple API calls, 40-300x slower
const dashboardStats = await apiClient.getOverviewStats();
const recentProperties = await apiClient.getAllData();
```

### After (Firestore - v3.1)
```typescript
// NEW: Single optimized call, 40-300x faster
const { data: stats, loading, error } = useFirestoreDashboard();
const { data: newest, loading: newestLoading } = useFirestoreNewest({ limit: 10 });
const { data: hotDeals } = useFirestoreHotDeals({ limit: 5 });
```

### Implementation in `app/dashboard/page.tsx`
```typescript
"use client";

import {
  useFirestoreDashboard,
  useFirestoreNewest,
  useFirestoreHotDeals,
  useFirestoreDashboardPolling,
} from "@/lib/hooks";

export default function DashboardPage() {
  // Main dashboard stats - cache for 1 hour
  const { data: stats, loading, error, refetch } = useFirestoreDashboard();

  // Recent listings with real-time polling
  const { data: newest } = useFirestoreNewestPolling({
    interval: 30000, // Update every 30 seconds
  });

  // Hot deals
  const { data: hotDeals } = useFirestoreHotDeals({ limit: 5 });

  if (loading) return <DashboardSkeleton />;
  if (error) return <ErrorBanner error={error} />;

  return (
    <div>
      {/* Key Stats */}
      <div className="grid grid-cols-4 gap-4">
        <StatsCard
          title="Total Properties"
          value={stats?.total_properties}
          icon={<Home />}
        />
        <StatsCard
          title="Total Sites"
          value={stats?.total_sites}
          icon={<Database />}
        />
        <StatsCard
          title="Avg Price"
          value={`₦${(stats?.price_range?.avg / 1000000).toFixed(1)}M`}
          icon={<TrendingUp />}
        />
        <StatsCard
          title="Premium Deals"
          value={hotDeals?.length || 0}
          icon={<Zap />}
        />
      </div>

      {/* Recent Listings */}
      <Card>
        <CardHeader>Recent Listings</CardHeader>
        <CardContent>
          {newest?.map((property) => (
            <PropertyCard key={property.metadata?.hash} property={property} />
          ))}
        </CardContent>
      </Card>
    </div>
  );
}
```

---

## 2. Property Listing Component Update

### Before (Legacy - Flat Structure)
```typescript
interface Property {
  title: string;
  price: number;
  location: string;
  bedrooms?: number;
  // Limited fields
}

// Render
<div>{property.price}</div>
<div>{property.bedrooms} beds</div>
```

### After (Firestore - Rich Nested Structure)
```typescript
import type { FirestoreProperty } from "@/lib/types";

interface PropertyCardProps {
  property: FirestoreProperty;
}

export function PropertyCard({ property }: PropertyCardProps) {
  return (
    <Card className="hover:shadow-lg transition">
      {/* Image */}
      <img
        src={property.media.images[0]?.url}
        alt={property.basic_info.title}
        className="w-full h-64 object-cover"
      />

      {/* Tags */}
      <div className="flex gap-2 p-2">
        {property.tags.premium && <Badge>⭐ Premium</Badge>}
        {property.tags.hot_deal && <Badge className="bg-red-500">🔥 Hot Deal</Badge>}
        {property.metadata?.quality_score > 80 && <Badge>✓ Verified</Badge>}
      </div>

      {/* Title */}
      <h3>{property.basic_info.title}</h3>

      {/* Rich Info with Nested Fields */}
      <div className="grid grid-cols-2 gap-2">
        <div>
          <span className="text-sm font-semibold">Price</span>
          <p>₦{(property.financial.price / 1000000).toFixed(1)}M</p>
        </div>
        <div>
          <span className="text-sm font-semibold">Price/BR</span>
          <p>₦{(property.financial.price_per_bedroom / 1000000).toFixed(1)}M</p>
        </div>
        <div>
          <span className="text-sm font-semibold">Bedrooms</span>
          <p>{property.property_details.bedrooms}</p>
        </div>
        <div>
          <span className="text-sm font-semibold">Furnishing</span>
          <p className="capitalize">{property.property_details.furnishing}</p>
        </div>
      </div>

      {/* Location & Landmarks */}
      <div>
        <span className="text-sm font-semibold">Location</span>
        <p>{property.location.area}, {property.location.lga}</p>
        {property.location.landmarks.length > 0 && (
          <p className="text-xs text-gray-500">
            Near: {property.location.landmarks.slice(0, 2).join(', ')}
          </p>
        )}
      </div>

      {/* Amenities */}
      {property.amenities.features.length > 0 && (
        <div>
          <span className="text-sm font-semibold">Amenities</span>
          <div className="flex flex-wrap gap-1">
            {property.amenities.features.slice(0, 3).map((amenity) => (
              <Badge key={amenity} variant="outline">{amenity}</Badge>
            ))}
          </div>
        </div>
      )}

      {/* Quality Score */}
      <div className="flex items-center gap-2">
        <span className="text-sm font-semibold">Quality</span>
        <ProgressBar value={property.metadata.quality_score} max={100} />
        <span className="text-xs">{property.metadata.quality_score}%</span>
      </div>
    </Card>
  );
}
```

---

## 3. Advanced Search/Filter Component

### Before (Legacy - Limited Filters)
```typescript
// OLD: Limited to basic fields
const filters = {
  price_min: 5000000,
  price_max: 50000000,
  bedrooms: 3,
  location: "Lekki",
};
```

### After (Firestore - Rich Nested Filtering)
```typescript
import { useFirestoreSearch } from "@/lib/hooks";
import type { FirestoreSearchRequest } from "@/lib/types";

export function AdvancedSearchPage() {
  const [searchRequest, setSearchRequest] = useState<FirestoreSearchRequest>({
    filters: {},
  });

  const { data: results, loading, error } = useFirestoreSearch(searchRequest);

  const handleSearch = () => {
    setSearchRequest({
      filters: {
        // Location filters (NEW!)
        area: formData.area,
        lga: formData.lga,
        // Price filters
        price_min: formData.priceMin,
        price_max: formData.priceMax,
        // Property details
        bedrooms_min: formData.minBedrooms,
        bedrooms_max: formData.maxBedrooms,
        bathrooms_min: formData.minBathrooms,
        property_type: formData.propertyType,
        // Status filters (NEW!)
        furnishing: formData.furnishing,
        condition: formData.condition,
        listing_type: formData.listingType,
        // Quality & tags (NEW!)
        quality_score_min: formData.qualityScore / 100,
        is_premium: formData.isPremium,
        is_hot_deal: formData.isHotDeal,
        is_verified: formData.isVerified,
        // Amenities (NEW!)
        amenities: formData.selectedAmenities,
      },
      sort_by: formData.sortBy,
      sort_desc: formData.sortDesc,
      limit: 50,
    });
  };

  return (
    <div>
      {/* Advanced Filters Form */}
      <div className="space-y-4">
        {/* Location Section (NEW!) */}
        <div>
          <label>Area/Neighborhood</label>
          <select onChange={(e) => setFormData({ ...formData, area: e.target.value })}>
            <option>Lekki Phase 1</option>
            <option>Lekki Phase 2</option>
            <option>Victoria Island</option>
            <option>Yaba</option>
            {/* All Lagos areas */}
          </select>
        </div>

        {/* LGA Filter (NEW!) */}
        <div>
          <label>Local Government Area</label>
          <select onChange={(e) => setFormData({ ...formData, lga: e.target.value })}>
            <option>Eti-Osa</option>
            <option>Lagos Island</option>
            <option>Surulere</option>
            <option>Mushin</option>
            {/* All Lagos LGAs */}
          </select>
        </div>

        {/* Furnishing Filter (NEW!) */}
        <div>
          <label>Furnishing</label>
          <select onChange={(e) => setFormData({ ...formData, furnishing: e.target.value })}>
            <option value="">Any</option>
            <option value="furnished">Furnished</option>
            <option value="semi-furnished">Semi-Furnished</option>
            <option value="unfurnished">Unfurnished</option>
          </select>
        </div>

        {/* Quality Score Slider (NEW!) */}
        <div>
          <label>Minimum Quality Score</label>
          <Slider
            value={[formData.qualityScore]}
            onValueChange={(value) =>
              setFormData({ ...formData, qualityScore: value[0] })
            }
            min={0}
            max={100}
          />
          <span>{formData.qualityScore}%</span>
        </div>

        {/* Tag Filters (NEW!) */}
        <div className="flex gap-4">
          <Checkbox
            label="Premium Only"
            checked={formData.isPremium}
            onChange={(checked) => setFormData({ ...formData, isPremium: checked })}
          />
          <Checkbox
            label="Hot Deals Only"
            checked={formData.isHotDeal}
            onChange={(checked) => setFormData({ ...formData, isHotDeal: checked })}
          />
          <Checkbox
            label="Verified Only"
            checked={formData.isVerified}
            onChange={(checked) => setFormData({ ...formData, isVerified: checked })}
          />
        </div>

        {/* Amenities Multi-Select (NEW!) */}
        <div>
          <label>Amenities</label>
          <MultiSelect
            options={amenityOptions}
            selected={formData.selectedAmenities}
            onChange={(amenities) =>
              setFormData({ ...formData, selectedAmenities: amenities })
            }
          />
        </div>

        <Button onClick={handleSearch}>Search Properties</Button>
      </div>

      {/* Results */}
      {loading && <div>Searching...</div>}
      {error && <ErrorBanner error={error} />}
      {results && (
        <div className="grid grid-cols-3 gap-4">
          {results.map((property) => (
            <PropertyCard key={property.metadata.hash} property={property} />
          ))}
        </div>
      )}
    </div>
  );
}
```

---

## 4. Location-Based Browsing (NEW!)

### Filter by LGA
```typescript
import { useFirestoreByLga } from "@/lib/hooks";

export function ByLgaPage({ lga }: { lga: string }) {
  const { data: properties, loading } = useFirestoreByLga(lga, {
    limit: 50,
    sort_by: "price",
    sort_desc: false,
  });

  return (
    <div>
      <h1>Properties in {lga}</h1>
      {properties?.map((p) => <PropertyCard key={p.metadata.hash} property={p} />)}
    </div>
  );
}
```

### Filter by Area/Neighborhood
```typescript
import { useFirestoreByArea } from "@/lib/hooks";

export function ByAreaPage({ area }: { area: string }) {
  const { data: properties } = useFirestoreByArea(area, { limit: 50 });

  return (
    <div>
      <h1>Properties in {area}</h1>
      {properties?.map((p) => <PropertyCard key={p.metadata.hash} property={p} />)}
    </div>
  );
}
```

---

## 5. Hot Deals Showcase (NEW!)

```typescript
import { useFirestoreHotDealsPolling } from "@/lib/hooks";

export function HotDealsPage() {
  // Real-time updates every 30 seconds
  const { data: hotDeals, loading } = useFirestoreHotDealsPolling({
    interval: 30000,
  });

  return (
    <div>
      <h1>🔥 Hot Deals</h1>
      <p>Properties with price per bedroom below ₦15M</p>

      <div className="grid grid-cols-3 gap-4">
        {hotDeals?.map((property) => (
          <Card key={property.metadata.hash}>
            <Badge className="bg-red-500">🔥 HOT DEAL</Badge>
            <PropertyCard property={property} />
            <div className="bg-red-50 p-2">
              <p className="text-red-700 font-bold">
                ₦{(property.financial.price_per_bedroom / 1000000).toFixed(1)}M per bedroom
              </p>
            </div>
          </Card>
        ))}
      </div>
    </div>
  );
}
```

---

## 6. New Pages to Create

### `app/locations/page.tsx` - Browse by LGA
```typescript
import { useFirestoreByLga } from "@/lib/hooks";

const LAGOS_LGAS = [
  "Eti-Osa",
  "Lagos Island",
  "Ikoyi",
  "Surulere",
  "Mushin",
  // ... all 20 Lagos LGAs
];

export default function LocationsPage() {
  return (
    <div>
      <h1>Browse by LGA</h1>
      <div className="grid grid-cols-2 gap-4">
        {LAGOS_LGAS.map((lga) => (
          <LocationCard key={lga} lga={lga} />
        ))}
      </div>
    </div>
  );
}

function LocationCard({ lga }: { lga: string }) {
  const { data: properties } = useFirestoreByLga(lga, { limit: 5 });

  return (
    <Link href={`/locations/${lga}`}>
      <Card className="hover:shadow-lg">
        <h3>{lga}</h3>
        <p>{properties?.length || 0} properties</p>
      </Card>
    </Link>
  );
}
```

### `app/hot-deals/page.tsx` - Hot Deals Showcase
```typescript
export default function HotDealsPage() {
  return <HotDealsShowcase />;
}
```

### `app/properties/verified/page.tsx` - Verified Properties
```typescript
import { useFirestoreVerified } from "@/lib/hooks";

export default function VerifiedPropertiesPage() {
  const { data: properties, loading } = useFirestoreVerified({ limit: 100 });

  return (
    <div>
      <h1>✓ Verified Properties</h1>
      <PropertyGrid properties={properties} />
    </div>
  );
}
```

---

## Migration Checklist

### Phase 1: Foundation
- [x] Update lib/types.ts with FirestoreProperty
- [x] Add Firestore methods to lib/api.ts
- [x] Create lib/hooks/useFirestore.ts with 20+ hooks
- [x] Export all hooks from lib/hooks/index.ts

### Phase 2: Dashboard
- [ ] Update app/dashboard/page.tsx to use useFirestoreDashboard
- [ ] Replace legacy stats with Firestore stats
- [ ] Add hot deals widget
- [ ] Add real-time newest listings (polling)

### Phase 3: Property Display
- [ ] Create PropertyCard component for FirestoreProperty
- [ ] Update property listings to show new fields
- [ ] Add auto-tag badges (premium, hot-deal)
- [ ] Display amenities, landmarks, quality score

### Phase 4: Filtering & Search
- [ ] Update search component with new filters
- [ ] Add furnishing filter UI
- [ ] Add LGA/area selector
- [ ] Add quality score slider
- [ ] Add amenity multi-select

### Phase 5: New Pages
- [ ] Create app/locations/page.tsx (browse by LGA)
- [ ] Create app/hot-deals/page.tsx
- [ ] Create app/properties/verified/page.tsx
- [ ] Create app/areas/[area]/page.tsx
- [ ] Create app/lga/[lga]/page.tsx

### Phase 6: Polish
- [ ] Update all type references from Property to FirestoreProperty
- [ ] Add loading skeletons
- [ ] Add error boundaries
- [ ] Test with real Firestore data
- [ ] Performance testing

---

## Key Differences: Legacy vs. Firestore

| Aspect | Legacy | Firestore |
|--------|--------|-----------|
| **Speed** | Slow (flat files) | 40-300x faster |
| **Data Structure** | Flat | 9-category nested |
| **Auto-Tagging** | None | Premium, Hot Deal |
| **Filters** | Basic | 20+ filter options |
| **Location Data** | Simple string | Full hierarchy + 50+ landmarks |
| **Quality Scoring** | Manual | Auto-calculated |
| **Furnishing** | Missing | Auto-inferred |
| **Condition** | Missing | Auto-detected |
| **Search Keywords** | None | Auto-generated |
| **Real-time Updates** | Not available | Available (polling) |

---

## Common Patterns

### Pattern 1: Basic Hook Usage
```typescript
const { data, loading, error } = useFirestoreTopDeals({ limit: 50 });
```

### Pattern 2: Error Fallback
```typescript
const { data: firestoreData, error: fsError } = useFirestoreDashboard();
const { data: legacyData, loading: legacyLoading } = useApi(getLegacy, {
  immediate: !!fsError,
});
const data = fsError ? legacyData : firestoreData;
```

### Pattern 3: Real-time Polling
```typescript
const { data: hotDeals } = useFirestoreHotDealsPolling({ interval: 30000 });
```

### Pattern 4: Advanced Search
```typescript
const { data: results } = useFirestoreSearch({
  filters: {
    location: "Lekki",
    furnishing: "furnished",
    is_premium: true,
  },
  sort_by: "price",
  limit: 50,
});
```

---

**Next Steps:**
1. Start with dashboard component (simplest)
2. Move to property cards (most visible)
3. Add filters (most complex)
4. Create new pages
5. Test thoroughly with real data

