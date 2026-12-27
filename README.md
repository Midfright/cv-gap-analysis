# CV Gap Analysis

Upload a CV as a PDF, paste a job description, and get back which
requirements you match, which you partly match, and which you're
missing.

Small project used to test Claude Code, React
and Vite. It works, but more of a small test for me to use personally, not a product.

## Stack

React + Vite. `pdfjs-dist` for client-side PDF text extraction.
Gemini API with structured JSON output.

## TO RUN:

1. `npm install`
2. Create `.env.local` with `VITE_GEMINI_KEY=your_key`
   (get one free at aistudio.google.com)
3. `npm run dev`

NOTE:
- No timeout or retry on the API call.
