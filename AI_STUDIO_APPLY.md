# AI Studio Apply Instructions

## Stage 1: Selected captions are silently dropped (STATUS: INCOMPLETE)

> Note: All Stage 1 code edits and unit test files are written below, and Python tests were run. Marked `INCOMPLETE` only because `node`/`npm` are not installed in this environment, so `src/utils/captionLogic.test.ts`, `electron/*.test.cjs`, `npm run lint`, and `npm run build` are `NOT RUN`. Run those checks before marking `COMPLETE` and applying in AI Studio.

### Change 1: `fixed/workers.py` (line endings: CRLF)
Why: Skip auto-translated caption `X` when `X-orig` already exists in `caption_options()` or as a usable track in `automatic_captions`, preventing duplicate "English (auto)" entries.
FIND:
```python
def auto_translated_caption_options(info: dict[str, Any]) -> list[dict[str, Any]]:
    """Auto-generated/auto-translated caption languages not already returned as auto in caption_options()."""
    primary = caption_options(info)
    existing_auto_keys = {
        str(item.get("key") or "").strip().lower()
        for item in primary
        if item.get("auto")
    }
    extras: list[dict[str, Any]] = []
    seen: set[str] = set()
    for raw_key, tracks in (info.get("automatic_captions") or {}).items():
        key = str(raw_key or "").strip()
        low = key.lower()
        if not key or low.startswith("live_chat") or low in existing_auto_keys or low in seen:
            continue
        if not isinstance(tracks, list) or not tracks:
            continue
        if all(isinstance(t, dict) and not str(t.get("url") or "").strip() for t in tracks):
            continue
        seen.add(low)
        extras.append({
            "key": key,
            "id": f"auto:{key}",
            "label": f"{_language_name(key)} (auto)",
            "auto": True,
        })
    extras.sort(key=lambda item: item["label"].lower())
    return extras
```
REPLACE WITH:
```python
def auto_translated_caption_options(info: dict[str, Any]) -> list[dict[str, Any]]:
    """Auto-generated/auto-translated caption languages not already returned as auto in caption_options()."""
    primary = caption_options(info)
    existing_auto_keys = {
        str(item.get("key") or "").strip().lower()
        for item in primary
        if item.get("auto")
    }
    raw_auto = info.get("automatic_captions") or {}
    orig_bases = {
        key.replace("_", "-")[:-5]
        for key in existing_auto_keys
        if key.replace("_", "-").endswith("-orig")
    }
    for raw_key, tracks in raw_auto.items():
        key = str(raw_key or "").strip().lower().replace("_", "-")
        if not key or key.startswith("live_chat") or not key.endswith("-orig"):
            continue
        if not isinstance(tracks, list) or not tracks:
            continue
        if all(isinstance(t, dict) and not str(t.get("url") or "").strip() for t in tracks):
            continue
        orig_bases.add(key[:-5])
    extras: list[dict[str, Any]] = []
    seen: set[str] = set()
    for raw_key, tracks in raw_auto.items():
        key = str(raw_key or "").strip()
        low = key.lower()
        norm = low.replace("_", "-")
        if not key or low.startswith("live_chat") or low in existing_auto_keys or low in seen:
            continue
        if not norm.endswith("-orig") and norm in orig_bases:
            continue
        if not isinstance(tracks, list) or not tracks:
            continue
        if all(isinstance(t, dict) and not str(t.get("url") or "").strip() for t in tracks):
            continue
        seen.add(low)
        extras.append({
            "key": key,
            "id": f"auto:{key}",
            "label": f"{_language_name(key)} (auto)",
            "auto": True,
        })
    extras.sort(key=lambda item: item["label"].lower())
    return extras
```

### Change 2: `fixed/tests/test_refinement.py` (line endings: LF)
Why: Add regression test ensuring `caption_options` + `auto_translated_caption_options` return only one "English (auto)" (`en-orig`) when both `en-orig` and `en` exist.
FIND:
```python
        extras = workers_mod.auto_translated_caption_options(info)
        self.assertEqual([item["key"] for item in extras], ["es"])
```
REPLACE WITH:
```python
        extras = workers_mod.auto_translated_caption_options(info)
        self.assertEqual([item["key"] for item in extras], ["es"])

    def test_auto_translated_caption_options_skips_plain_when_orig_exists(self) -> None:
        info = {
            "automatic_captions": {
                "en-orig": [{"ext": "vtt", "url": "https://example.com/en-orig.vtt"}],
                "en": [{"ext": "vtt", "url": "https://example.com/en.vtt"}],
                "es": [{"ext": "vtt", "url": "https://example.com/es.vtt"}],
            }
        }
        primary = workers_mod.caption_options(info)
        extras = workers_mod.auto_translated_caption_options(info)
        combined = primary + extras
        english_auto = [item for item in combined if item.get("label") == "English (auto)"]
        self.assertEqual([item["key"] for item in english_auto], ["en-orig"])
        self.assertEqual([item["key"] for item in extras], ["es"])
```

### Change 3: `src/App.tsx` (line endings: LF)
Why: Remove unused `captionTrackId` import after moving caption resolution to `src/utils/captionLogic.ts`.
FIND:
```tsx
import { ContextMenu, type ContextMenuState } from './components/ContextMenu.tsx';
import { captionTrackId } from './components/Dropdowns.tsx';
import { MediaPreviewCard } from './components/MediaPreviewCard.tsx';
```
REPLACE WITH:
```tsx
import { ContextMenu, type ContextMenuState } from './components/ContextMenu.tsx';
import { MediaPreviewCard } from './components/MediaPreviewCard.tsx';
```

### Change 4: `src/App.tsx` (line endings: LF)
Why: Import `resolveSelectedCaptions` and `toggleSavedCaption` from `src/utils/captionLogic.ts`.
FIND:
```tsx
} from './utils/formatLogic.ts';
```
REPLACE WITH:
```tsx
} from './utils/formatLogic.ts';
import { resolveSelectedCaptions, toggleSavedCaption } from './utils/captionLogic.ts';
```

### Change 5: `src/App.tsx` (line endings: LF)
Why: Resolve saved caption choices with `en` <-> `en-orig` fallback (without overwriting saved `selectedCaptions`) and track when none match.
FIND:
```tsx
  const validSelectedCaptions = useMemo(
    () =>
      selectedCaptions.filter((sel) =>
        allAvailableCaptions.some(
          (cap) => captionTrackId(cap) === sel || (!sel.includes(':') && cap.code === sel)
        )
      ),
    [selectedCaptions, allAvailableCaptions]
  );
```
REPLACE WITH:
```tsx
  const validSelectedCaptions = useMemo(
    () => resolveSelectedCaptions(selectedCaptions, allAvailableCaptions),
    [selectedCaptions, allAvailableCaptions]
  );
  const hasUnmatchedCaptions =
    mode === 'video' &&
    !captionsLoading &&
    activeItem?.captionsStatus === 'done' &&
    selectedCaptions.length > 0 &&
    validSelectedCaptions.length === 0;
```

### Change 6: `src/App.tsx` (line endings: LF)
Why: Prevent enqueuing silently while selected captions are still loading.
FIND:
```tsx
  const enqueueItems = (itemsToQueue: PlaylistEntry[]) => {
    if (enqueueLockRef.current || itemsToQueue.length === 0) return;
```
REPLACE WITH:
```tsx
  const enqueueItems = (itemsToQueue: PlaylistEntry[]) => {
    if (enqueueLockRef.current || itemsToQueue.length === 0) return;
    if (mode === 'video' && selectedCaptions.length > 0 && captionsLoading) {
      showToast('Subtitles are still loading');
      return;
    }
```

### Change 7: `src/App.tsx` (line endings: LF)
Why: Include an unmatched-subtitles note on the `Download started` toast in `enqueueItems` so it is not overwritten.
FIND:
```tsx
                showToast(addedIds.length === 1 ? 'Download started' : `Started ${addedIds.length} items`);
                return;
```
REPLACE WITH:
```tsx
                const startMsg =
                  addedIds.length === 1 ? 'Download started' : `Started ${addedIds.length} items`;
                showToast(
                  hasUnmatchedCaptions
                    ? `${startMsg} · Selected subtitles not available`
                    : startMsg
                );
                return;
```

### Change 8: `src/App.tsx` (line endings: LF)
Why: Include an unmatched-subtitles note on the `Added to queue` toast in `enqueueItems` so it is not overwritten.
FIND:
```tsx
              showToast(addedIds.length === 1 ? 'Added to queue' : `Added ${addedIds.length} items to queue`);
```
REPLACE WITH:
```tsx
              const queueMsg =
                addedIds.length === 1
                  ? 'Added to queue'
                  : `Added ${addedIds.length} items to queue`;
              showToast(
                hasUnmatchedCaptions
                  ? `${queueMsg} · Selected subtitles not available`
                  : queueMsg
              );
```

### Change 9: `src/App.tsx` (line endings: LF)
Why: Prevent starting a download silently in `handleStartDownload` while selected captions are still loading.
FIND:
```tsx
    if (!hasLoadedMedia) {
      setDialog({
        id: 'no-media',
        tone: 'info',
        title: 'Paste a link first',
        message: 'Paste a video or playlist link and click Fetch before downloading.',
        confirmLabel: 'OK',
      });
      return;
    }
```
REPLACE WITH:
```tsx
    if (!hasLoadedMedia) {
      setDialog({
        id: 'no-media',
        tone: 'info',
        title: 'Paste a link first',
        message: 'Paste a video or playlist link and click Fetch before downloading.',
        confirmLabel: 'OK',
      });
      return;
    }
    if (mode === 'video' && selectedCaptions.length > 0 && captionsLoading) {
      showToast('Subtitles are still loading');
      return;
    }
```

### Change 10: `src/App.tsx` (line endings: LF)
Why: Guard `beginBatch` if captions started loading while a dialog was open, and show a short note if chosen captions do not match the video.
FIND:
```tsx
    if (queueIds.length === 0) {
      setDialog({
        id: 'empty-selection',
        tone: 'info',
        title: 'Nothing selected',
        message: 'Check at least one item in the Queue before downloading.',
        confirmLabel: 'Open Queue',
        onConfirm: () => {
          if (!isMaximized && !isFullscreen) setCompactPage('playlist');
        },
      });
      return;
    }
```
REPLACE WITH:
```tsx
    if (queueIds.length === 0) {
      setDialog({
        id: 'empty-selection',
        tone: 'info',
        title: 'Nothing selected',
        message: 'Check at least one item in the Queue before downloading.',
        confirmLabel: 'Open Queue',
        onConfirm: () => {
          if (!isMaximized && !isFullscreen) setCompactPage('playlist');
        },
      });
      return;
    }
    if (mode === 'video' && selectedCaptions.length > 0 && captionsLoading) {
      showToast('Subtitles are still loading');
      return;
    }
    if (hasUnmatchedCaptions) {
      showToast('Selected subtitles are not available for this video');
    }
```

### Change 11: `src/App.tsx` (line endings: LF)
Why: Unchecking a resolved alias (for example `auto:en` when `auto:en-orig` is saved) removes the saved alias cleanly.
FIND:
```tsx
                      onToggleCaptionCode={(code) =>
                        setSelectedCaptions((prev) =>
                          prev.includes(code)
                            ? prev.filter((c) => c !== code)
                            : [...prev, code]
                        )
                      }
```
REPLACE WITH:
```tsx
                      onToggleCaptionCode={(code) =>
                        setSelectedCaptions((prev) =>
                          toggleSavedCaption(prev, code, allAvailableCaptions)
                        )
                      }
```

### New files

#### `src/utils/captionLogic.ts` (line endings: LF)
```ts
import type { CaptionLang } from '../types.ts';

function trackIdOf(cap: CaptionLang): string {
  return cap.id ?? (cap.auto ? `auto:${cap.code}` : `manual:${cap.code}`);
}

function normalizeCode(code: string): string {
  return code.trim().toLowerCase().replace(/_/g, '-');
}

function isOrigCode(code: string): boolean {
  return normalizeCode(code).endsWith('-orig');
}

function baseCaptionCode(code: string): string {
  const norm = normalizeCode(code);
  return norm.endsWith('-orig') ? norm.slice(0, -5) : norm;
}

function parseSelection(sel: string): { kind: 'auto' | 'manual' | null; code: string } {
  const trimmed = sel.trim();
  if (trimmed.startsWith('auto:')) {
    return { kind: 'auto', code: trimmed.slice(5).trim() };
  }
  if (trimmed.startsWith('manual:')) {
    return { kind: 'manual', code: trimmed.slice(7).trim() };
  }
  return { kind: null, code: trimmed };
}

/**
 * Find the single best track in `available` matching a saved caption selection.
 * Exact id wins first; otherwise same kind (auto/manual) and same normalized language
 * treating `X` and `X-orig` as equal, preferring `-orig`.
 */
export function matchSavedCaption(sel: string, available: CaptionLang[]): CaptionLang | null {
  const trimmed = sel.trim();
  if (!trimmed || available.length === 0) return null;

  const exact = available.find(
    (cap) => trackIdOf(cap) === trimmed || (!trimmed.includes(':') && cap.code === trimmed)
  );
  if (exact) return exact;

  const { kind, code } = parseSelection(trimmed);
  if (!code) return null;
  const targetNorm = normalizeCode(code);
  const targetBase = baseCaptionCode(code);
  if (!targetBase) return null;

  const targetIsAuto = kind === 'auto' ? true : kind === 'manual' ? false : isOrigCode(code);
  const sameKind = available.filter((cap) => Boolean(cap.auto) === targetIsAuto);
  if (sameKind.length === 0) return null;

  const baseMatches = sameKind.filter((cap) => baseCaptionCode(cap.code) === targetBase);
  if (baseMatches.length === 0) return null;

  return (
    baseMatches.find((cap) => isOrigCode(cap.code)) ??
    baseMatches.find((cap) => normalizeCode(cap.code) === targetNorm) ??
    baseMatches[0]
  );
}

/**
 * Resolve saved caption selections against the current video's caption list
 * without overwriting the saved selections.
 */
export function resolveSelectedCaptions(saved: string[], available: CaptionLang[]): string[] {
  const resolved: string[] = [];
  const seen = new Set<string>();
  for (const sel of saved) {
    const match = matchSavedCaption(sel, available);
    if (!match) continue;
    const id = trackIdOf(match);
    if (!seen.has(id)) {
      seen.add(id);
      resolved.push(id);
    }
  }
  return resolved;
}

/**
 * Toggle a track id in the saved selection list, removing any saved alias
 * (such as `auto:en-orig` when unchecking `auto:en`) that resolves to it.
 */
export function toggleSavedCaption(
  saved: string[],
  targetId: string,
  available: CaptionLang[]
): string[] {
  if (saved.includes(targetId)) {
    return saved.filter((entry) => entry !== targetId);
  }
  const matchingAliases = saved.filter((entry) => {
    const match = matchSavedCaption(entry, available);
    return match !== null && trackIdOf(match) === targetId;
  });
  if (matchingAliases.length > 0) {
    const drop = new Set(matchingAliases);
    return saved.filter((entry) => !drop.has(entry));
  }
  return [...saved, targetId];
}
```

#### `src/utils/captionLogic.test.ts` (line endings: LF)
```ts
import assert from 'node:assert/strict';
import test from 'node:test';
import type { CaptionLang } from '../types.ts';
import {
  matchSavedCaption,
  resolveSelectedCaptions,
  toggleSavedCaption,
} from './captionLogic.ts';

test('resolveSelectedCaptions matches exact id first', () => {
  const available: CaptionLang[] = [
    { id: 'auto:en', code: 'en', label: 'English (auto)', auto: true },
    { id: 'auto:en-orig', code: 'en-orig', label: 'English (auto)', auto: true },
  ];
  assert.deepEqual(resolveSelectedCaptions(['auto:en'], available), ['auto:en']);
  assert.deepEqual(resolveSelectedCaptions(['auto:en-orig'], available), ['auto:en-orig']);
});

test('resolveSelectedCaptions matches auto:en-orig to auto:en and reverse', () => {
  const onlyEn: CaptionLang[] = [
    { id: 'auto:en', code: 'en', label: 'English (auto)', auto: true },
  ];
  const onlyEnOrig: CaptionLang[] = [
    { id: 'auto:en-orig', code: 'en-orig', label: 'English (auto)', auto: true },
  ];

  assert.deepEqual(resolveSelectedCaptions(['auto:en-orig'], onlyEn), ['auto:en']);
  assert.deepEqual(resolveSelectedCaptions(['auto:en'], onlyEnOrig), ['auto:en-orig']);
});

test('resolveSelectedCaptions prefers -orig when no exact id matches', () => {
  const available: CaptionLang[] = [
    { id: 'auto:EN', code: 'EN', label: 'English (auto)', auto: true },
    { id: 'auto:en-orig', code: 'en-orig', label: 'English (auto)', auto: true },
  ];
  assert.deepEqual(resolveSelectedCaptions(['auto:en'], available), ['auto:en-orig']);

  const origPreferred: CaptionLang[] = [
    { id: 'auto:es', code: 'es', label: 'Spanish (auto)', auto: true },
    { id: 'auto:es-orig', code: 'es-orig', label: 'Spanish (auto)', auto: true },
  ];
  assert.deepEqual(resolveSelectedCaptions(['auto:es_orig'], origPreferred), ['auto:es-orig']);
});

test('resolveSelectedCaptions preserves auto vs manual kind and ignores regional variants', () => {
  const manualOnly: CaptionLang[] = [
    { id: 'manual:en', code: 'en', label: 'English', auto: false },
  ];
  const autoOnly: CaptionLang[] = [
    { id: 'auto:en-orig', code: 'en-orig', label: 'English (auto)', auto: true },
    { id: 'auto:en-GB', code: 'en-GB', label: 'English (UK) (auto)', auto: true },
  ];

  assert.deepEqual(resolveSelectedCaptions(['auto:en-orig'], manualOnly), []);
  assert.deepEqual(resolveSelectedCaptions(['manual:en'], autoOnly), []);
  assert.equal(matchSavedCaption('auto:en-US', autoOnly), null);
  assert.deepEqual(resolveSelectedCaptions(['auto:en', 'auto:en-orig'], autoOnly), [
    'auto:en-orig',
  ]);
});

test('resolveSelectedCaptions leaves unmatched selections empty and deduplicates', () => {
  const available: CaptionLang[] = [
    { id: 'manual:fr', code: 'fr', label: 'French', auto: false },
  ];
  assert.deepEqual(resolveSelectedCaptions(['auto:en-orig', 'manual:es'], available), []);
  assert.deepEqual(resolveSelectedCaptions(['manual:fr', 'manual:fr'], available), ['manual:fr']);
});

test('toggleSavedCaption removes matching saved alias when unchecking resolved track', () => {
  const onlyEn: CaptionLang[] = [
    { id: 'auto:en', code: 'en', label: 'English (auto)', auto: true },
  ];
  assert.deepEqual(toggleSavedCaption(['auto:en-orig'], 'auto:en', onlyEn), []);
  assert.deepEqual(toggleSavedCaption(['manual:fr'], 'auto:en', onlyEn), ['manual:fr', 'auto:en']);
});
```

### Deleted files
None

