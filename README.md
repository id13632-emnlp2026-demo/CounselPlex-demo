# CounselPlex demo page

Static, anonymous-friendly listening demo for paper review. Hosts 8 short conversation excerpts and CounselPlex's spoken response for each.

## Local preview

```bash
cd CounselPlex-demo
python -m http.server 8000
# open http://localhost:8000
```

## Files

```
.
├── index.html         # single page, vanilla JS, loads manifest.json at runtime
├── manifest.json      # 8 conversation snippets + audio paths
└── audio/             # 8 mono WAVs (~4 MB each), CounselPlex's response with prior-context audio
```

## Deploy to a `*.github.io/<repo>/` URL (anonymous)

The URL pattern `https://<account>.github.io/<repo>/` requires the repo to live on a GitHub *account* (or *organization*) whose name appears in the URL. To keep author identity hidden during review:

1. **Make an anonymous-looking GitHub account** (e.g. `counselplex-emnlp2026-demo`, `id13632-emnlp2026`, etc.). Sign out of your main account first; use a fresh email or alias.
2. **Create a new public repo** on that account, name it whatever should appear after the slash (e.g. `CounselPlex-Demo`).
3. **Push this folder** to that repo's `main` branch.
4. **Enable Pages**: repo Settings → Pages → Source: *Deploy from a branch* → Branch: `main` / `(root)` → Save. Wait ~1 minute.
5. The published URL appears at the top of the Pages settings: `https://<your-anon-account>.github.io/CounselPlex-Demo/`.

If you only need a quick preview without creating an account, the `python -m http.server 8000` command above is sufficient.
