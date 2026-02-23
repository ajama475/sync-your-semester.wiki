# Frontend

## Stack
- Next.js (App Router)
- React
- TailwindCSS
- lucide-react icons

## Routes
- `/` - landing + main PanicUpload experience (current)
- (Optional future) `/panic` - dashboard shell route if added later

## Core Components
### PanicUpload
File: `frontend/app/components/PanicUpload.tsx`
Role: Orchestrates the entire flow:
- parse PDF → extract → merge/manual edits → filter → export `.ics`
- manages selected candidate + Inspector

### UploadCard
File: `frontend/app/components/UploadCard.tsx`
Role:
- drag/drop PDF + input picker
- status and basic UX messaging

### DeadlineList
File: `frontend/app/components/DeadlineList.tsx`
Role:
- table-style list of candidates
- selection + “Manual Entry”

### Inspector
File: `frontend/app/components/Inspector.tsx`
Role:
- edit title/type/date/time
- show evidence snippet + matched keywords
- warns on low confidence

## Theme
Theme variables and utility classes live in:
- `frontend/app/globals.css`

Key utilities:
- `.bento-card`
- `.glass`
- `.upload-zone-active`