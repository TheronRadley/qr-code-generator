# QR Studio

A browser-based QR code generator for creating and exporting styled codes. Payloads and designs are processed locally in the browser; the app has no backend or account requirement.

## Features

- Generate QR codes for URLs, plain text, Wi-Fi, vCards, email, and SMS.
- Customize module and finder styles, colors, gradients, quiet zone, error correction, and an optional center logo.
- Review scan-readiness guidance for contrast, quiet-zone size, logo coverage, and matrix density.
- Export SVG or 1024 × 1024 PNG, copy a QR image where clipboard permissions allow, or copy the design configuration as JSON.

## Run locally

Requirements: Node.js 18 or later and npm.

```sh
npm install
npm run dev
```

Vite prints the local development URL when the server is ready.

## Build

```sh
npm run build
npm run preview
```

The production site is written to `dist/`. Deploy that directory to any static web host. The app uses a single route (`/`).

## Notes

- The scan-readiness report is guidance, not a guarantee. Test exported codes with the devices and conditions where they will be used, especially when applying logos, gradients, or non-square module shapes.
- QR payloads are encoded in the browser. Logo images are read locally for preview and export.
- PNG export is fixed at 1024 × 1024 pixels. SVG export is vector-based.
