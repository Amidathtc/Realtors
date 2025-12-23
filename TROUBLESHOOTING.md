# Troubleshooting Infinite Loading Issues

## Problem Description

The deployed frontend at https://scrap-ivory.vercel.app/ shows "Loading..." forever without rendering page content.

## Root Causes Identified

### 1. **Render API Cold Starts (Most Likely)**

- **Issue**: Render.com free tier services "sleep" after 15 minutes of inactivity
- **Symptom**: First request after sleep can take 30-60 seconds to wake up
- **Solution**:
  - Wait 60 seconds on first load
  - Implement retry logic in `useApi` hook
  - Consider upgrading to Render paid tier or use keep-alive pings

### 2. **Missing Environment Variables**

- **Issue**: `NEXT_PUBLIC_API_URL` not configured in Vercel deployment
- **Check**: Visit `/config-debug` page to verify configuration
- **Solution**:
  1. Go to Vercel Dashboard → Your Project → Settings → Environment Variables
  2. Add: `NEXT_PUBLIC_API_URL` = `https://realtors-practice-api.onrender.com/api`
  3. Redeploy application

### 3. **CORS Policy Issues**

- **Issue**: API server not configured to accept requests from Vercel domain
- **Symptom**: Browser console shows CORS errors
- **Solution**: Update API server to include Vercel domain in CORS allowed origins

### 4. **Network Timeout Issues**

- **Issue**: Requests timing out before completing
- **Current Protection**: 30-second timeout in `useApi` hook
- **Recommendation**: May need to increase timeout for slow API responses

## Diagnostic Steps

### Step 1: Check API Health

1. Navigate to Dashboard page
2. Look for **API Status** card at the top
3. Check status badge:
   - 🟢 Green = API responding normally
   - 🔴 Red = API connection failed
   - 🟡 Yellow = Checking...

### Step 2: Check Configuration

1. Navigate to "Config Debug" in sidebar (under DEV section)
2. Verify:
   - ✅ API URL is configured
   - ✅ Internet connection is active
   - ✅ Environment is correct (production/development)

### Step 3: Check Browser Console

1. Open browser DevTools (F12)
2. Go to Console tab
3. Look for errors:
   - **CORS errors**: Need to configure API server
   - **Network errors**: Check internet connection
   - **Timeout errors**: API is slow or down
   - **404 errors**: Wrong API URL

### Step 4: Check Network Tab

1. Open browser DevTools (F12)
2. Go to Network tab
3. Refresh page and watch for:
   - **Pending requests**: API is slow (likely cold start)
   - **Failed requests**: Network or CORS issue
   - **Status codes**:
     - 200 = Success
     - 500 = Server error
     - 0 = CORS or network blocked

## Quick Fixes

### Fix 1: Wait for Cold Start

**If you see the API is slow to respond:**

```
1. Wait 60 seconds on first page load
2. Refresh the page
3. API should be "warm" now and respond quickly
```

### Fix 2: Configure Environment Variable

**If Config Debug shows API URL not configured:**

```bash
# For Vercel:
1. Vercel Dashboard → Project → Settings → Environment Variables
2. Add: NEXT_PUBLIC_API_URL
3. Value: https://realtors-practice-api.onrender.com/api
4. Redeploy

# For Local Development:
echo "NEXT_PUBLIC_API_URL=https://realtors-practice-api.onrender.com/api" > .env.local
# Restart dev server
```

### Fix 3: Clear Cache and Hard Reload

```
Chrome/Edge: Ctrl+Shift+R (Windows) or Cmd+Shift+R (Mac)
Firefox: Ctrl+F5 (Windows) or Cmd+Shift+R (Mac)
```

## Components That Help Debug

### 1. LoadingSpinner Component

- **Location**: `components/ui/loading-spinner.tsx`
- **Purpose**: Shows which page is loading with animated spinner
- **Features**:
  - Displays page name in label
  - Spinning icon animation
  - Fullscreen mode for main content
  - Inline variant for smaller areas

### 2. ApiHealthCheck Component

- **Location**: `components/diagnostics/api-health-check.tsx`
- **Purpose**: Tests API connectivity and shows status
- **Features**:
  - Real-time health check on mount
  - Shows API endpoint being used
  - Lists possible issues if connection fails
  - Provides troubleshooting suggestions

### 3. useApi Hook with Timeout

- **Location**: `lib/hooks/useApi.ts`
- **Purpose**: Prevents infinite loading with 30s timeout
- **Features**:
  - Automatic timeout after 30 seconds
  - Clear error messages
  - Loading state management
  - Retry capability

## Advanced Debugging

### Enable Verbose Logging

The app already logs to browser console. Look for:

```
[Home] activeTab changed to: dashboard
[Home] Page change requested: properties
[Home] Rendering content for activeTab: properties
[ApiHealthCheck] Testing API connection...
[ApiHealthCheck] Health check result: {...}
```

### Test API Directly

```bash
# Test if API is accessible
curl https://realtors-practice-api.onrender.com/api/health

# Expected response:
{
  "status": "healthy",
  "timestamp": "2024-01-01T00:00:00.000Z",
  ...
}
```

### Check Vercel Deployment Logs

1. Go to Vercel Dashboard
2. Select your project
3. Go to "Deployments"
4. Click on latest deployment
5. Check "Build Logs" and "Function Logs" for errors

## Known Issues & Solutions

| Issue             | Symptom                   | Solution                                   |
| ----------------- | ------------------------- | ------------------------------------------ |
| Render Cold Start | 30-60s initial load       | Wait and refresh, or upgrade Render tier   |
| Missing Env Var   | "API URL not configured"  | Add NEXT_PUBLIC_API_URL in Vercel settings |
| CORS Error        | "CORS policy blocked"     | Configure API server CORS settings         |
| Network Timeout   | "Request timeout" message | Check internet, increase timeout, or retry |
| Wrong API URL     | All endpoints fail        | Verify API URL in Config Debug page        |

## Prevention Measures Implemented

1. **30-second timeout** in useApi hook prevents infinite hangs
2. **LoadingSpinner** with page labels shows what's loading
3. **ApiHealthCheck** component shows API status on dashboard
4. **Config Debug** page verifies environment configuration
5. **Console logging** throughout app for debugging
6. **Toast notifications** for errors and timeouts
7. **Error boundaries** (TODO) to catch React errors

## Contact & Support

If issues persist after following this guide:

1. Check all diagnostic tools (API Health, Config Debug, Browser Console)
2. Verify Vercel environment variables are set
3. Wait 60 seconds for Render cold start
4. Try accessing API directly with curl/Postman
5. Check Vercel deployment logs for build errors

## Next Steps to Improve

1. **Add Error Boundaries** around Suspense boundaries
2. **Implement Retry Logic** with exponential backoff
3. **Add Service Worker** for offline support
4. **Show Skeleton Screens** instead of full spinner
5. **Add Keep-Alive Ping** to prevent Render sleep
6. **Implement Request Queue** to prevent overwhelming API
7. **Add Performance Monitoring** (e.g., Sentry, LogRocket)
