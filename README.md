# sandeep-juneja.github.io

Personal academic website of **Prof. Sandeep Juneja**, Professor of Computer Science at Ashoka University and Director of the Safexpress Centre for Data, Learning and Decision Sciences (SCDLDS).

Live site: https://sandeep-juneja.github.io/

The site is a single static HTML page served by GitHub Pages from the `main` branch. There is no build step: any change committed to `main` goes live within a minute or two.

## What's in the repo

| Path | What it is | Used by the live site? |
|---|---|---|
| `index.html` | The home page (Bootstrap 5, loaded from a CDN) | Yes |
| `FamilyTree.htm` | "My Academic Family Tree" page, linked from the home page | Yes |
| `files/Resume_<Mon>_<Year>.pdf` / `.docx` | The current CV, in PDF (linked) and Word (editable source) | Yes, the PDF |
| `files/publications.pdf` | Publications list, linked from the home page | Yes |
| `files/Publications.docx` | Word source for `publications.pdf` | Source file |
| `files/brief_bio.pdf` / `.docx` | Short bio (PDF linked) and its Word source | Yes, the PDF |
| `files/images/image005.jpg` | Profile photo on the home page | Yes |
| `avail_papers/` | Archive of paper PDFs and preprints, kept at its original path so any outside links to it keep working | Not linked from the home page |
| `archive/` | Older files no longer used by the site (see below) | No |

## How to update the CV

1. Edit the latest `files/Resume_<Mon>_<Year>.docx` and export a PDF.
2. Save both as a new version, e.g. `files/Resume_Jan_2027.docx` and `files/Resume_Jan_2027.pdf`, and upload them to `files/`.
3. In `index.html`, update the Resume link and its date:
   ```html
   <a href="./files/Resume_Jan_2027.pdf">Resume</a> (Last updated January 2027)<br>
   ```
4. Move the previous version's `.docx` and `.pdf` into `archive/files/`.

The same pattern applies to `publications.pdf` and `brief_bio.pdf`: edit the `.docx`, export to PDF, and replace the PDF under the same name so the link in `index.html` keeps working.

## The `archive/` folder

Nothing has been deleted from this repo. Files that the live site no longer links to were moved into `archive/`, keeping their original folder structure (for example, `files/Resume_May_2024.pdf` is now `archive/files/Resume_May_2024.pdf`). They include:

- older CV versions (May 2024 to October 2026)
- unused photos from `files/images/`
- an older copy of `publications.pdf` and an empty `publications.docx` from the repo root
- files left over from earlier versions of the home page made in Word and TextEdit (`index.docx`, `index_files/`, `index_2_files/`, `index-2_files/`, `index.fld/`, `index.rtfd/`, `index2.rtfd/`, `index copy.rtfd/`, `index copy.webarchive`)
- a photo (`sandeep.jpg`) from the repo root

`.DS_Store` files are macOS system files and can be ignored.

To bring a file back into use, move it out of `archive/` and link to it from `index.html`.
