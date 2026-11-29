# Assets

## Brisa site brand

The reusable site logo is in `web/public/logos/brisa/`: `brisa-principal`,
`brisa-claro`, `brisa-monocromo`, and their `brisa-simbolo-` counterparts.
Each has an outlined SVG and a transparent PNG. The approved “Brisa en el
horizonte” concept combines a lowercase b, a sun and a coastal horizon.
The visual direction was explored with ImageGen and selected by the user;
the final mark is native SVG, not an embedded generated bitmap. It identifies
the fictional demo, not a real insurer. The favicon uses this same mark.
IBM Plex Sans lettering is converted to paths; retain `web/public/fonts/OFL.txt`.
See [brand variants and usage](docs/marca/README.md) for sizes and accessibility.
The site uses the primary logo in its header and the light variant in its footer.

This demo uses fictional, generated illustrations. People, homes, businesses,
brands, insurance scenarios, and prices do not represent real customers,
companies, products, or offers.

The SHA-256 values below identify the files included in this export. The four
blog-cover values also match the corresponding WebP hashes in the visual
catalog. The insurance-photo IDs are the demo's product slugs; the hero ID is
its public filename stem.

## Generated photos

| ID | Exported file | SHA-256 |
|---|---|---|
| `brisa-coast` | `web/public/images/brisa-coast.webp` | `ebc7fbf1ecb2aad228154d2d54eb257277a5b576c6f10c6483fcab23e755bfdf` |
| `gastos-medicos-individual` | `web/public/images/seguros/gastos-medicos-individual.webp` | `727d26b488d2ff3422936d4335a9a2a919bd19c563443b01f82b32a1066de4ed` |
| `gastos-medicos-colectivo` | `web/public/images/seguros/gastos-medicos-colectivo.webp` | `cfdaad97145fa486cfc8618495dde6d021e3471b5025935c34bb1d7c4773776f` |
| `auto-individual` | `web/public/images/seguros/auto-individual.webp` | `1315a89d6c29bbf1ca4776a7bd1d171c2bc730c0c057a7d11ca0d4540cdaa414` |
| `auto-flotilla` | `web/public/images/seguros/auto-flotilla.webp` | `41d4fc11a05041ef71db32e696f14f323d6d8f857709c390fc5c243324926d90` |
| `vida-hombre-clave` | `web/public/images/seguros/vida-hombre-clave.webp` | `01a6caedaca583c14c1c480e1123cb467f6296537264277e813f2a83d7e5097f` |
| `danos-empresas` | `web/public/images/seguros/danos-empresas.webp` | `cc2651a6db7f9cc9449570401aed19dcc5a3eaba01783e319df14778b176afb2` |
| `riesgos-comerciales` | `web/public/images/seguros/riesgos-comerciales.webp` | `d9d61f22a8a6ba8c5cca893d4c1381006deb05a22bb0a732d6facb267212992b` |
| `afinidad` | `web/public/images/seguros/afinidad.webp` | `f1e5ef4a52a938fa586dfdc241a18e507145b0839b10d452c20a0b0496e6c512` |
| `hogar` | `web/public/images/seguros/hogar.webp` | `7ba1cf761e1336fe0a212c13cd0e1823a28439f08d6b29917bbb008ecc09e720` |
| `13-blog-auto-viaje` | `web/public/images/stock/13-blog-auto-viaje.webp` | `8d9da3e6cabb23b006fc7b137e5b1425ca111f8c5c42dbae0002ee8226a16a5a` |
| `14-blog-hogar-interior` | `web/public/images/stock/14-blog-hogar-interior.webp` | `49c5ea6482a3727be0336fd8d5c4f1b4dda2a41010ec156e2e138170958a2105` |
| `15-blog-bienestar` | `web/public/images/stock/15-blog-bienestar.webp` | `587f669ca34c67e44feb9787367abfd9327623e82e47ce1cefe6cfa602ab74c3` |
| `16-blog-negocio-cafe` | `web/public/images/stock/16-blog-negocio-cafe.webp` | `b3562f58dfa1602970641acfc638d26015b92077e3409da739b47d3c5fd08a88` |

The blog covers are generated illustrations from the visual set; their source
IDs, WebP paths, and hashes were checked against that set's catalog. The other
photos were created for the fictional insurance demo. Their PNG masters and
generation material are not included.

## Fictitious insurer logos

These native SVG marks were created for fictional demo insurers. They are not
real company marks, endorsements, or certification badges.

| ID | Exported file | SHA-256 |
|---|---|---|
| `brisa-norte` | `web/public/logos/aseguradoras/brisa-norte.svg` | `8174cf3b3d093549c29478fa8bdf7b7d9a7c7533e9447d7bce3b8d7418d4afe9` |
| `brisa-valle` | `web/public/logos/aseguradoras/brisa-valle.svg` | `1ce503d1f163968294b243503d60c6ee55b2522481bee6c71965bdafdca11329` |
| `brisa-horizonte` | `web/public/logos/aseguradoras/brisa-horizonte.svg` | `af573fbb903b50458b6657bd63abbc4a334d0a37659f599127c055dafe879df5` |

Logo lettering uses IBM Plex Sans converted to vector paths. The font files used
by the application are in `web/public/fonts/`; the included
`web/public/fonts/OFL.txt` contains their license. The interface's small
decorative SVG paths are part of `web/src/app/shared/icon.ts`; no separate
stock-icon files or third-party icon library are included.

The app also includes this local site icon:

| ID | Exported file | SHA-256 |
|---|---|---|
| `favicon` | `web/public/favicon.svg` | `316ac3de36a61a893bea91fce34cb032925eff9713e7a825fa99a552e2e94d06` |

No code license is declared by this asset inventory.
