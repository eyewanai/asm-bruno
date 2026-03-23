# asm-bruno

Bruno collection for the ASM backend API.

## Contents

This repository contains requests for:

- health check
- auth: register, login, me
- users: create, list, get, update, delete
- brands: create, list, get, update, delete, refresh subdomains
- assets: create, list, get, delete, trigger scan, get DNS links
- scans: list recent scans, get single result, get batch results

## Usage

1. Open the folder in Bruno.
2. Set `baseUrl` if your API is not running on `http://localhost:8081`.
3. Run `register` or `login`.
4. Copy the returned JWT into the `token` runtime variable for protected requests.
5. Adjust `userId`, `brandId`, `assetId`, `scannerId`, and `limit` variables as needed.

## Source of truth

The collection is aligned with routes defined in the backend router:

- `internal/api/router.go`

## Notes

- Protected endpoints use `Bearer {{token}}`.
- Example payloads are included and can be edited per environment.
- No hardcoded real JWT tokens are stored in this repository.
