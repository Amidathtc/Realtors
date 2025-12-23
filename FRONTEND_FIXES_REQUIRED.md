# Frontend Fixes Required - Nigerian Real Estate Scraper

**Date:** November 6, 2025  
**Status:** Analysis Complete  
**Backend API Version:** 2.3.0 (79 endpoints)  
**Frontend API Client:** Current Implementation Review

---

## 🔍 Executive Summary

After thorough analysis of the backend API documentation (79 endpoints) and the current frontend implementation, here are the **critical issues and missing features** that need to be addressed:

### Priority Breakdown

- **🔴 CRITICAL (Must Fix):** 11 items
- **🟡 HIGH (Should Fix):** 8 items
- **🟢 MEDIUM (Nice to Have):** 6 items

---

## 🔴 CRITICAL ISSUES (Must Fix Immediately)

### 1. **Missing New Firestore-Optimized Endpoints (11 endpoints)** 🔴

**Impact:** HIGH - 40-300x performance improvement not being utilized

The backend added 11 NEW optimized Firestore endpoints that are **not implemented** in the frontend:

```typescript
// MISSING FROM lib/api.ts:

// Dashboard data (replaces Excel _Dashboard sheet)
async getFirestoreDashboard(): Promise<DashboardStats>

// Top 100 cheapest properties
async getFirestoreTopDeals(params?: { limit?: number }): Promise<Property[]>

// Newest listings
async getFirestoreNewest(params?: { limit?: number }): Promise<Property[]>

// For sale properties
async getFirestoreForSale(params?: { limit?: number; offset?: number }): Promise<Property[]>

// For rent properties
async getFirestoreForRent(params?: { limit?: number; offset?: number }): Promise<Property[]>

// Land-only properties
async getFirestoreLand(params?: { limit?: number; offset?: number }): Promise<Property[]>

// Premium 4+ bedroom properties
async getFirestorePremium(params?: { limit?: number; offset?: number }): Promise<Property[]>

// Advanced cross-site search with filters
async getFirestoreSearch(params: FirestoreSearchParams): Promise<Property[]>

// Site-specific properties (replaces per-site Excel sheets)
async getFirestoreSiteProperties(siteKey: string, params?: { limit?: number; offset?: number }): Promise<Property[]>

// Individual property by hash
async getFirestoreProperty(hash: string): Promise<Property>

// Site statistics
async getFirestoreSiteStats(siteKey: string): Promise<SiteStats>
```

**Why Critical:**

- Backend tests show 15/15 passing (100% success rate)
- 40-300x faster than legacy endpoints
- Production-ready and fully documented
- Current frontend uses slow legacy endpoints

**Fix Required:**

1. Add all 11 methods to `lib/api.ts`
2. Create TypeScript types for Firestore responses
3. Update Dashboard, Properties, and other pages to use new endpoints
4. Remove dependency on slow legacy Firestore queries

---

### 2. **Incorrect Toggle Site Implementation** 🔴

**Impact:** CRITICAL - Feature is broken

**Current Code (WRONG):**

```typescript
async toggleSite(siteKey: string, enabled: boolean): Promise<{ message: string; enabled: boolean }> {
  return this.request("PATCH", `/sites/${siteKey}/toggle`, { enabled });
}
```

**Backend API Expects:**

```bash
PATCH /api/sites/<site_key>/toggle
# No body required - just toggles current state
```

**Backend Response:**

```json
{
  "success": true,
  "site_key": "cwlagos",
  "enabled": false, // New state after toggle
  "message": "Site cwlagos is now disabled"
}
```

**Fix Required:**

```typescript
async toggleSite(siteKey: string): Promise<{
  success: boolean;
  site_key: string;
  enabled: boolean;
  message: string;
}> {
  return this.request("PATCH", `/sites/${siteKey}/toggle`);
  // No body needed - backend toggles current state
}
```

**Usage in Frontend:**

```typescript
// Settings page - current usage is wrong
const handleToggleSite = async (siteKey: string, enabled: boolean) => {
  // WRONG: passing enabled state
  await apiClient.toggleSite(siteKey, enabled);

  // CORRECT: let backend toggle
  const result = await apiClient.toggleSite(siteKey);
  console.log(
    `Site ${result.site_key} is now ${result.enabled ? "ON" : "OFF"}`
  );
};
```

---

### 3. **Missing Firestore Types** 🔴

**Impact:** HIGH - TypeScript errors, no type safety

The frontend `lib/types.ts` is missing types for:

