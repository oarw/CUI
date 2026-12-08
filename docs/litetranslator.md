# LiteTranslator fork

`oarw/CUI:litetranslator` tracks upstream stable releases while retaining the
translator's C99 API extensions. This update merges upstream 1.5.0
(`f9597a30d3bba4f7ef3e0f918e31c28bdcd4d2a3`) onto
`b14c1e9b06835ae4ec99f691f1482616bd60050a`. The application pins the resulting
immutable commit, rather than following a moving branch.

## Preserved integration

- `CUI_ICON_FONT_ONLY` embeds Lucide; the application maps Windows text fonts and
  lends their bytes to `cui_font_load_memory`. Font mappings outlive the context.
- `cui_input_opts.scroll`, `follow_end`, `text_size`, and `scroll_changed` support
  translation panes and synchronized scrolling. Wheel input uses upstream routing
  so nested controls and disabled fields retain their expected behavior.
- `cui_platform_iface.set_text_input_size` reaches the Windows IME together with
  the caret rectangle from the final layout. Native candidate exclusion covers the
  whole text line; composition font height follows the logical em size and DPI.
- `cui_app_set_frame_callback` supports manual app loops during native resizing.
- `cui_app_release_surface` releases the software framebuffer and invalidates the
  incremental cache. A newly allocated framebuffer is always fully drawn, including
  when its address matches the old allocation. WM_PAINT forces presentation of an
  unchanged frame when the window was exposed.
- Software drawing uses a complete retained framebuffer, upstream dirty tiles,
  one helper thread and a 60 Hz ceiling. There is no band renderer. GPU backends
  remain optional and are not enabled by the translator.

## Validation on 2026-12-08

Verified on Windows x64 / MSVC 19.44 / Release, in the remote `pro` checkout:

```powershell
cmake -S . -B build -G "Visual Studio 18 2026" -A x64 -T v143 -DCUI_BUILD_EXAMPLES=OFF -DCUI_BUILD_TESTS=ON -DCUI_PLATFORM=win32
cmake --build build --config Release --parallel 4
ctest --test-dir build -C Release --output-on-failure
```

```text
100% tests passed out of 29
```

With `CUI_TEXT_SHAPING=ON`, the core, bidi and RTL-layout targets were built and run:

```text
1/3 Test  #1: cui_tests ........................   Passed    3.14 sec
2/3 Test #29: cui_test_bidi ....................   Passed    0.01 sec
3/3 Test #30: cui_rtl_layout ...................   Passed    0.23 sec

100% tests passed out of 3
```

The application's integration tests additionally verify native IME fonts at
96/168/192 DPI, caret geometry, live resizing, sheet exit animation, streamed scroll
position, hide/minimize/restore and exposed-window pixels. Across 210 frames, its
main window and settings sheet produce identical pixels with incremental and full
software drawing, including font-size, theme, viewport and DPI changes. Its Release
AddressSanitizer test executable passed as well. The application records its
benchmark method, screenshots and results in `docs/validation.md`.

Other OS backends, physical high-DPI monitors and hardware GPU performance were
not tested for this fork integration. Upstream features remain present; these
results describe the Windows software path used by LiteTranslator.

Build and test locally on the authorized remote `pro` machine. Do not compile on
the user's `code` machine. Fork Actions workflows are manual fallbacks and must
not run again after a successful local remote-machine validation.