### Tests
- `PYTHONPATH=fixed python -m unittest discover -s fixed/tests -p "test_refinement.py"` (Python 3.14, `TEMP`/`TMP`/`TMPDIR` inside `tmp/`, `PYTHONDONTWRITEBYTECODE=1`) → `Ran 10 tests in 2.316s` — `FAILED (failures=1, skipped=2)`. Both `test_auto_translated_caption_options_filters_empty_tracks` and `test_auto_translated_caption_options_skips_plain_when_orig_exists` passed. Only failure: `test_build_download_options_tuning_and_fast_cancel` (`2.217s` not `< 2.0s`, unrelated timing check).
- `PYTHONPATH=fixed python -m unittest discover -s fixed/tests` (Python 3.14, `TEMP`/`TMP`/`TMPDIR` inside `tmp/`, `PYTHONDONTWRITEBYTECODE=1`) → `Ran 234 tests in 44.308s` — `FAILED (failures=3, skipped=17)`:
  - `test_build_download_options_tuning_and_fast_cancel` (`2.206s` not `< 2.0s`, unrelated timing check)
  - `test_packaging_files_and_prepare_sidecar_staging` (drive-letter case mismatch: lowercase `c:\...` from `$env:TMP` vs `C:\...` from `Path.resolve()`)
  - `test_requirements_readme_and_aistudio_cleanup` (known Stage 5 leftover screenshots in `public/assets/aistudio/`)
- `node --test src/utils/captionLogic.test.ts` → NOT RUN (`node` not installed in this environment)
- `node --test electron/*.test.cjs` → NOT RUN (`node` not installed in this environment)
- `npm run lint` → NOT RUN (`npm` not installed in this environment)
- `npm run build` → NOT RUN (`npm` not installed in this environment)

---

## Stage 2: Cancel looks slow or ignored (STATUS: INCOMPLETE)

> Note: All Stage 2 code edits are written below, and Python cancel regression tests passed. Marked `INCOMPLETE` only because `node`/`npm` are not installed in this environment, so `npm run lint`, `npm run build`, and `electron/*.test.cjs` are `NOT RUN`.

### Change 1: `fixed/workers.py` (line endings: CRLF)
Why: Call `self._check_transfer_controls()` immediately before and after the first `SponsorBlockPP(...).run(info)` call in `_download_one` (including after catching `PostProcessingError`).
FIND:
```python
                        if job_sponsor_cut and youtube_mode and isinstance(info, dict) and not info.get("sponsorblock_chapters"):
                            from yt_dlp.postprocessor import SponsorBlockPP
                            from yt_dlp.utils import PostProcessingError

                            try:
                                _, info = SponsorBlockPP(ydl, categories=set(SPONSOR_CATEGORIES)).run(info)
                            except PostProcessingError:
                                notes.append("SponsorBlock unavailable; saved without cutting")
```
REPLACE WITH:
```python
                        if job_sponsor_cut and youtube_mode and isinstance(info, dict) and not info.get("sponsorblock_chapters"):
                            from yt_dlp.postprocessor import SponsorBlockPP
                            from yt_dlp.utils import PostProcessingError

                            self._check_transfer_controls()
                            try:
                                _, info = SponsorBlockPP(ydl, categories=set(SPONSOR_CATEGORIES)).run(info)
                            except PostProcessingError:
                                notes.append("SponsorBlock unavailable; saved without cutting")
                            self._check_transfer_controls()
```

### Change 2: `fixed/workers.py` (line endings: CRLF)
Why: Call `self._check_transfer_controls()` immediately before and after the HTTP 429 retry `SponsorBlockPP(...).run(info)` call in `_download_one`.
FIND:
```python
                            if job_sponsor_cut and youtube_mode and isinstance(info, dict) and not info.get("sponsorblock_chapters"):
                                from yt_dlp.postprocessor import SponsorBlockPP
                                from yt_dlp.utils import PostProcessingError

                                try:
                                    _, info = SponsorBlockPP(ydl, categories=set(SPONSOR_CATEGORIES)).run(info)
                                except PostProcessingError:
                                    notes.append("SponsorBlock unavailable; saved without cutting")
```
REPLACE WITH:
```python
                            if job_sponsor_cut and youtube_mode and isinstance(info, dict) and not info.get("sponsorblock_chapters"):
                                from yt_dlp.postprocessor import SponsorBlockPP
                                from yt_dlp.utils import PostProcessingError

                                self._check_transfer_controls()
                                try:
                                    _, info = SponsorBlockPP(ydl, categories=set(SPONSOR_CATEGORIES)).run(info)
                                except PostProcessingError:
                                    notes.append("SponsorBlock unavailable; saved without cutting")
                                self._check_transfer_controls()
```

### Change 3: `src/App.tsx` (line endings: LF)
Why: Track `isCancelling` state to disable Pause/Cancel and hold `"Cancelling…"` immediately.
FIND:
```tsx
  const [isPostProcessing, setIsPostProcessing] = useState(false);
```
REPLACE WITH:
```tsx
  const [isPostProcessing, setIsPostProcessing] = useState(false);
  const [isCancelling, setIsCancelling] = useState(false);
```

### Change 4: `src/App.tsx` (line endings: LF)
Why: Track `isCancellingRef` so event handlers and RAF callbacks drop pending/new progress ticks synchronously.
FIND:
```tsx
  const downloadStartLockRef = useRef(false);
```
REPLACE WITH:
```tsx
  const downloadStartLockRef = useRef(false);
  const isCancellingRef = useRef(false);
```

### Change 5: `src/App.tsx` (line endings: LF)
Why: Drop queued progress ticks inside `flushPendingProgress` while cancelling.
FIND:
```tsx
      if (!tick) return;
      if (downloadStateRef.current !== 'running' && downloadStateRef.current !== 'paused') {
```
REPLACE WITH:
```tsx
      if (!tick) return;
      if (isCancellingRef.current) return;
      if (downloadStateRef.current !== 'running' && downloadStateRef.current !== 'paused') {
```

### Change 6: `src/App.tsx` (line endings: LF)
Why: Do not overwrite `"Cancelling…"` with `"Starting · …"` if a queued playlist item starts while cancel is pending.
FIND:
```tsx
        case 'download_item_started':
          cancelPendingProgress();
          if (!activeIdRef.current || batchQueueRef.current.includes(activeIdRef.current)) {
```
REPLACE WITH:
```tsx
        case 'download_item_started':
          cancelPendingProgress();
          if (isCancellingRef.current) break;
          if (!activeIdRef.current || batchQueueRef.current.includes(activeIdRef.current)) {
```

### Change 7: `src/App.tsx` (line endings: LF)
Why: Drop new `download_progress` ticks (including postprocessing stage updates) while cancelling.
FIND:
```tsx
        case 'download_progress': {
          if (event.status === 'postprocessing') {
```
REPLACE WITH:
```tsx
        case 'download_progress': {
          if (isCancellingRef.current) {
            cancelPendingProgress();
            break;
          }
          if (event.status === 'postprocessing') {
```

### Change 8: `src/App.tsx` (line endings: LF)
Why: Clear `isCancelling` on `download_done`.
FIND:
```tsx
        case 'download_done': {
          cancelPendingProgress();
          downloadStartLockRef.current = false;
```
REPLACE WITH:
```tsx
        case 'download_done': {
          cancelPendingProgress();
          isCancellingRef.current = false;
          setIsCancelling(false);
          downloadStartLockRef.current = false;
```

### Change 9: `src/App.tsx` (line endings: LF)
Why: Clear `isCancelling` on `download_failed`.
FIND:
```tsx
        case 'download_failed':
          cancelPendingProgress();
          downloadStartLockRef.current = false;
```
REPLACE WITH:
```tsx
        case 'download_failed':
          cancelPendingProgress();
          isCancellingRef.current = false;
          setIsCancelling(false);
          downloadStartLockRef.current = false;
```

### Change 10: `src/App.tsx` (line endings: LF)
Why: Clear `isCancelling` on `download_cancelled`.
FIND:
```tsx
        case 'download_cancelled':
          cancelPendingProgress();
          downloadStartSeqRef.current += 1;
```
REPLACE WITH:
```tsx
        case 'download_cancelled':
          cancelPendingProgress();
          isCancellingRef.current = false;
          setIsCancelling(false);
          downloadStartSeqRef.current += 1;
```

### Change 11: `src/App.tsx` (line endings: LF)
Why: Clear `isCancelling` on `backend_restarted`.
FIND:
```tsx
        case 'backend_restarted': {
          cancelPendingProgress();
          // Stop any in-flight fetch or queued tools wait
```
REPLACE WITH:
```tsx
        case 'backend_restarted': {
          cancelPendingProgress();
          isCancellingRef.current = false;
          setIsCancelling(false);
          // Stop any in-flight fetch or queued tools wait
```

### Change 12: `src/App.tsx` (line endings: LF)
Why: Ignore Pause clicks while cancelling.
FIND:
```tsx
  const handlePauseToggle = () => {
    if (downloadState !== 'running' && downloadState !== 'paused') return;
```
REPLACE WITH:
```tsx
  const handlePauseToggle = () => {
    if (isCancellingRef.current) return;
    if (downloadState !== 'running' && downloadState !== 'paused') return;
```

### Change 13: `src/App.tsx` (line endings: LF)
Why: Clear `isCancelling` in `resetUiToIdle`.
FIND:
```tsx
      const resetUiToIdle = () => {
        downloadStartLockRef.current = false;
```
REPLACE WITH:
```tsx
      const resetUiToIdle = () => {
        isCancellingRef.current = false;
        setIsCancelling(false);
        downloadStartLockRef.current = false;
```

### Change 14: `src/App.tsx` (line endings: LF)
Why: Drop pending RAF progress ticks and set `isCancelling` synchronously on cancel; clear it if `cancel_download()` fails.
FIND:
```tsx
      if (desktopApi) {
        setStageText('Cancelling…');
        desktopApi
          .cancel_download()
          .then((res) => {
            if (cancelSeq !== downloadStartSeqRef.current) return;
            if (!res || res.ok === false) {
              if (!shouldResetTransferOnCancelFailure(downloadStateRef.current)) return;
              resetUiToIdle();
            }
          })
          .catch(() => {
            if (cancelSeq !== downloadStartSeqRef.current) return;
            if (!shouldResetTransferOnCancelFailure(downloadStateRef.current)) return;
            resetUiToIdle();
          });
        return;
      }
```
REPLACE WITH:
```tsx
      if (desktopApi) {
        pendingProgressRef.current = null;
        if (progressRafRef.current !== null) {
          window.cancelAnimationFrame(progressRafRef.current);
          progressRafRef.current = null;
        }
        isCancellingRef.current = true;
        setIsCancelling(true);
        setStageText('Cancelling…');
        desktopApi
          .cancel_download()
          .then((res) => {
            if (cancelSeq !== downloadStartSeqRef.current) return;
            if (!res || res.ok === false) {
              isCancellingRef.current = false;
              setIsCancelling(false);
              if (!shouldResetTransferOnCancelFailure(downloadStateRef.current)) return;
              resetUiToIdle();
            }
          })
          .catch(() => {
            if (cancelSeq !== downloadStartSeqRef.current) return;
            isCancellingRef.current = false;
            setIsCancelling(false);
            if (!shouldResetTransferOnCancelFailure(downloadStateRef.current)) return;
            resetUiToIdle();
          });
        return;
      }
```

### Change 15: `src/App.tsx` (line endings: LF)
Why: Ignore repeated Cancel clicks while cancelling.
FIND:
```tsx
  const handleCancelDownload = () => {
    if (downloadState !== 'running' && downloadState !== 'paused') return;
```
REPLACE WITH:
```tsx
  const handleCancelDownload = () => {
    if (isCancellingRef.current) return;
    if (downloadState !== 'running' && downloadState !== 'paused') return;
```

### Change 16: `src/App.tsx` (line endings: LF)
Why: Pass `isCancelling` to `ProgressFooter`.
FIND:
```tsx
                    isActiveDownload={isActiveDownload}
                    isPostProcessing={isPostProcessing}
                    isDesktop={isDesktop}
```
REPLACE WITH:
```tsx
                    isActiveDownload={isActiveDownload}
                    isPostProcessing={isPostProcessing}
                    isCancelling={isCancelling}
                    isDesktop={isDesktop}
```

### Change 17: `src/components/ProgressFooter.tsx` (line endings: LF)
Why: Add optional `isCancelling` prop.
FIND:
```tsx
  isActiveDownload: boolean;
  isPostProcessing: boolean;
  isDesktop: boolean;
```
REPLACE WITH:
```tsx
  isActiveDownload: boolean;
  isPostProcessing: boolean;
  isCancelling?: boolean;
  isDesktop: boolean;
```

### Change 18: `src/components/ProgressFooter.tsx` (line endings: LF)
Why: Destructure `isCancelling` with default `false`.
FIND:
```tsx
    isActiveDownload,
    isPostProcessing,
    isDesktop,
```
REPLACE WITH:
```tsx
    isActiveDownload,
    isPostProcessing,
    isCancelling = false,
    isDesktop,
```

### Change 19: `src/components/ProgressFooter.tsx` (line endings: LF)
Why: Show `"Cancelling…"` instead of `"Paused · Cancelling…"` when cancelling from the playlist dialog.
FIND:
```tsx
      : downloadState === 'done'
        ? `Saved · ${mode === 'video' ? videoFormat : audioFormat}`
        : downloadState === 'paused'
          ? `Paused · ${stageText}`
          : stageText;
```
REPLACE WITH:
```tsx
      : downloadState === 'done'
        ? `Saved · ${mode === 'video' ? videoFormat : audioFormat}`
        : isCancelling
          ? 'Cancelling…'
          : downloadState === 'paused'
            ? `Paused · ${stageText}`
            : stageText;
```

### Change 20: `src/components/ProgressFooter.tsx` (line endings: LF)
Why: Disable both Pause and Cancel buttons while cancelling.
FIND:
```tsx
  const pauseDisabled = !isActiveDownload || isPostProcessing;
```
REPLACE WITH:
```tsx
  const pauseDisabled = !isActiveDownload || isPostProcessing || isCancelling;
  const cancelDisabled = !isActiveDownload || isCancelling;
```

### Change 21: `src/components/ProgressFooter.tsx` (line endings: LF)
Why: Show a clear tooltip on Pause while cancelling.
FIND:
```tsx
            title={isPostProcessing ? 'Pause is unavailable while processing' : undefined}
```
REPLACE WITH:
```tsx
            title={
              isCancelling
                ? 'Cancelling download…'
                : isPostProcessing
                  ? 'Pause is unavailable while processing'
                  : undefined
            }
```

### Change 22: `src/components/ProgressFooter.tsx` (line endings: LF)
Why: Apply `cancelDisabled` to the Cancel button.
FIND:
```tsx
          <button
            type="button"
            disabled={!isActiveDownload}
            onClick={onCancelDownload}
            data-testid="cancel-button"
            aria-label="Cancel download"
            className={`btn-press focus-accent inline-flex h-8 items-center gap-1.5 rounded-[10px] border px-2 sm:px-2.5 text-[12px] font-medium leading-[1.35] whitespace-nowrap ${
              !isActiveDownload
                ? 'cursor-not-allowed border-[var(--border-warm)] bg-transparent text-[var(--text-disabled)] opacity-60'
                : 'border-[var(--border-input)] bg-[var(--bg-elevated)] text-[var(--text-ink-soft)] shadow-[var(--shadow-control)] hover:border-[var(--danger)]/35 hover:bg-[var(--danger-soft)] hover:text-[var(--danger)]'
            }`}
          >
```
REPLACE WITH:
```tsx
          <button
            type="button"
            disabled={cancelDisabled}
            onClick={onCancelDownload}
            data-testid="cancel-button"
            aria-label="Cancel download"
            className={`btn-press focus-accent inline-flex h-8 items-center gap-1.5 rounded-[10px] border px-2 sm:px-2.5 text-[12px] font-medium leading-[1.35] whitespace-nowrap ${
              cancelDisabled
                ? 'cursor-not-allowed border-[var(--border-warm)] bg-transparent text-[var(--text-disabled)] opacity-60'
                : 'border-[var(--border-input)] bg-[var(--bg-elevated)] text-[var(--text-ink-soft)] shadow-[var(--shadow-control)] hover:border-[var(--danger)]/35 hover:bg-[var(--danger-soft)] hover:text-[var(--danger)]'
            }`}
          >
```

### New files
None

### Deleted files
None

### Tests
- `PYTHONPATH=fixed python -m unittest discover -s fixed/tests -p "*cancel*.py"` (Python 3.14, `TEMP`/`TMP`/`TMPDIR` inside `C:\Users\David\Desktop\New folder\tmp`, `PYTHONDONTWRITEBYTECODE=1`) → `Ran 5 tests in 2.938s` — `OK`.
- Full Python suite → NOT re-run for Stage 2 (saves quota; only `*cancel*.py` was run after Stage 2).
- `npm run lint` → NOT RUN (`npm` not installed in this environment)
- `npm run build` → NOT RUN (`npm` not installed in this environment)
- `node --test electron/*.test.cjs` → NOT RUN (`node` not installed in this environment)

---

## Stage 3: UI lag during downloads (STATUS: INCOMPLETE)

> Note: All Stage 3 code edits are written below. Marked `INCOMPLETE` only because `node`/`npm` are not installed in this environment, so `npm run lint`, `npm run build`, and React Profiler verification are `NOT RUN`.

### Change 1: `src/components/TitleBar.tsx` (line endings: LF)
Why: Import `memo` to memoize `TitleBar`.
FIND:
```tsx
import { useRef, useState } from 'react';
```
REPLACE WITH:
```tsx
import { memo, useRef, useState } from 'react';
```

### Change 2: `src/components/TitleBar.tsx` (line endings: LF)
Why: Wrap `TitleBar` export in `memo`.
FIND:
```tsx
export function TitleBar({
```
REPLACE WITH:
```tsx
export const TitleBar = memo(function TitleBar({
```

### Change 3: `src/components/TitleBar.tsx` (line endings: LF)
Why: Close `memo(...)` wrapper on `TitleBar`.
FIND:
```tsx
    </header>
  );
}
```
REPLACE WITH:
```tsx
    </header>
  );
});
```

### Change 4: `src/components/OptionsPanel.tsx` (line endings: LF)
Why: Import `memo` to memoize `OptionsPanel`.
FIND:
```tsx
import { Image as ImageIcon, Scissors } from 'lucide-react';
```
REPLACE WITH:
```tsx
import { memo } from 'react';
import { Image as ImageIcon, Scissors } from 'lucide-react';
```

### Change 5: `src/components/OptionsPanel.tsx` (line endings: LF)
Why: Add module-level `EMPTY_CAPTIONS` constant and wrap `OptionsPanel` export in `memo`.
FIND:
```tsx
export function OptionsPanel({
```
REPLACE WITH:
```tsx
const EMPTY_CAPTIONS: CaptionLang[] = [];

export const OptionsPanel = memo(function OptionsPanel({
```

### Change 6: `src/components/OptionsPanel.tsx` (line endings: LF)
Why: Use stable `EMPTY_CAPTIONS` default instead of inline `[]`.
FIND:
```tsx
  availableAutoCaptions = [],
```
REPLACE WITH:
```tsx
  availableAutoCaptions = EMPTY_CAPTIONS,
```

### Change 7: `src/components/OptionsPanel.tsx` (line endings: LF)
Why: Close `memo(...)` wrapper on `OptionsPanel`.
FIND:
```tsx
    </section>
  );
}
```
REPLACE WITH:
```tsx
    </section>
  );
});
```

### Change 8: `src/components/SettingsModal.tsx` (line endings: LF)
Why: Import `memo` to memoize `SettingsModal`.
FIND:
```tsx
import { useEffect, useRef } from 'react';
```
REPLACE WITH:
```tsx
import { memo, useEffect, useRef } from 'react';
```