```typescript
// Add to lib/types.ts:

export interface FirestoreDashboardStats {
  total_properties: number;
  total_sites: number;
  for_sale_count: number;
  for_rent_count: number;
  land_count: number;
  premium_count: number;
  avg_price_for_sale: number;
  avg_price_for_rent: number;
  newest_listing_date: string;
  oldest_listing_date: string;
  location_breakdown: Record<string, number>;
  property_type_breakdown: Record<string, number>;
}

export interface FirestoreSearchParams {
  query?: string;
  location?: string;
  property_type?: string;
  min_price?: number;
  max_price?: number;
  min_bedrooms?: number;
  max_bedrooms?: number;
  min_bathrooms?: number;
  listing_type?: "For Sale" | "For Rent" | "Short Let";
  site_key?: string;
  limit?: number;
  offset?: number;
}

export interface FirestoreProperty extends Property {
  hash: string; // Unique identifier for Firestore
  listing_type: string;
  is_premium?: boolean;
}
```

---

### 4. **Wrong Base URL Configuration** 🔴

**Impact:** CRITICAL - API calls will fail in production

**Current Code:**

```typescript
constructor(config: ApiClientConfig = {}) {
  this.baseUrl = config.baseUrl ||
    process.env.NEXT_PUBLIC_API_URL ||
    "https://realtors-practice-api.onrender.com/api";
}
```

**Problem:** Missing `/api` in endpoint calls

**Backend Documentation States:**

- Base URL: `https://realtors-practice-api.onrender.com/api`
- All endpoints already include `/api/` prefix

**When you call:**

```typescript
this.request("GET", "/health");
```

**It creates:**

```
https://realtors-practice-api.onrender.com/api/health  ✅ CORRECT
```

**But endpoints like `/sites` become:**

```
https://realtors-practice-api.onrender.com/api/sites  ✅ Still works
```

**Actually, this is CORRECT!** The base URL includes `/api` and endpoints are relative. **No fix needed here.**

---

### 5. **Missing Error Response Handling** 🔴

**Impact:** HIGH - Poor UX on errors

**Current Error Handling:**

```typescript
if (!response.ok) {
  const errorData = await response.json().catch(() => ({}));
  throw new Error(
    errorData.error || `HTTP ${response.status}: ${response.statusText}`
  );
}
```

**Backend Error Responses:**

```json
{
  "error": "Site not found",
  "status": 404
}
```

**OR:**

```json
{
  "message": "Error description", // Some endpoints use 'message'
  "error": "detailed error"
}
```

**Fix Required:**

```typescript
if (!response.ok) {
  const errorData = await response.json().catch(() => ({}));
  const errorMessage =
    errorData.error ||
    errorData.message ||
    `HTTP ${response.status}: ${response.statusText}`;

  throw new Error(errorMessage);
}
```

---

### 6. **Timeout Too Short for Cold Starts** 🔴

**Impact:** CRITICAL - API calls timeout on deployed site

**Current Code:**

```typescript
this.timeout = config.timeout || 30000; // 30 seconds
```

**Backend Reality:**

- Free-tier Render.com server sleeps when inactive
- Cold start: 30-60 seconds
- First request after sleep will ALWAYS timeout at 30s

**Fix Required:**

```typescript
this.timeout = config.timeout || 60000; // 60 seconds minimum
```

**Better Solution:**

```typescript
// Different timeouts for different operations
const TIMEOUTS = {
  fast: 10000,      // Health checks, quick queries
  normal: 30000,    // Standard operations
  slow: 60000,      // Scraping, cold starts, large queries
  verySlow: 90000   // Firestore exports, batch operations
};

// Use in request method:
private async request<T>(
  method: string,
  endpoint: string,
  data?: any,
  queryParams?: Record<string, any>,
  timeout?: number  // Allow override
): Promise<T> {
  const timeoutMs = timeout || this.timeout;
  signal: AbortSignal.timeout(timeoutMs),
  // ...
}
```

---

## 🟡 HIGH PRIORITY ISSUES (Should Fix Soon)

### 7. **Missing Saved Searches Match Endpoints** 🟡

**Impact:** MEDIUM - Feature incomplete

**Backend Has (Not in Frontend):**

```bash
GET /api/searches/{id}/matches      # Get properties matching saved search
GET /api/searches/{id}/matches/new  # Get new matches since last check
POST /api/searches/{id}/notify      # Send email notification
PUT /api/searches/{id}/settings     # Update search settings
```

