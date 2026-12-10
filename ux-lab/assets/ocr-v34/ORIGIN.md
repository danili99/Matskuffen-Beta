# Lokal OCR-bundle – kildejournal, 01.12.2026

Uendrede lokale installerte distribusjonsfiler: Tesseract.js 7.0.0 (`tesseract.min.js`, `worker.min.js`), Tesseract.js-core 7.0.0 (`tesseract-core-lstm.js`, `tesseract-core-lstm.wasm`) og Debian `tesseract-ocr-eng`/tessdata_fast `eng.traineddata`. Kildene er dokumentert av medfølgende package.json, Apache-2.0-lisenser, minifiserte bundle-notiser og Debian copyright. Ikke lastet fra internett under kjøringen. SHA256SUMS i arkivroten identifiserer alle filer. Ikke modifisert leverandørkode.

- https://github.com/naptha/tesseract.js og https://github.com/naptha/tesseract.js-core – lokalt installerte kilder og versjoner, lisensfiler vedlagt.
- https://github.com/tesseract-ocr/tessdata_fast/ – språkmodell; medfølgende Debian copyright (Apache-2.0).
- Distribusjonsnotiser følger de to minifiserte filene; lokale lisenser for regenerator-runtime, zlibjs, wasm-feature-detect, idb-keyval, bmp-js og is-url vedlagt. `buffer` MIT (Feross Aboukhadijeh og bidragsytere, deler basert på Node.js) og `ieee754` BSD-3-Clause (Fair Oaks Labs, Inc., 2008) identifisert via medfølgende notis og https://github.com/feross/buffer/blob/master/LICENSE / https://github.com/feross/ieee754 (kontrollert 01.12.2026). Fullstendig bundlet tredjeparts-SBOM, eksakte transitive versjoner og fullstendige upstream-notiser må gjennomgås før kommersiell redistribusjon; ikke juridisk godkjenning.

Brukerinput (fiktivt foto) håndteres lokalt i workerens minne, med `cacheMethod: 'none'`. Ingen CDN-adresse brukes ved korrekt eksplisitt konfigurasjon. Fysisk nettleser, mobilkamera, norsk OCR og faktisk nettverkstrafikk må kontrolleres i beskyttet miljø før reell bruk.
