# Implementation Plan — Research Radar

## 1. Goal (Statement & Outcome)
- **App Name:** Research Radar (`research_radar`, package `com.example.research_radar`)
- **Statement:** An offline-first academic research companion built with Flutter for students and researchers to discover papers by topic, organize a personal library, format/import/export citations, read and annotate PDFs, and manage conference or journal deadlines.
- **Outcome:** Opening the app presents a Material 3 Research Dashboard showing followed topics, recently discovered papers, saved references, reading progress, and upcoming deadlines—backed by local persistence, traceable source metadata, and verified Android/Web builds.

---

## 2. User Roles, Privacy, Source Reliability & Data Ownership
- **User Role:** Single-user student/researcher profile (offline-first, no mandatory login).
- **Privacy & Data Ownership:** Library records, citations, PDF annotations, reading lists, and deadlines are stored locally on-device. Users can export (JSON/BibTeX/RIS) or delete their data at any time. No document contents or personal data are collected or transmitted unnecessarily; any optional API credentials use approved secure storage.
- **Source Reliability:** Every discovered or imported paper preserves explicit provenance (`source`: `arXiv`, `Crossref`, `Semantic Scholar`, `BibTeX/RIS Import`, or `Local Sample`; `retrievedAt`; `doi`; `sourceUrl`). Missing bibliographic fields are surfaced clearly rather than fabricated.

---

## 3. Screens & Bottom Navigation

### Primary Bottom Navigation (5 Destinations)
1. **Dashboard** — Followed topics, recent discoveries, saved count, reading progress summary, and upcoming/overdue deadlines.
2. **Discover** — Keyword & DOI search, followed topic chips, year/type filters, relevance/date sorting, and multi-source paper cards.
3. **Library** — Personal saved papers grouped by topic/collection, local search, citation tools, and BibTeX/RIS import/export.
4. **Lists** — Custom reading lists with `Not Started`, `Reading`, and `Completed` status tracking and list-level progress bars.
5. **Deadlines** — Conference, journal, writing, and review deadlines with upcoming-list and calendar views plus reminder toggles.

### Secondary / Pushed Screens
- **Paper Details (`PaperDetailsScreen`)** — Full bibliographic metadata, abstract, DOI, source link, open-access/local PDF actions, save, cite, and add-to-list actions.
- **Citations (`CitationsScreen`)** — APA, MLA, IEEE, and Chicago formatter with field editor, missing-field warnings, copy, and BibTeX/RIS/plain-text import & export.
- **PDF Reader (`PdfReaderScreen`)** — In-app PDF viewer with page navigation, zoom, full-screen mode, page bookmarks, highlights, and page-linked notes.
- **Settings (`SettingsScreen`)** — Research interests, default citation style, update frequency, light/dark/system theme, notification preferences, and data export/wipe.

---

## 4. Data Model & Offline-First Persistence

### Core Entities
- `Paper`: `id`, `title`, `authors`, `abstractText`, `publishedDate`, `year`, `publicationType`, `doi`, `source`, `sourceUrl`, `pdfUrl`, `localPdfPath`, `retrievedAt`, `topics`, `isSaved`, `syncState`.
- `Topic`: `id`, `name`, `query`, `isFollowed`, `lastCheckedAt`, `updateFrequency`.
- `CitationRecord`: `paperId`, `style` (`APA` | `MLA` | `IEEE` | `Chicago`), `formattedText`, `customOverrides`, `missingFields`.
- `ReadingList` & `ReadingListItem`: `listId`, `name`, `description`, `createdAt`; items link `paperId` + `status` (`notStarted` | `reading` | `completed`) without duplicating `Paper` records.
- `PdfBookmark` & `PdfAnnotation`: `id`, `paperId`, `pageNumber`, `anchorText`, `rectsJson`, `note`, `colorHex`, `createdAt`.
- `Deadline`: `id`, `eventName`, `venue`, `kind` (`conference` | `journal` | `writing` | `review`), `dueAt`, `timeZone`, `status`, `priority`, `notes`, `reminderMinutesBefore`.
- `UserPreferences`: `researchInterests`, `defaultCitationStyle`, `refreshIntervalHours`, `themeMode`, `notificationsEnabled`.

### Persistence & Adapter Architecture
- **Local Persistence:** SQLite (`sqflite` + `sqflite_common_ffi` for tests/desktop) for structured entities (`Paper`, `Topic`, `ReadingList`, `PdfAnnotation`, `Deadline`) and `shared_preferences` for lightweight `UserPreferences`. PDFs imported by the user are validated (extension/size) and stored in app-private storage (`path_provider`).
- **Interchangeable Source Adapters:** `AcademicSourceAdapter` interface implemented by:
  - `LocalSampleSourceAdapter` (deterministic offline academic dataset for tests/offline mode)
  - `ArxivSourceAdapter` (arXiv Atom API)
  - `CrossrefSourceAdapter` (Crossref REST API)
  - `SemanticScholarSourceAdapter` (optional, graceful rate-limit/unavailable error handling)

---

## 5. Theme (Material 3, Light + Dark) & `Source-Code/lib/` Structure

- **Theme:** Material 3 (`useMaterial3: true`) with `ColorScheme.fromSeed` light and dark palettes, accessible contrast, scalable typography (`TextTheme`), semantic labels, and responsive phone/tablet layouts (`NavigationBar` on compact screens, `NavigationRail` on wide screens).

