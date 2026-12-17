# Project memory

## Product intent & audience

- **Batman Belediyesi – Mezarlıklar Müdürlüğü Defin Kayıt & Taşıt Görev Emir Sistemi**: burial registration plus vehicle/transport task order system.
- Audience: municipality cemetery administration staff; burial records and printing task orders (görev emri) & permission documents (izin belgesi).
- Source of truth: user's own design draft (originally at steady-record-keeper.vercel.app); code now lives in this Bolt project.

## Brand personality & voice

- Turkish-language interface; official municipal/administrative tone.

## Visual design & UX direction

- Layout: fixed left column ("Evrak & İşlemler") plus horizontally scrollable record tables.
- Sidebar behavior: bottom of left sidebar holds a single fixed "Ayarlar" button (per user request). "Müdür Ayarları" is no longer in the sidebar or top tabs — it is reachable only via the Ayarlar tab (müdür section). All redundant müdür shortcuts (including mobile top bar) were removed.
- User favors a single consolidated settings path; avoid scattering settings shortcuts across tabs/bars.
- Print is core: dedicated print windows/styles for görev emri and izin belgesi.
- Original draft: single HTML file with Tailwind CSS and Lucide icons; now a Vite project in this workspace.

## Decisions, constraints & rationale

- Draft ported into this project as a Vite app; build confirmed working.
- Records live client-side (per-browser memory); not shared between machines.
- GitHub repo previously inaccessible; live site used as reference.
- Excel export added: driver list (single column, ad soyad) and vehicle list (plaka, araç tipi/modeli) downloadable from sidebar sections; files encoded for correct Turkish characters in Excel.
- Müdür Ayarları consolidation into Ayarlar tab completed; app runs fine.

## Open questions & assumptions

- Unresolved: migrate records to persistent shared database (burial records, drivers, vehicles, cemetery info) or do other draft changes first.
- Confirm backend/persistence approach once user decides.
- Confirm full scope of planned improvements (new screens, visual refinements).