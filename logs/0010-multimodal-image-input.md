# 0010 — Multimodal Image Input (Clipboard Paste, File Picker, Drag-and-Drop & Vision Protocols)

- **Date**: 2026-12-15
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Status**: Implemented & Verified

## Summary

Added end-to-end multimodal **image input** across all layers (`dive-proto` → `dive-llm` / `dive-store` → `dive-harness` → `dive-server` → `dive-ui`), supporting both **OpenAI Vision** (`image_url` data URIs) and **Anthropic Messages** (base64 `image` content blocks), plus native macOS clipboard paste (`⌘V`), file picker attachment, drag-and-drop, thumbnail previews, and a full-size lightbox viewer in `dive-ui`.

## Changes

### Layer 0 — `dive-proto`
- Added [`ImageAttachment`](https://github.com/CeteFall/dive/blob/main/crates/dive-proto/src/thread.rs) (`media_type`, `data_base64`, optional `filename`, and `as_data_url()` helper).
- Extended `ThreadEvent::UserMessage`, `InferenceMessage`, `LocalIpcRequest::{SendPrompt, SendPromptStream}`, and `RpcRequest::SubmitThreadPrompt` with backwards-compatible `#[serde(default, skip_serializing_if = "Vec::is_empty")] images: Vec<ImageAttachment>`.

### Layer 1 & 2 — `dive-llm` & `dive-harness`
- **`dive-llm`**:
  - OpenAI-compatible `build_payload`: emits standard multipart content arrays (`{"type": "text", ...}` + `{"type": "image_url", "image_url": {"url": "data:..."}}`) when images are attached, while keeping plain string `content` for text-only messages.
  - Anthropic Messages `build_anthropic_payload`: emits native base64 `{"type": "image", "source": {"type": "base64", "media_type": ..., "data": ...}}` blocks alongside text.
- **`dive-harness`**:
  - Added `run_turn_with_images` and `run_turn_streaming_with_images`, persisting attached images inside `ThreadEvent::UserMessage` in SQLite and forwarding them via `events_to_messages` to the model provider.

### Layer 3 — `dive-server`
- Threaded `images` through `LocalIpcRequest::{SendPrompt, SendPromptStream}`, `RpcRequest::SubmitThreadPrompt`, and `WhaleDaemon::{run_local_prompt, run_local_prompt_streaming}`.
- Updated `generate_thread_title` to annotate image attachments in title-generation snippets so image-only prompts still receive meaningful session titles.

### Layer 4 — `dive-ui`
- **Three native ways to attach images** (PNG, JPEG, WebP, GIF, BMP; magic-byte sniffed, 20 MB per-image guard, up to 8 images per message):
  1. **Clipboard paste (`⌘V`)** inside the composer (`InputPasteImageEvent` in `text_input.rs` handling both `ClipboardEntry::Image` screenshots and copied Finder image files).
  2. **Attach button (`Icon::Image`)** in the composer opening the native macOS multi-file picker (`cx.prompt_for_paths`).
  3. **Drag-and-drop** (`on_drop::<ExternalPaths>`) dropping image files directly onto the window.
- **Composer & Timeline UX**:
  - Pending thumbnail strip above the composer input with filename captions, click-to-zoom, and per-image `×` removal; allows submitting image-only prompts without requiring text.
  - Cached GPU image decoding (`image_preview_cache`) for smooth scrolling of persisted image thumbnails inside user speech bubbles across both `Subtle` and `Standard` views.
  - Click-to-zoom full-size **Lightbox** overlay (`Esc` or backdrop click to close).

## Verification

- `cargo test --workspace`: all 30 tests pass, including:
  - `dive-llm`: `serializes_multimodal_images_for_openai_and_anthropic_protocols`
  - `dive-harness`: `harness_persists_and_forwards_user_images_to_provider`
- `cargo build -p dive-cli -p dive-ui`: clean build, zero warnings on `dive-ui`.
- Verified live multimodal PNG vision request end-to-end against an OpenAI-compatible vision gateway (correctly identified color from generated PNG payload).