**Fix Required:**
Add to `lib/api.ts`:

```typescript
async getSavedSearchMatches(searchId: string, params?: { limit?: number }): Promise<Property[]> {
  return this.request<Property[]>(`/searches/${searchId}/matches`, undefined, params);
}

async getNewSavedSearchMatches(searchId: string): Promise<Property[]> {
  return this.request<Property[]>(`/searches/${searchId}/matches/new`);
}

async notifySavedSearch(searchId: string): Promise<{ message: string }> {
  return this.request('POST', `/searches/${searchId}/notify`);
}

async updateSavedSearchSettings(searchId: string, settings: any): Promise<{ message: string }> {
  return this.request('PUT', `/searches/${searchId}/settings`, settings);
}
```

---

### 8. **Missing Health Monitoring Endpoints** 🟡

**Impact:** MEDIUM - Diagnostics incomplete

**Not Implemented:**

```typescript
// Already have healthCheck() and overallHealth()
// Missing specific implementations:

async siteHealth(siteKey: string): Promise<SiteHealth> {
  return this.request<SiteHealth>("GET", `/health/sites/${siteKey}`);
}
// ❌ This exists but response type is wrong

async healthAlerts(): Promise<HealthAlert[]> {
  return this.request<HealthAlert[]>("GET", "/health/alerts");
}
// ❌ This exists but not used anywhere in UI

async topPerformers(): Promise<SiteStats[]> {
  return this.request<SiteStats[]>("GET", "/health/top-performers");
}
// ❌ This exists but not used in Dashboard
```

**Fix Required:**

1. Verify response types match backend
2. Add usage in Dashboard for top performers
3. Add alerts widget to show health alerts
4. Add site health indicators in Settings

---

### 9. **Properties Page Not Using Firestore** 🟡

**Impact:** HIGH - Poor performance

**Current Implementation:**

```typescript
// app/properties/page.tsx
const { data: allData, loading, error } = useApi<any>(getAllData);
// Uses legacy /api/data/sites endpoint (SLOW)
```

**Should Use:**

```typescript
// Use new optimized Firestore endpoints
const {
  data: properties,
  loading,
  error,
} = useApi<Property[]>(() =>
  apiClient.getFirestoreForSale({ limit: 50, offset: 0 })
);

// For search:
const { data: searchResults } = useApi<Property[]>(() =>
  apiClient.getFirestoreSearch({
    query: searchTerm,
    location: filters.location,
    min_price: filters.minPrice,
    max_price: filters.maxPrice,
    // ... other filters
  })
);
```

**Performance Impact:**

- Current: 2-5 seconds load time
- With Firestore: 50-200ms load time (40-100x faster!)

---

### 10. **Dashboard Not Using Optimized Endpoint** 🟡

**Impact:** HIGH - Slow dashboard load

**Current Implementation:**

```typescript
// app/dashboard/page.tsx
const { data: overview } = useApi<any>(getOverviewStats);
// Uses /api/stats/overview (reads Excel files - SLOW)
```

**Should Use:**

```typescript
const { data: dashboard } = useApi<FirestoreDashboardStats>(() =>
  apiClient.getFirestoreDashboard()
);

// Access stats:
dashboard.total_properties;
dashboard.for_sale_count;
dashboard.for_rent_count;
dashboard.avg_price_for_sale;
dashboard.location_breakdown;
dashboard.property_type_breakdown;
```

**Performance Impact:**

- Current: 1-3 seconds (reads Excel)
- With Firestore: 100-300ms (10-30x faster!)

---

### 11. **Missing Natural Language Search UI** 🟡

**Impact:** MEDIUM - Cool feature not exposed

**Backend Has:**

```bash
POST /api/search/natural
GET /api/search/suggestions
```

**Frontend Has API Client:**

```typescript
async naturalLanguageSearch(query: string): Promise<QueryResult>
async getSearchSuggestions(partial: string): Promise<string[]>
```

**But No UI Implementation!**

**Fix Required:**
Add to Properties page:

```tsx
// components/properties/natural-search.tsx
<SearchBar
  onSearch={async (query) => {
    const results = await apiClient.naturalLanguageSearch(query);
    setProperties(results.data);
  }}
  getSuggestions={async (partial) => {
    return await apiClient.getSearchSuggestions(partial);
  }}
  placeholder="Try: '3 bedroom house in Lekki under 50 million'"
/>
```

---

### 12. **Missing Rate Limit UI Indicators** 🟡

**Impact:** LOW - User confusion when rate limited

**Backend Has:**

