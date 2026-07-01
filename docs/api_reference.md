# CadasterGhost REST API Reference

**Base URL:** `https://api.cadasterghost.io/v2`

> NOTE: v1 is deprecated as of March 2026. Priya already emailed the three clients still on it. If you're reading this and you're one of them — please update, the old polygon serialization was broken anyway and we knew it for months.

---

## Authentication

All requests require a Bearer token in the `Authorization` header. Tokens are scoped per-organization.

```
Authorization: Bearer cg_prod_9fK2mXpR7tBqL4nW8vJ3dA5hY6uC0eG1iO
```

<!-- TODO: document API key rotation — Dmitri was supposed to write this section by June 14 and I keep forgetting to chase him -->

**Rate limits:** 120 req/min for ingestion endpoints, 600 req/min for read endpoints. We'll probably have to lower this once the Texas clients come online. Sigh.

---

## Plat Ingestion

### `POST /plats/ingest`

Submit a scan (TIFF, PDF, or raw JPG) for processing. The pipeline does deskew, binarization, vectorization, and dumps the result into the polygon queue. Processing is async — you get a job ID back, poll `/plats/jobs/{job_id}` for status.

**Request**

```http
POST /plats/ingest
Content-Type: multipart/form-data
```

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `file` | binary | yes | Max 400MB. Bigger than that, use `/plats/ingest/chunked` (see below, section isn't written yet, sorry) |
| `county_fips` | string | yes | 5-digit FIPS code |
| `survey_year_est` | integer | no | Helps the OCR model. Omit if you don't know. Don't guess. |
| `source_type` | enum | no | `microfilm`, `blueprint`, `photostat`, `unknown` — default `unknown` |
| `client_ref` | string | no | Your internal matter number, we store it and echo it back |

**Response `202 Accepted`**

```json
{
  "job_id": "plat_j_8827af93b2d1",
  "status": "queued",
  "estimated_seconds": 47,
  "client_ref": "TX-MARATHON-2024-0091"
}
```

<!-- nota bene: estimated_seconds is a lie for microfilm scans older than 1920. the handwriting model chokes on pre-Roaring-Twenties penmanship and it takes 3-4x longer. JIRA-441 -->

---

### `GET /plats/jobs/{job_id}`

Poll processing status.

**Response `200 OK`**

```json
{
  "job_id": "plat_j_8827af93b2d1",
  "status": "completed",
  "plat_id": "plt_19f3c7d22a88",
  "polygon_count": 14,
  "confidence_mean": 0.871,
  "confidence_min": 0.43,
  "warnings": ["low_confidence_parcel_7", "metes_bearing_conflict_parcel_11"],
  "elapsed_ms": 61240
}
```

`status` values: `queued` → `processing` → `completed` | `failed` | `needs_review`

`needs_review` means the confidence floor dropped below 0.40 on at least one parcel. These go into the manual review queue. We notify you via webhook if configured (see `/webhooks`, section TBD — honestly Priya should own this part).

---

### `GET /plats/{plat_id}`

Fetch metadata for an ingested plat.

```json
{
  "plat_id": "plt_19f3c7d22a88",
  "county_fips": "48317",
  "county_name": "Martin County",
  "state": "TX",
  "survey_year_est": 1931,
  "source_type": "microfilm",
  "polygon_ids": ["pgn_a1", "pgn_a2", "pgn_a3"],
  "created_at": "2026-06-28T03:14:52Z",
  "ingested_by": "org_permian_basin_title_llc"
}
```

---

## Polygon Retrieval

### `GET /polygons/{polygon_id}`

Returns a single parcel polygon with geometry and metadata.

**Query params:**

| Param | Default | Notes |
|-------|---------|-------|
| `crs` | `EPSG:4326` | Also accepts `EPSG:32614` for UTM zone 14N (common in TX/OK). Other CRS support: pas encore, demandez à Dmitri |
| `format` | `geojson` | `geojson` or `wkt`. GeoPackage export is `/polygons/{id}/export` |
| `include_raw_trace` | `false` | Returns the raw vectorized outline before smoothing. Useful for debugging weird slivers |

**Response `200 OK`**

```json
{
  "polygon_id": "pgn_a1",
  "plat_id": "plt_19f3c7d22a88",
  "parcel_label": "Tract 7",
  "area_acres": 640.12,
  "confidence": 0.912,
  "geometry": {
    "type": "Polygon",
    "coordinates": [[ [-102.3341, 32.1892], "..." ]]
  },
  "metes_and_bounds_raw": "Beginning at the NE corner of Section 14...",
  "crs": "EPSG:4326"
}
```

<!-- why is area_acres a float and not decimal. I know why. I hate it. CR-2291 -->

---

### `GET /polygons`

List polygons for a plat or within a bounding box.

**Query params:**

| Param | Notes |
|-------|-------|
| `plat_id` | Filter to one plat (recommended) |
| `bbox` | `min_lon,min_lat,max_lon,max_lat` — spatial query, hits PostGIS directly |
| `county_fips` | Filter by county |
| `confidence_min` | Float 0–1. Default 0.0. Set to 0.7 for production title work |
| `limit` | Max 500. Default 50 |
| `cursor` | Pagination cursor from previous response |

```http
GET /polygons?county_fips=48317&confidence_min=0.70&limit=100
```

---

### `POST /polygons/batch`

Fetch up to 200 polygons by ID in one call. Body is `{"ids": ["pgn_a1", "pgn_a2", ...]}`. Same params as `/polygons/{id}`. I added this after the Amarillo client was making 800 sequential requests and their parallelism was... let's say creative.

---

## Title Chain Queries

<!-- this whole section is half-done. the title chain feature shipped two weeks ago and I have not slept properly since. lo siento a cualquiera que lea esto buscando documentación completa -->

### `POST /title-chain/trace`

The crown jewel. Given a polygon (by ID or by submitting geometry directly), traces the chain of ownership back through all ingested plats that spatially overlap or share metes-and-bounds language.

**Request**

```json
{
  "polygon_id": "pgn_a1",
  "depth": 5,
  "include_gaps": true,
  "date_range": {
    "from": "1880-01-01",
    "to": "1970-12-31"
  }
}
```

`depth` controls how many conveyance hops back in time to follow. Default 3, max 10. At depth > 6 you will hit rate limits and also possibly a philosophical crisis about land ownership.

**Response `200 OK`**

```json
{
  "trace_id": "trc_f291ab",
  "root_polygon_id": "pgn_a1",
  "chain": [
    {
      "hop": 0,
      "polygon_id": "pgn_a1",
      "plat_id": "plt_19f3c7d22a88",
      "year_est": 1931,
      "grantor": "Permian Land & Cattle Co.",
      "grantee": null,
      "overlap_pct": 1.0,
      "confidence": 0.912
    },
    {
      "hop": 1,
      "polygon_id": "pgn_b7",
      "plat_id": "plt_04a8c1e77f33",
      "year_est": 1908,
      "grantor": "Republic of Texas Survey Abstract 1441",
      "grantee": "Permian Land & Cattle Co.",
      "overlap_pct": 0.987,
      "confidence": 0.741
    }
  ],
  "gaps_detected": false,
  "gap_years": []
}
```

`overlap_pct` below 0.95 usually means boundary discrepancy between surveys — totally normal for pre-1930 Texas, maddening for attorneys. This is a feature, not a bug. The attorneys are billing you either way.

### `GET /title-chain/gaps/{trace_id}`

If `gaps_detected: true`, call this to get details on the gap periods. Returns estimated year ranges where no plat coverage was found. We cross-reference against the GLO abstract index but coverage is patchy before 1890.

<!-- TODO: ask Fatima if the GLO scraper is still running or if they changed the cert again — I think it broke around June 17 -->

---

## Errors

We use standard HTTP status codes. Error body is always:

```json
{
  "error": "plat_not_found",
  "message": "No plat with id plt_xxxxxxxx exists in your organization scope",
  "request_id": "req_9z3kM"
}
```

| Code | Meaning |
|------|---------|
| `400` | Bad request — check your params |
| `401` | Invalid or expired token |
| `403` | Your org doesn't have access to that plat (multi-tenant thing) |
| `404` | Not found |
| `409` | Duplicate ingestion — same file hash already processed, returns existing `plat_id` |
| `413` | File too large |
| `422` | File processed but zero polygons extracted — usually means the scan quality is below our floor. DPI < 200 will do this |
| `429` | Rate limited |
| `503` | The vectorization workers are down. It happens. Check status.cadasterghost.io |

---

## Webhooks

Section coming soon. For now just poll. I know. I know.

<!-- последнее обновление: 2026-06-30 ~2am, перед сном наконец -->

---

*Questions: engineering@cadasterghost.io or ping #api-support in Slack*