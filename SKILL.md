---
name: pdf-to-obsidian-note
description: Extract text from PDF files (using OCR when necessary), analyze content to identify key concepts and definitions, and create a structured Obsidian note summarizing the document.
category: productivity
---

# PDF to Obsidian Note Skill

## Description
This skill extracts text from PDF files (using OCR when necessary), analyzes the content to identify key concepts, definitions, and important statements, and creates a structured Obsidian note summarizing the document.

## When to Use
- When you have a PDF document you want to understand and summarize
- When you want to create structured knowledge notes in your Obsidian vault
- When dealing with scanned PDFs or image-based PDFs that require OCR
- For academic papers, books, reports, or any PDF content you want to capture in your knowledge base

## Prerequisites
- macOS or Linux environment (for OCR tools)
- Required tools installed:
  - `pdftoppm` (from poppler) for PDF to image conversion
  - `tesseract` with language data for OCR
  - Standard shell utilities (find, wc, etc.)
- Optional but recommended: Italian language data for tesseract (`tesseract-lang`)

## Step-by-Step Process

### 1. Prepare the PDF
```
# Ensure you have the PDF file ready
# Example: ~/Downloads/document.pdf
```

### 2. Convert PDF to Images (if not already done)
```bash
# Convert PDF to PNG images at 150 DPI for good OCR quality
pdftoppm -png -r 150 /path/to/document.pdf /path/to/output_prefix
```
This will create files like: `output_prefix-001.png`, `output_prefix-002.png`, etc.

### 3. Extract Text Using OCR
```bash
# Set TESSDATA_PREFIX environment variable
export TESSDATA_PREFIX=/opt/homebrew/share/tessdata  # macOS with Homebrew
# or
export TESSDATA_PREFIX=/usr/share/tessdata  # Linux

# Process pages in batches to avoid timeouts and track progress
BATCH_SIZE=50
PAGE_COUNT=$(ls output_prefix-*.png | wc -l)
echo "Found $PAGE_COUNT pages to process"

> extracted_text.txt  # Clear or create output file
for ((i=1; i<=PAGE_COUNT; i+=BATCH_SIZE)); do
  end=$((i + BATCH_SIZE - 1))
  if [ $end -gt $PAGE_COUNT ]; then
    end=$PAGE_COUNT
  fi
  echo "Processing pages $i to $end..."
  for png in output_prefix-*.png; do
    # Extract page number from filename like output_prefix-001.png
    page_num=$(echo "$png" | grep -o '[0-9]\+' | head -1)
    # Pad to 3 digits for comparison
    page_num_padded=$(printf "%03d" $page_num)
    if [ $page_num_padded -ge $i ] && [ $page_num_padded -le $end ]; then
      echo "Processing $png (page $page_num_padded)..."
      tesseract "$png" stdout -l ita 2>>tesseract_errors.log >> extracted_text.txt
      echo "--- End of $png ---" >> extracted_text.txt
    fi
  done
done

# Check for OCR errors
if [ -s tesseract_errors.log ]; then
  echo "Warnings: Tesseract encountered some issues (see tesseract_errors.log)"
fi
```

### 4. Analyze and Summarize
The skill will then:
- Count total pages, characters extracted
- Identify key concepts using improved filtering:
  - ALL CAPS headings (minimum 3 chars)
  - Title case section headers
  - Numbered sections (Capitolo, Sezione, Parte)
  - Lines containing domain-specific terms with quality filtering
  - Bulleted/numbered list items (cleaned)
  - Lines ending with proper punctuation (.!?:;)
  - Exclude OCR artifacts and incomplete sentences
- Extract definitional sentences using Italian patterns:
  - "è definito", "si intende", "concetto di", "definizione di"
  - "significa che", "cioè", "ovvero", "in altre parole"
  - "definizione", "definirsi come"
- Extract assertive/observational statements:
  - "secondo", "gli autori affermano", "si può osservare che"
  - "notiamo che", "evidenzia che", "dimostra che"
  - "si afferma che", "risulta che", "evidente che"
- Apply semantic clustering to reduce redundancy
- Prioritize concepts by relevance score (technical term density + structural importance)

### 5. Create Obsidian Note
The skill creates a structured markdown note in your Obsidian vault with:
- Title based on the PDF filename
- Metadata about the extraction process
- Sections for:
  - Key concepts identified
  - Fundamental definitions
  - Important observations/statements
  - Methodology notes
  - Contextual links (when applicable)

## Parameters
When using this skill via the agent, you would typically:
1. Specify the PDF file path
2. Indicate the target Obsidian vault and folder
3. Optionally specify language for OCR (default: Italian)
4. Optionally adjust OCR resolution (default: 150 DPI)

## Example Usage
```text
Process the PDF at ~/Downloads/Pragmatica della comunicazione umana.pdf
Create a note in ~/Desktop/obsidian vault/ADE/Comunicazione/
Use Italian OCR language
```

## Output
- A structured markdown note in your Obsidian vault
- A complete text dump of the OCR output (for reference)
- An analysis summary file

## Tips and Best Practices
- For best OCR results, use 150-300 DPI when converting PDF to images
- Italian language data significantly improves accuracy for Italian texts
- The skill automatically handles failed OCR attempts by retrying without language specification
- Processing time scales linearly with page count (~0.6 seconds per page on modern hardware)
- Large PDFs (>100 pages) may take several minutes to process
- Always verify the output note for OCR errors, especially with technical terminology

## Customization
You can modify the skill to:
- Change the OCR language (edit the "-l ita" parameter)
- Adjust the DPI for image conversion
- Modify the concept/definition extraction patterns
- Change the Obsidian note structure or sections
- Add support for other output formats (not just markdown)

## Troubleshooting
- If Tesseract can't find language data: Set TESSDATA_PREFIX correctly
- If pages are missing: Ensure all PNG files were generated from the PDF
- If text quality is poor: Try increasing the DPI during PDF to image conversion
- If special characters are garbled: This is a known OCR limitation; manually correct in the note if needed

## Related Skills
- `obsidian`: For direct interaction with Obsidian vault
- Various academic and research skills for processing specific types of documents