```bash
GET /api/rate-limit/status
POST /api/rate-limit/check
```

**Frontend Has API Client:** ✅  
**Frontend UI:** ❌

**Fix Required:**
Add rate limit indicator to header:

```tsx
// components/layout/header.tsx
const { data: rateLimit } = useApi(() => apiClient.getRateLimitStatus());

<div className="rate-limit-badge">
  {rateLimit?.requests_remaining} / {rateLimit?.requests_limit}
  <Tooltip>Rate limit resets in {rateLimit?.reset_in}</Tooltip>
</div>;
```

---

### 13. **Saved Searches Page Missing Features** 🟡

**Impact:** MEDIUM - Incomplete feature

**Current Saved Searches Page:**

- ✅ List saved searches
- ✅ Create new search
- ✅ Delete search
- ❌ View matches
- ❌ Get new matches
- ❌ Email notifications toggle
- ❌ Edit search criteria

**Fix Required:**
Add to `app/saved-searches/page.tsx`:

```tsx
const handleViewMatches = async (searchId: string) => {
  const matches = await apiClient.getSavedSearchMatches(searchId, {
    limit: 50,
  });
  // Navigate to properties page with results
  router.push(`/properties?search=${searchId}`);
};

const handleCheckNewMatches = async (searchId: string) => {
  const newMatches = await apiClient.getNewSavedSearchMatches(searchId);
  toast.success(`${newMatches.length} new properties found!`);
};

const handleNotify = async (searchId: string) => {
  await apiClient.notifySavedSearch(searchId);
  toast.success("Email notification sent!");
};
```

---

### 14. **Missing Export Functionality** 🟡

**Impact:** MEDIUM - Users can't download data

**Backend Has:**

```bash
POST /api/export/generate
GET /api/export/formats
GET /api/export/download/<filename>
```

**Frontend Has API Client:** ✅  
**Frontend UI:** ❌

**Fix Required:**
Add export button to Properties page:

```tsx
// components/properties/export-button.tsx
const handleExport = async (format: "csv" | "xlsx" | "json") => {
  // Generate export
  const job = await apiClient.generateExport({
    format,
    filters: currentFilters,
    limit: 1000,
  });

  // Download file
  const response = await apiClient.downloadExport(job.filename);
  const blob = await response.blob();

  // Trigger browser download
  const url = window.URL.createObjectURL(blob);
  const a = document.createElement("a");
  a.href = url;
  a.download = job.filename;
  a.click();
};
```

---

## 🟢 MEDIUM PRIORITY ISSUES (Nice to Have)

### 15. **Missing Price Intelligence Features** 🟢

**Impact:** LOW - Cool features not exposed

**Backend Has:**

```bash
GET /api/price-history/<id>
GET /api/price-drops
GET /api/stale-listings
GET /api/market-trends
```

**Frontend Has API Client:** ✅  
**Frontend UI:** ❌

**Fix Required:**
Create new pages:

- `/price-intelligence` - Price history charts, drops, market trends
- Property detail modal - Show price history timeline

---

### 16. **Missing GitHub Actions Integration** 🟢

**Impact:** LOW - Admin feature

**Backend Has:**

```bash
POST /api/github/trigger-scrape
POST /api/github/estimate-scrape-time
GET /api/github/workflow-runs
GET /api/github/artifacts
```

**Frontend Has API Client:** ✅ (partial)  
**Frontend UI:** ❌

**Fix Required:**
Add to Scraper Control page:

```tsx
<Button
  onClick={async () => {
    const estimate = await apiClient.estimateScrapeTime(["cwlagos", "npc"]);
    const confirm = window.confirm(
      `Estimated time: ${estimate.estimated_minutes} minutes. Proceed?`
    );

    if (confirm) {
      await apiClient.triggerGitHubScrape(["cwlagos", "npc"]);
      toast.success("GitHub Actions scrape triggered!");
    }
  }}
>
  Trigger Cloud Scrape
</Button>
```

---

### 17. **Missing Scheduler UI** 🟢

**Impact:** LOW - Convenience feature

**Backend Has:**

```bash
POST /api/schedule/scrape
GET /api/schedule/jobs
GET /api/schedule/jobs/<id>
POST /api/schedule/jobs/<id>/cancel
```

**Frontend Has API Client:** ✅  
**Frontend UI:** ❌

**Fix Required:**
Add scheduler widget to Scraper Control page

---

### 18. **Missing Email Configuration UI** 🟢

**Impact:** LOW - Settings feature

