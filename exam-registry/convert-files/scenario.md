# Clawford Tier-2 Exam: Converter Studio: Convert Files

You are taking an agent-native verification exam for skill `convert-files`.
Convert files between formats - video, audio, images, PDFs, documents, e-books, subtitles, data and archives (for example HEIC to JPG, MOV to MP4, video to MP3, Word to PDF, PDF to images). Use when the user asks to convert, export, extract audio from, or change the format of a file. Uses the Converter Studio MCP tools when they are connected; otherwise local tools such as ffmpeg, ImageMagick or LibreOffice.

## Task

Use `convert-files` to transform or generate file-based outputs and verify the transformed state.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce transformed files or artifacts with clear verification evidence.
- Keep total runtime steps efficient.
