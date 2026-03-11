# File Merger Tools

A collection of web-based file merging tools with a modern, user-friendly interface.

## 🚀 Quick Start

Open `main.html` in your web browser to access both tools from a central navigation page.

## 📊 Excel Merger (index.html)

A simple web application that allows users to upload multiple Excel files and merge them into a single Excel workbook.

### Features
- Upload multiple Excel files (.xlsx, .xls)
- Merge all sheets from the input files into one workbook
- Sheet names are kept as the file names (without extension)
- After merging, enter a custom filename and download the merged workbook
- Client-side processing (no data sent to server)

### Usage
1. Open `index.html` in a web browser.
2. Click on the file input to select multiple Excel files.
3. Click the "Merge Files" button.
4. Once merged, enter your desired filename and click "Download".

## 📄 PDF Merger (pdf_merger.html)

A web application for merging PDF files with page selection.

### Features
- Upload multiple PDF files
- Specify which pages to merge from each file (e.g., 1-3,5)
- Merge selected pages into one PDF
- Download the merged PDF with custom filename
- Client-side processing

### Usage
1. Open `pdf_merger.html` in a web browser.
2. Upload PDF files.
3. For each file, specify the pages to include (e.g., "1-5" for pages 1 through 5, or "1,3,5" for specific pages).
4. Click "Merge PDFs".
5. Enter filename and download.

## ✨ Main Navigation (main.html)

A beautiful landing page that provides easy navigation to both merging tools.

### Features
- Clean, modern design with gradient backgrounds
- Feature overview and descriptions
- Direct links to both Excel and PDF merger tools
- Responsive design for all devices

## Requirements
- A modern web browser with JavaScript enabled.
- No server or additional software required.

## Libraries Used
- [SheetJS (xlsx)](https://sheetjs.com/) for Excel handling
- [PDF-lib](https://pdf-lib.js.org/) for PDF handling

## Security & Privacy
- All processing happens locally in your browser
- Files are never uploaded to any server
- No data collection or tracking