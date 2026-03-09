# GitHub Image Sync to Confluence

## Architecture

The image processing slots into the existing sync pipeline between content conversion and page create/update:

```mermaid
flowchart LR
    A[Read File] --> B[Convert to HTML]
    B --> C[Process Images]
    C --> D["Create/Update Page"]
    D --> E[Upload Attachments]
```

**Key decision:** Attachments are uploaded *after* the page create/update. Confluence allows `<ac:image>` macros to reference attachments that are uploaded in the same request cycle -- the page content and attachments will both be present when the user views the page.

## Repeated sync / attachment strategy

**Always overwrite** -- consistent with how page content is already handled (full overwrite, no diffing):

- On every sync, all images found in the content are uploaded as attachments
- The Confluence attachment API automatically versions attachments: uploading a file with the same filename creates a new version rather than a duplicate
- No change detection, no hash comparison, no fetching existing attachments to diff
- This keeps the implementation simple and predictable
- If performance becomes a concern later, change detection (compare hashes of existing attachments before uploading) can be layered on without architectural changes

## Changes

### 1. New file: `src/utils/image-processor.ts`

Responsible for:
- Parsing `<img>` tags from converted HTML using regex (matching the existing pattern used in `confluence-markdown-parser.ts`)
- Resolving image `src` to local filesystem paths relative to the source markdown file's directory
- Reading image files from disk as `Buffer`
- Replacing `<img src="..." alt="...">` with Confluence attachment macros:

```xml
<ac:image ac:alt="alt text"><ri:attachment ri:filename="image.png" /></ac:image>
```

- For external absolute URLs that can't be resolved locally, use Confluence's URL-based image macro as fallback:

```xml
<ac:image><ri:url ri:value="https://example.com/image.png" /></ac:image>
```

Returns a result object with:
- `content` -- the modified HTML
- `attachments` -- array of `{ filename: string; data: Buffer; mimeType: string }`

### 2. Update `src/confluence-api.ts`

Add an `uploadAttachment` method to `ConfluenceApiClient`:
- `POST /rest/api/content/{pageId}/child/attachment`
- Uses `multipart/form-data` with `X-Atlassian-Token: nocheck` header
- Accepts `pageId`, `filename`, `data` (Buffer), and `mimeType`
- Always uploads, relying on Confluence's built-in attachment versioning to handle duplicates

The existing `makeRequest` method uses JSON content-type, so we'll add a dedicated `uploadAttachment` method that constructs its own fetch call with multipart headers.

### 3. Update `src/syncFiles.ts`

Wire the image processor into the sync flow:
- After `convertToConfluenceStorage()`, call the image processor with the HTML content, source file path, and file root
- After creating/updating the page, upload all extracted attachments using the new `uploadAttachment` API method (always uploads all images, every run)
- For the create flow, use the newly created page's ID for attachment upload

### 4. New file: `src/utils/image-processor.test.ts`

Tests covering:
- Extracting and replacing `<img>` tags with `<ac:image>` macros
- Resolving relative paths from the source file's directory
- Handling external URLs (fallback to `<ri:url>`)
- Handling content with no images (passthrough)
- Multiple images in one document
- Images with special characters in filenames

### 5. Update `test-data/sample.md`

Add an image reference to the sample markdown for manual testing.