```text
Source-Code/lib/
├── main.dart
├── app.dart
├── core/
│   ├── constants/
│   │   ├── app_constants.dart
│   │   └── enums.dart
│   ├── theme/
│   │   ├── app_theme.dart
│   │   ├── color_tokens.dart
│   │   └── typography.dart
│   └── utils/
│       ├── bibtex_ris_codec.dart
│       ├── citation_formatter.dart
│       ├── date_helpers.dart
│       └── doi_normalizer.dart
├── models/
│   ├── annotation.dart
│   ├── citation.dart
│   ├── deadline.dart
│   ├── paper.dart
│   ├── reading_list.dart
│   ├── topic.dart
│   └── user_preferences.dart
├── services/
│   ├── academic_source_adapter.dart
│   ├── arxiv_adapter.dart
│   ├── crossref_adapter.dart
│   ├── local_database_service.dart
│   ├── local_sample_adapter.dart
│   ├── notification_service.dart
│   └── pdf_storage_service.dart
├── repositories/
│   ├── annotation_repository.dart
│   ├── deadline_repository.dart
│   ├── library_repository.dart
│   ├── paper_repository.dart
│   ├── preferences_repository.dart
│   ├── reading_list_repository.dart
│   └── topic_repository.dart
├── state/
│   ├── app_state.dart
│   ├── deadline_controller.dart
│   ├── discover_controller.dart
│   ├── library_controller.dart
│   └── reading_list_controller.dart
├── widgets/
│   ├── empty_state_view.dart
│   ├── error_banner.dart
│   ├── paper_card.dart
│   ├── responsive_scaffold.dart
│   ├── status_badge.dart
│   └── topic_chip.dart
└── screens/
    ├── citations_screen.dart
    ├── dashboard_screen.dart
    ├── deadlines_screen.dart
    ├── discover_screen.dart
    ├── library_screen.dart
    ├── paper_details_screen.dart
    ├── pdf_reader_screen.dart
    ├── reading_lists_screen.dart
    └── settings_screen.dart
```

---

## 6. Milestones (`M1` – `M6`), Screenshots & Verification

| Milestone | Scope & Deliverables | Screenshot | Verification |
| :--- | :--- | :--- | :--- |
| **M1** | Material 3 light/dark theme, responsive 5-tab navigation shell, core models, SQLite/preferences persistence layer, and Research Dashboard (empty/loading + summary cards). | `assets/screenshots/01-dashboard-shell.png` | `flutter analyze` (0 errors) + `flutter test` (models & theme/nav widget tests) |
| **M2** | Discovery interface, `LocalSampleSourceAdapter`, `ArxivSourceAdapter`, `CrossrefSourceAdapter`, topic following/unfollowing, keyword/DOI search, year/type filters, sorting, and DOI deduplication. | `assets/screenshots/02-discover-topics.png` | `flutter analyze` + `flutter test` (DOI normalizer, dedup, mocked adapter tests) |
| **M3** | `PaperDetailsScreen`, Personal Research Library (save/remove/filter/collections), `CitationsScreen` (APA/MLA/IEEE/Chicago + missing-field alerts), and BibTeX/RIS/plain-text import & export with preview. | `assets/screenshots/03-library-citations.png` | `flutter analyze` + `flutter test` (citation formatting & BibTeX/RIS codec tests) |
| **M4** | Reading Lists (`ReadingListsScreen`) with create/rename/delete, multi-list membership without duplicate papers, and `Not Started` / `Reading` / `Completed` progress tracking. | `assets/screenshots/04-reading-lists.png` | `flutter analyze` + `flutter test` (reading list repository & progress widget tests) |
| **M5** | In-app `PdfReaderScreen` (page nav, zoom, full-screen), local PDF import validation (type/size/missing-file handling), page bookmarks, highlights, and page-linked notes persisted by document & page. | `assets/screenshots/05-pdf-reader-annotations.png` | `flutter analyze` + `flutter test` (annotation persistence & PDF validation tests) |
| **M6** | `DeadlinesScreen` (calendar + upcoming list, time-zone/status/priority), reminder scheduling with permission-denial fallback, `SettingsScreen` (profile, theme, data export/wipe), and full audit/error-handling polish. | `assets/screenshots/06-deadlines-settings.png` | `flutter analyze` + `flutter test` (deadline calculations, reminder settings, full suite) |

---

## 7. Risks & Open Questions
1. **Missing CLI Tools in Current Environment:** Step 1 audit showed `flutter`, `python`, and `adb` are not currently on `PATH`. They must be installed/configured before Step 3 (`flutter create`) and Steps 4–5.
2. **Web Preview vs. Android Capabilities:** Chrome preview (`flutter run -d chrome --web-port=8080`) may encounter CORS restrictions on external academic APIs and lacks native Android `flutter_local_notifications` scheduling; adapters and reminder services will degrade gracefully with clear UI status messages.
3. **Final APK Filename:** `PROMPT.md` Step 5 specifies `apk/<app_name>-1.0.0.apk`, whereas the Research Radar spec (Prompt 29) specifies `apk/ResearchRadar.apk`. Please confirm which filename you prefer at Step 5 (or both).