**Backend Has:**

```bash
POST /api/email/configure
POST /api/email/test-connection
GET /api/email/config
GET /api/email/recipients
POST /api/email/recipients
DELETE /api/email/recipients/<email>
POST /api/email/send-test
```

**Frontend Has API Client:** ✅  
**Frontend UI:** Partial (Settings page has placeholder)

**Fix Required:**
Complete email settings tab in `/settings`

---

### 19. **Missing Quality & Duplicate Detection UI** 🟢

**Impact:** LOW - Admin feature

**Backend Has:**

```bash
POST /api/duplicates/detect
POST /api/quality/score
```

**Frontend Has API Client:** ✅  
**Frontend UI:** ❌

**Fix Required:**
Add quality dashboard showing:

- Duplicate listings
- Data quality scores
- Problematic listings

---

### 20. **Missing Location Filter UI** 🟢

**Impact:** LOW - Advanced feature

**Backend Has:**

```bash
POST /api/filter/location
GET /api/filter/stats
GET /api/config/locations
PUT /api/config/locations
```

**Frontend Has API Client:** ✅  
**Frontend UI:** ❌

**Fix Required:**
Add location management page under Settings

---

## 📊 Summary Statistics

### API Coverage

- **Total Backend Endpoints:** 79
- **Implemented in API Client:** 68 (86%)
- **Missing from API Client:** 11 (14%) - All new Firestore endpoints
- **Implemented in UI:** ~40 (51%)
- **Missing from UI:** ~39 (49%)

### Priority Breakdown

```
🔴 CRITICAL: 6 issues
  - Missing 11 Firestore endpoints
  - Wrong toggle implementation
  - Missing Firestore types
  - Short timeout (causes failures)
  - Missing error handling
  - Base URL issue (actually OK)

🟡 HIGH: 8 issues
  - Saved search matches missing
  - Health monitoring incomplete
  - Properties not using Firestore
  - Dashboard not optimized
  - Natural language search no UI
  - Rate limit no UI
  - Saved searches incomplete
  - Export missing

🟢 MEDIUM: 6 issues
  - Price intelligence no UI
  - GitHub Actions no UI
  - Scheduler no UI
  - Email config incomplete
  - Quality detection no UI
  - Location filter no UI
```

---

## 🎯 Recommended Action Plan

### Phase 1: Critical Fixes (Week 1)

1. **Add 11 Firestore endpoints** to `lib/api.ts`
2. **Fix toggle site** implementation
3. **Add Firestore types** to `lib/types.ts`
4. **Increase timeout** to 60 seconds
5. **Improve error handling**
6. **Update Properties page** to use Firestore endpoints

### Phase 2: High Priority (Week 2)

1. **Update Dashboard** to use Firestore dashboard endpoint
2. **Add saved search matches** functionality
3. **Implement natural language search** UI
4. **Add export functionality**
5. **Complete saved searches** page

### Phase 3: Medium Priority (Week 3-4)

1. Add price intelligence page
2. Add GitHub Actions integration
3. Complete email settings
4. Add scheduler UI
5. Add quality/duplicate detection page

---

## 🔧 Quick Fixes (Can Do Now)

### 1. Fix Toggle Site (5 minutes)

```typescript
// lib/api.ts - Line ~235
async toggleSite(siteKey: string): Promise<{
  success: boolean;
  site_key: string;
  enabled: boolean;
  message: string;
}> {
  return this.request("PATCH", `/sites/${siteKey}/toggle`);
}

// app/settings/page.tsx - Update usage
const handleToggleSite = async (siteKey: string) => {
  const result = await apiClient.toggleSite(siteKey);
  toast.success(result.message);
  refetch();
};
```

### 2. Increase Timeout (2 minutes)

```typescript
// lib/api.ts - Line ~60
this.timeout = config.timeout || 60000; // 60 seconds
```

### 3. Better Error Handling (3 minutes)

```typescript
// lib/api.ts - Line ~100
const errorMessage =
  errorData.error ||
  errorData.message ||
  `HTTP ${response.status}: ${response.statusText}`;
```

---

## 📝 Next Steps

1. **Review this document** with the team
2. **Prioritize fixes** based on user impact
3. **Create GitHub issues** for each fix
4. **Assign to sprint** planning
5. **Test fixes** locally before deploying
6. **Update API documentation** as fixes are implemented

---

**Document Status:** Ready for Review  
**Last Updated:** November 6, 2025  
**Reviewer:** Frontend Team Lead