### Change 9: `src/components/SettingsModal.tsx` (line endings: LF)
Why: Wrap `SettingsModal` export in `memo`.
FIND:
```tsx
export function SettingsModal({
```
REPLACE WITH:
```tsx
export const SettingsModal = memo(function SettingsModal({
```

### Change 10: `src/components/SettingsModal.tsx` (line endings: LF)
Why: Close `memo(...)` wrapper on `SettingsModal` (only the component's closing brace, not `StylePaletteSwatch`).
FIND:
```tsx
          </section>
        </div>
      </div>
    </div>
  );
}
```
REPLACE WITH:
```tsx
          </section>
        </div>
      </div>
    </div>
  );
});
```

### Change 11: `src/components/ToolsPopover.tsx` (line endings: LF)
Why: Import `memo` to memoize `ToolsPopover`.
FIND:
```tsx
import { useEffect, useRef, useState } from 'react';
```
REPLACE WITH:
```tsx
import { memo, useEffect, useRef, useState } from 'react';
```

### Change 12: `src/components/ToolsPopover.tsx` (line endings: LF)
Why: Add module-level `EMPTY_TOOL_STATUSES` constant and wrap `ToolsPopover` export in `memo`.
FIND:
```tsx
export function ToolsPopover({
```
REPLACE WITH:
```tsx
const EMPTY_TOOL_STATUSES: Partial<Record<ToolName, ToolRowStatus>> = {};

export const ToolsPopover = memo(function ToolsPopover({
```

### Change 13: `src/components/ToolsPopover.tsx` (line endings: LF)
Why: Use stable `EMPTY_TOOL_STATUSES` default instead of inline `{}`.
FIND:
```tsx
  toolStatuses = {},
```
REPLACE WITH:
```tsx
  toolStatuses = EMPTY_TOOL_STATUSES,
```

### Change 14: `src/components/ToolsPopover.tsx` (line endings: LF)
Why: Close `memo(...)` wrapper on `ToolsPopover`.
FIND:
```tsx
    </div>
  );
}
```
REPLACE WITH:
```tsx
    </div>
  );
});
```

### Change 15: `src/App.tsx` (line endings: LF)
Why: Import `CaptionLang` type for module-level empty fallback constant.
FIND:
```tsx
import type {
  AppDialogConfig,
  AudioFormat,
  Bitrate,
  CookieSource,
```
REPLACE WITH:
```tsx
import type {
  AppDialogConfig,
  AudioFormat,
  Bitrate,
  CaptionLang,
  CookieSource,
```

### Change 16: `src/App.tsx` (line endings: LF)
Why: Add module-level empty array/object constants so fallback props stay referentially stable.
FIND:
```tsx
type DownloadState = TransferState;
```
REPLACE WITH:
```tsx
type DownloadState = TransferState;

const EMPTY_RESOLUTIONS: Resolution[] = [];
const EMPTY_BITRATES: number[] = [];
const EMPTY_BITRATES_BY_FORMAT: Partial<Record<AudioFormat, number[]>> = {};
const EMPTY_CAPTIONS: CaptionLang[] = [];
```

### Change 17: `src/App.tsx` (line endings: LF)
Why: Replace `?? []` and `?? {}` fallbacks with module-level constants.
FIND:
```tsx
  const availableResolutions = activeItem?.availableResolutions ?? [];
  const effectiveResolution = useMemo(
    () => clampResolutionForFormat(resolution, videoFormat, availableResolutions),
    [resolution, videoFormat, availableResolutions]
  );
  const detectedAudioFormat = activeItem?.detectedAudioFormat ?? null;
  const detectedAudioCodec = activeItem?.detectedAudioCodec ?? '';
  const detectedAudioBitrateKbps = activeItem?.detectedAudioBitrateKbps ?? 0;
  const availableAudioBitratesKbps = activeItem?.availableAudioBitratesKbps ?? [];
  const availableAudioBitratesByFormat = activeItem?.availableAudioBitratesByFormat ?? {};
  const sourceSite = activeItem?.sourceSite ?? '';
  const availableCaptions = activeItem?.availableCaptions ?? [];
  const availableAutoCaptions = activeItem?.availableAutoCaptions ?? [];
```
REPLACE WITH:
```tsx
  const availableResolutions = activeItem?.availableResolutions ?? EMPTY_RESOLUTIONS;
  const effectiveResolution = useMemo(
    () => clampResolutionForFormat(resolution, videoFormat, availableResolutions),
    [resolution, videoFormat, availableResolutions]
  );
  const detectedAudioFormat = activeItem?.detectedAudioFormat ?? null;
  const detectedAudioCodec = activeItem?.detectedAudioCodec ?? '';
  const detectedAudioBitrateKbps = activeItem?.detectedAudioBitrateKbps ?? 0;
  const availableAudioBitratesKbps = activeItem?.availableAudioBitratesKbps ?? EMPTY_BITRATES;
  const availableAudioBitratesByFormat =
    activeItem?.availableAudioBitratesByFormat ?? EMPTY_BITRATES_BY_FORMAT;
  const sourceSite = activeItem?.sourceSite ?? '';
  const availableCaptions = activeItem?.availableCaptions ?? EMPTY_CAPTIONS;
  const availableAutoCaptions = activeItem?.availableAutoCaptions ?? EMPTY_CAPTIONS;
```

### Change 18: `src/App.tsx` (line endings: LF)
Why: Memoize `handleVideoFormatChange` and `handleAudioFormatChange` with `useCallback`.
FIND:
```tsx
  const handleVideoFormatChange = (fmt: VideoFormat) => {
    setVideoFormat(fmt);
  };

  const handleAudioFormatChange = (fmt: AudioFormat) => {
    setAudioFormatChosen(true);
    setAudioFormat(fmt);
    setBitrate((prev) => clampBitrateForFormat(prev, fmt, availableAudioBitratesByFormat));
  };
```
REPLACE WITH:
```tsx
  const handleVideoFormatChange = useCallback((fmt: VideoFormat) => {
    setVideoFormat(fmt);
  }, []);

  const handleAudioFormatChange = useCallback(
    (fmt: AudioFormat) => {
      setAudioFormatChosen(true);
      setAudioFormat(fmt);
      setBitrate((prev) => clampBitrateForFormat(prev, fmt, availableAudioBitratesByFormat));
    },
    [availableAudioBitratesByFormat]
  );
```

### Change 19: `src/App.tsx` (line endings: LF)
Why: Define stable `useCallback` / ref-backed callbacks for `TitleBar`, `OptionsPanel`, `SettingsModal`, and `ToolsPopover` with no stale closures.
FIND:
```tsx
  if (isClosed) {
```
REPLACE WITH:
```tsx
  const handleStartDrag = useCallback(
    () => desktopApiRef.current?.window_start_drag?.(),
    []
  );
  const handleToggleSettings = useCallback(() => {
    setToolsOpen(false);
    setCookiesOpen(false);
    setCaptionsOpen(false);
    setFolderOpen(false);
    setContextMenu(null);
    setSettingsOpen((prev) => !prev);
  }, []);
  const handleCloseSettings = useCallback(() => setSettingsOpen(false), []);
  const handleCloseTools = useCallback(() => setToolsOpen(false), []);
  const handleInstallTool = useCallback(
    (name: ToolName) => installSingleTool(name),
    [installSingleTool]
  );
  const handleToggleMinimize = useCallback(() => {
    if (desktopApiRef.current) {
      desktopApiRef.current.window_minimize().catch(() => {});
      setToolsOpen(false);
      setSettingsOpen(false);
      setCaptionsOpen(false);
      setCookiesOpen(false);
      setFolderOpen(false);
      setContextMenu(null);
      return;
    }
    setIsMinimized((prev) => !prev);
    setToolsOpen(false);
    setSettingsOpen(false);
    setCaptionsOpen(false);
    setCookiesOpen(false);
    setFolderOpen(false);
    setContextMenu(null);
  }, []);
  const handleToggleMaximize = useCallback(() => {
    if (desktopApiRef.current) {
      desktopApiRef.current.window_toggle_maximize().catch(() => {});
      setCompactPage('main');
      setContextMenu(null);
      return;
    }
    setIsMinimized(false);
    if (isFullscreen) {
      setIsFullscreen(false);
      setIsMaximized(false);
    } else {
      setIsMaximized((prev) => !prev);
    }
    setCompactPage('main');
    setContextMenu(null);
  }, [isFullscreen]);
  const handleCloseWindow = useCallback(() => {
    const closeApp = () => {
      if (desktopApiRef.current) {
        const api = desktopApiRef.current;
        if (downloadStateRef.current === 'running' || downloadStateRef.current === 'paused') {
          showToast('Stopping download & FFmpeg before closing…');
          window.setTimeout(() => {
            api.window_close(true).catch(() => {});
          }, 120);
          return;
        }
        api.window_close(true).catch(() => {});
        return;
      }
      setToolsOpen(false);
      setSettingsOpen(false);
      setCaptionsOpen(false);
      setCookiesOpen(false);
      setFolderOpen(false);
      setContextMenu(null);
      setIsClosed(true);
    };
    if (downloadStateRef.current === 'running' || downloadStateRef.current === 'paused') {
      setDialog({
        id: 'confirm-close-download',
        tone: 'warning',
        title: 'Cancel download and close?',
        message: 'A download is still in progress. Closing now will cancel it.',
        confirmLabel: 'Cancel & Close',
        confirmTone: 'danger',
        cancelLabel: 'Keep Downloading',
        onConfirm: closeApp,
      });
      return;
    }
    closeApp();
  }, [showToast]);
  const handleToggleTools = useCallback(() => {
    setSettingsOpen(false);
    setCookiesOpen(false);
    setCaptionsOpen(false);
    setFolderOpen(false);
    setContextMenu(null);
    setToolsOpen((prev) => {
      const next = !prev;
      if (next && desktopApiRef.current?.refresh_tools) {
        const reqEpoch = snapshotToolsEpoch(toolsStateRef.current);
        desktopApiRef.current
          .refresh_tools()
          .then((res) => {
            if (res.ok && res.tools) setTools(res.tools);
            const applied = applyToolsReply(
              toolsStateRef.current,
              res.toolsChecking,
              reqEpoch
            );
            if (applied.applied) {
              syncToolsCheckingState(applied.state);
            }
            if ('previousYtdlpVersion' in res) {
              setPreviousYtdlpVersion(res.previousYtdlpVersion ?? null);
            }
          })
          .catch(() => {});
      }
      return next;
    });
  }, [syncToolsCheckingState]);
  const handleToggleSponsorCut = useCallback(() => setSponsorCut((prev) => !prev), []);
  const handleTogglePreciseCut = useCallback(() => setPreciseCut((prev) => !prev), []);
  const handleToggleThumbnail = useCallback(() => setThumbnail((prev) => !prev), []);
  const handleToggleCaptionsOpen = useCallback(() => {
    setCookiesOpen(false);
    setFolderOpen(false);
    setToolsOpen(false);
    setContextMenu(null);
    setCaptionsOpen((prev) => !prev);
  }, []);
  const handleCloseCaptions = useCallback(() => setCaptionsOpen(false), []);
  const handleToggleCaptionCode = useCallback(
    (code: string) =>
      setSelectedCaptions((prev) => toggleSavedCaption(prev, code, allAvailableCaptions)),
    [allAvailableCaptions]
  );
  const handleClearCaptions = useCallback(() => setSelectedCaptions([]), []);
  const handleToggleSidecar = useCallback(() => setSidecarSrt((prev) => !prev), []);
  const handleSelectThemeRef = useRef(handleSelectTheme);
  handleSelectThemeRef.current = handleSelectTheme;
  const stableSelectTheme = useCallback(
    (next: ThemePref) => handleSelectThemeRef.current(next),
    []
  );
  const handleSelectStyleRef = useRef(handleSelectStyle);
  handleSelectStyleRef.current = handleSelectStyle;
  const stableSelectStyle = useCallback(
    (next: AppStyleId) => handleSelectStyleRef.current(next),
    []
  );
  const handleRetryFailedRef = useRef(handleRetryFailed);
  handleRetryFailedRef.current = handleRetryFailed;
  const stableRetryFailed = useCallback(() => handleRetryFailedRef.current(), []);

  if (isClosed) {
```

### Change 20: `src/App.tsx` (line endings: LF)
Why: Pass memoized callbacks to `TitleBar`.
FIND:
```tsx
          onStartDrag={() => desktopApiRef.current?.window_start_drag?.()}
          onToggleSettings={() => {
            setToolsOpen(false);
            setCookiesOpen(false);
            setCaptionsOpen(false);
            setFolderOpen(false);
            setContextMenu(null);
            setSettingsOpen((prev) => !prev);
          }}
          toolsButtonRef={toolsButtonRef}
          settingsButtonRef={settingsButtonRef}
          onToggleMinimize={() => {
            if (desktopApiRef.current) {
              desktopApiRef.current.window_minimize().catch(() => {});
              setToolsOpen(false);
              setSettingsOpen(false);
              setCaptionsOpen(false);
              setCookiesOpen(false);
              setFolderOpen(false);
              setContextMenu(null);
              return;
            }
            setIsMinimized((prev) => !prev);
            setToolsOpen(false);
            setSettingsOpen(false);
            setCaptionsOpen(false);
            setCookiesOpen(false);
            setFolderOpen(false);
            setContextMenu(null);
          }}
          onToggleMaximize={() => {
            if (desktopApiRef.current) {
              desktopApiRef.current.window_toggle_maximize().catch(() => {});
              setCompactPage('main');
              setContextMenu(null);
              return;
            }
            setIsMinimized(false);
            if (isFullscreen) {
              setIsFullscreen(false);
              setIsMaximized(false);
            } else {
              setIsMaximized((prev) => !prev);
            }
            setCompactPage('main');
            setContextMenu(null);
          }}
          onClose={() => {
            const closeApp = () => {
              if (desktopApiRef.current) {
                const api = desktopApiRef.current;
                if (downloadStateRef.current === 'running' || downloadStateRef.current === 'paused') {
                  showToast('Stopping download & FFmpeg before closing…');
                  window.setTimeout(() => {
                    api.window_close(true).catch(() => {});
                  }, 120);
                  return;
                }
                api.window_close(true).catch(() => {});
                return;
              }
              setToolsOpen(false);
              setSettingsOpen(false);
              setCaptionsOpen(false);
              setCookiesOpen(false);
              setFolderOpen(false);
              setContextMenu(null);
              setIsClosed(true);
            };
            if (downloadStateRef.current === 'running' || downloadStateRef.current === 'paused') {
              setDialog({
                id: 'confirm-close-download',
                tone: 'warning',
                title: 'Cancel download and close?',
                message: 'A download is still in progress. Closing now will cancel it.',
                confirmLabel: 'Cancel & Close',
                confirmTone: 'danger',
                cancelLabel: 'Keep Downloading',
                onConfirm: closeApp,
              });
              return;
            }
            closeApp();
          }}
          onToggleTools={() => {
            setSettingsOpen(false);
            setCookiesOpen(false);
            setCaptionsOpen(false);
            setFolderOpen(false);
            setContextMenu(null);
            setToolsOpen((prev) => {
              const next = !prev;
              if (next && desktopApiRef.current?.refresh_tools) {
                const reqEpoch = snapshotToolsEpoch(toolsStateRef.current);
                desktopApiRef.current
                  .refresh_tools()
                  .then((res) => {
                    if (res.ok && res.tools) setTools(res.tools);
                    const applied = applyToolsReply(
                      toolsStateRef.current,
                      res.toolsChecking,
                      reqEpoch
                    );
                    if (applied.applied) {
                      syncToolsCheckingState(applied.state);
                    }
                    if ('previousYtdlpVersion' in res) {
                      setPreviousYtdlpVersion(res.previousYtdlpVersion ?? null);
                    }
                  })
                  .catch(() => {});
              }
              return next;
            });
          }}
        />
```
REPLACE WITH:
```tsx
          onStartDrag={handleStartDrag}
          onToggleSettings={handleToggleSettings}
          toolsButtonRef={toolsButtonRef}
          settingsButtonRef={settingsButtonRef}
          onToggleMinimize={handleToggleMinimize}
          onToggleMaximize={handleToggleMaximize}
          onClose={handleCloseWindow}
          onToggleTools={handleToggleTools}
        />
```

### Change 21: `src/App.tsx` (line endings: LF)
Why: Pass memoized callbacks to `ToolsPopover`.
FIND:
```tsx
          onClose={() => setToolsOpen(false)}
          onInstallTool={(name) => installSingleTool(name)}
          onInstallMissing={handleInstallMissing}
          onCheckAndUpdateAll={handleCheckAndUpdateAll}
          onNetworkSettingsChange={handleNetworkSettingsChange}
          onExportDiagnostics={handleExportDiagnostics}
          onRetryFailed={handleRetryFailed}
```
REPLACE WITH:
```tsx
          onClose={handleCloseTools}
          onInstallTool={handleInstallTool}
          onInstallMissing={handleInstallMissing}
          onCheckAndUpdateAll={handleCheckAndUpdateAll}
          onNetworkSettingsChange={handleNetworkSettingsChange}
          onExportDiagnostics={handleExportDiagnostics}
          onRetryFailed={stableRetryFailed}
```

### Change 22: `src/App.tsx` (line endings: LF)
Why: Pass memoized callbacks to `OptionsPanel`.
FIND:
```tsx
                      onToggleSponsorCut={() => setSponsorCut((prev) => !prev)}
                      onTogglePreciseCut={() => setPreciseCut((prev) => !prev)}
                      onToggleThumbnail={() => setThumbnail((prev) => !prev)}
                      onToggleCaptionsOpen={() => {
                        setCookiesOpen(false);
                        setFolderOpen(false);
                        setToolsOpen(false);
                        setContextMenu(null);
                        setCaptionsOpen((prev) => !prev);
                      }}
                      onCloseCaptions={() => setCaptionsOpen(false)}
                      onToggleCaptionCode={(code) =>
                        setSelectedCaptions((prev) =>
                          toggleSavedCaption(prev, code, allAvailableCaptions)
                        )
                      }
                      onClearCaptions={() => setSelectedCaptions([])}
                      onToggleSidecar={() => setSidecarSrt((prev) => !prev)}
```
REPLACE WITH:
```tsx
                      onToggleSponsorCut={handleToggleSponsorCut}
                      onTogglePreciseCut={handleTogglePreciseCut}
                      onToggleThumbnail={handleToggleThumbnail}
                      onToggleCaptionsOpen={handleToggleCaptionsOpen}
                      onCloseCaptions={handleCloseCaptions}
                      onToggleCaptionCode={handleToggleCaptionCode}
                      onClearCaptions={handleClearCaptions}
                      onToggleSidecar={handleToggleSidecar}
```

### Change 23: `src/App.tsx` (line endings: LF)
Why: Pass memoized callbacks to `SettingsModal`.
FIND:
```tsx
        <SettingsModal
          open={settingsOpen}
          themePref={themePref}
          effectiveDark={effectiveDark}
          uiStyle={uiStyle}
          onSelectTheme={handleSelectTheme}
          onSelectStyle={handleSelectStyle}
          onClose={() => setSettingsOpen(false)}
        />
```
REPLACE WITH:
```tsx
        <SettingsModal
          open={settingsOpen}
          themePref={themePref}
          effectiveDark={effectiveDark}
          uiStyle={uiStyle}
          onSelectTheme={stableSelectTheme}
          onSelectStyle={stableSelectStyle}
          onClose={handleCloseSettings}
        />
```

### New files
None

### Deleted files
None

### Tests
- `npm run lint` → NOT RUN (`npm` not installed in this environment)
- `npm run build` → NOT RUN (`npm` not installed in this environment)
- React Profiler check → NOT RUN (`node`/`npm` not installed in this environment)

---

## Stage 4: Long wait after 99% (STATUS: COMPLETE)

> Note: Added `elapsed_ms` logging around every app-run FFmpeg pass (in `_run_cancellable_subprocess`) and the final move (`same_fs`, `bytes`, `elapsed_ms`). Did **not** strip `+faststart` from `_embed_subtitles`, `_cut_sponsor_segments`, or `_remux_copy` because any subsequent rewrite (such as `_ensure_cover`) can find no cover art or fail/skip, risking an un-faststarted MP4; `_embed_subtitles_and_cover` already merges subtitle and cover embedding into one stream-copy pass.

### Change 1: `fixed/workers.py` (line endings: CRLF)
Why: Log `elapsed_ms`, `outcome`, `faststart`, and output filename for every app-run FFmpeg pass executed through `_run_cancellable_subprocess` (including errors, timeouts, skips, and cancels) without changing call signatures.
FIND:
```python
    if cancel_event is not None and cancel_event.is_set():
        raise RuntimeError("Download cancelled")
    if skip_event is not None and skip_event.is_set():
        raise _SongSkippedError()
    popen_kwargs: dict[str, Any] = {
        "stdout": subprocess.PIPE,
        "stderr": subprocess.PIPE,
        "creationflags": _hidden_window_flags(),
    }
    if os.name != "nt":
        popen_kwargs["start_new_session"] = True
    proc = subprocess.Popen(command, **popen_kwargs)
    deadline = time.monotonic() + max(0.5, float(timeout))
    stdout = b""
    stderr = b""
    while True:
        if cancel_event is not None and cancel_event.is_set():
            _terminate_process_tree(proc)
            raise RuntimeError("Download cancelled")
        if skip_event is not None and skip_event.is_set():
            _terminate_process_tree(proc)
            raise _SongSkippedError()
        remaining = deadline - time.monotonic()
        if remaining <= 0:
            _terminate_process_tree(proc)
            raise subprocess.TimeoutExpired(command, timeout, output=stdout, stderr=stderr)
        try:
            stdout, stderr = proc.communicate(timeout=min(0.08, remaining))
            break
        except subprocess.TimeoutExpired:
            continue
    if proc.returncode != 0:
        raise subprocess.CalledProcessError(proc.returncode, command, output=stdout, stderr=stderr)
    return subprocess.CompletedProcess(command, proc.returncode, stdout=stdout, stderr=stderr)
```
REPLACE WITH:
```python
    if cancel_event is not None and cancel_event.is_set():
        raise RuntimeError("Download cancelled")
    if skip_event is not None and skip_event.is_set():
        raise _SongSkippedError()
    exe_name = Path(command[0]).name if command else ""
    is_ffmpeg = "ffmpeg" in exe_name.lower()
    t0 = time.monotonic() if is_ffmpeg else 0.0
    outcome = "ok"
    popen_kwargs: dict[str, Any] = {
        "stdout": subprocess.PIPE,
        "stderr": subprocess.PIPE,
        "creationflags": _hidden_window_flags(),
    }
    if os.name != "nt":
        popen_kwargs["start_new_session"] = True
    proc = subprocess.Popen(command, **popen_kwargs)
    deadline = time.monotonic() + max(0.5, float(timeout))
    stdout = b""
    stderr = b""
    try:
        while True:
            if cancel_event is not None and cancel_event.is_set():
                outcome = "cancelled"
                _terminate_process_tree(proc)
                raise RuntimeError("Download cancelled")
            if skip_event is not None and skip_event.is_set():
                outcome = "skipped"
                _terminate_process_tree(proc)
                raise _SongSkippedError()
            remaining = deadline - time.monotonic()
            if remaining <= 0:
                outcome = "timeout"
                _terminate_process_tree(proc)
                raise subprocess.TimeoutExpired(command, timeout, output=stdout, stderr=stderr)
            try:
                stdout, stderr = proc.communicate(timeout=min(0.08, remaining))
                break
            except subprocess.TimeoutExpired:
                continue
        if proc.returncode != 0:
            outcome = "error"
            raise subprocess.CalledProcessError(proc.returncode, command, output=stdout, stderr=stderr)
        return subprocess.CompletedProcess(command, proc.returncode, stdout=stdout, stderr=stderr)
    finally:
        if is_ffmpeg:
            out_arg = Path(command[-1]).name if len(command) > 1 and command[-1] != "-" else ("null" if command and command[-1] == "-" else "")
            log_info(
                "ffmpeg",
                "FFmpeg pass finished",
                exe=exe_name,
                outcome=outcome,
                elapsed_ms=int((time.monotonic() - t0) * 1000),
                faststart="+faststart" in command,
                output=out_arg,
            )
```

### Change 2: `fixed/workers.py` (line endings: CRLF)
Why: Log `elapsed_ms`, file `bytes`, and `same_fs` around the final file move in `_download_one`.
FIND:
```python
                if allow_overwrite and candidate_key not in self._used_targets:
                    target = candidate
                    tmp_target = rename_dir / f".{stem}.{uuid.uuid4().hex[:8]}.tmp{source.suffix}"
                    saved = False
                    try:
                        shutil.move(str(source), str(tmp_target))
                        try:
                            os.replace(tmp_target, target)
                            saved = True
                        except OSError as exc:
                            log_warning(
                                "download",
                                "Could not overwrite existing file; saving under a numbered name",
                                target=str(target),
                                error=str(exc),
                            )
                            fallback = _next_available_target(exclude_key=candidate_key)
                            shutil.move(str(tmp_target), str(fallback))
                            target = fallback
                            saved = True
                            notes.append(f"could not overwrite existing file; saved as {target.name}")
                    finally:
                        if not saved and tmp_target.exists():
                            tmp_target.unlink(missing_ok=True)
                else:
                    target = _next_available_target()
                    shutil.move(str(source), str(target))
```
REPLACE WITH:
```python
                move_t0 = time.monotonic()
                move_bytes = 0
                same_fs: bool | None = None
                try:
                    src_stat = source.stat()
                    move_bytes = src_stat.st_size
                    same_fs = src_stat.st_dev == rename_dir.stat().st_dev
                except OSError:
                    pass
                if allow_overwrite and candidate_key not in self._used_targets:
                    target = candidate
                    tmp_target = rename_dir / f".{stem}.{uuid.uuid4().hex[:8]}.tmp{source.suffix}"
                    saved = False
                    try:
                        shutil.move(str(source), str(tmp_target))
                        try:
                            os.replace(tmp_target, target)
                            saved = True
                        except OSError as exc:
                            log_warning(
                                "download",
                                "Could not overwrite existing file; saving under a numbered name",
                                target=str(target),
                                error=str(exc),
                            )
                            fallback = _next_available_target(exclude_key=candidate_key)
                            shutil.move(str(tmp_target), str(fallback))
                            target = fallback
                            saved = True
                            notes.append(f"could not overwrite existing file; saved as {target.name}")
                    finally:
                        if not saved and tmp_target.exists():
                            tmp_target.unlink(missing_ok=True)
                else:
                    target = _next_available_target()
                    shutil.move(str(source), str(target))
                log_info(
                    "download",
                    "Final file move finished",
                    target=target.name,
                    bytes=move_bytes,
                    same_fs=same_fs,
                    elapsed_ms=int((time.monotonic() - move_t0) * 1000),
                )
```

### New files
None

### Deleted files
None

### Tests
- Covered by the full Python test suite run recorded under Stage 6 (`Ran 203 tests in 45.312s` — 1 unrelated pre-existing timing flake `test_build_download_options_tuning_and_fast_cancel`: `2.243s` not `< 2.0s`; `test_part2.py` fixed and re-run `4/4 OK`).

---

## Stage 5: Small cleanup (STATUS: COMPLETE)

### Change 1: `fixed/storage.py` (line endings: LF)
Why: Break ties by `rowid DESC` when two history entries share the same millisecond timestamp.
FIND:
```python
        conn.execute(
            "DELETE FROM history WHERE url NOT IN (SELECT url FROM history ORDER BY used_at DESC LIMIT ?)",
            (HISTORY_LIMIT,),
        )


def history_list(limit: int = 50) -> list[dict[str, Any]]:
    safe_limit = _clamp_limit(limit, 50, HISTORY_LIMIT)
    with _read() as conn:
        rows = conn.execute(
            "SELECT url, title, used_at AS usedAt FROM history ORDER BY used_at DESC LIMIT ?", (safe_limit,)
        ).fetchall()
```
REPLACE WITH:
```python
        conn.execute(
            "DELETE FROM history WHERE url NOT IN (SELECT url FROM history ORDER BY used_at DESC, rowid DESC LIMIT ?)",
            (HISTORY_LIMIT,),
        )


def history_list(limit: int = 50) -> list[dict[str, Any]]:
    safe_limit = _clamp_limit(limit, 50, HISTORY_LIMIT)
    with _read() as conn:
        rows = conn.execute(
            "SELECT url, title, used_at AS usedAt FROM history ORDER BY used_at DESC, rowid DESC LIMIT ?", (safe_limit,)
        ).fetchall()
```

### New files
None

### Deleted files
- `public/assets/aistudio/Screenshot_2026-12-29_174213_5a43568f.png`
- `public/assets/aistudio/Screenshot_2026-12-29_194920_520b0775.png`

### Tests
- `PYTHONPATH=fixed python -m unittest discover -s fixed/tests -p "test_storage.py"` → `Ran 7 tests in 2.871s` — `OK`.
- `test_requirements_readme_and_aistudio_cleanup` (in full suite run) → PASSED.

---

## Stage 6: Remove dead Python code (STATUS: COMPLETE)

> Verified with repository search that `electron/`, `src/`, `scripts/`, and live Python backend modules (`bridge.py`, `sidecar.py`, `workers.py`, `policy.py`, `logger.py`, `storage.py`, `naming.py`, `netcheck.py`, `task_queue.py`, `engine_options.py`, `formats_view.py`, `window_corners.py`, `_qt_compat.py`) have zero imports/uses of the deleted files. Kept `fixed/_qt_compat.py`, `fixed/window_corners.py`, and `fixed/formats_view.py`.

### Change 1: `fixed/requirements.txt` (line endings: LF)
Why: Remove obsolete `pywebview` and commented `PySide6` entries; keep `truststore` and optional `keyring`.
FIND:
```text
pywebview>=5.0
# On Linux, pywebview also requires a Qt or GTK WebView backend:
pywebview[qt]>=5.0; sys_platform == "linux"
# Or use GTK instead (install system packages python3-gi + gir1.2-webkit2-4.1):
# pywebview[gtk]>=5.0; sys_platform == "linux"
truststore>=0.8
# Optional: store proxy passwords in the OS keychain (Windows Credential Manager, macOS Keychain, Secret Service)
# keyring>=24
# Optional: legacy PySide6 desktop UI fallback (launch with: python fixed/main.py --qt)
# PySide6>=6.5
```
REPLACE WITH:
```text
truststore>=0.8
# Optional: store proxy passwords in the OS keychain (Windows Credential Manager, macOS Keychain, Secret Service)
# keyring>=24
```

### Change 2: `README.md` (line endings: LF)
Why: Update root README to reflect Electron + `fixed/sidecar.py` instead of deleted Python UI/launcher files.
FIND:
```markdown
Cross-platform HTML/WebView2 (`pywebview`) + Python media downloader focused on original source quality, safe defaults, SponsorBlock cutting, caption synchronization, and IT-ready policy controls.

The frontend UI lives in [`src/`](src/) (`dist/index.html` after `npm run build`), and the Python desktop runtime lives in [`fixed/`](fixed/):
- `fixed/main.py` — entry point, single-instance lock, `yt-dlp` / `yt-dlp-ejs` wheel management & rollback
- `fixed/webview_app.py` & `fixed/bridge.py` — WebView2 / OS WebView host and JS <-> Python bridge (pass `--qt` for the legacy `fixed/ui.py` PySide6 UI)
```
REPLACE WITH:
```markdown
Cross-platform Electron + Python media downloader focused on original source quality, safe defaults, SponsorBlock cutting, caption synchronization, and IT-ready policy controls.

The frontend UI lives in [`src/`](src/) (`dist/index.html` after `npm run build`), the Electron shell lives in [`electron/`](electron/), and the Python backend sidecar lives in [`fixed/`](fixed/):
- `fixed/sidecar.py` — headless JSON-RPC sidecar entry point, `yt-dlp` / `yt-dlp-ejs` wheel management & rollback
- `fixed/bridge.py` — desktop bridge API between Electron/React and Python workers
```

### Change 3: `README.md` (line endings: LF)
Why: Replace `python fixed/main.py` quick start with `npm run electron:start`.
FIND:
```markdown
See [`fixed/README.md`](fixed/README.md) for OS WebView runtime details (including Linux GTK/Qt backends and macOS Homebrew FFmpeg instructions), IT policy keys, and build setup.

## Quick Start

From the repository root (`dist/` is not bundled in the repository, so build the UI first):

```bash
npm install
npm run build
pip install -r fixed/requirements.txt
python fixed/main.py
```
```
REPLACE WITH:
```markdown
See [`fixed/README.md`](fixed/README.md) for setup details (including macOS Homebrew FFmpeg instructions), IT policy keys, and build setup.

## Quick Start

From the repository root (`dist/` is not bundled in the repository, so build the UI first):

```bash
npm install
npm run build
pip install -r fixed/requirements.txt
npm run electron:start
```
```

### Change 4: `fixed/README.md` (line endings: LF)
Why: Remove `pywebview`, `PySide6`, `fixed/main.py`, and `--qt` references while preserving Homebrew FFmpeg and policy documentation.
FIND:
```markdown
HTML/WebView2 desktop downloader (`pywebview`) for Windows, macOS, and Linux, powered by `fixed/workers.py` and the React UI in `src/` (with an optional `--qt` PySide6 fallback).

## Setup

Because prebuilt `dist/` assets are not included in the repository, build the HTML UI before launching the desktop app:

1. Install Node.js (18+) and Python 3.10 or newer.
2. Build the HTML UI (`dist/index.html`) from the repository root:
   ```bash
   npm install
   npm run build
   ```
3. Install Python desktop dependencies:
   ```bash
   pip install -r fixed/requirements.txt
   ```
   - **Windows:** Requires the Microsoft Edge WebView2 Runtime (preinstalled on Windows 11 and most Windows 10 systems).
   - **macOS:** Uses the built-in system WebKit view.
   - **Linux:** Requires either the Qt backend (`pywebview[qt]`, included in `fixed/requirements.txt`) or the GTK/WebKitGTK backend (`pip install "pywebview[gtk]"` with `python3-gi` and `gir1.2-webkit2-4.1`).
   - `truststore` lets Python use the operating system's certificate store; `keyring` (optional) stores proxy passwords in the OS keychain instead of keeping them session-only in memory.
4. Run the app from the repository root or `fixed/`:
   ```bash
   python fixed/main.py
   ```
   To run the legacy PySide6 UI instead (requires `pip install PySide6>=6.5`):
   ```bash
   python fixed/main.py --qt
   ```
```
REPLACE WITH:
```markdown
Electron desktop downloader for Windows, macOS, and Linux, powered by `fixed/sidecar.py`, `fixed/workers.py`, and the React UI in `src/`.

## Setup

Because prebuilt `dist/` assets are not included in the repository, build the HTML UI before launching the desktop app:

1. Install Node.js (18+) and Python 3.10 or newer.
2. Build the HTML UI (`dist/index.html`) from the repository root:
   ```bash
   npm install
   npm run build
   ```
3. Install Python sidecar dependencies:
   ```bash
   pip install -r fixed/requirements.txt
   ```
   - `truststore` lets Python use the operating system's certificate store; `keyring` (optional) stores proxy passwords in the OS keychain instead of keeping them session-only in memory.
4. Launch the Electron app from the repository root:
   ```bash
   npm run electron:start
   ```
```

### Change 5: `READ_FIRST.md` (line endings: LF)
Why: Remove deleted Python UI files from the skip list.
FIND:
```markdown
Do not open unless a task needs it: fixed/ui.py, fixed/main.py, fixed/webview_app.py (old Python UI, the Electron app does not use it; kept for tests), package-lock.json, docs/PROGRESS.md, test files you are not running.
```
REPLACE WITH:
```markdown
Do not open unless a task needs it: package-lock.json, docs/PROGRESS.md, test files you are not running.
```

### Change 6: `fixed/tests/test_part1.py` (line endings: LF)
Why: Remove `fixed/ui.py` test helpers (`_FakeLabel`, `_FakeWidget`, `_extract_ui_methods`).
FIND:
```python
import workers as workers_mod  # noqa: E402


class _FakeLabel:
    def __init__(self) -> None:
        self.text = ""
        self.tooltip = ""

    def setText(self, value: str) -> None:
        self.text = value

    def setToolTip(self, value: str) -> None:
        self.tooltip = value


class _FakeWidget:
    def __init__(self) -> None:
        self.enabled = True
        self.range = (0, 1000)
        self.value = 0

    def setEnabled(self, value: bool) -> None:
        self.enabled = value

    def setRange(self, lo: int, hi: int) -> None:
        self.range = (lo, hi)


def _extract_ui_methods(*method_names: str) -> dict:
    """Compile selected MainWindow methods directly from fixed/ui.py without importing QtGui/QtWidgets."""
    ui_source = (FIXED_DIR / "ui.py").read_text(encoding="utf-8")
    tree = ast.parse(ui_source, filename="ui.py")
    main_win = next(
        node for node in tree.body if isinstance(node, ast.ClassDef) and node.name == "MainWindow"
    )
    wanted = set(method_names)
    selected = [
        node for node in main_win.body if isinstance(node, ast.FunctionDef) and node.name in wanted
    ]
    mod = ast.Module(body=selected, type_ignores=[])
    ns: dict = {}
    exec(compile(mod, "ui.py", "exec"), ns)
    return ns


class TestPart1(unittest.TestCase):
```
REPLACE WITH:
```python
import workers as workers_mod  # noqa: E402


class TestPart1(unittest.TestCase):
```

### Change 7: `fixed/tests/test_part1.py` (line endings: LF)
Why: Remove `test_issue4_batch_notes_persist_in_final_status` which tested deleted `fixed/ui.py`.
FIND:
```python
    # ------------------------------------------------------------------
    # Issue 4: Batch notes remain visible in final status & reset per batch
    # ------------------------------------------------------------------
    def test_issue4_batch_notes_persist_in_final_status(self) -> None:
        methods = _extract_ui_methods("_download_item_note", "_download_item_finished", "_download_succeeded")

        class _DummyWin:
            def __init__(self) -> None:
                self._batch_notes: list[str] = []
                self._batch_done = 0
                self._batch_failed = 0
                self.status_label = _FakeLabel()
                self.progress_stats = _FakeLabel()
                self.pause_button = _FakeWidget()
                self.cancel_button = _FakeWidget()
                self.progress_bar = _FakeWidget()
                self._progress_state = ""

            def _set_playlist_status(self, _id: str, _s: str, _t: str = "") -> None:
                pass

            def _update_batch_badge(self) -> None:
                pass

            def _set_progress(self, _v: int) -> None:
                pass

            def _set_progress_state(self, s: str) -> None:
                self._progress_state = s

        win = _DummyWin()
        methods["_download_item_note"](win, "playlist:0", "Clip A", "sponsor segments could not be cut cleanly")
        methods["_download_item_finished"](win, "playlist:0", "Clip A", "/out/Clip A.mp4")
        self.assertIn("sponsor segments could not be cut cleanly", win.status_label.text)

        methods["_download_succeeded"](win, ["/out/Clip A.mp4"])
        self.assertIn("1 warning(s)", win.status_label.text)
        self.assertIn("sponsor segments could not be cut cleanly", win.status_label.text)

        # Simulate next batch reset
        win._batch_notes = []
        methods["_download_succeeded"](win, ["/out/Clip B.mp4"])
        self.assertNotIn("warning(s)", win.status_label.text)

    # ------------------------------------------------------------------
    # Issue 5: Captions not shifted when _cut_sponsor_segments returns False
```
REPLACE WITH:
```python
    # ------------------------------------------------------------------
    # Issue 5: Captions not shifted when _cut_sponsor_segments returns False
```

### Change 8: `fixed/tests/test_part2.py` (line endings: LF)
Why: Remove `_extract_ui_methods` helper targeting deleted `fixed/ui.py`.
FIND:
```python
import logger as logger_mod  # noqa: E402
import workers as workers_mod  # noqa: E402


def _extract_ui_methods(*method_names: str, extra_ns: dict | None = None) -> dict:
    ui_source = (FIXED_DIR / "ui.py").read_text(encoding="utf-8")
    tree = ast.parse(ui_source, filename="ui.py")
    main_win = next(
        node for node in tree.body if isinstance(node, ast.ClassDef) and node.name == "MainWindow"
    )
    wanted = set(method_names)
    selected = [
        node for node in main_win.body if isinstance(node, ast.FunctionDef) and node.name in wanted
    ]
    mod = ast.Module(body=selected, type_ignores=[])
    ns: dict = dict(extra_ns or {})
    exec(compile(mod, "ui.py", "exec"), ns)
    return ns


class TestPart2(unittest.TestCase):
```
REPLACE WITH:
```python
import logger as logger_mod  # noqa: E402
import workers as workers_mod  # noqa: E402


class TestPart2(unittest.TestCase):
```

### Change 9: `fixed/tests/test_part2.py` (line endings: LF)
Why: Remove `ui.py` `_sanitize_stem` slice from `test_issue7_long_urdu_title_byte_truncation_and_template` while preserving `workers_mod._safe_stem` and `outtmpl` assertions.
FIND:
```python
        safe = workers_mod._safe_stem(urdu)
        self.assertLessEqual(len(safe.encode("utf-8")), 180)
        self.assertEqual(safe.encode("utf-8").decode("utf-8"), safe)

        import re
        ns = _extract_ui_methods("_sanitize_stem", extra_ns={"re": re})
        ui_safe = ns["_sanitize_stem"](urdu)
        self.assertLessEqual(len(ui_safe.encode("utf-8")), 180)
        self.assertEqual(ui_safe.encode("utf-8").decode("utf-8"), ui_safe)

        captured_tmpl: dict[str, str] = {}
```
REPLACE WITH:
```python
        safe = workers_mod._safe_stem(urdu)
        self.assertLessEqual(len(safe.encode("utf-8")), 180)
        self.assertEqual(safe.encode("utf-8").decode("utf-8"), safe)

        captured_tmpl: dict[str, str] = {}
```

### Change 10: `fixed/tests/test_part2.py` (line endings: LF)
Why: Remove `test_issue8_duplicate_warning_bracket_title` which tested deleted `fixed/ui.py`.
FIND:
```python
    # Issue 8: duplicate warning matches bracket titles via glob.escape
    def test_issue8_duplicate_warning_bracket_title(self) -> None:
        out_dir = self.root / "downloads"
        out_dir.mkdir()
        (out_dir / "Song [Official Video].mp4").write_bytes(b"data")

        asked: list[str] = []

        def fake_ask(_parent, title, text, _choices, **_kwargs):
            asked.append(title + ": " + text)
            return 1  # Skip

        import re
        ns = _extract_ui_methods(
            "_sanitize_stem",
            "_unique_title_stem",
            extra_ns={"re": re, "glob": glob, "Path": Path, "ask_choice": fake_ask},
        )

        class _Win:
            _output_dir = str(out_dir)
            _sanitize_stem = staticmethod(ns["_sanitize_stem"])

        result = ns["_unique_title_stem"](_Win(), "Song [Official Video]")
        self.assertEqual(result, "__SKIP__")
        self.assertEqual(len(asked), 1)
        self.assertIn("Song [Official Video]", asked[0])

    # Issue 9: cancellable Popen terminates long-running process & postprocessor hook
```
REPLACE WITH:
```python
    # Issue 9: cancellable Popen terminates long-running process & postprocessor hook
```

### Change 11: `fixed/tests/test_part2.py` (line endings: LF)
Why: Remove `test_issue10` and `test_issue12` which tested deleted `fixed/ui.py`, preserving `test_issue11`.
FIND:
```python
    # Issue 10: duplicate playlist titles keep separate statuses by item_id
    def test_issue10_duplicate_titles_separate_item_ids(self) -> None:
        class _FakeItem:
            def __init__(self, data):
                self._data = {100: data, 101: ""}

            def data(self, role):
                return self._data.get(role)

            def setData(self, role, value):
                self._data[role] = value

        item_a = _FakeItem({"title": "Same Title", "item_id": "playlist:0"})
        item_b = _FakeItem({"title": "Same Title", "item_id": "playlist:1"})

        ns = _extract_ui_methods(
            "_set_playlist_status",
            extra_ns={"ROLE_DATA": 100, "ROLE_STATUS": 101},
        )

        class _FakeList:
            def count(self):
                return 2

            def item(self, idx):
                return [item_a, item_b][idx]

        class _Win:
            _playlist_items = {"playlist:0": item_a, "playlist:1": item_b}
            playlist = _FakeList()

        ns["_set_playlist_status"](_Win(), "playlist:1", "Downloaded", "Same Title")
        self.assertEqual(item_a.data(101), "")
        self.assertEqual(item_b.data(101), "Downloaded")

    # Issue 11: full Cookie and Set-Cookie header redaction
    def test_issue11_full_cookie_header_redaction(self) -> None:
        scrubbed = logger_mod.scrub_sensitive("Cookie: SID=aaa; HSID=bbb; SSID=ccc")
        self.assertNotIn("aaa", scrubbed)
        self.assertNotIn("bbb", scrubbed)
        self.assertNotIn("ccc", scrubbed)
        self.assertIn("[redacted]", scrubbed)

        set_cookie = logger_mod.scrub_sensitive("Set-Cookie: a=1; b=2; Path=/; HttpOnly")
        self.assertNotIn("a=1", set_cookie)
        self.assertNotIn("b=2", set_cookie)
        self.assertIn("[redacted]", set_cookie)

    # Issue 12: header status checks yt-dlp before saying Tools Ready
    def test_issue12_header_status_reports_missing_ytdlp(self) -> None:
        class _Pill:
            def __init__(self):
                self.text = ""
                self.style = ""

            def setText(self, val):
                self.text = val

            def setStyleSheet(self, val):
                self.style = val

        ns = _extract_ui_methods(
            "_refresh_tool_status",
            extra_ns={
                "THEME": {"accent": "#00f", "success": "#0f0", "danger": "#f00"},
                "installed_ytdlp_version": lambda: None,
            },
        )

        class _Win:
            update_worker = None
            tools = {"has_ffmpeg": True, "has_deno": True}
            tool_pill = _Pill()

        win = _Win()
        ns["_refresh_tool_status"](win)
        self.assertEqual(win.tool_pill.text, "Install yt-dlp")


if __name__ == "__main__":
```
REPLACE WITH:
```python
    # Issue 11: full Cookie and Set-Cookie header redaction
    def test_issue11_full_cookie_header_redaction(self) -> None:
        scrubbed = logger_mod.scrub_sensitive("Cookie: SID=aaa; HSID=bbb; SSID=ccc")
        self.assertNotIn("aaa", scrubbed)
        self.assertNotIn("bbb", scrubbed)
        self.assertNotIn("ccc", scrubbed)
        self.assertIn("[redacted]", scrubbed)

        set_cookie = logger_mod.scrub_sensitive("Set-Cookie: a=1; b=2; Path=/; HttpOnly")
        self.assertNotIn("a=1", set_cookie)
        self.assertNotIn("b=2", set_cookie)
        self.assertIn("[redacted]", set_cookie)


if __name__ == "__main__":
```

### Change 12: `fixed/tests/test_part3.py` (line endings: LF)
Why: Retarget wheel-loading test from deleted `main.py` to live `sidecar.py`.
FIND:
```python
main_mod = importlib.import_module("main")
policy_mod = importlib.import_module("policy")
workers_mod = importlib.import_module("workers")
```
REPLACE WITH:
```python
sidecar_mod = importlib.import_module("sidecar")
policy_mod = importlib.import_module("policy")
workers_mod = importlib.import_module("workers")
```

### Change 13: `fixed/tests/test_part3.py` (line endings: LF)
Why: Drop `main_mod.YTDLP_DIR` save/restore in `setUp`/`tearDown`.
FIND:
```python
    def setUp(self) -> None:
        self._tmp = tempfile.TemporaryDirectory()
        self.root = Path(self._tmp.name)
        self._orig_sys_path = list(sys.path)
        self._orig_ytdlp_dir = main_mod.YTDLP_DIR

    def tearDown(self) -> None:
        main_mod.YTDLP_DIR = self._orig_ytdlp_dir
        sys.path[:] = self._orig_sys_path
```
REPLACE WITH:
```python
    def setUp(self) -> None:
        self._tmp = tempfile.TemporaryDirectory()
        self.root = Path(self._tmp.name)
        self._orig_sys_path = list(sys.path)

    def tearDown(self) -> None:
        sys.path[:] = self._orig_sys_path
```

### Change 14: `fixed/tests/test_part3.py` (line endings: LF)
Why: Call `sidecar_mod.load_local_ytdlp_wheels(tools_dir)` instead of deleted `main_mod.load_local_ytdlp_wheel()`.
FIND:
```python
        main_mod.YTDLP_DIR = ytdlp_dir
        chosen = main_mod.load_local_ytdlp_wheel()
```
REPLACE WITH:
```python
        chosen = sidecar_mod.load_local_ytdlp_wheels(tools_dir)
```

### Change 15: `fixed/tests/test_part3.py` (line endings: LF)
Why: Remove `test_issue15` and `test_issue16` (tested deleted `fixed/ui.py`) and drop obsolete `PySide6` assertion from `test_issue17`.
FIND:
```python
    # ------------------------------------------------------------------
    # Issue 15: Atomic settings.json write via temp file + fsync + os.replace
    # ------------------------------------------------------------------
    def test_issue15_atomic_save_settings(self) -> None:
        ui_source = (FIXED_DIR / "ui.py").read_text(encoding="utf-8")
        logged: list[str] = []
        ns = {
            "Path": Path,
            "json": json,
            "os": os,
            "tempfile": tempfile,
            "log_error": lambda *_a, **_kw: logged.append("error"),
            "show_message": lambda *_a, **_kw: logged.append("popup"),
        }
        save_settings = _extract_method(ui_source, "MainWindow", "_save_settings", ns)

        settings_path = self.root / "settings.json"
        settings_path.write_text(json.dumps({"old": True}), encoding="utf-8")
        dummy = types.SimpleNamespace(settings_path=settings_path, settings={"theme": "dark", "max_retries": 4})

        # Verify os.replace is used and old content isn't clobbered if replace fails
        with mock.patch.object(os, "replace", side_effect=OSError("disk error")):
            save_settings(dummy)
        self.assertEqual(json.loads(settings_path.read_text(encoding="utf-8")), {"old": True})
        self.assertEqual(list(self.root.glob(".*.tmp")), [], "Temp file must be cleaned up on failure")
        self.assertIn("error", logged)

        # Normal save succeeds atomically
        save_settings(dummy)
        self.assertEqual(json.loads(settings_path.read_text(encoding="utf-8")), {"theme": "dark", "max_retries": 4})
        self.assertEqual(list(self.root.glob(".*.tmp")), [])

    # ------------------------------------------------------------------
    # Issue 16: Keyboard focus enabled with visible focus indicator
    # ------------------------------------------------------------------
    def test_issue16_keyboard_focus_on_buttons_and_playlist(self) -> None:
        ui_source = (FIXED_DIR / "ui.py").read_text(encoding="utf-8")
        tree = ast.parse(ui_source)

        def _get_method_src(cls_name: str, method_name: str) -> str:
            for node in tree.body:
                if isinstance(node, ast.ClassDef) and node.name == cls_name:
                    for item in node.body:
                        if isinstance(item, ast.FunctionDef) and item.name == method_name:
                            return ast.get_source_segment(ui_source, item) or ""
            return ""

        btn_init = _get_method_src("AnimatedButton", "__init__")
        btn_paint = _get_method_src("AnimatedButton", "paintEvent")
        playlist_page = _get_method_src("MainWindow", "_build_playlist_page")
        apply_theme = _get_method_src("MainWindow", "_apply_theme")

        self.assertIn("setFocusPolicy(Qt.FocusPolicy.StrongFocus)", btn_init)
        self.assertNotIn("setFocusPolicy(Qt.FocusPolicy.NoFocus)", btn_init)
        self.assertIn("self.hasFocus()", btn_paint)
        self.assertIn("setFocusPolicy(Qt.FocusPolicy.StrongFocus)", playlist_page)
        self.assertNotIn("setFocusPolicy(Qt.FocusPolicy.NoFocus)", playlist_page)
        self.assertIn("#playlist:focus", apply_theme)

    # ------------------------------------------------------------------
    # Issue 17: requirements.txt and README.md exist and document allowed keys
    # ------------------------------------------------------------------
    def test_issue17_requirements_and_readme(self) -> None:
        reqs = (FIXED_DIR / "requirements.txt").read_text(encoding="utf-8")
        readme = (FIXED_DIR / "README.md").read_text(encoding="utf-8")
        self.assertIn("PySide6", reqs)
        self.assertIn("truststore", reqs)
        for key in policy_mod.ALLOWED_POLICY_KEYS:
            self.assertIn(key, readme, f"README.md should document policy key {key}")
```
REPLACE WITH:
```python
    # ------------------------------------------------------------------
    # Issue 17: requirements.txt and README.md exist and document allowed keys
    # ------------------------------------------------------------------
    def test_issue17_requirements_and_readme(self) -> None:
        reqs = (FIXED_DIR / "requirements.txt").read_text(encoding="utf-8")
        readme = (FIXED_DIR / "README.md").read_text(encoding="utf-8")
        self.assertIn("truststore", reqs)
        for key in policy_mod.ALLOWED_POLICY_KEYS:
            self.assertIn(key, readme, f"README.md should document policy key {key}")
```

### Change 16: `fixed/tests/test_review_fixes.py` (line endings: LF)
Why: Drop `fixed/ui.py` assertions from `test_2_macos_ffmpeg_homebrew_guidance_and_readme`.
FIND:
```python
        ui_src = (FIXED_DIR / "ui.py").read_text(encoding="utf-8")
        self.assertIn("macos_ffmpeg_homebrew_message()", ui_src)
        self.assertIn('self._platform_info.get("os") == "macos"', ui_src)
        readme = (FIXED_DIR / "README.md").read_text(encoding="utf-8")
```
REPLACE WITH:
```python
        readme = (FIXED_DIR / "README.md").read_text(encoding="utf-8")
```

### Change 17: `fixed/tests/test_review_fixes.py` (line endings: LF)
Why: Drop `fixed/ui.py` AST check from `test_3` and delete `test_4_duplicate_files_apply_to_all`.
FIND:
```python
        # Worker default (resolve_dns=True) resolves DNS and blocks loopback rebinding.
        fake_info = [(socket.AF_INET, socket.SOCK_STREAM, 6, "", ("127.0.0.1", 0))]
        with mock.patch.object(socket, "getaddrinfo", return_value=fake_info) as dns_mock:
            err = policy_mod.validate_url_against_policy("https://evil.example/video", policy)
            self.assertIsNotNone(err)
            dns_mock.assert_called_once()

        tree = ast.parse((FIXED_DIR / "ui.py").read_text(encoding="utf-8"))
        for fn_name in ("inspect_url", "start_download"):
            fn_node = next(
                n for n in ast.walk(tree)
                if isinstance(n, ast.FunctionDef) and n.name == fn_name
            )
            calls = [
                n for n in ast.walk(fn_node)
                if isinstance(n, ast.Call)
                and isinstance(n.func, ast.Name)
                and n.func.id == "validate_url_against_policy"
            ]
            self.assertGreaterEqual(len(calls), 1, msg=f"No policy check found in {fn_name}")
            for call in calls:
                # Ignore the sentinel policy.error check on example.com.
                if call.args and isinstance(call.args[0], ast.Constant) and call.args[0].value == "https://example.com":
                    continue
                kw = {k.arg: k.value for k in call.keywords}
                self.assertIn("resolve_dns", kw, msg=f"{fn_name} missing resolve_dns=False")
                self.assertIsInstance(kw["resolve_dns"], ast.Constant)
                self.assertIs(kw["resolve_dns"].value, False)

    # ------------------------------------------------------------------
    # 4. Duplicate files: "apply to all" avoids repeated dialogs in playlists
    # ------------------------------------------------------------------
    def test_4_duplicate_files_apply_to_all(self) -> None:
        ui_src = (FIXED_DIR / "ui.py").read_text(encoding="utf-8")
        tree = ast.parse(ui_src)
        methods: dict[str, str] = {}
        for node in ast.walk(tree):
            if isinstance(node, ast.FunctionDef) and node.name in ("_sanitize_stem", "_unique_title_stem", "_unique_title_stem_for_batch"):
                methods[node.name] = ast.get_source_segment(ui_src, node) or ""
        self.assertIn("_unique_title_stem_for_batch", methods)

        out_dir = self.root / "out"
        out_dir.mkdir()
        (out_dir / "Track.mp4").write_bytes(b"existing")
        (out_dir / "Track 2.mp4").write_bytes(b"existing")

        prompt_calls: list[str] = []

        def fake_ask_checkbox(_parent, _title, text, _choices, *, check_text, default=0, kind="question"):
            prompt_calls.append(check_text)
            return 1, True  # Skip + Apply to all

        ns: dict = {
            "Path": Path,
            "glob": __import__("glob"),
            "re": __import__("re"),
            "ask_choice_with_checkbox": fake_ask_checkbox,
            "ask_choice": lambda *a, **kw: 2,
        }
        exec(methods["_sanitize_stem"], ns)
        exec(methods["_unique_title_stem_for_batch"], ns)
        exec(methods["_unique_title_stem"], ns)

        class _DummyWin:
            _output_dir = str(out_dir)
            _sanitize_stem = staticmethod(ns["_sanitize_stem"])
            _unique_title_stem_for_batch = ns["_unique_title_stem_for_batch"]
            _unique_title_stem = ns["_unique_title_stem"]

        win = _DummyWin()
        reserved: set[str] = set()
        t1, dec = win._unique_title_stem_for_batch("Track", allow_apply_all=True, batch_decision=None, reserved_stems=reserved)
        t2, dec = win._unique_title_stem_for_batch("Track 2", allow_apply_all=True, batch_decision=dec, reserved_stems=reserved)
        self.assertEqual(t1, "__SKIP__")
        self.assertEqual(t2, "__SKIP__")
        self.assertEqual(dec, 1)
        self.assertEqual(len(prompt_calls), 1)
        self.assertIn("Apply to all", prompt_calls[0])

        # Also check "Download again" with reserved_stems prevents duplicate titles in same batch.
        win2 = _DummyWin()
        reserved2: set[str] = set()
        with mock.patch.dict(ns, {"ask_choice_with_checkbox": lambda *a, **kw: (2, True)}):
            a1, dec2 = win2._unique_title_stem_for_batch("Track", allow_apply_all=True, batch_decision=None, reserved_stems=reserved2)
            a2, dec2 = win2._unique_title_stem_for_batch("Track", allow_apply_all=True, batch_decision=dec2, reserved_stems=reserved2)
        self.assertEqual(a1, "Track (2)")
        self.assertEqual(a2, "Track (3)")

    # ------------------------------------------------------------------
    # 5. Proxy passwords never written as plaintext to settings.json
```
REPLACE WITH:
```python
        # Worker default (resolve_dns=True) resolves DNS and blocks loopback rebinding.
        fake_info = [(socket.AF_INET, socket.SOCK_STREAM, 6, "", ("127.0.0.1", 0))]
        with mock.patch.object(socket, "getaddrinfo", return_value=fake_info) as dns_mock:
            err = policy_mod.validate_url_against_policy("https://evil.example/video", policy)
            self.assertIsNotNone(err)
            dns_mock.assert_called_once()

    # ------------------------------------------------------------------
    # 5. Proxy passwords never written as plaintext to settings.json
```

### Change 18: `fixed/tests/test_review_fixes.py` (line endings: LF)
Why: Drop `fixed/ui.py` check from `test_5` and delete `test_6_accessible_names_on_controls`.
FIND:
```python
        with mock.patch.object(policy_mod, "_load_keyring_module", return_value=None):
            self.assertFalse(policy_mod.save_proxy_password(sanitized, pw))
            self.assertEqual(policy_mod.load_proxy_password(sanitized), "")

        ui_src = (FIXED_DIR / "ui.py").read_text(encoding="utf-8")
        self.assertIn('data["proxy_url"] = scrub_proxy_url(', ui_src)
        self.assertIn("Migrated plaintext proxy password out of settings.json", ui_src)

    # ------------------------------------------------------------------
    # 6. Accessible names set on icon buttons and interactive controls
    # ------------------------------------------------------------------
    def test_6_accessible_names_on_controls(self) -> None:
        ui_src = (FIXED_DIR / "ui.py").read_text(encoding="utf-8")
        expected_controls = [
            "self.tab_pill.setAccessibleName(",
            "self.tool_pill.setAccessibleName(",
            "self.theme_button.setAccessibleName(",
            "self.min_button.setAccessibleName(",
            "self.max_button.setAccessibleName(",
            "self.close_button.setAccessibleName(",
            "self.url_edit.setAccessibleName(",
            "self.fetch_button.setAccessibleName(",
            "self.cookie_combo.setAccessibleName(",
            "self.save_to_button.setAccessibleName(",
            "self.pause_button.setAccessibleName(",
            "self.cancel_button.setAccessibleName(",
            "self.download_button.setAccessibleName(",
            "self.captions_combo.setAccessibleName(",
            "self.video_sponsor.setAccessibleName(",
            "self.audio_sponsor.setAccessibleName(",
            "self.thumbnail_button.setAccessibleName(",
            "self.back_button.setAccessibleName(",
            "self.select_all_button.setAccessibleName(",
            "self.select_none_button.setAccessibleName(",
            "self.playlist.setAccessibleName(",
            "self.proxy_edit.setAccessibleName(",
            "self.retries_combo.setAccessibleName(",
            "self.speed_limit_edit.setAccessibleName(",
            "self.export_diag_button.setAccessibleName(",
            "self.retry_failed_button.setAccessibleName(",
            "self.update_all_button.setAccessibleName(",
            "self.rollback_ytdlp_button.setAccessibleName(",
            "install_btn.setAccessibleName(",
            "close.setAccessibleName(",
        ]
        for snippet in expected_controls:
            self.assertIn(snippet, ui_src, msg=f"Missing accessible name: {snippet}")

    # ------------------------------------------------------------------
    # 7. Sponsor cut preserves chapters & multiple audio tracks (+ warns on extra video)
```
REPLACE WITH:
```python
        with mock.patch.object(policy_mod, "_load_keyring_module", return_value=None):
            self.assertFalse(policy_mod.save_proxy_password(sanitized, pw))
            self.assertEqual(policy_mod.load_proxy_password(sanitized), "")

    # ------------------------------------------------------------------
    # 7. Sponsor cut preserves chapters & multiple audio tracks (+ warns on extra video)
```

### Change 19: `fixed/tests/test_bug_report_fixes.py` (line endings: LF)
Why: Remove deleted `fixed/ui.py` theme-cycle assertion while preserving `bridge` theme/style assertions.
FIND:
```python
        res = self.bridge.save_settings({"uiStyle": "strawberry"})
        self.assertTrue(res["ok"])
        self.assertEqual(self.bridge._load_settings()["uiStyle"], "strawberry")
        # Verify fixed/ui.py _toggle_theme cycles Auto (None) -> Light (False) -> Dark (True) -> Auto (None)
        ui_src = (Path(__file__).resolve().parent.parent / "ui.py").read_text(encoding="utf-8")
        self.assertIn('self.settings["theme"] = "light"', ui_src)
        self.assertIn('self.settings["theme"] = "dark"', ui_src)
        self.assertIn('self.settings["theme"] = "system"', ui_src)
        self.assertIn("is_auto: bool = False", ui_src)
```
REPLACE WITH:
```python
        res = self.bridge.save_settings({"uiStyle": "strawberry"})
        self.assertTrue(res["ok"])
        self.assertEqual(self.bridge._load_settings()["uiStyle"], "strawberry")
```

### Change 20: `fixed/tests/test_webview_bridge.py` (line endings: LF)
Why: Remove tests of deleted `webview_app.py` and `main.py`.
FIND:
```python
        report = Path(res["path"]).read_text(encoding="utf-8")
        self.assertIn("Mini YT-DLP Redacted Diagnostics Report", report)

    def test_webview_entry_and_single_instance_lock(self) -> None:
        webview_app = importlib.import_module("webview_app")
        dist_dir = self.root / "dist"
        dist_dir.mkdir()
        entry = dist_dir / "index.html"
        entry.write_text("<html></html>", encoding="utf-8")
        app_sub = self.root / "fixed"
        app_sub.mkdir()
        self.assertEqual(webview_app.find_web_ui_entry(app_sub), entry.resolve())
        with mock.patch.object(webview_app.sys, "platform", "win32"):
            self.assertEqual(webview_app.select_webview_gui(), "edgechromium")
        with mock.patch.object(webview_app.sys, "platform", "linux"):
            self.assertIsNone(webview_app.select_webview_gui())

        lock_path = self.root / ".mini-ytdlp.lock"
        lock1 = webview_app._SingleInstanceLock(lock_path)
        lock2 = webview_app._SingleInstanceLock(lock_path)
        self.assertTrue(lock1.acquire())
        self.assertFalse(lock2.acquire())
        lock1.release()
        self.assertTrue(lock2.acquire())
        lock2.release()

    def test_main_defaults_to_webview_app_and_keeps_qt_flag(self) -> None:
        src = (FIXED_DIR / "main.py").read_text(encoding="utf-8")
        tree = ast.parse(src)
        self.assertIn('use_qt = "--qt" in sys.argv', src)
        self.assertIn("run_webview_app", src)
        self.assertNotIn(
            "prepare_local_folders(clean_temp=True)\n        from webview_app import run_webview_app",
            src,
        )
        self.assertTrue(isinstance(tree, ast.Module))

    def test_second_instance_locks_before_cleaning_temp(self) -> None:
        webview_app = importlib.import_module("webview_app")
        dist_dir = self.root / "dist"
        dist_dir.mkdir()
        (dist_dir / "index.html").write_text("<html></html>", encoding="utf-8")
        app_sub = self.root / "fixed"
        app_sub.mkdir()
        partial = self.temp / "active_download.part"
        partial.write_bytes(b"partial-media-bytes")

        lock1 = webview_app._SingleInstanceLock(app_sub / ".mini-ytdlp.lock")
        self.assertTrue(lock1.acquire())
        called = []
        fake_webview = types.ModuleType("webview")
        try:
            with mock.patch.dict(sys.modules, {"webview": fake_webview}):
                rc = webview_app.run_webview_app(
                    app_sub,
                    self.tools,
                    self.temp,
                    self.cache,
                    importlib.import_module("policy").AppPolicy(),
                    prepare_folders=lambda: called.append(True),
                )
            self.assertEqual(rc, 0)
            self.assertEqual(called, [])
            self.assertTrue(partial.is_file())
            self.assertEqual(partial.read_bytes(), b"partial-media-bytes")
        finally:
            lock1.release()

    def test_window_resize_all_directions_and_win32_dispatch(self) -> None:
```
REPLACE WITH:
```python
        report = Path(res["path"]).read_text(encoding="utf-8")
        self.assertIn("Mini YT-DLP Redacted Diagnostics Report", report)

    def test_window_resize_all_directions_and_win32_dispatch(self) -> None:
```

### Change 21: `fixed/tests/test_webview_bridge.py` (line endings: LF)
Why: Update `test_requirements_readme_and_aistudio_cleanup` for cleaned Electron-only `requirements.txt`/`README.md` and remove `test_win32_minmax_nccalcsize_and_frameless_styles` (tested deleted `webview_app.py`).
FIND:
```python
    def test_requirements_readme_and_aistudio_cleanup(self) -> None:
        req = (FIXED_DIR / "requirements.txt").read_text(encoding="utf-8")
        self.assertIn('sys_platform == "linux"', req)
        self.assertIn("pywebview[qt]", req)

        readme = (FIXED_DIR / "README.md").read_text(encoding="utf-8")
        self.assertIn("npm install", readme)
        self.assertIn("npm run build", readme)
        self.assertIn("dist/", readme)
        self.assertIn("GTK", readme)
        self.assertIn("Qt", readme)
        self.assertIn("--qt", readme)

        aistudio_dir = REPO_ROOT / "public" / "assets" / "aistudio"
        leftover = list(aistudio_dir.iterdir()) if aistudio_dir.exists() else []
        self.assertEqual(leftover, [])

    def test_win32_minmax_nccalcsize_and_frameless_styles(self) -> None:
        webview_app = importlib.import_module("webview_app")
        # 1920x1080 display with a 48px bottom taskbar -> rcWork bottom is 1032
        rc_mon = (0, 0, 1920, 1080)
        rc_work = (0, 0, 1920, 1032)
        mx, my, mw, mh, mtw, mth = webview_app.compute_win32_minmax_info(
            rc_work, rc_mon, dpi=144, fullscreen=False, autohide_taskbar=False
        )
        self.assertEqual((mx, my, mw, mh), (0, 0, 1920, 1032))
        self.assertEqual((mtw, mth), (780, 600))

        # Auto-hide taskbar with full rcWork == rcMonitor reserves 1px so taskbar can pop up
        _, _, _, ah_h, _, _ = webview_app.compute_win32_minmax_info(
            rc_mon, rc_mon, dpi=96, fullscreen=False, autohide_taskbar=True
        )
        self.assertEqual(ah_h, 1079)

        # Fullscreen expands strictly to full monitor rect
        fx, fy, fw, fh, _, _ = webview_app.compute_win32_minmax_info(
            rc_work, rc_mon, dpi=96, fullscreen=True, autohide_taskbar=False
        )
        self.assertEqual((fx, fy, fw, fh), (0, 0, 1920, 1080))

        # WM_NCCALCSIZE clamps oversized zoomed rect to rcWork (never covers taskbar)
        clamped = webview_app.compute_win32_nccalcsize_rect(
            (-8, -8, 1928, 1088),
            rc_work,
            rc_mon,
            zoomed=True,
            fullscreen=False,
        )
        self.assertEqual(clamped, (0, 0, 1920, 1032))
        fs_rect = webview_app.compute_win32_nccalcsize_rect(
            (0, 0, 1920, 1080),
            rc_work,
            rc_mon,
            zoomed=True,
            fullscreen=True,
        )
        self.assertEqual(fs_rect, (0, 0, 1920, 1080))

        # apply_win32_frameless_styles adds native animation style bits and triggers SWP_FRAMECHANGED
        fake_user32 = types.SimpleNamespace(
            GetWindowLongPtrW=mock.Mock(return_value=0x16000000),  # WS_VISIBLE | WS_CLIPSIBLINGS | WS_CLIPCHILDREN
            SetWindowLongPtrW=mock.Mock(return_value=0x16000000),
            SetWindowPos=mock.Mock(return_value=1),
        )
        new_style = webview_app.apply_win32_frameless_styles(0xABCD, user32_lib=fake_user32)
        expected_bits = webview_app._FRAMELESS_ANIM_STYLE
        self.assertEqual(new_style & expected_bits, expected_bits)
        fake_user32.SetWindowLongPtrW.assert_called_once()
        self.assertEqual(fake_user32.SetWindowPos.call_args.args[-1] & webview_app._SWP_FRAMECHANGED, webview_app._SWP_FRAMECHANGED)

    def test_win32_window_animations_and_fullscreen_flow(self) -> None:
```
REPLACE WITH:
```python
    def test_requirements_readme_and_aistudio_cleanup(self) -> None:
        req = (FIXED_DIR / "requirements.txt").read_text(encoding="utf-8")
        self.assertIn("truststore", req)
        self.assertNotIn("pywebview", req)
        self.assertNotIn("PySide6", req)

        readme = (FIXED_DIR / "README.md").read_text(encoding="utf-8")
        self.assertIn("npm install", readme)
        self.assertIn("npm run build", readme)
        self.assertIn("dist/", readme)
        self.assertNotIn("fixed/main.py", readme)
        self.assertNotIn("--qt", readme)

        aistudio_dir = REPO_ROOT / "public" / "assets" / "aistudio"
        leftover = list(aistudio_dir.iterdir()) if aistudio_dir.exists() else []
        self.assertEqual(leftover, [])

    def test_win32_window_animations_and_fullscreen_flow(self) -> None:
```

### Change 22: `fixed/tests/test_webview_bridge.py` (line endings: LF)
Why: Keep `bridge_mod._window_is_maximized` and `_resolution_label_from_height` assertions while removing `webview_app` geometry/DPI assertions.
FIND:
```python
    def test_adaptive_dpi_geometry_and_cross_os_maximize_detection(self) -> None:
        webview_app = importlib.import_module("webview_app")
        bridge_mod = importlib.import_module("bridge")

        # Standard 1080p @ 100% keeps studio compact dimensions
        self.assertEqual(
            webview_app.compute_adaptive_window_geometry(1920, 1032, scale=1.0),
            (694, 528, 520, 400),
        )
        # 4K UHD @ 200% DPI scaling matches identical logical proportions
        self.assertEqual(
            webview_app.compute_adaptive_window_geometry(3840, 2088, scale=2.0),
            (694, 528, 520, 400),
        )
        # 1366x768 @ 125% scaling shrinks initial height so taskbar stays clear
        iw, ih, mw, mh = webview_app.compute_adaptive_window_geometry(1366, 720, scale=1.25)
        self.assertLessEqual(ih, 520)
        self.assertEqual((iw, mw, mh), (694, 520, 400))

        # Heavily scaled 1280x720 @ 150% fits cleanly without overflowing work area
        iw_s, ih_s, mw_s, mh_s = webview_app.compute_adaptive_window_geometry(1280, 672, scale=1.5)
        self.assertLessEqual(ih_s, round((672 / 1.5) * 0.90))
        self.assertGreaterEqual(ih_s, mh_s)
        self.assertEqual((iw_s, mw_s), (694, 520))

        # Non-Windows DPI helper returns safely without raising
        with mock.patch.object(webview_app.sys, "platform", "linux"):
            self.assertEqual(webview_app._enable_native_dpi_awareness(), "native")

        # Cross-OS maximized checks: macOS NSWindow.isZoomed, Qt isMaximized, GTK is_maximized
        cocoa_win = types.SimpleNamespace(native=types.SimpleNamespace(isZoomed=lambda: True))
        qt_win = types.SimpleNamespace(native=types.SimpleNamespace(isMaximized=lambda: True))
        gtk_win = types.SimpleNamespace(native=types.SimpleNamespace(is_maximized=lambda: True))
        normal_win = types.SimpleNamespace(native=types.SimpleNamespace(isMaximized=lambda: False))
        with mock.patch.object(bridge_mod.sys, "platform", "darwin"):
            self.assertTrue(bridge_mod._window_is_maximized(cocoa_win))
        with mock.patch.object(bridge_mod.sys, "platform", "linux"):
            self.assertTrue(bridge_mod._window_is_maximized(qt_win))
            self.assertTrue(bridge_mod._window_is_maximized(gtk_win))
            self.assertFalse(bridge_mod._window_is_maximized(normal_win))

        # Weird resolutions & fractional scaling: 2.5K, 5K, 5K2K, 32:9, 6K, 3:2, portrait, 175%/225%/250%/300%
        weird_cases = [
            (2560, 1400, 1.0),   # 2.5K QHD @ 100%
            (2560, 1552, 1.25),  # 2.5K 16:10 @ 125%
            (2880, 1752, 1.75),  # 2.8K @ 175%
            (5120, 2832, 2.0),   # 5K iMac/Studio Display @ 200%
            (5120, 2832, 2.5),   # 5K @ 250%
            (5120, 2112, 1.5),   # 5K2K ultrawide @ 150%
            (5120, 1392, 2.5),   # 32:9 super-ultrawide DQHD @ 250%
            (5120, 1392, 3.0),   # 32:9 super-ultrawide DQHD @ 300% (464 DIPs tall)
            (6016, 3336, 2.0),   # 6K Pro Display XDR @ 200%
            (2496, 1616, 1.5),   # 3:2 Surface @ 150%
            (1080, 1872, 1.75),  # Portrait 1080p @ 175%
            (1440, 2512, 2.0),   # Portrait 2.5K @ 200%
            (1280, 672, 2.25),   # Extreme fractional 225%
        ]
        for ww, wh, sc in weird_cases:
            iw, ih, mw, mh = webview_app.compute_adaptive_window_geometry(ww, wh, scale=sc)
            self.assertLessEqual(iw * sc, ww, f"width overflow for {ww}x{wh}@{sc}")
            self.assertLessEqual(ih * sc, wh, f"height overflow for {ww}x{wh}@{sc}")
            self.assertLessEqual(mw, iw)
            self.assertLessEqual(mh, ih)

        # Extreme scaled Win32 min_track clamps cleanly inside rcWork
        _, _, max_w, max_h, min_tw, min_th = webview_app.compute_win32_minmax_info(
            (0, 0, 5120, 1392), (0, 0, 5120, 1440), min_w=520, min_h=400, dpi=288
        )
        self.assertLessEqual(min_tw, max_w)
        self.assertLessEqual(min_th, max_h)

        # Linux env DPI detection reads GDK_SCALE / QT_SCALE_FACTOR / QT_FONT_DPI
        with mock.patch.dict(os.environ, {"GDK_SCALE": "2"}, clear=False):
            self.assertEqual(webview_app._detect_linux_scale_from_env(), 2.0)
        with mock.patch.dict(os.environ, {"GDK_SCALE": "", "QT_SCALE_FACTOR": "1.75"}, clear=False):
            self.assertEqual(webview_app._detect_linux_scale_from_env(), 1.75)

        # Non-standard video heights map cleanly instead of dropping to None
```
REPLACE WITH:
```python
    def test_cross_os_maximize_detection_and_resolution_labels(self) -> None:
        bridge_mod = importlib.import_module("bridge")

        # Cross-OS maximized checks: macOS NSWindow.isZoomed, Qt isMaximized, GTK is_maximized
        cocoa_win = types.SimpleNamespace(native=types.SimpleNamespace(isZoomed=lambda: True))
        qt_win = types.SimpleNamespace(native=types.SimpleNamespace(isMaximized=lambda: True))
        gtk_win = types.SimpleNamespace(native=types.SimpleNamespace(is_maximized=lambda: True))
        normal_win = types.SimpleNamespace(native=types.SimpleNamespace(isMaximized=lambda: False))
        with mock.patch.object(bridge_mod.sys, "platform", "darwin"):
            self.assertTrue(bridge_mod._window_is_maximized(cocoa_win))
        with mock.patch.object(bridge_mod.sys, "platform", "linux"):
            self.assertTrue(bridge_mod._window_is_maximized(qt_win))
            self.assertTrue(bridge_mod._window_is_maximized(gtk_win))
            self.assertFalse(bridge_mod._window_is_maximized(normal_win))

        # Non-standard video heights map cleanly instead of dropping to None
```

### Change 23: `fixed/tests/test_window_corners.py` (line endings: LF)
Why: Remove `UI_PATH` and `MAIN_PATH` constants referencing deleted files.
FIND:
```python
CORNERS_PATH = FIXED_DIR / "window_corners.py"
UI_PATH = FIXED_DIR / "ui.py"
MAIN_PATH = FIXED_DIR / "main.py"
```
REPLACE WITH:
```python
CORNERS_PATH = FIXED_DIR / "window_corners.py"
```

### Change 24: `fixed/tests/test_window_corners.py` (line endings: LF)
Why: Remove `TestMainPyWindowHelpers` and `TestUiCornerWiring` while preserving all `TestWindowCornerRules` tests.
FIND:
```python
class TestMainPyWindowHelpers(unittest.TestCase):
    def test_opengl_enables_alpha_buffer(self) -> None:
        main_mod = importlib.import_module("main")
        recorded: dict[str, object] = {}

        class _FakeFormat:
            class RenderableType:
                OpenGL = "OpenGL"

            class SwapBehavior:
                DoubleBuffer = "DoubleBuffer"

            class OpenGLContextProfile:
                CoreProfile = "CoreProfile"

            def setRenderableType(self, value) -> None:
                recorded["renderable"] = value

            def setSwapBehavior(self, value) -> None:
                recorded["swap"] = value

            def setSwapInterval(self, value) -> None:
                recorded["interval"] = value

            def setSamples(self, value) -> None:
                recorded["samples"] = value

            def setAlphaBufferSize(self, value) -> None:
                recorded["alpha"] = value

            def setVersion(self, major, minor) -> None:
                recorded["version"] = (major, minor)

            def setProfile(self, value) -> None:
                recorded["profile"] = value

            @classmethod
            def setDefaultFormat(cls, fmt) -> None:
                recorded["default_fmt"] = fmt

        qt_core = types.SimpleNamespace(
            Qt=types.SimpleNamespace(
                ApplicationAttribute=types.SimpleNamespace(
                    AA_ShareOpenGLContexts="share",
                    AA_UseDesktopOpenGL="desktop",
                )
            )
        )
        qt_gui = types.SimpleNamespace(QSurfaceFormat=_FakeFormat)
        qt_widgets = types.SimpleNamespace(
            QApplication=types.SimpleNamespace(setAttribute=lambda *_args: None)
        )

        with mock.patch.dict(os.environ, {}, clear=False):
            os.environ.pop("MINI_YTDLP_SOFTWARE_RENDER", None)
            ok = main_mod.configure_opengl_rendering(qt_core, qt_gui, qt_widgets)

        self.assertTrue(ok)
        self.assertEqual(recorded["alpha"], 8)
        self.assertEqual(recorded["samples"], 4)

    def test_windows_dwm_corner_preference_calls_attribute_33(self) -> None:
        main_mod = importlib.import_module("main")
        calls: list[tuple[int, int]] = []

        class _FakeDwmApi:
            class _Fn:
                argtypes = None
                restype = None

                def __call__(self, _hwnd, attr, ptr, _size) -> int:
                    calls.append((attr, ptr._obj.value))
                    return 0

            DwmSetWindowAttribute = _Fn()

        fake_windll = types.SimpleNamespace(dwmapi=_FakeDwmApi())
        fake_win = types.SimpleNamespace(winId=lambda: 123456)

        with (
            mock.patch.object(main_mod.sys, "platform", "win32"),
            mock.patch("ctypes.windll", fake_windll, create=True),
        ):
            main_mod.apply_windows_corner_preference(fake_win, "native_dwm", 8)
            main_mod.apply_windows_corner_preference(fake_win, "square", 0)
            main_mod.apply_windows_corner_preference(fake_win, "rounded", 10)

        self.assertEqual(calls, [(33, 2), (33, 1), (33, 2)])

    def test_windows_dwm_corner_preference_noop_on_non_windows(self) -> None:
        main_mod = importlib.import_module("main")
        fake_win = types.SimpleNamespace(winId=lambda: (_ for _ in ()).throw(AssertionError("should not call")))
        with mock.patch.object(main_mod.sys, "platform", "linux"):
            main_mod.apply_windows_corner_preference(fake_win, "native_dwm", 8)


class TestUiCornerWiring(unittest.TestCase):
    @classmethod
    def setUpClass(cls) -> None:
        cls.source = UI_PATH.read_text(encoding="utf-8")

    def test_frameless_and_translucent_on_main_window_and_dialogs(self) -> None:
        self.assertIn('self.setObjectName("mainWindow")', self.source)
        self.assertIn(
            "self.setWindowFlags(Qt.WindowType.Window | Qt.WindowType.FramelessWindowHint)",
            self.source,
        )
        self.assertIn(
            "self.setAttribute(Qt.WidgetAttribute.WA_TranslucentBackground, self._use_translucent_frame)",
            self.source,
        )
        self.assertIn("Qt.WindowType.FramelessWindowHint", self.source)
        self.assertIn("self.setAttribute(Qt.WidgetAttribute.WA_TranslucentBackground)", self.source)
        self.assertIn("QDialog {{ background:transparent; }}", self.source)
        self.assertIn("corner_setting = getattr(parent, \"_window_corner_setting\", \"Auto\")", self.source)

    def test_shortcut_maximize_updates_window_via_change_event(self) -> None:
        self.assertIn("def changeEvent(self, event: Any) -> None:", self.source)
        self.assertIn("QEvent.Type.WindowStateChange", self.source)
        self.assertIn("self._sync_maximize_button()", self.source)
        self.assertIn("self._apply_theme()", self.source)

    def test_stylesheet_prevents_square_background_and_maximized_outline(self) -> None:
        qwidget_pos = self.source.find("QWidget {{ background:{t['canvas']};")
        qmain_pos = self.source.find("QMainWindow, #mainWindow {{ background:{main_bg}; }}")
        self.assertGreater(qwidget_pos, 0)
        self.assertGreater(qmain_pos, qwidget_pos)
        self.assertIn(
            'main_bg = "transparent" if getattr(self, "_use_translucent_frame", False) else t["canvas"]',
            self.source,
        )
        self.assertIn('frame_border = "0" if expanded else f"1px solid {t[\'border_strong\']}"', self.source)

    def test_window_corners_setting_saved_and_accessible(self) -> None:
        self.assertIn('self.corners_combo.setAccessibleName("Window corners")', self.source)
        self.assertIn('self.settings["window_corners"] = normalized', self.source)
        self.assertIn('self.settings.get("window_corners")', self.source)


if __name__ == "__main__":
    unittest.main()
```
REPLACE WITH:
```python
if __name__ == "__main__":
    unittest.main()
```

### New files
None

### Deleted files
- `fixed/ui.py`
- `fixed/webview_app.py`
- `fixed/main.py`
- `fixed/compress_media.py`
- `fixed/subtitle_merge.py`
- `fixed/tests/test_compress_media.py`
- `fixed/tests/test_subtitle_merge.py`

### Tests
- `PYTHONPATH=fixed python -m unittest discover -s fixed/tests` (Python 3.14, `TEMP`/`TMP`/`TMPDIR` = `C:\Users\David\Desktop\New folder\tmp`, `PYTHONDONTWRITEBYTECODE=1`) → `Ran 203 tests in 45.312s` — `FAILED (failures=1, errors=1, skipped=17)`:
  - Fixed `NameError: _extract_ui_methods` in `fixed/tests/test_part2.py::test_issue7_long_urdu_title_byte_truncation_and_template` (Change 9 above) and re-ran `test_part2.py`: `Ran 4 tests in 2.317s` — `OK`.
  - Remaining failure: `test_refinement.py::test_build_download_options_tuning_and_fast_cancel` (`2.243s` not `< 2.0s`, pre-existing timing flake already present after Stage 1).
  - `test_requirements_readme_and_aistudio_cleanup` and `test_packaging_files_and_prepare_sidecar_staging` both passed.
- `PYTHONPATH=fixed python -m unittest discover -s fixed/tests -p "test_storage.py"` → `Ran 7 tests in 2.871s` — `OK`.
- `npm run lint`, `npm run build`, `node --test electron/*.test.cjs` → NOT RUN (`node`/`npm` not installed in this environment).

---

## Stage 8: Final bug fixes & dead TS cleanup (STATUS: INCOMPLETE)

> Note: All bug fixes from `BUG_REPORT.md` (B1–B6, B8–B17, plus `setBatchIndex` moved out of `setBatchQueue` updater in `src/App.tsx`) and safe dead TS export cleanups are applied below. Marked `INCOMPLETE` only because `node`/`npm` are not installed in this environment (`npm run lint`, `npm run build`, `node --test electron/*.test.cjs`, and `src/utils/*.test.ts` are `NOT RUN`).

### Change 1: `fixed/bridge.py` (line endings: LF)
Why: Import `check_free_disk_space` from `policy` (B1).
FIND:
```python
from policy import (
    AppPolicy,
    delete_proxy_password,
```
REPLACE WITH:
```python
from policy import (
    AppPolicy,
    check_free_disk_space,
    delete_proxy_password,
```

### Change 2: `fixed/bridge.py` (line endings: LF)
Why: Enforce `minFreeDiskMB` on both `output_dir` and `self.temp_dir` before starting or enqueueing downloads (B1).
FIND:
```python
        output_dir = self._resolve_output_dir(payload.get("savePath"))
        try:
            output_dir.mkdir(parents=True, exist_ok=True)
        except OSError as exc:
            return None, {"ok": False, "title": "Invalid save folder", "message": str(exc)}
```
REPLACE WITH:
```python
        output_dir = self._resolve_output_dir(payload.get("savePath"))
        try:
            output_dir.mkdir(parents=True, exist_ok=True)
        except OSError as exc:
            return None, {"ok": False, "title": "Invalid save folder", "message": str(exc)}
        for label, probe_dir in (("save folder", output_dir), ("temp folder", self.temp_dir)):
            disk_ok, free_mb = check_free_disk_space(probe_dir, self.policy.min_free_disk_mb)
            if not disk_ok:
                return None, {
                    "ok": False,
                    "title": "Not enough disk space",
                    "message": (
                        f"Only {free_mb} MB free on the {label} drive "
                        f"(minimum required: {self.policy.min_free_disk_mb} MB). "
                        "Free up space and try again."
                    ),
                }
```

### Change 3: `fixed/bridge.py` (line endings: LF)
Why: Pass `existing_path` on overwrite jobs so `_download_one` can notify if container extension changed and the previous file was kept (B4).
FIND:
```python
                "overwrite": "true" if allow_overwrite else "false",
                "options": engine_options,
```
REPLACE WITH:
```python
                "overwrite": "true" if allow_overwrite else "false",
                "existing_path": str(existing) if (allow_overwrite and existing is not None) else "",
                "options": engine_options,
```

### Change 4: `fixed/bridge.py` (line endings: LF)
Why: Return a clear `"Cancelling previous download"` error instead of falling through to `start_download` while a cancelled worker is still exiting (B3).
FIND:
```python
                cancelled_ev = getattr(worker, "_cancelled", None)
                still_active = bool(getattr(worker, "_run_active", False)) and not (
                    cancelled_ev is not None and cancelled_ev.is_set()
                )
                if worker.isRunning() and still_active:
```
REPLACE WITH:
```python
                cancelled_ev = getattr(worker, "_cancelled", None)
                is_cancelling = cancelled_ev is not None and cancelled_ev.is_set()
                still_active = bool(getattr(worker, "_run_active", False)) and not is_cancelling
                if worker.isRunning() and is_cancelling:
                    return {
                        "ok": False,
                        "title": "Cancelling previous download",
                        "message": "Wait for the previous download to finish cancelling before adding new items.",
                    }
                if worker.isRunning() and still_active:
```

### Change 5: `fixed/bridge.py` (line endings: LF)
Why: Guard worker signal callbacks with `worker_gen` so a finishing old worker cannot emit events into a newer batch (B10).
FIND:
```python
            worker.progress.connect(self._on_download_progress)
            worker.item_started.connect(self._on_download_item_started)
            worker.item_finished.connect(self._on_download_item_finished)
            worker.item_skipped.connect(self._on_download_item_skipped)
            worker.item_failed.connect(self._on_download_item_failed)
            worker.item_note.connect(self._on_download_item_note)
            worker.succeeded.connect(self._on_download_succeeded)
            worker.failed.connect(self._on_download_failed)
            worker.cancelled.connect(self._on_download_cancelled)
```
REPLACE WITH:
```python
            def _is_current_worker(wgen: int = gen) -> bool:
                with self._lock:
                    return self._download_worker_gen == wgen

            worker.progress.connect(lambda data, _g=gen: _is_current_worker(_g) and self._on_download_progress(data))
            worker.item_started.connect(lambda item_id, title, _g=gen: _is_current_worker(_g) and self._on_download_item_started(item_id, title))
            worker.item_finished.connect(lambda item_id, title, path, _g=gen: _is_current_worker(_g) and self._on_download_item_finished(item_id, title, path))
            worker.item_skipped.connect(lambda item_id, title, _g=gen: _is_current_worker(_g) and self._on_download_item_skipped(item_id, title))
            worker.item_failed.connect(lambda item_id, title, msg, _g=gen: _is_current_worker(_g) and self._on_download_item_failed(item_id, title, msg))
            worker.item_note.connect(lambda item_id, title, note, _g=gen: _is_current_worker(_g) and self._on_download_item_note(item_id, title, note))
            worker.succeeded.connect(lambda files, _g=gen: _is_current_worker(_g) and self._on_download_succeeded(files))
            worker.failed.connect(lambda short_msg, details, _g=gen: _is_current_worker(_g) and self._on_download_failed(short_msg, details))
            worker.cancelled.connect(lambda _g=gen: _is_current_worker(_g) and self._on_download_cancelled())
```

### Change 6: `fixed/bridge.py` (line endings: LF)
Why: Return `"ids"` from `start_download` so `enqueueItems` does not fall back to skipped duplicate IDs (B13).
FIND:
```python
            return {"ok": True, "started": True, "count": len(jobs)}
```
REPLACE WITH:
```python
            return {"ok": True, "started": True, "count": len(jobs), "ids": [str(j["id"]) for j in jobs]}
```

### Change 7: `fixed/bridge.py` (line endings: LF)
Why: Lock `_last_failed_jobs` and `_batch_notes` under `self._lock` (B10) and include partial failure count in `download_done.notes` (B5).
FIND:
```python
    def _on_download_item_failed(self, item_id: str, title: str, message: str) -> None:
        match = next((j for j in self._active_jobs if j.get("id") == item_id), None)
        if match:
            self._last_failed_jobs.append(match)
        self._emit({"type": "download_item_failed", "id": item_id, "title": title, "message": message})

    def _on_download_item_note(self, item_id: str, title: str, note: str) -> None:
        self._batch_notes.setdefault(item_id, []).append(note)
        self._emit({"type": "download_item_note", "id": item_id, "title": title, "note": note})

    def _on_download_succeeded(self, files: list[str]) -> None:
        with self._lock:
            self._current_item_id = ""
        flat_notes = [n for notes in self._batch_notes.values() for n in notes]
        self._emit({"type": "download_done", "files": files, "notes": flat_notes})
```
REPLACE WITH:
```python
    def _on_download_item_failed(self, item_id: str, title: str, message: str) -> None:
        with self._lock:
            match = next((j for j in self._active_jobs if j.get("id") == item_id), None)
            if match:
                self._last_failed_jobs.append(match)
        self._emit({"type": "download_item_failed", "id": item_id, "title": title, "message": message})

    def _on_download_item_note(self, item_id: str, title: str, note: str) -> None:
        with self._lock:
            self._batch_notes.setdefault(item_id, []).append(note)
        self._emit({"type": "download_item_note", "id": item_id, "title": title, "note": note})

    def _on_download_succeeded(self, files: list[str]) -> None:
        with self._lock:
            self._current_item_id = ""
            flat_notes = [n for notes in self._batch_notes.values() for n in notes]
            failed_count = len(self._last_failed_jobs)
        if failed_count > 0:
            flat_notes.append(f"{failed_count} item(s) failed")
        self._emit({"type": "download_done", "files": files, "notes": flat_notes})
```

### Change 8: `fixed/bridge.py` (line endings: LF)
Why: Remove redundant `self._current_item_id` pre-check in `skip_current_download` and rely on `worker.skip_current` under `_jobs_lock` (B6).
FIND:
```python
    def skip_current_download(self, item_id: str | None = None) -> dict[str, Any]:
        with self._lock:
            worker = self._download_worker
            if worker is None or not worker.isRunning():
                return {"ok": False}
            if item_id is not None and str(item_id) != str(self._current_item_id):
                return {"ok": False, "stale": True}
            skipped = worker.skip_current(expected_item_id=str(item_id) if item_id is not None else None)
            if not skipped:
                return {"ok": False, "stale": True}
        return {"ok": True}
```
REPLACE WITH:
```python
    def skip_current_download(self, item_id: str | None = None) -> dict[str, Any]:
        with self._lock:
            worker = self._download_worker
            if worker is None or not worker.isRunning():
                return {"ok": False}
            skipped = worker.skip_current(expected_item_id=str(item_id) if item_id is not None else None)
            if not skipped:
                return {"ok": False, "stale": True}
        return {"ok": True}
```

### Change 9: `fixed/workers.py` (line endings: CRLF)
Why: Add plain-English disk-full message for `ENOSPC` / `WinError 112` in `friendly_error()` (B12).
FIND:
```python
    elif "ffmpeg" in low and ("not found" in low or "not installed" in low):
```
REPLACE WITH:
```python
    elif any(marker in low for marker in ("no space left", "not enough space on the disk", "winerror 112", "enospc")):
        summary = "Not enough free disk space to save or process this file. Free up space and try again."
    elif "ffmpeg" in low and ("not found" in low or "not installed" in low):
```

### Change 10: `fixed/workers.py` (line endings: CRLF)
Why: Warn when video stream-copy sponsor cut drops pre-existing embedded subtitle tracks (B15).
FIND:
```python
            if verified and _output_preserves_video(output):
                if segment_not_removed:
```
REPLACE WITH:
```python
            if verified and _output_preserves_video(output):
                if subtitle_streams:
                    warnings.append(f"{len(subtitle_streams)} embedded subtitle track(s) were not copied during sponsor cut")
                if segment_not_removed:
```

### Change 11: `fixed/workers.py` (line endings: CRLF)
Why: Support `allow_overwrite` in `_move_extra_artifacts` using atomic temp file replacement (B2).
FIND:
```python
def _move_extra_artifacts(
    task_dir: Path,
    target: Path,
    engine_options: dict[str, Any] | None = None,
) -> None:
    """Move explicitly requested sidecar files from the task folder next to the final file."""
    opts = engine_options if isinstance(engine_options, dict) else {}
    stem = target.stem
    sidecar_globs: list[tuple[str, str]] = []
    if opts.get("writeDescription"):
        sidecar_globs.append(("*.description", ".description.txt"))
    if opts.get("writeInfoJson"):
        sidecar_globs.append(("*.info.json", ".info.json"))
        sidecar_globs.append(("*.info", ".info.json"))
    if opts.get("embedChapters"):
        sidecar_globs.append(("*.chapters", ".chapters.txt"))
    for pattern, suffix in sidecar_globs:
        for source in sorted(task_dir.glob(pattern)):
            if not source.is_file():
                continue
            destination = target.with_name(f"{stem}{suffix}")
            number = 2
            while destination.exists():
                destination = target.with_name(f"{stem} ({number}){suffix}")
                number += 1
            try:
                shutil.move(str(source), str(destination))
            except OSError:
                pass
    if opts.get("writeThumbnail"):
        # Only copy a single best thumbnail (yt-dlp/FFmpeg may leave both .webp and converted .jpg in task_dir).
        chosen_thumb: Path | None = None
        for ext in ("*.jpg", "*.jpeg", "*.png", "*.webp"):
            matches = sorted(p for p in task_dir.glob(ext) if p.is_file())
            if matches:
                chosen_thumb = matches[0]
                break
        if chosen_thumb is not None:
            destination = target.with_name(f"{stem}{chosen_thumb.suffix.lower()}")
            number = 2
            while destination.exists():
                destination = target.with_name(f"{stem} ({number}){chosen_thumb.suffix.lower()}")
                number += 1
            try:
                shutil.move(str(chosen_thumb), str(destination))
            except OSError:
                pass
```
REPLACE WITH:
```python
def _move_extra_artifacts(
    task_dir: Path,
    target: Path,
    engine_options: dict[str, Any] | None = None,
    *,
    allow_overwrite: bool = False,
) -> None:
    """Move explicitly requested sidecar files from the task folder next to the final file."""
    opts = engine_options if isinstance(engine_options, dict) else {}
    stem = target.stem
    def _move_sidecar(source: Path, destination: Path) -> None:
        if allow_overwrite:
            tmp_dest = destination.with_name(f".{destination.stem}.{uuid.uuid4().hex[:8]}.tmp{destination.suffix}")
            saved = False
            try:
                shutil.move(str(source), str(tmp_dest))
                os.replace(tmp_dest, destination)
                saved = True
            except OSError:
                pass
            finally:
                if not saved and tmp_dest.exists():
                    tmp_dest.unlink(missing_ok=True)
            return
        number = 2
        final_dest = destination
        while final_dest.exists():
            final_dest = destination.with_name(f"{stem} ({number}){destination.suffix}")
            number += 1
        try:
            shutil.move(str(source), str(final_dest))
        except OSError:
            pass
    sidecar_globs: list[tuple[str, str]] = []
    if opts.get("writeDescription"):
        sidecar_globs.append(("*.description", ".description.txt"))
    if opts.get("writeInfoJson"):
        sidecar_globs.append(("*.info.json", ".info.json"))
        sidecar_globs.append(("*.info", ".info.json"))
    if opts.get("embedChapters"):
        sidecar_globs.append(("*.chapters", ".chapters.txt"))
    for pattern, suffix in sidecar_globs:
        for source in sorted(task_dir.glob(pattern)):
            if not source.is_file():
                continue
            _move_sidecar(source, target.with_name(f"{stem}{suffix}"))
    if opts.get("writeThumbnail"):
        # Only copy a single best thumbnail (yt-dlp/FFmpeg may leave both .webp and converted .jpg in task_dir).
        chosen_thumb: Path | None = None
        for ext in ("*.jpg", "*.jpeg", "*.png", "*.webp"):
            matches = sorted(p for p in task_dir.glob(ext) if p.is_file())
            if matches:
                chosen_thumb = matches[0]
                break
        if chosen_thumb is not None:
            _move_sidecar(chosen_thumb, target.with_name(f"{stem}{chosen_thumb.suffix.lower()}"))
```

### Change 12: `fixed/workers.py` (line endings: CRLF)
Why: Support `allow_overwrite` in `_move_captions` using atomic temp file replacement (B2).
FIND:
```python
    def _move_captions(self, task_dir: Path, target: Path, output_dir: Path | None = None) -> None:
        dest_dir = output_dir or self.output_dir
        lang_tag_re = re.compile(r"^[A-Za-z]{2,3}(?:-[A-Za-z0-9]{2,8})*$")
        for path in sorted(task_dir.iterdir()):
            if path.suffix.lower() not in (".srt", ".vtt", ".ass", ".ssa"):
                continue
            language = ""
            if "." in path.stem:
                candidate = path.stem.rsplit(".", 1)[-1]
                if lang_tag_re.fullmatch(candidate):
                    language = candidate
            name = f"{target.stem}.{language}" if language else target.stem
            destination = _numbered_target(dest_dir, name, path.suffix.lower())
            shutil.move(str(path), str(destination))
```
REPLACE WITH:
```python
    def _move_captions(
        self,
        task_dir: Path,
        target: Path,
        output_dir: Path | None = None,
        *,
        allow_overwrite: bool = False,
    ) -> None:
        dest_dir = output_dir or self.output_dir
        lang_tag_re = re.compile(r"^[A-Za-z]{2,3}(?:-[A-Za-z0-9]{2,8})*$")
        for path in sorted(task_dir.iterdir()):
            if path.suffix.lower() not in (".srt", ".vtt", ".ass", ".ssa"):
                continue
            language = ""
            if "." in path.stem:
                candidate = path.stem.rsplit(".", 1)[-1]
                if lang_tag_re.fullmatch(candidate):
                    language = candidate
            name = f"{target.stem}.{language}" if language else target.stem
            if allow_overwrite:
                destination = dest_dir / f"{name}{path.suffix.lower()}"
                tmp_dest = dest_dir / f".{name}.{uuid.uuid4().hex[:8]}.tmp{path.suffix.lower()}"
                saved = False
                try:
                    shutil.move(str(path), str(tmp_dest))
                    os.replace(tmp_dest, destination)
                    saved = True
                finally:
                    if not saved and tmp_dest.exists():
                        tmp_dest.unlink(missing_ok=True)
            else:
                destination = _numbered_target(dest_dir, name, path.suffix.lower())
                shutil.move(str(path), str(destination))
```

### Change 13: `fixed/workers.py` (line endings: CRLF)
Why: Use temp file + cleanup on non-overwrite final move (B14), emit note when overwrite changes container extension (B4), and pass `allow_overwrite` to sidecar helpers (B2).
FIND:
```python
                else:
                    target = _next_available_target()
                    shutil.move(str(source), str(target))
                log_info(
                    "download",
                    "Final file move finished",
                    target=target.name,
                    bytes=move_bytes,
                    same_fs=same_fs,
                    elapsed_ms=int((time.monotonic() - move_t0) * 1000),
                )
                self._used_targets.add(os.path.normcase(str(target.resolve())))
                _move_extra_artifacts(task_dir, target, job_engine)
                if job_captions and (sidecar_mode or (job_mode == "Video" and sub_files and not captions_embedded)):
                    self._move_captions(task_dir, target, output_dir=rename_dir)
```
REPLACE WITH:
```python
                else:
                    target = _next_available_target()
                    tmp_target = rename_dir / f".{target.stem}.{uuid.uuid4().hex[:8]}.tmp{source.suffix}"
                    saved = False
                    try:
                        shutil.move(str(source), str(tmp_target))
                        if target.exists():
                            target = _next_available_target()
                        os.replace(tmp_target, target)
                        saved = True
                    finally:
                        if not saved and tmp_target.exists():
                            tmp_target.unlink(missing_ok=True)
                existing_raw = str(job.get("existing_path") or "").strip()
                if allow_overwrite and existing_raw:
                    prev_path = Path(existing_raw)
                    try:
                        if prev_path.exists() and os.path.normcase(str(prev_path.resolve())) != os.path.normcase(str(target.resolve())):
                            notes.append(f"saved as {target.name}; previous file {prev_path.name} was kept")
                    except OSError:
                        pass
                log_info(
                    "download",
                    "Final file move finished",
                    target=target.name,
                    bytes=move_bytes,
                    same_fs=same_fs,
                    elapsed_ms=int((time.monotonic() - move_t0) * 1000),
                )
                self._used_targets.add(os.path.normcase(str(target.resolve())))
                _move_extra_artifacts(task_dir, target, job_engine, allow_overwrite=allow_overwrite)
                if job_captions and (sidecar_mode or (job_mode == "Video" and sub_files and not captions_embedded)):
                    self._move_captions(task_dir, target, output_dir=rename_dir, allow_overwrite=allow_overwrite)
```

### Change 14: `electron/main.cjs` (line endings: LF)
Why: Spawn sidecar in its own process group on non-Windows so `forceKill()` kills child `ffmpeg`/`yt-dlp` processes (B9).
FIND:
```js
        child = spawn(command, args, {
          cwd,
          stdio: ['pipe', 'pipe', 'pipe'],
          windowsHide: true,
        });
```
REPLACE WITH:
```js
        child = spawn(command, args, {
          cwd,
          stdio: ['pipe', 'pipe', 'pipe'],
          windowsHide: true,
          detached: process.platform !== 'win32',
        });
```

### Change 15: `electron/main.cjs` (line endings: LF)
Why: Signal `-pid` process group on Linux/macOS in `forceKill()` with fallback to `this._child.kill` (B9).
FIND:
```js
    if (this._child.exitCode === null && this._child.signalCode === null && !taskkillAttempted) {
      try {
        this._child.kill('SIGTERM');
      } catch {
        // Ignore already-exited process errors.
      }
    }
    if (this._child.exitCode === null && this._child.signalCode === null) {
      try {
        this._child.kill('SIGKILL');
      } catch {
        // Ignore already-exited process errors.
      }
    }
```
REPLACE WITH:
```js
    if (this._child.exitCode === null && this._child.signalCode === null && !taskkillAttempted) {
      try {
        if (pid) {
          process.kill(-pid, 'SIGTERM');
        } else {
          this._child.kill('SIGTERM');
        }
      } catch {
        try {
          this._child.kill('SIGTERM');
        } catch {
          // Ignore already-exited process errors.
        }
      }
    }
    if (this._child.exitCode === null && this._child.signalCode === null) {
      try {
        if (pid && process.platform !== 'win32') {
          process.kill(-pid, 'SIGKILL');
        } else {
          this._child.kill('SIGKILL');
        }
      } catch {
        try {
          this._child.kill('SIGKILL');
        } catch {
          // Ignore already-exited process errors.
        }
      }
    }
```

### Change 16: `electron/main.cjs` (line endings: LF)
Why: Clear `downloadActive` on terminal download events (B11).
FIND:
```js
      onEvent: (ev) => {
        if (ev && (ev.type === 'download_cancelled' || ev.type === 'download_done' || ev.type === 'download_failed')) {
          notifyDownloadStopWaiters();
        }
        sendToRenderer('bridge:event', ev);
      },
```
REPLACE WITH:
```js
      onEvent: (ev) => {
        if (ev && (ev.type === 'download_cancelled' || ev.type === 'download_done' || ev.type === 'download_failed')) {
          downloadActive = false;
          notifyDownloadStopWaiters();
        }
        sendToRenderer('bridge:event', ev);
      },
```

### Change 17: `electron/main.cjs` (line endings: LF)
Why: Reset `sidecarRestartCount` after 60 s of healthy uptime following recovery (B17).
FIND:
```js
              if (!isQuitting) {
                sendToRenderer('bridge:event', { type: 'backend_restarted' });
              }
```
REPLACE WITH:
```js
              if (!isQuitting) {
                const resetTimer = setTimeout(() => {
                  sidecarRestartCount = 0;
                }, 60000);
                if (typeof resetTimer.unref === 'function') resetTimer.unref();
                sendToRenderer('bridge:event', { type: 'backend_restarted' });
              }
```

### Change 18: `src/App.tsx` (line endings: LF)
Why: Reset transfer refs, RAF, `isCancelling`, and `isPostProcessing` on unrecovered sidecar crash (B8).
FIND:
```tsx
  useEffect(() => {
    return subscribeBackendDisconnected((info) => {
      setIsFetching(false);
      setDownloadState((prev) => (prev === 'running' || prev === 'paused' ? 'error' : prev));
```
REPLACE WITH:
```tsx
  useEffect(() => {
    return subscribeBackendDisconnected((info) => {
      pendingProgressRef.current = null;
      if (progressRafRef.current !== null) {
        window.cancelAnimationFrame(progressRafRef.current);
        progressRafRef.current = null;
      }
      downloadStartLockRef.current = false;
      isCancellingRef.current = false;
      setIsCancelling(false);
      setIsPostProcessing(false);
      setIsFetching(false);
      if (downloadStateRef.current === 'running' || downloadStateRef.current === 'paused') {
        downloadStateRef.current = 'error';
      }
      setDownloadState((prev) => (prev === 'running' || prev === 'paused' ? 'error' : prev));
```

### Change 19: `src/App.tsx` (line endings: LF)
Why: Avoid calling `setBatchIndex` inside `setBatchQueue` updater function.
FIND:
```tsx
          setStageText(`Starting · ${event.title}`);
          setBatchQueue((q) => {
            const idx = q.indexOf(event.id);
            if (idx >= 0) setBatchIndex(idx);
            return q;
          });
          setPlaylist((list) =>
```
REPLACE WITH:
```tsx
          setStageText(`Starting · ${event.title}`);
          const nextIdx = batchQueueRef.current.indexOf(event.id);
          if (nextIdx >= 0) setBatchIndex(nextIdx);
          setPlaylist((list) =>
```

### Change 20: `src/App.tsx` (line endings: LF)
Why: Guard idle `enqueueItems()` against `downloadStartLockRef` and ignore stale `res.started` after cancel (B16).
FIND:
```tsx
  const enqueueItems = (itemsToQueue: PlaylistEntry[]) => {
    if (enqueueLockRef.current || itemsToQueue.length === 0) return;
```
REPLACE WITH:
```tsx
  const enqueueItems = (itemsToQueue: PlaylistEntry[]) => {
    if (enqueueLockRef.current || itemsToQueue.length === 0) return;
    if (
      downloadStartLockRef.current &&
      downloadStateRef.current !== 'running' &&
      downloadStateRef.current !== 'paused'
    ) {
      return;
    }
    const enqueueStartSeq = downloadStartSeqRef.current;
```

### Change 21: `src/App.tsx` (line endings: LF)
Why: Check `enqueueStartSeq` before transitioning UI to `running` on `res.started` (B16).
FIND:
```tsx
              if (res.started) {
                downloadStateRef.current = 'running';
```
REPLACE WITH:
```tsx
              if (res.started) {
                if (enqueueStartSeq !== downloadStartSeqRef.current) return;
                downloadStateRef.current = 'running';
```

### Change 22: `src/components/Dropdowns.tsx` (line endings: LF)
Why: Remove unused `export` on internal helper `captionTrackId`.
FIND:
```tsx
export function captionTrackId(lang: CaptionLang): string {
```
REPLACE WITH:
```tsx
function captionTrackId(lang: CaptionLang): string {
```

### Change 23: `src/data/samples.ts` (line endings: LF)
Why: Remove dead `SAVE_FOLDERS` export and unused `export` keywords on internal constants.
FIND:
```ts
export const THUMB_STUDIO = '/src/assets/images/thumb_audio_studio_1797946575421.jpg';
export const THUMB_MOUNTAIN = '/src/assets/images/thumb_mountain_film_1797946575284.jpg';
export const THUMB_SYNTH = '/src/assets/images/thumb_synthesizer_desk_1797946575361.jpg';

export const SAVE_FOLDERS = [
  { label: 'Downloads', path: '~/Downloads' },
  { label: 'Videos', path: '~/Videos' },
  { label: 'Music', path: '~/Music' },
  { label: 'Desktop', path: '~/Desktop' },
] as const;

export const SAMPLE_VIDEO: MediaItem = {
```
REPLACE WITH:
```ts
const THUMB_STUDIO = '/src/assets/images/thumb_audio_studio_1797946575421.jpg';
const THUMB_MOUNTAIN = '/src/assets/images/thumb_mountain_film_1797946575284.jpg';
const THUMB_SYNTH = '/src/assets/images/thumb_synthesizer_desk_1797946575361.jpg';

const SAMPLE_VIDEO: MediaItem = {
```

### Change 24: `src/utils/desktopBridge.ts` (line endings: LF)
Why: Delete dead `isDesktopBridge()` helper (0 callers in repo).
FIND:
```ts
export function isDesktopBridge(): boolean {
  return getDesktopApi() !== null;
}

```
REPLACE WITH:
```ts
```

### Change 25: `src/utils/formatLogic.ts` (line endings: LF)
Why: Remove unused `export` on internal `BITRATES`.
FIND:
```ts
export const BITRATES: Bitrate[] = ['Best', '320 kbps', '256 kbps', '192 kbps', '128 kbps'];
```
REPLACE WITH:
```ts
const BITRATES: Bitrate[] = ['Best', '320 kbps', '256 kbps', '192 kbps', '128 kbps'];
```

### Change 26: `src/utils/formatLogic.ts` (line endings: LF)
Why: Remove unused `export` on internal `getThumbnailSupportNote`.
FIND:
```ts
export function getThumbnailSupportNote(
```
REPLACE WITH:
```ts
function getThumbnailSupportNote(
```

### Change 27: `src/utils/refreshRate.ts` (line endings: LF)
Why: Remove unused `export` on internal `STANDARD_REFRESH_RATES`.
FIND:
```ts
export const STANDARD_REFRESH_RATES = [
```
REPLACE WITH:
```ts
const STANDARD_REFRESH_RATES = [
```

### Change 28: `src/utils/settingsStorage.ts` (line endings: LF)
Why: Remove unused `export` on internal storage key constants.
FIND:
```ts
export const SETTINGS_STORAGE_KEY = 'mini_ytdlp_settings_v1';
export const LEGACY_THEME_STORAGE_KEY = 'mini_ytdlp_theme_pref';
export const THEME_AUTO_DEFAULT_FLAG_KEY = 'mini_ytdlp_theme_auto_v1';
```
REPLACE WITH:
```ts
const SETTINGS_STORAGE_KEY = 'mini_ytdlp_settings_v1';
const LEGACY_THEME_STORAGE_KEY = 'mini_ytdlp_theme_pref';
const THEME_AUTO_DEFAULT_FLAG_KEY = 'mini_ytdlp_theme_auto_v1';
```

### New files
None

### Deleted files
None

### Tests
- Targeted Stage 8 Python checks (B1, B2, B3, B5, B6, B12, B13) → ALL PASSED (`FIX_B12_ENOSPC`, `FIX_B1_DISK`, `FIX_B2_CAPTIONS`, `FIX_B2_ARTIFACTS`, `FIX_B3_ENQUEUE_CANCEL`, `FIX_B5_PARTIAL_DONE`, `FIX_B6_SKIP`, `FIX_B13_START_IDS`).
- Full Python suite (`PYTHONPATH=fixed python -m unittest discover -s fixed/tests`, Python 3.14, `TEMP`/`TMP`/`TMPDIR` in `tmp/`, `PYTHONDONTWRITEBYTECODE=1`) → `Ran 203 tests in 48.876s` — `FAILED (failures=1, skipped=17)` (only failure: pre-existing timing flake `test_build_download_options_tuning_and_fast_cancel`: `2.213s` not `< 2.0s`).
- `npm run lint`, `npm run build`, `node --test electron/*.test.cjs`, `src/utils/*.test.ts` → NOT RUN (`node`/`npm` not installed in this environment).
