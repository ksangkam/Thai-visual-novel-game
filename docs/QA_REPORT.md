# QA Report — Deployment Build

## Result

**Passed for static prototype deployment.** The `dist/` build contains the app, five runtime data files, manifests, and the optimized assets used by the game. Original prompt packs, high-resolution source images, and working documents are not copied to the deployment folder.

## Checks performed

- Asset validator: 50 raster images readable and in expected formats/dimensions; 30 character sprites retain alpha; 7 SVGs parse; all active asset references resolve.
- Data/runtime checks: all five JSON data files parse; app JavaScript passes Node module syntax validation.
- Browser review (existing baseline): checked mobile-width and desktop-width layouts; dialogue text center matches the dialogue frame center in both axes; full 16:9 CG stays visible in the stage, with blurred side fill on wide screens; character sprites are placed by scene position metadata.
- Current UX update: speaker sprite is brighter, larger, animated, and layered above dimmed supporting sprites; the speaker label now flows above dialogue text to prevent overlap on narrow screens; controls have rounder corners and hover/press feedback; scene and dialogue transitions use restrained motion with reduced-motion support. The local browser rejected the preview connection during this iteration, so these new layout changes still need a visual browser pass.
- Scene 02 refinement: the character layer is constrained to the same 43:24 contain frame as its background; the active speaker gets a brighter gold edged focus while other sprites recede, and narration focuses Khunchang as the scene's visual subject. Scenes 04, 06, and 07 use the same matched 43:24 character frame as their backgrounds; scene 06 now displays Wanthong, Phlai Ngam, and Khrua Nak using its scene metadata. Choice order is shuffled per playthrough, saved so feedback/reloads do not move options, and re-shuffled on restart; displayed option numbers follow the new order.
- Game flow: chapter navigation, dialogue advance, choice feedback, final quiz (10 questions), scored result, and restart.
- Static build: `python scripts/deploy/build_static.py` completed; output includes 57 runtime art files plus two manifests and is approximately 69.4 MB. Windows `desktop.ini` and source-only README files are excluded.
- Current verification: `node --check src/app.js` passed; `git diff --check` passed; the static build completed with 59 asset files and 69.4 MB output. Visual browser review remains unavailable in this iteration because the local preview connection was refused.

## Known product notes

- The user approved using all supplied pictures as-is. Scene 06 has people painted into the background, and the four CG outfits do not exactly match the sprite sheets; these were kept in the prototype per that instruction.
- Progress and scores are stored in local browser storage; there is no account sync or server-side save.
- A live public deploy has not been made because no hosting destination or domain was specified. The contents of `dist/` are ready for static hosting.
