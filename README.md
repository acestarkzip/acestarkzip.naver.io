# SSS Robotics | Notion-to-Naver Blog Draft Automation

A content preparation pipeline that converts selected Notion articles into Naver Blog-ready drafts, formatted documents, and media packages. The default selection is the current date in Korea Standard Time (KST).

## Design principles

- Prepare content for Naver's editor without attempting to reproduce unsupported Notion-specific formatting.
- Use TXT for plain text, DOCX for formatted content, and HTML for preview only.
- Number images in source order under `images/` using the existing naming convention.
- Highlight image insertion placeholders in DOCX and match them to image file numbers.
- Preserve YouTube, website, and email text links without generating contact-card images.
- GitHub Actions prepares drafts only; it does not log into Naver or publish posts. Review and publication remain manual.

## Scheduled and manual execution

Workflow: `.github/workflows/naver-blog.yml`. The documented schedule is 07:07 and 19:07 KST daily. Use **Actions → Naver Blog Drafts → Run workflow** for manual execution.

Supported selection modes: `Today`, `Yesterday`, `Week`, `Month`, and `ALL`.

- New pages generate drafts.
- Unpublished pages are refreshed when `last_edited_time` or the content-block hash changes.
- Missing draft folders or required output files are regenerated.
- Unchanged, complete drafts are skipped.
- Pages marked `published` are protected in every mode.
- Date intervals use separate start and end conditions combined with the Notion API's `and` filter.
- Sunday runs additionally check pages edited within the previous 14 days, regardless of publication date.
- The first day of each month runs a full query.

## Configuration

Share the source database with the Notion integration. Configure the following in **Settings → Secrets and variables → Actions**:

| Secret | Purpose |
| --- | --- |
| `NOTION_TOKEN` | Notion integration credential |
| `NOTION_DATABASE_ID` | Source database identifier |

### Notion properties

The Korean names below are literal schema defaults, not prose requiring translation.

| Environment variable | Default property | Purpose |
| --- | --- | --- |
| `NOTION_PROPERTY_TITLE` | `제목` | Article title |
| `NOTION_PROPERTY_DATE` | `날짜` | Publication date filter |
| `NOTION_PROPERTY_MEMO` | `간단메모` | Internal notes |
| `NOTION_PROPERTY_TAGS` | `태그` | Internal metadata; not inserted into drafts |

### Additional settings

| Variable | Default | Purpose |
| --- | --- | --- |
| `FETCH_MODE` | `Today` | Local selection mode; supplied by Actions in automated runs |
| `MAX_DOWNLOAD_MB` | `50` | Per-file media download limit |
| `CODE_FONT_PATH` | Automatic detection | Optional code-image font path |

## Generated files

Output is stored in `Naver_Drafts/<date>_<title>/`. Existing Korean filenames are retained for compatibility with the generator.

| File | Purpose |
| --- | --- |
| `00_네이버_블로그_사용방법.txt` | Usage instructions |
| `01_네이버_제목.txt` | Article title |
| `02_네이버_본문.txt` | Plain-text article |
| `02_네이버_본문_서식.docx` | Formatted article with image placeholders |
| `03_이미지_목록.txt` | Ordered image list |
| `04_발행_체크리스트.txt` | Publication checklist |
| `05_코드_원문.txt` | Original code backup, when applicable |
| `06_미리보기.html` | Browser preview only |
| `07_이미지_전체.zip` | Image download bundle |
| `images/` | Numbered images in source order |
| `metadata.json` | Notion page ID and processing metadata |

## Publication workflow

1. Download and extract the relevant draft folder.
2. Copy the title from the title TXT file into Naver Blog.
3. Open the formatted DOCX in Word and paste its body into the editor.
4. Verify formatting after pasting: heading sizes are H1 30 pt, H2 28 pt, H3 24 pt, H4 19 pt, and body 15 pt.
5. Extract the image ZIP, upload the images, and place each numbered image at its matching highlighted placeholder. Remove the placeholder text.
6. Check the ordered image list and the YouTube, website, and email links.
7. Use the plain TXT version when formatting is unnecessary. TXT cannot retain font sizes or yellow highlights.
8. Use HTML only for browser preview, not for copying content into Naver.
9. Review the publication checklist and final preview, then publish manually.

## Code rendering

Code snippets are rendered as images, including Korean comments. The original code is preserved separately when applicable. GitHub Actions installs `fonts-noto-cjk`; local execution searches installed Korean-compatible fonts.

## Incremental updates and recovery

`processed_pages.json` stores per-page processing history, including Notion edit timestamps and generated folders. Do not routinely delete or reset it.

```json
{
  "version": 1,
  "pages": {}
}
```

On the first run with content hashes, older unpublished drafts within the selected range may be refreshed once. Later runs skip unchanged complete outputs. Missing files are restored automatically. The `Week` selection covers the most recent seven days by publication date; the Sunday `EDITED_WEEK` run also detects edits to older articles.

## Privacy and security

In a public repository, committed drafts, images, and processing metadata are publicly accessible. Review content before committing it and restrict repository visibility where appropriate. Store API credentials exclusively in GitHub Secrets or local environment configuration, never in committed files.

[SSS Robotics](https://www.sssrobotics.com/)
