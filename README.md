# Vibe Coding Playground (ArkCoder)

Generate a runnable "single-file Web App" (`HTML + CSS + JavaScript`) from a one-sentence idea, and preview it in real-time on the page.

This template consists of two parts:
- **Frontend**: Next.js 14 Static Export (`output: "export"`), responsible for inputting prompts and displaying/previewing the generated results.
- **Backend**: Pages Functions (`functions/` directory), which calls the [Byteplus ModelArk Chat Completions API](https://docs.byteplus.com/en/docs/ModelArk/1494384) to generate code.

The generated result will be treated as a **complete HTML document** and previewed in a sandbox via `<iframe srcdoc="...">`.

## Runtime Environment

- Node.js `>= 18.17`
- npm

## Quick Start (Local Development)

1. Install dependencies

```bash
cd template/vibe-coding
npm install
```

2. Start the frontend (UI)

```bash
npm run dev
```

It will open `http://localhost:3000` by default.

3. Configure the "Generate Code" API address
- After deploying to Pages: `/functions/api/generateCode`
- After running a local function proxy/gateway: `http://localhost:<port>/functions/api/generateCode`

## Deploying to Pages

This template uses a "Static Site + Functions" combination deployment:
- After `npm run build`, static resources are output to `out/`.
- The `functions/` directory is deployed as Pages Functions (providing `/functions/api/generateCode`).

```bash
npm run build
```

Note: On the Pages platform, you can choose to automatically create Ark resources. Pages will automatically create an Ark model endpoint for you, and the relevant information of the endpoint will be injected into the function in the form of environment variables.

If you have already created an Ark model endpoint in advance, you can also manually configure the corresponding environment variables when creating the project, so that your project can directly use this resource.

## Ark Environment Variables (Functions Side)

Functions will read from **server-side environment variables**:
- `ARK_MODEL_ID`: Model/Endpoint ID
- `ARK_API_KEY`: Ark API Key

## Usage

- Enter a requirement on the homepage (e.g., "Build a calculator app").
- Click generate, and the iframe on the right will render the preview as the stream returns.
- The left side can display the complete generated `index.html` code.

## Directory Structure

- [app/(main)/page.tsx](app/(main)/page.tsx): Main page (input, request, streaming read, display)
- [components/code-viewer.tsx](components/code-viewer.tsx): Code display + iframe `srcdoc` preview
- [functions/api/generateCode.js](functions/api/generateCode.js): Calls Ark (`stream: true`) and parses SSE `data: ...` into plain text output

## Implementation Details

- The frontend reads the streaming response via `ReadableStream`, continuously concatenating text and updating `generatedCode`.
- Functions use `TransformStream` to parse Ark SSE data line by line, extract `choices[0].delta.content`, and output it directly.
- The generated code is required to "only return HTML, no Markdown wrapper", and start with `<!DOCTYPE html>`.

## Security & Precautions

- Do not expose `ARK_API_KEY` to the browser side; it must only exist in the server-side environment variables of Functions.
- The generated HTML will execute scripts in the iframe.
- The current Ark request address is fixed to `https://ark.ap-southeast.bytepluses.com/api/v3/chat/completions` (see [generateCode.js](functions/api/generateCode.js)); if you need to adapt to other Regions/domains, please adjust it in the function.

## Credits

- Inspired by [llamacoder](https://github.com/Nutlope/llamacoder)
- Derived from [deepseekCoder](https://github.com/sing1ee/deepseekCoder)
